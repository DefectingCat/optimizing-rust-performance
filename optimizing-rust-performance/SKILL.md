---
name: optimizing-rust-performance
description: |
  用于 Rust 局部性能审查和优化，包括降低复杂度、减少分配或拷贝，以及优化热点路径。
  当任务明确涉及性能，或代码审查中发现可能影响性能的问题时使用。审查时记录证据和建议，
  执行优化时确认语义与 API 兼容性，并用代表性负载验证收益。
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

## 优化顺序

```
1. 算法与复杂度 — 输入规模增大时，操作成本如何增长？
2. 内存分配     — 热点路径有哪些可以省掉的分配或拷贝？
3. 数据布局     — 内存访问模式、数据大小或对齐是否影响缓存命中？
4. 并发         — 实测表明锁竞争是瓶颈时，再评估同步方案。
```

## 审查与修改

遇到下列模式时，先确认调用方依赖的顺序、所有权、输入行为和公开 API。纯审查任务记录发现和证据。
执行性能优化时，先建立适合目标的基线，再应用有依据且保持契约的改动，并用相同负载比较改动前后。
测量条件不足时，说明已确认的复杂度或分配差异，以及还需验证的性能结论。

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

## 改动说明

说明瓶颈、改动适用条件及已确认的复杂度或分配变化。可以用 Flamegraph 找 CPU 热点，
用 Criterion 比较局部实现，再用代表性负载核对端到端影响。报告实测值时带上输入规模和构建配置。

## 自检清单（提交 Rust 改动前逐条过）

- [ ] 删除或过滤改动是否保留调用方要求的顺序和容量行为？
- [ ] 转移所有权是否符合源值应保留、清空或替换的契约？
- [ ] 字符串改动是否保留合法输入及 Unicode 行为？
- [ ] 新增依赖或公开签名变更是否与实测收益相称？
- [ ] 是否验证了代表性输入，并标明仍待验证的结论？

## 注意（应用前必读 —— 防止过度优化）

优化有成本。应用下列模式前先权衡，**别为了用模式而用**：

- **先处理已确认的瓶颈**。考虑 `#[inline]`、手动 SIMD 或 `unsafe` 前，先试能降低算法复杂度或减少热点分配的改动。
- **新增依赖有代价**：`SmallVec`/`TinyVec` 要加 crate 依赖、增加编译时间。只为"通常 2-3 个元素"就在非热点代码里引入依赖，多半不划算——优先考虑能否直接用数组 `[T; N]` / slice / 返回迭代器。
- **返回类型变化会影响调用方**。`SmallVec` 改变返回类型。`Cow<'_, str>` 和借用的 `Token<'src>` 还要求调用方考虑输入缓冲区的生命周期。修改签名前检查受影响的调用方。
- **量入为出**：Cow/SmallVec 引入复杂度，确认该路径真的是热点或高频才上。非热点的小函数直接 `Vec`/`String` 更清晰。

**决策速查**：

| 情况                 | 推荐                                        |
| -------------------- | ------------------------------------------- |
| 非热点、简单工具函数 | 直接 `Vec`/`String`/`clone`，别上模式       |
| 公开 API 返回类型    | 检查类型与生命周期的兼容性                 |
| 内部热点函数         | 按成本评估 Cow、SmallVec 或借用切片          |
| 新增依赖             | 先看能否用 `[T; N]` / 迭代器 / 现有类型替代 |
