---
name: optimizing-rust-performance
description: |
  用于 Rust 函数、模块和热点路径的性能审查或优化。识别重复计算、高复杂度操作、分配与拷贝，
  保持语义和 API 兼容性，并比较代表性输入下的性能。普通重构中已有瓶颈证据时也适用。
allowed-tools:
  - Read
  - Edit
  - Grep
  - Glob
metadata:
  trigger: Rust 代码性能审查 / 重构 / 热点路径优化 / 减少 heap 分配
  source: 基于 Rust 性能优化通用最佳实践 + 真实 baseline 测试提炼
---

# Rust 性能优化（Performance Optimization）

## 工作流程

1. 确认目标和调用路径。性能审查报告发现、证据和适用条件。执行优化时，先检查调用方依赖的
   顺序、重复项、所有权、合法输入和公开 API。
2. 依据采样或代码中的证据定位候选热点，优先检查随输入规模增长的重复工作，再看分配和拷贝。
   记录常见输入及上限场景，尽可能复用现有基准。需要建立局部基准或判断差异是否超过噪声时，
   读 [局部基准与算法案例](references/benchmarking.md)。
3. 针对同一负载比较最小可行改动，并复验调用方行为。记录已测量的指标和构建配置。
   缺少测量条件时，写明能确认的复杂度或分配变化及待证实的运行时收益。

构建参数、全局分配器和线程争用等需要跨模块证据的问题，按系统级性能实验处理。

## 算法与复杂度

一批待查 ID 逐个调用 `allowed.contains(&id)` 时，切片查找可能扫描整个允许列表。
设待查 ID 有 `n` 个，允许 ID 有 `m` 个，最坏成本为 O(n × m)。
当允许列表在本批查询期间稳定时，先构建 `HashSet` 再查找，预期总成本为 O(m + n)，
额外空间为 O(m)。只用集合做成员判断，继续遍历原待查序列，以保留顺序和重复项。

比较短列表的直接扫描、建表后立即查询、复用现成索引三种情况。允许列表已排序时也可比较
`binary_search`，每批 O(n log m) 且无需另建索引。每次重建时把构建成本计入基准，
跨请求复用时确认索引能在源数据更新后按契约失效。

## 核心模式（触发条件 → 动作）

### 模式 1：集合删除（顺序无关时）

**触发**：代码用 `.remove(index)` 删除 `Vec` 元素，且调用方不关心顺序。

**动作**：用 `.swap_remove(index)` 将末尾元素移到被删位置，省去后续元素整体左移，复杂度为 O(1)。

```rust
// ❌ O(n)：删中间元素要把后面所有元素左移
self.items.remove(index);

// ✅ O(1)：末尾元素换位，不保证顺序
self.items.swap_remove(index);
```

**收益**：删除操作的最坏时间复杂度由 O(n) 降为 O(1)。

### 模式 2：集合过滤

**触发**：从借用的 `Vec` 逐个克隆保留项、构建新集合，且可以直接修改原集合。

**动作**：用 `.retain()` 原地过滤并保留剩余项的相对顺序。谓词确实需要修改元素时用
`.retain_mut()`。确认原集合可以保留原有容量。

```rust
// ❌ 分配第二个 Vec + 每个元素 clone
let mut kept = Vec::new();
for item in &self.items {
    if item.in_stock { kept.push(item.clone()); }
}
self.items = kept;

// ✅ 原地过滤，零额外分配，零 clone
self.items.retain(|item| item.in_stock);
```

