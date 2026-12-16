# MapReduce：简化大规模集群上的数据处理

## 1. PROBLEM

- **数据量大**：单词统计、倒排索引等计算逻辑并不复杂，但单机很难在合理时间内处理完海量数据。
- **分布式编程复杂**：程序员除了实现计算逻辑，还要处理数据划分、任务调度、跨机器通信和故障恢复。
- **集群资源利用不均**：跨机器搬运数据会占用网络带宽，少数慢任务还可能拖延整个作业。

## 2. METHOD

### 2.1 执行流程

1. **编程模型**：用户用 Map 生成中间键值对，用 Reduce 合并同一个键对应的值，框架负责分组。
2. **分布式实现**：框架划分输入，Master 分派任务，Worker 并行计算。尽量就近读取数据，失败时重新调度，接近结束时为慢任务安排备用执行。
3. **扩展机制**：通过分区函数控制数据去向，满足条件时用 Combiner 在本地预聚合，减少网络传输。

<img src="./assets/fig1.png" alt="fig1" style="zoom: 50%;" />

```go
// Input
files       // 输入文件集
M           // Map 任务数量
R           // Reduce 任务数量
Map         // 用户定义的 Map 函数
Reduce      // 用户定义的 Reduce 函数

// 1. 初始化
splits = SPLIT(files, M)
master, workers = START_CLUSTER()

// 2. Map 阶段
parallel for i from 0 to M-1:
    worker = master.SCHEDULE(workers)
    records = worker.READ(splits[i])

    for (k1, v1) in records:
        for (k2, v2) in Map(k1, v1):
            r = HASH(k2) % R                 // 分区
            buffer[r].APPEND(k2, v2)

    locations[i] = worker.WRITE_LOCAL(buffer) // 写入本地磁盘
    master.COMMIT_MAP(i, locations[i])        // 登记中间文件位置

// 3. Shuffle & Reduce 阶段
parallel for r from 0 to R-1:
    worker = master.SCHEDULE(workers)
    files = master.GET_LOCATIONS(r)           // 获取第 r 个分区的所有文件
    data = worker.REMOTE_READ(files)           // RPC 拉取中间数据
    groups = GROUP_BY_KEY(SORT(data))         // 排序、分组

    for (k2, values) in groups:
        result = Reduce(k2, values)
        output[r].APPEND(k2, result)

    GFS.ATOMIC_WRITE(output[r])               // 原子提交最终结果
    master.COMMIT_REDUCE(r)

// 4. 作业完成
master.WAIT_ALL()
return output[0:R]
```

### 2.2 细节补充

#### 3.2 Master 的数据结构

master 维护若干数据结构。

- 对于每个 Map 任务和 Reduce 任务，它都记录任务状态（空闲、执行中或已完成）；对于不处于空闲状态的任务，还记录负责执行该任务的机器标识。
- 对于每个已完成的 Map 任务，master 都保存该任务产生的 *R* 个中间文件区域的位置和大小。每当一个 Map 任务完成，master 就会收到更新后的位置和大小信息，并将这些信息增量推送给正在执行 Reduce 任务的工作进程。

#### 3.3 容错

##### Worker 故障

Master 通过心跳检测 Worker 是否存活。

- **未完成的 Map 和 Reduce 任务**：重置为空闲，等待重新调度。
- **已完成的 Map 任务**：重新执行，等待重新调度（因为中间结果存储在本地磁盘）。
- **已完成的 Reduce 任务**：无需重新执行，因为结果已存储在 GFS。

Map 任务重新执行后，尚未读取中间数据的 Reduce 任务改从新的 Worker 读取。

##### Master 故障

1. **检查点恢复（Checkpoint）**：定期保存 Master 的状态，故障后从最近一次检查点启动新的 Master，继续执行。
2. **整个作业重试（论文采用）**：Master 故障后中止本次计算，由客户端按需重新提交整个作业。

##### 发生故障时的语义

通过**原子提交**保证任务即使被重复执行，最终也只保留一份有效结果。

