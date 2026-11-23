---
name: rust-advanced-performance
description: |
  用于 Rust 系统级性能审查和实验，包括 Cargo 构建、分配器、SIMD、缓存布局、
  同步争用和解析架构。按瓶颈选择采集方法，比较吞吐、尾延迟、内存或构建成本，
  并判断收益是否足以支持系统级变更。
allowed-tools:
  - Read
  - Edit
  - Grep
  - Glob
metadata:
  trigger: Rust 系统级性能优化 / 编译期配置 / 内存布局与缓存 / 无锁并发 / 零拷贝架构
  related: 基础 skill optimizing-rust-performance 处理局部技巧；本 skill 处理架构级手段
---

# Rust 高级性能优化（系统级 / 架构级 / 编译器级）

## 实验流程

1. 明确主指标和约束。例如在同等请求速率下降低 p99，同时保持错误率与 RSS 在现有预算内。
   用目标平台上的代表性负载建立基线，并预先写下值得采用的最小收益。
2. 根据已有证据选择采集路径。需要采集时，按 [系统级测量与验收](references/measurement.md)
   只读相关场景。只有症状数据时，先补相关应用指标或设计可回退的单变量对照实验。
   若单个模块的改动能消除同一瓶颈，先验证成本较低的方案。
3. 每次改变一个变量，重复比较两版。先核对语义、兼容性和资源约束，再决定是否采用。
   纯审查报告证据和待验证方案。缺少工具、部署环境或负载时，说明证据缺口。

## 一、编译期与配置

### 模式 1：开启 LTO（Link-Time Optimization）

**触发**：release 构建的运行时间或二进制体积需要优化，尤其是涉及跨 crate 调用的工作负载。

**动作**：用现有 release 构建作为基线，在 workspace 根的 `Cargo.toml` 添加独立的实验 profile。
下面的配置对应 `cargo build --profile release-thin`。另测 `lto = "fat"`（等同于 `true`），
并单独改变 `codegen-units` 来判断它的影响。

```toml
[profile.release-thin]
inherits = "release"
lto = "thin"
```