**收益**：上例省掉新 `Vec` 的缓冲区及保留项的克隆。由 `into_iter().filter().collect::<Vec<_>>()`
消费原集合时，标准库在满足条件的情况下可复用缓冲区，比较实际分配再决定。
[标准库原地收集实现](https://doc.rust-lang.org/src/alloc/vec/in_place_collect.rs.html)

### 模式 3：所有权转移，避免 clone

**触发**：调用方需要取走旧值，字段随后应清空或替换为新值。

**动作**：

- `Option<T>` 取值 → `option.take()`（取出并留 `None`，无 clone）
- `T: Default` 取出旧值 → `std::mem::take(dest)`（旧值返回，`dest` 变默认）
- 替换为指定值 → `std::mem::replace(dest, src)`（返回旧值，无深拷贝）

```rust
// ❌ clone 后原值仍在，字段没被清空（还可能是 bug）
fn clear_promo_by_clone(&mut self) -> Option<PromoCode> {
    self.active_promo.clone()
}

// ✅ take：取出所有权，字段变 None，无 clone
fn clear_promo(&mut self) -> Option<PromoCode> {
    self.active_promo.take()
}
```

**收益**：移动旧值可省掉深拷贝及其分配。确认替代值的构造成本，并在调用方需要保留源值时保留
`clone`。

### 模式 4：内联存储（短生命周期小集合）

**触发**：热点路径频繁创建小型 `Vec`，且大部分输入的元素数能放进固定容量。

**动作**：按实测元素数量与类型大小选择内联容量。`SmallVec` 将元素内联存放在容器自身，
超过容量时为元素另行分配堆缓冲区。

```rust
use smallvec::{SmallVec, smallvec};

fn tags_for_vec(id: u32) -> Vec<String> {
    vec![format!("tag-{id}-a"), format!("tag-{id}-b")]
}

// 容器将两个 String 内联存放。每个 String 仍为文本分配缓冲区。
fn tags_for(id: u32) -> SmallVec<[String; 4]> {
    smallvec![format!("tag-{id}-a"), format!("tag-{id}-b")]
}
```

**收益**：上例省掉外层集合的一次堆分配。基准应覆盖常见负载和超过内联容量的负载，
并考虑内联容量如何影响容器大小。
[SmallVec 文档](https://docs.rs/smallvec/latest/smallvec/struct.SmallVec.html)

### 模式 5：Copy-on-Write 延迟分配

**触发**：字符串或切片处理通常可返回借用结果，少数输入需要生成新的拥有型结果。

**动作**：用 `Cow::Borrowed` 返回能直接从输入得到的切片，需要生成新内容时用 `Cow::Owned`。
下面的快速路径保留原有的 Unicode 小写规则。

```rust
use std::borrow::Cow;

fn normalize_owned(name: &str) -> String {
    name.trim().to_lowercase()
}

fn normalize(name: &str) -> Cow<'_, str> {
    let trimmed = name.trim();
    if trimmed.is_ascii() && !trimmed.bytes().any(|byte| byte.is_ascii_uppercase()) {
        Cow::Borrowed(trimmed)
    } else {
        Cow::Owned(trimmed.to_lowercase())
    }
}
```

**收益**：去除首尾空白由借用切片完成。裁剪后只含 ASCII 且无需转小写时，返回结果无需分配。
非 ASCII 输入沿用 `str::to_lowercase()`，保留重音字母及上下文相关的大小写转换，
并为非空结果分配字符串缓冲区。
[Rust 字符串小写规则](https://doc.rust-lang.org/std/primitive.str.html#method.to_lowercase)

## 热点路径额外模式

解析器、词法器或序列化代码出现在性能采样的热点中时，可以检查以下操作。

- **切片取词素**。用 `&input[start..pos]` 借用原输入，省去中间字符集合和结果拷贝。索引是字节偏移，并且 `&str` 的两个端点必须落在 UTF-8 字符边界上。
- **借用切片匹配后再拥有化**：先在借用的 `&str` 上 match 关键字（零分配），仅非关键字才 `.to_string()`。
- **按输入契约选择字符谓词**。协议只允许 ASCII 时，用 `is_ascii_digit()`、`is_ascii_alphabetic()` 或 `is_ascii_alphanumeric()` 表达约束。`char::is_digit(10)` 本身就只接受 ASCII 数字。

## 自检清单

- [ ] 删除或过滤改动是否保留调用方要求的顺序和容量行为？
- [ ] 转移所有权是否符合源值应保留、清空或替换的契约？
- [ ] 字符串改动是否保留合法输入及 Unicode 行为？
- [ ] 新增依赖或公开签名变更是否与实测收益相称？
- [ ] 是否使用相同的输入和构建对比两版，并标明仍待验证的结论？

## 改动成本

- 可以用现有数组、切片或迭代器实现时，将它们纳入比较。引入 `SmallVec` 等依赖时，计入容器体积和构建成本。
- `SmallVec` 改变返回类型。`Cow<'_, str>` 和借用的 `Token<'src>` 还会影响调用方能持有结果的时长。
  修改签名前检查受影响的调用方。