1. **Map 任务**：将结果写入独立的临时文件，向 Master 提交文件位置。Master 忽略已完成任务的重复提交。
2. **Reduce 任务**：将结果写入临时文件，通过原子重命名提交。保证最终文件只包含某一次完整执行的结果。

根据用户函数是否具有确定性，提供不同的语义保证：

- **确定性函数（推荐）**：整个作业的结果与无故障的顺序执行完全一致。
- **非确定性函数（例如随机数）**：每个 Reduce 任务的结果分别等价于某次顺序执行的结果，但不同 Reduce 任务可能对应不同次顺序执行。

#### 3.4 数据局部性（Locality）

输入数据由 GFS 管理，存储在集群各机器的本地磁盘上。GFS 将文件划分为 64 MB 的数据块，每个数据块通常在不同机器上保存 3 个副本。

Master 调度 Map 任务时，优先选择：

1. 存有对应输入数据副本的机器。
2. 与数据副本位于同一交换机下的机器。
3. 其他可用机器。

#### 3.5 任务粒度

将 Map 阶段划分为 *M* 个任务，Reduce 阶段划分为 *R* 个任务。理想情况下，*M* 和 *R* 都应远大于 Worker 数量。

**优点：**

1. **动态负载均衡**：性能较好的 Worker 可以执行更多任务。
2. **加快故障恢复**：失效 Worker 的任务可以分散到其他 Worker 上并行重算。

**限制：**

1. Master 需要执行 `O(M + R)` 次调度决策，维护 `O(M × R)` 的状态信息。
2. 每个 Reduce 任务对应一个输出文件，因此 *R* 受输出文件数量限制。

**实际配置：**

- 每个 Map 任务处理 16–64 MB 的输入数据。
- Reduce 任务数量通常为 Worker 数量的几倍。
- 论文示例：2,000 个 Worker，200,000 个 Map 任务，5,000 个 Reduce 任务。

**补充：** 每个 Map 任务都会产生 *R* 份中间结果，Master 需要记录这些结果的位置和大小。

|      | Reduce1  | Reduce2  |
| ---- | -------- | -------- |
| Map1 | 文件 1-1 | 文件 1-2 |
| Map2 | 文件 2-1 | 文件 2-2 |
| Map3 | 文件 3-1 | 文件 3-2 |

#### 3.6 备用任务

由于硬件故障、资源竞争等原因，部分 Worker 执行速度异常缓慢，拖延整个作业的完成时间，称为**拖尾问题（Straggler）**。

**通过冗余计算，以少量额外资源换取更短的整体执行时间。**

**解决方案：**

1. 当作业接近完成时，Master 为剩余未完成的任务安排备用执行。
2. 原任务和备用任务在不同 Worker 上并行执行。
3. 任意一个先完成，就将该任务标记为已完成。

#### 3.7 分区函数（Partitioning Function）

通过分区函数决定中间键值对由哪个 Reduce 任务处理。

**保证相同 Key 被分配到同一个 Reduce 任务，同时尽量实现负载均衡**

默认使用哈希分区。

```go
partition = hash(key) % R
```

用户也可以自定义分区函数，例如按域名分区。这样，同一主机下的所有 URL 都会被分配到同一个 Reduce 任务。

```go
partition = hash(Hostname(url)) % R
```

#### 3.8 顺序保证（Ordering Guarantees）

MapReduce 保证每个分区内的中间键值对按照 Key 升序处理。

1. 方便生成有序的输出文件。
2. 便于后续按 Key 进行高效查找。

#### 3.9 Combiner 函数（局部聚合）

当中间结果存在大量重复 Key，且 Reduce 操作满足交换律和结合律时，可以在 Map 端提前进行局部聚合。

例如：

```
聚合前：
(apple, 1)
(apple, 1)
(apple, 1)
(banana, 1)

聚合后：
(apple, 3)
(banana, 1)
```

**补：Combiner 与 Reduce 的区别**

|          | Combiner | Reduce              |
| -------- | -------- | ------------------- |
| 执行位置 | Map 端   | Reduce 端           |
| 处理范围 | 局部数据 | 同一 Key 的全部数据 |
| 输出位置 | 中间文件 | 最终文件            |