**验证**：比较运行时间、产物大小、构建时间和峰值内存。收益随负载和工具链变化。
Cargo 默认的 `lto = false` 在适用条件下仍会做 crate 内的 ThinLTO。
[构建测量命令](references/measurement.md#构建与产物) · [Cargo Profiles](https://doc.rust-lang.org/cargo/reference/profiles.html#lto)

### 模式 2：更换内存分配器（jemalloc / mimalloc）

**触发**：高并发分配或内存占用需要调查。用分配统计、调用栈或受控实验检验分配器是否影响目标指标。

**动作**：在相同负载下比较当前全局分配器与 `mimalloc` 或 `jemalloc`。

```rust
// Cargo.toml: mimalloc = "0.1"
use mimalloc::MiMalloc;
#[global_allocator]
static GLOBAL: MiMalloc = MiMalloc;
```

**验证**：分配器可能降低竞争，也可能改变内存占用。比较吞吐、尾延迟和驻留内存，
并核对新增依赖的目标平台支持。
[运行时采集命令](references/measurement.md#运行时采样)

## 二、内存布局与缓存友好优化（Cache Locality）

CPU 密集型热点的核心：让数据紧凑、让缓存行命中。

### 模式 3：SIMD / 自动向量化

**触发**：对超大数组做相同数学运算（矩阵、图像处理、加密、批量数值计算）。

**动作**：先用连续切片上的逐元素循环，给编译器提供互不依赖的运算。用发布配置针对部署目标
检查生成代码。需要显式控制时可评估 nightly 的 `std::simd` 或 stable 可用的 `wide`、`pulp`。

```rust
pub fn add_each(values: &mut [f32], delta: f32) {
    for value in values {
        *value += delta;
    }
}
```

**验证**：是否向量化取决于编译器、目标指令集和循环形态，实际吞吐还受内存带宽等因素影响。
浮点 `sum::<f32>()` 的加法重排可能改变舍入结果，LLVM 在许多目标上会保留标量归约。
手写 intrinsics 时检查目标特性、剩余元素的处理和浮点语义。
[汇编与 CPU 采样](references/measurement.md#运行时采样) · [LLVM 浮点归约说明](https://llvm.org/docs/Vectorizers.html#reductions)

### 模式 4：数据布局、对齐与伪共享

**触发**：

- cache locality 差：热循环只访问大结构体的少数字段，导致读入较多用不到的数据。
- **伪共享（false sharing）**。不同核心频繁访问同一缓存行上的不同变量，其中至少有一个核心写入，
  导致缓存一致性开销。

**动作**：

- 用 `size_of` 和 `align_of` 检查当前布局。默认 Rust 布局允许编译器重排字段。`#[repr(C)]`
  按声明顺序布局，内部填充取决于每个字段的对齐要求。按访问模式评估拆分冷热字段。
- 用 `CachePadded` 隔开独立的热点变量，或按部署目标显式指定对齐。用 `[u8; N]` 将结构体大小
  补到 64 字节时，仍需单独检查类型的对齐。

```rust
use crossbeam_utils::CachePadded;
use std::sync::atomic::AtomicU64;

struct Counters {
    a: CachePadded<AtomicU64>,
    b: CachePadded<AtomicU64>,
}
```

**验证**：测量目标机器上多线程读写的吞吐和内存占用。`CachePadded` 采用随架构而异的估计值。
调整已有布局时，检查 FFI 以及依赖内存布局的二进制格式。
[Rust 类型布局](https://doc.rust-lang.org/reference/type-layout.html)
· [CachePadded 文档](https://docs.rs/crossbeam-utils/latest/crossbeam_utils/struct.CachePadded.html)

## 三、哈希表与并发

用采样、应用指标或受控实验判断哈希表或线程同步的成本。

### 模式 5：用 FxHash / AHash 替代默认哈希

**触发**：`HashMap` 读写是热点，且 key 来自可信输入（内部计算、无恶意外部输入）。

**动作**：把标准库 `HashMap` 作为基线，用实际的键分布和读写比例评估 FxHash 或 AHash。

```rust
use fxhash::FxHashMap; // = HashMap<K, V, FxBuildHasher>
let mut m: FxHashMap<&str, u32> = FxHashMap::default();
```

**验证**：比较整个查找和插入路径的耗时。对于不可信输入，保留为防御 HashDoS 设计的标准库默认
hasher。其具体算法由标准库决定。
[HashMap 文档](https://doc.rust-lang.org/std/collections/struct.HashMap.html)

### 模式 6：减少同步争用

**触发**：提高并发后出现锁等待、队列积压或尾延迟退化。分别调查锁、应用队列和 CPU 调度。

**动作**：

- 单独的计数器可用目标平台支持的原子类型。`Relaxed` 适用于只关心计数且无需同步其他数据的场景。
- Rust 1.67 起，标准库 `mpsc` 采用基于 `crossbeam-channel` 的实现。需要多消费者或
  `select!` 等功能时评估 `crossbeam-channel`，再用实际消息大小、队列容量和并发度比较。
- 并发哈希表可评估 `DashMap` 的分片读写锁。检查热点键分布、持锁范围和回调中的重入。

```rust
use std::sync::atomic::{AtomicU64, Ordering};
static HITS: AtomicU64 = AtomicU64::new(0);

fn record_hit() {
    HITS.fetch_add(1, Ordering::Relaxed);
}
```

**验证**：比较吞吐、尾延迟和锁等待。单个高频原子变量也可能成为争用热点。涉及多个字段的不变量
或发布其他数据时，按同步契约选择内存序或锁。
[Rust 1.67 发布说明](https://blog.rust-lang.org/2023/01/26/Rust-1.67.0/)
· [DashMap 源码](https://docs.rs/dashmap/latest/src/dashmap/lib.rs.html)
· [Rust 原子内存序](https://doc.rust-lang.org/std/sync/atomic/enum.Ordering.html)

## 四、零拷贝架构（Zero-Copy）

### 模式 7：借用反序列化（Serde / `Deserialize<'de>`）

**触发**：解析 JSON/二进制时为每个字符串字段分配新 `String`，profiling 显示分配是热点。

**动作**：从切片反序列化 JSON 时，使用带 `#[serde(borrow)]` 的 `Cow<'a, str>`。无转义的
字符串可直接借用，需解码的转义字符串由解析结果持有。只有输入格式能保证字段可直接借用时，
才考虑使用 `&'a str`。

```rust
use serde::Deserialize;
use std::borrow::Cow;

#[derive(Deserialize)]
struct User<'a> {
    #[serde(borrow)]
    name: Cow<'a, str>,
    #[serde(borrow)]
    email: Cow<'a, str>,
}

fn parse_user(input: &[u8]) -> serde_json::Result<User<'_>> {
    serde_json::from_slice(input)
}
```

**验证**：覆盖普通字符串与带转义的合法 JSON，并测量可借用字段节省的分配。结果中的借用字段
受输入缓冲区生命周期约束。从 `Read` 流直接反序列化或需要尽早释放大缓冲区时，评估使用拥有型字段。
[Serde 反序列化生命周期](https://serde.rs/lifetimes.html#transient-borrowed-and-owned-data)

## 改动说明

报告瓶颈证据、基线与改动后的指标，以及受影响的构建时间、内存或 API。
记录工作负载、构建配置、目标平台、重复次数和波动。系统级变更需要代表性端到端负载来核对局部结果。
按 [验收方法](references/measurement.md#判断收益是否可复现) 区分可复现收益、候选方案和已观察到的回退。

## 自检清单（应用系统级优化前逐条过）

- [ ] 是否建立了能代表部署场景的基线，并检查过成本更低的局部改动？
- [ ] 构建配置和分配器的影响范围、运行收益及构建成本是否已经验证？
- [ ] SIMD 和布局变化是否符合目标指令集、浮点语义、对齐及 FFI 约定？
- [ ] 更换 hasher 的路径是否只处理可信输入？
- [ ] 同步改动是否保留所需的内存序、阻塞行为和数据不变量？
- [ ] 借用解析是否覆盖转义输入？调用方能否满足结果对输入生命周期的要求？
