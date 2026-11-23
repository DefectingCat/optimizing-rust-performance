# 系统级测量与验收

先复用现有构建、基准及监控。根据怀疑的瓶颈选一组采集手段，在同一工具链、目标平台及
负载下比较。带探针的运行用于解释差异，最终的吞吐和尾延迟用普通发布二进制测量。

| 现象 | 优先采集 | 解释 |
| --- | --- | --- |
| CPU 时间集中在计算或解析 | CPU 调用栈、每单位工作量的 cycles 和 instructions | 先定位热点函数。对 SIMD 候选再检查部署目标的机器码。 |
| 分配多或 RSS 增长 | 分配调用栈、分配次数和字节、进程 RSS | 分配量与 RSS 反映不同成本。更换分配器时检查两者。 |
| 并发提高后 p99 变差 | 请求速率、p99、错误率、队列和锁等待、调度延迟 | 两版在相同线程数、CPU 配额和数据分布下比较。固定请求速率看延迟，单独测饱和吞吐。 |
| 构建慢或产物过大 | 构建时间、产物字节数、运行时指标 | 单独比较 LTO 与 codegen units。分别记录全量构建和热缓存重建。 |

## 构建与产物

下面比较本机目标的现有 `release` 与技能中的 `release-thin` 示例。把 package 和二进制名换成项目值，
并使用项目已有的 features 和目标设置。先确保锁文件和依赖可用。首次下载或冷编译缓存的影响应单独记录。

```bash
package=my-package
binary=my-binary
run_dir=$(mktemp -d)

(
    set -e
    for profile in release release-thin; do
        target_dir="$run_dir/$profile"
        time cargo build --locked -p "$package" --bin "$binary" \
            --profile "$profile" --target-dir "$target_dir"
        printf '%s artifact bytes: ' "$profile"
        wc -c < "$target_dir/$profile/$binary"
    done
)
```

各 profile 使用全新的 target 目录进行全量比较。重复全量实验时新建目录，并轮换执行顺序。
测热缓存重建时，保留各自缓存，对两版施加等价改动后重跑，并记录是否启用了 rustc 增量编译。
`time` 的 `real` 是墙钟时间。
需要统计整个并行构建的峰值内存时，使用能覆盖所有构建子进程的现有监控。在同一套 strip、
调试信息及打包规则下比较最终产物大小。
[Cargo 构建参数](https://doc.rust-lang.org/cargo/commands/cargo-build.html)

## 运行时采样

以下命令以 Linux 为例。设 `bin` 为待比较的发布二进制绝对路径，`args` 为同一组负载参数。
将稳定的请求或输入生成过程交给项目已有的负载工具。两版使用相同的工作目录、数据、预热和测量窗口。

```bash
bin=/absolute/path/to/release/my-binary
args=(--input /absolute/path/to/fixture.json)
run_dir=$(mktemp -d)
```

- **CPU 和缓存**。先找热点，复验时按处理的请求数或元素数换算计数器。符号或栈不完整时，
  可用同等优化级别和调试行信息重新构建两版，再对照普通发布构建的最终读数。

  ```bash
  perf stat -r 5 -e cycles,instructions,cache-misses -- "$bin" "${args[@]}"
  perf record -o "$run_dir/cpu.data" --call-graph dwarf -- "$bin" "${args[@]}"
  perf report -i "$run_dir/cpu.data" --stdio
  ```

  验证 SIMD 时，可针对部署目标构建目标 crate 的二进制。选择需要的 `--target`、features 与 CPU 特性，
  并确认向量指令出现在实际热循环中。

  ```bash
  cargo rustc --release -p "$package" --bin "$binary" -- --emit=asm
  ```

  [Linux perf stat](https://github.com/torvalds/linux/blob/master/tools/perf/Documentation/perf-stat.txt)
  · [Linux perf record](https://github.com/torvalds/linux/blob/master/tools/perf/Documentation/perf-record.txt)

- **分配**。用已有分配统计或在测试负载下运行 Heaptrack，查看调用栈和峰值。命令结束后，
  使用输出提示里的采集文件路径。

  ```bash
  heaptrack "$bin" "${args[@]}"
  heaptrack_print /path/from/heaptrack-output
  ```

  对自定义分配器，确认采集工具能观察实际分配路径，必要时改用分配器统计或专用 profiler。
  [Heaptrack 用法](https://github.com/KDE/heaptrack#using-heaptrack)

- **锁、队列与调度**。先对照应用记录的锁等待、入队到出队的耗时、队列深度和阻塞发送次数。
  缺少这些数据时，可在预生产对同一位置补轻量埋点，再对照有无埋点的开销。
  若需要区分被唤醒后等待 CPU 的时间，可采集调度事件。

  ```bash
  perf sched record -o "$run_dir/sched.data" -- "$bin" "${args[@]}"
  perf sched -i "$run_dir/sched.data" timehist
  ```

  调度延迟只描述线程何时获得 CPU。判断某把锁或异步任务是否在等待，仍需应用追踪或等待栈。
  如果权限、内核或硬件使事件不可用，记录缺失的证据，并使用项目已有的可观测指标。
  比较通道时保持容量、背压、顺序和关闭语义一致。
  [Linux perf sched](https://github.com/torvalds/linux/blob/master/tools/perf/Documentation/perf-sched.txt)

## 判断收益是否可复现

1. 核对功能结果及语义，包括错误率、解析兼容性、并发不变量和尾部输入。约束回退时，先处理回退。
2. 用同一版本重复跑，估计环境自身的波动。切换两个版本时，交替或随机化运行顺序，
   使用同一预热与测量窗口，并保留每轮结果。
3. 用逐轮差异和波动判断收益。差异应稳定超过正常波动，并达到预先设定的最小收益。
   当重复结果方向不一或变化接近波动时，将结论标为不确定。若有置信区间，说明它如何估计及样本来自多少次独立运行。
4. 记录版本、构建参数、机器、输入、重复次数、基线与改动值、适用约束及已知回退。
   大并发或长尾结果应注明负载强度、窗口和样本数。