#### 3.10 输入和输出类型（Input and Output Types）

MapReduce 允许用户自定义数据的读取和写入方式实现**数据读写与计算逻辑分离**

例如，读取同一个文本文件：

- 按文件读取：`(文件名, 文件内容)`
- 按行读取：`(行偏移量, 行内容)`

#### 3.11 副作用（Side-effects）

副作用是指 Map 或 Reduce 除了正常输出外，还执行了额外操作，例如写文件、修改数据库。

由于任务可能重复执行，用户程序需要自行保证：

- **原子性**：要么全部成功，要么完全不生效。
- **幂等性**：执行多次与执行一次效果相同。

#### 3.12 跳过坏记录（Skipping Bad Records）

某些特定输入记录可能触发用户代码中的 Bug，导致任务反复崩溃。

**解决方案：**

1. Worker 执行 Map 或 Reduce 前，记录当前输入参数的序号。
2. 发生特定崩溃时，通过信号处理程序向 Master 发送包含序号的 UDP 消息。
3. 如果同一条记录多次导致崩溃，Master 在下次调度时要求 Worker 跳过该记录。

```go
if failureCount[recordID] > 1:
    SKIP(recordID)
```

#### 3.13 本地执行（Local Execution）

分布式环境下，任务动态分配到不同机器，调试较为困难。

MapReduce 提供本地执行模式：

1. 在单台机器上顺序执行 MapReduce 作业。
2. 支持只执行指定的 Map 任务。
3. 可以使用 `gdb` 等常规调试工具。

#### 3.14 状态信息（Status Information）

提高分布式计算过程的可观测性。Master 内部运行一个 HTTP 服务器，提供作业状态监控页面。

#### 3.15 计数器

MapReduce 库提供了计数器机制，用来统计各类事件发生的次数。例如，用户代码可能需要统计一共处理了多少个单词，或者为多少篇德语文档建立了索引。

## 3. EXPERIENCE

### 性能实验

论文在约 1,800 台机器组成的集群上运行了两类任务：Grep 从约 1 TB 的数据中筛选少量匹配记录，耗时约 150 秒；Sort 对约 1 TB 的数据进行排序，需要通过 Shuffle 传输大量中间数据。

**同一个排序作业在不同条件下的表现：**

| 实验条件 | 总耗时 | 相比正常执行 |
| --- | ---: | ---: |
| 正常执行 | 891 秒 | 基准 |
| 禁用备用任务 | 1,283 秒 | 增加 44% |
| 运行中终止 1,746 个 Worker 进程中的 200 个 | 933 秒 | 增加约 5% |

- **备用任务**：禁用后，第 960 秒只剩 5 个 Reduce 任务，却又花了约 300 秒才完成。少数慢任务就能拖延整个作业。
- **故障恢复**：实验终止的是进程，机器仍然可用。调度器立即重启 Worker，丢失的 Map 中间结果通过重新计算恢复。

### 生产实践

Google 用 MapReduce 重写了网页搜索的索引系统，将超过 20 TB 的原始文档交给 5–10 轮 MapReduce 作业依次处理。

1. **简化代码**：框架接管任务分发、并行执行和容错后，其中一个阶段的 C++ 代码从约 3,800 行减少到约 700 行。
2. **便于修改**：不同计算可以分开实现，不必为了少扫描几遍数据而写在一起。旧系统中一项耗时数月的改动，在新系统中只用了几天。
3. **降低运维成本**：框架自动处理大部分机器故障、慢任务和短暂的网络异常，也可以通过增加机器来提升索引构建速度。

## 4. LIMIT

1. **编程模型受限**：计算需要能拆成 Map 和按键聚合的 Reduce。需要多轮迭代的算法通常要串联多个作业，反复读写中间结果。
2. **Master 是单点**：论文中的实现没有启用检查点恢复。Master 故障会中止整个作业，客户端需要重新提交才能继续计算。
3. **数据倾斜**：同一 Key 的数据必须由同一个 Reduce 任务处理。如果某个 Key 的数据量特别大，单纯增加 Reduce 任务数也无法把它分摊到多台机器上。
4. **重试有条件**：非确定性函数可能让不同 Reduce 任务读到不同版本的中间结果。写数据库等额外操作也不会随任务重试自动回滚，需要用户自行保证原子性和幂等性。

