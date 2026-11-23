# 局部基准与算法案例

优先复用项目已有的基准框架和发布配置。仅在需要隔离某个局部热点且项目没有对应基准时，
使用下面的 Criterion 示例。示例固定查询数为允许列表长度的两倍，命中率为 50%。
实际使用时独立改变两个长度，并按负载调整命中率、命中位置和访问顺序。

## 多次成员查询

下面比较逐次扫描、每批建索引和跨批复用索引。三个版本都按原查询序列计数，查询中的重复
ID 会各计一次，允许列表中的重复 ID 不会使单次匹配多计。返回列表时也应按原序列过滤。

将依赖和基准声明合并到示例 crate 的 `Cargo.toml`。已有 Criterion 时沿用项目版本及其 MSRV。

```toml
[dev-dependencies]
criterion = "0.8"

[[bench]]
name = "membership"
harness = false
```

将下面的代码放进 `benches/membership.rs`。

```rust
use std::{collections::HashSet, hint::black_box};

use criterion::{BenchmarkId, Criterion, Throughput, criterion_group, criterion_main};

fn scan(queries: &[u64], allowed: &[u64]) -> usize {
    queries.iter().filter(|id| allowed.contains(id)).count()
}

fn lookup(queries: &[u64], index: &HashSet<u64>) -> usize {
    queries.iter().filter(|id| index.contains(*id)).count()
}

fn build_and_lookup(queries: &[u64], allowed: &[u64]) -> usize {
    let index = allowed.iter().copied().collect();
    lookup(queries, &index)
}

fn benchmarks(c: &mut Criterion) {
    let queries = [3, 1, 3, 2, 0];
    let allowed = [3, 3, 0];
    assert_eq!(scan(&queries, &allowed), 3);
    assert_eq!(build_and_lookup(&queries, &allowed), 3);
    assert_eq!(build_and_lookup(&queries, &[]), 0);
    assert_eq!(build_and_lookup(&[], &allowed), 0);

    let mut group = c.benchmark_group("membership");
    for size in [8_u64, 128, 4096] {
        let allowed: Vec<u64> = (0..size).map(|id| id * 2).collect();
        let queries: Vec<u64> = (0..2 * size).collect();
        let index: HashSet<u64> = allowed.iter().copied().collect();
        assert_eq!(scan(&queries, &allowed) as u64, size);
        assert_eq!(lookup(&queries, &index) as u64, size);
        assert_eq!(build_and_lookup(&queries, &allowed) as u64, size);
        group.throughput(Throughput::Elements(queries.len() as u64));

        group.bench_function(BenchmarkId::new("scan", size), |b| {
            b.iter(|| scan(black_box(&queries), black_box(&allowed)));
        });
        group.bench_function(BenchmarkId::new("build_and_lookup", size), |b| {
            b.iter(|| build_and_lookup(black_box(&queries), black_box(&allowed)));
        });
        group.bench_function(BenchmarkId::new("reuse_index", size), |b| {
            b.iter(|| lookup(black_box(&queries), black_box(&index)));
        });
    }
    group.finish();
}

criterion_group!(benches, benchmarks);
criterion_main!(benches);
```

先校验输入和输出，再运行计时。

```bash
cargo bench --bench membership -- --test
cargo bench --bench membership
```

`build_and_lookup` 包含每次建立和销毁哈希表的时间。`reuse_index` 测量已持有索引时的查询成本，
适用于索引能够跨批复用的场景，采用前仍需计入实际重建频率和索引内存。三个 benchmark ID
可在同一次运行的报告中对照。若要对比同一实现的两次修订，保留 benchmark ID、输入分布、
构建设置和 Cargo target 目录，在改动前后运行对应命令。

```bash
# 改动前
cargo bench --bench membership -- --save-baseline before

# 改动后
cargo bench --bench membership -- --baseline before
```

## 读数与验收

- 使用同一工具链、构建参数和输入。覆盖常见输入以及能显露复杂度差异的规模。
  对会触发不同分支的输入，分别报告结果。
- 从相同版本的重复运行估计波动。改动前先定义实际有价值的收益幅度，再查看相对变化区间。
  区间与正常波动重叠、收益幅度不明确或重复运行方向不一致时，报告尚无明确收益。
- 将准备动作放在计时范围内还是外，取决于生产调用是否在每次操作中承担该成本。
  此例的吞吐单位是待查元素数，`time` 对应处理一批的耗时。另行测量分配的次数、字节数或
  内存峰值，确认局部收益能对应到代表性调用路径。

[Criterion 命令行选项](https://criterion-rs.github.io/book/user_guide/command_line_options.html)