## 附录：编程模型

### 示例

```java
map(String key, String value):
    // key：文档名
    // value：文档内容
    for each word w in value:
        EmitIntermediate(w, "1");

reduce(String key, Iterator values):
    // key：一个单词
    // values：一组计数值
    int result = 0;
    for each v in values:
        result += ParseInt(v);
    Emit(AsString(result));
```

### 类型

| 符号 | 含义                 | 示例                            |
| ---- | -------------------- | ------------------------------- |
| `k1` | 输入键的类型         | 文件名 `"a.txt"`                |
| `v1` | 输入值的类型         | 文件内容 `"apple banana apple"` |
| `k2` | 中间键、输出键的类型 | 单词 `"apple"`                  |
| `v2` | 中间值、输出值的类型 | 出现次数 `1`                    |

前面的伪代码用字符串表示输入和输出。不过从概念上讲，用户提供的 Map 和 Reduce 函数具有以下类型：

```python
map      (k1, v1)        → list(k2, v2)
reduce   (k2, list(v2))  → list(v2)

# 一个文档
原始输入 (k1, v1)
("a.txt", "apple banana apple")
              │
              ▼ Map
中间结果 list(k2, v2)
[("apple",1), ("banana",1), ("apple",1)]
              │
              ▼ Shuffle（框架自动完成）
分组结果 (k2, list(v2))
("apple",  [1,1])
("banana", [1])
              │
              ▼ Reduce
最终结果
("apple",  2)
("banana", 1)

# 多个文档
[
    ("a.txt", "apple banana apple"),
    ("b.txt", "banana orange"),
    ("c.txt", "apple orange")
]
# Map
Map(a.txt) → [(apple,1), (banana,1), (apple,1)]
Map(b.txt) → [(banana,1), (orange,1)]
Map(c.txt) → [(apple,1), (orange,1)]
# shuffle
apple  → [1, 1, 1]
banana → [1, 1]
orange → [1, 1]
# Reduce
Reduce("apple",  [1,1,1]) → 3
Reduce("banana", [1,1])   → 2
Reduce("orange", [1,1])   → 2
```

也就是说，输入键和值的取值域与输出键和值的取值域不同，而中间键和值的取值域与输出键和值的取值域相同。

### 更多示例

**分布式 Grep。** 如果某一行匹配给定的模式，Map 函数就输出这一行。Reduce 函数是恒等函数，只把收到的中间数据原样复制到输出。

**统计 URL 访问次数。** Map 函数处理网页请求日志，输出 `⟨URL, 1⟩`。Reduce 函数把同一 URL 对应的所有值相加，输出 `⟨URL, total count⟩`，即 URL 及其访问总次数。

**反向网页链接图。** 对于名为 `source` 的网页中每条指向 `target` 的链接，Map 函数都输出 `⟨target, source⟩`。Reduce 函数将指向同一目标 URL 的所有来源 URL 串接成一个列表，输出 `⟨target, list(source)⟩`。

**按主机生成词项向量。** 词项向量用一组 `⟨word, frequency⟩` 对来概括一篇或一组文档中最重要的词。对于每篇输入文档，Map 函数从其 URL 提取主机名，输出 `⟨hostname, term vector⟩`。Reduce 函数接收给定主机下所有文档各自的词项向量，将它们相加，丢弃低频词项，最后输出 `⟨hostname, term vector⟩`。

**倒排索引。** Map 函数解析每篇文档，输出一系列 `⟨word, document ID⟩` 对。Reduce 函数接收某个单词对应的所有键值对，将文档 ID 排序，输出 `⟨word, list(document ID)⟩`。所有输出键值对合起来就是一个简单的倒排索引。稍加扩展，还能记录单词在文档中的位置。

**分布式排序。** Map 函数从每条记录中提取键，输出 `⟨key, record⟩`。Reduce 函数将所有键值对原样输出。这项计算依赖第 3.7 节的分区机制和第 3.8 节的顺序保证。
