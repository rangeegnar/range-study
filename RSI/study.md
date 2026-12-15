## 1. AHE：Agentic Harness Engineering：由可观测性驱动的编程智能体 harness 自动演化

### 1. PROBLEM

#### 1. 最优 harness 依赖具体模型

- 泛化性差：harness往往依赖具体的模型，必须随着基础模型的变化重新适配。
- 效率低下：适配依靠人工完成——开发者检查轨迹，识别反复出现的失败模式，并手动修改提示词、工具、中间件与技能。

#### 2. 无法联合 & 稳定的演化智能体

- 无法一起进化：大多数方法聚焦于单个组件，通常是提示词、技能等。
- 轨迹上下文太大：冗长、非结构化的轨迹难以提供可采取行动的信号。

- 高耦合：高度耦合的 harness 又使提示词之外的修改容易出错。

### 2. METHOD

1. 通过解耦 harness 实现**组件可观测性**，将七种可编辑组件类型暴露为文件，使每种失败模式都能清晰地映射到一个组件类别；
2. 通过从数百万原始轨迹词元中提炼出的分层、可下钻证据语料实现**经验可观测性**，让演化器读取结构化根因，而非原始日志；
3. 通过将每项修改与自行声明的预测配对的变更清单实现**决策可观测性**，随后根据下一轮任务级结果验证预测，使每项修改成为可证伪的契约，并能以文件粒度回退无效修改。

![流程图](./assets/figure_2.png)



```python
# input
model	 # 基础模型
tasks	 # 任务集
k	 	 # 每个任务的执行次数

# 1. 组件可观测性
harness = {Prompt, Skills, Tools, Middleware, Subagent, Memory}

best_harness = harness[1] = {Tools}   # 初始harness
for t from 1 to N :         # 最大迭代次数N
    trace[t] = ROLLOUT(model, harness[t], tasks, k)   # 获得运行轨迹
    if t >= 2:
        judge[t] = ATTRIBUTE(change[t], trace[t-1], trace[t]) # 是否要撤销(是/否)
        harness[t-1] = ROLLBACK(harness[t-1], judge[t])
    else:
        judge[t] = None
    clean_trace[t] = CLEAN(trace[t])        # 格式化运行轨迹	   2.1 经验可观测性
    report[t] = AGENT_DEBUG(clean_trace[t])    # 本轮诊断报告		2.2 经验可观测性
    harness[t+1], change[t+1] = EVOLVE(harness[t-1], report[t], judge[t]) # 得到进化的harness 和 本次变更的组件及证据（3.决策可观测性）
    COMMIT(harness[t], change[t], t)
    if score(trace[t]) > score(best_harness):	# soore 为 pass@1
        best_harness = harness[t]
return best_harness
```

注：评测指标



### 3.EXPERIMENTS

#### 3.1实验设计

`harness[1]` 就是 **NexAU₀**。它给模型一个基础系统提示词和一个 bash 工具。负责解题的模型固定为 **GPT‑5.4 high**。

- **题集**用 Terminal‑Bench 2 的全部 **89 题**，其中简单 4 题、中等 55 题、困难 30 题。
- **每轮**用当前 harness 把 89 题各跑 **2 次**，共 **178 次执行**。每次开一个新沙箱，由任务验证器判通过或失败。单次限时 1 小时、最多 300 个模型轮次，任务执行并发数是 96。
- **计分**时，每次通过记 1，失败或超时记 0，178 个结果的平均值就是这轮的 `pass@1`。比如一道题只过了 1 次，这道题的单次成功率估计就是 50%

#### 3.1 对比实验

| 比较对象                | 比较方法                                                     | 整体 `pass@1`                    |
| ----------------------- | ------------------------------------------------------------ | -------------------------------- |
| **初始版 vs. 完整 AHE** | 先测 NexAU₀，再测 AHE 十轮里得分最高的版本                   | **69.7% → 77.0%**                |
| **其他自动演化方法**    | ACE、TF‑GRPO 也从 NexAU₀ 出发，各自用自己的方法从执行反馈里积累经验，再测各自产生的版本 | ACE **68.9%**，TF‑GRPO **72.3%** |
| **人工设计的 harness**  | 同表比较 OpenCode、Terminus‑2、Codex 在这批题上的成绩        | **47.2%**、**62.9%**、**71.9%**  |

#### 3.2 迁移实验

作者把选出的 AHE harness **冻结后直接评估**，做了两个方向的迁移。

- **更换评测集，保留 GPT‑5.4。** 从 Terminal‑Bench 2 换到 **SWE‑bench Verified 的 500 道题**。在这 500 道新题上，分别测初始版、AHE、ACE 和 TF‑GRPO。后三个版本都是在 Terminal‑Bench 2 上演化出来的。初始版到 AHE 的成功率是 **75.2% → 75.6%**，平均每次执行的输入加输出 token 从 **52.6 万 → 46.1 万**，下降约 **12%**。这组迁移里，较明显的变化是成本下降。
- **更换模型，保留原来的 Terminal‑Bench 2。** 对每个新模型都做两次评估，一次搭配**初始 NexAU₀**，一次搭配**同一个冻结的 AHE**。例如 DeepSeek‑V4‑Flash 用初始版得 **51.7%**，用冻结 AHE 得 **61.8%**。GPT‑5.4 的 medium、xhigh，以及 Gemini、DeepSeek、Qwen 的三个配置，都是这样在**同一个模型内部**做配对比较

#### 3.3 消融实验

| 评测的版本                 | 整体 `pass@1` | 相对初始版    |
| -------------------------- | ------------- | ------------- |
| 初始 NexAU₀                | 69.7%         | —             |
| 初始版＋演化后的长期记忆   | 75.3%         | +5.6 个百分点 |
| 初始版＋演化后的工具       | 73.0%         | +3.3 个百分点 |
| 初始版＋演化后的中间件     | 71.9%         | +2.2 个百分点 |
| 初始版＋演化后的系统提示词 | 67.4%         | −2.3 个百分点 |
| 完整 AHE                   | 77.0%         | +7.3 个百分点 |

### 4. Limitation

**1.迁移效果的测试场景太少。**

**2.换模型的结果也受时间和步数限制影响**

**3.后续修改清单的管理问题**





## 2.RRSI：智能体运行框架的正则化递归自我改进

### 1. PROBLEM

早期：工程依赖人工投入：人类检查失败轨迹并手动调整脚手架，因此，进展受限于工程师能够阅读多少条轨迹。

近期：过拟合问题（泛化能力差）：来自适应过拟合风险：演化集上的性能可能提高，而未见任务上的性能并未相应提升

### 2. METHOD

提出 RRSI，这是一个对Harness-RSI 进行正则化的框架。它保留运行框架的完全可编辑性，同时约束有限演化集反馈引导搜索的方式。RRSI 对演化循环的两端同时进行正则化：在提出候选方案时鼓励更简单、更可复用的修改;采用稳健的选择标准，避免保留由特定基准信号、评估噪声或不必要复杂度驱动的改进。

- $L_0$ ：限制一次更新中独立生效的修改数量。
- $L_1$ ：持续无效的组件会从保留的运行框架中移除，从而产生更稀疏的结构。
- $L_2$：抑制总体资源占用的无约束增长，而不要求删除某个特定组件。

![image-20261118155126055](./assets/image-20261118155126055.png)

```python
# input
model                       # 基础模型
harness[1]                  # 初始 harness
tasks                       # 演化任务集
k                           # 每个任务的执行次数
t, rounds                   # 当前轮次、总轮数
components                  # 组件类型集合
b_max, b_min                # 修改预算的上界、下界
stall_window                # 停滞检测窗口
prune_window                # 剪枝窗口
draft_slots                 # 停滞时预留的探索名额

# 演化开始前，只执行一次
history = []
noise = ESTIMATE_NOISE(model, harness[1], tasks, k)
score[1], cost[1] = EVALUATE(model, harness[1], tasks, k)
best_score = score[1]

# 算法 1. 提议侧
feedback[t] = ANALYZE(harness[t], tasks)  # 当前方案的失败反馈

# l0：限制每个候选能捆绑的原子修改数，预算随轮次下降
budget[t] = CEIL(b_min + (b_max - b_min) * (1 + COS(pi * (t-1) / rounds)) / 2)

stalled = false
if t > stall_window:
    stalled = (score[t] - score[t-stall_window] <= noise)

tried[t] = {record.component for record in history}
untried[t] = components - tried[t]
explore = (stalled, untried[t], draft_slots)  # 停滞时给未探索组件留名额

# l1 类比：近期最好增益也不为正的组件，列为剪枝目标
prune = {part for part in tried[t]
         if RECENT_MAX_GAIN(history, part, t, prune_window) <= 0}

candidates[t] = PROPOSE(harness[t], feedback[t], history, budget[t], explore, prune)

screened[t] = []
for candidate in candidates[t]:
    edits = 每项修改的组件和假设
    diff = SOURCE_DIFF(harness[t], candidate.harness)  # 实际源码差异
    if COUNT(edits) <= budget[t] and LEAKAGE_CHECK(diff): # 禁背评测集
        screened[t].APPEND(candidate)  # 预算和源码筛查都通过

return screened[t]


# input
screened[t]                  	# 提议侧返回的候选
model                        	# 基础模型
harness[t], score[t], cost[t] 	# 当前版本、实测分数和成本
t, tasks, k                  	# 当前轮次、演化任务集、每题执行次数
best_score, noise            	# 历史最高分、噪声容差
beta0, beta1                 	# 基础成本容许量、增益对应的成本系数
w_score, w_cost, w_novelty   	# 分数、成本、新颖性的权重
history                      	# 已测修改记录

# 算法 2. 选择侧
measured = PARALLEL_EVALUATE(model, screened[t], tasks, k)  # 保存各候选的实测结果
eligible = []

for candidate in measured:
    new_score = SCORE(candidate)
    score_gain = new_score - score[t]
    cost_change = (COST(candidate) - cost[t]) / cost[t]
    novelty = NOVELTY(t, candidate)
    
	# l2类比：控制总体的花销
    if score_gain > noise:
        cost_ok = (cost_change <= beta0 + beta1 * score_gain)
    else:
        utility = (w_score * score_gain
                   - w_cost * cost_change
                   + w_novelty * novelty)
        cost_ok = (utility > 0)

    floor_ok = (new_score >= best_score - noise)
    guard_ok = DOMAIN_GUARD(harness[t], candidate)
    if floor_ok and cost_ok and guard_ok:
        eligible.APPEND(candidate)

# 从合格候选里选分数最高的，空集就沿用当前版
winner = none
if eligible is empty:
    harness[t+1], score[t+1], cost[t+1] = harness[t], score[t], cost[t]
else:
    winner = ARGMAX_BY_SCORE(eligible)
    harness[t+1], score[t+1], cost[t+1] = winner, SCORE(winner), COST(winner)

best_score = MAX(best_score, score[t+1])

for candidate in measured:
    accepted = (candidate == winner and harness[t+1] != harness[t])
    RECORD_EDITS(history, t, candidate, accepted)  # 每项实测修改记一条

return harness[t+1]
```

注：评测指标
$$
S(H;\mathcal D)=\mathbb E_{x\sim\mathcal D}\mathbb E_{\tau\sim A(\cdot\mid x)}[r(x,\tau)],\qquad
C(H;\mathcal D)=\mathbb E_{x\sim\mathcal D}\mathbb E_{\tau\sim A(\cdot\mid x)}[c(\tau)].
$$



### 3.EXPERIMENTS

#### 3.1 实验设计

`harness[1]` 是各领域未经演化的初始 harness。**编程**使用 **Terminus‑2**；**智能体工作空间**和**工程设计**使用接入 MCP 工具的 ReAct 循环，配有动态工具集和 ReSum 式上下文管理。主实验的解题模型固定为 **Claude Opus 4.8**。提议器、分析器和负责检查候选源码的信息泄漏评判器也使用该模型。

| **领域**       | **演化集**                | **演化轮数** | **每个候选每题执行次数 `k`** | **单个候选的总执行次数** |
| -------------- | ------------------------- | ------------ | ---------------------------- | ------------------------ |
| 编程           | Terminal‑Bench 2.1，89 题 | 20           | 2                            | 178                      |
| 智能体工作空间 | Harvey LAB，120 题        | 20           | 2                            | 240                      |
| 工程设计       | EngDesign，61 题          | 40           | 4                            | 244                      |

- **候选预算。** 每轮有 **2 个候选名额**。每个候选能带的原子修改数另行限制，三个领域的起始上限分别是 **4、3、4 项**，随后按轮退火。编程实验的 **178 次执行是单个候选的评估量**。两个候选都通过源码筛查时，该轮候选评估共执行 356 次。
- **噪声标定。** 演化前重复评估同一个初始 harness，估计得分的正常波动。代码里的 `noise` 对应论文的 \(\delta\)。编程、工作空间、工程设计分别取 **0.017、0.004、0.020**。编程的 `0.017` 约对应 178 次执行中的 **3 次通过**。
- **轮内操作。** 以 `harness[t]` 为起点，依次执行**提议修改、筛查源码、并行评估、判定准入**。所有合格候选中，实测分数最高的进入 `harness[t+1]`。没有候选合格时沿用当前版本。提议、评估和选版均使用演化集。留出集在演化结束后评估冻结的最终版本。
- **计分口径。** Terminal‑Bench 2.1 以隐藏单元测试判定单次执行是否通过。Harvey LAB 按交付物满足的**评分条目比例**计分。EngDesign 使用各任务固定的仿真器或测试平台。**成本**统一记录为每次试验中解题模型消耗的 token 数。
- **重复运行。** 三个领域的 RRSI 主实验各独立执行两次，只重新采样提议器的随机性。论文对相对初始版的增益进行 **10,000 次任务级配对重采样**，报告 95% 置信区间。

#### 3.2 对比实验

**初始版与完整 RRSI。** 各领域分别测初始版和演化后的最终版。在演化集上，Terminal‑Bench 2.1 从 **74.2 → 80.2**，Harvey LAB 从 **89.4 → 90.5**，EngDesign 从 **50.0 → 54.9**。

**与其他自动演化方法比较。** 这组对比在**智能体工作空间**上做。Meta‑Harness、AHE、TTHE、HarnessX 和 RRSI 使用相同的初始 harness、解题模型、Harvey LAB 演化集和候选预算。各方法完成演化后，分别测演化集、同分布留出集和三个分布外基准。

| **方法**       | **Harvey LAB 演化集** | **Harvey LAB 留出集** | **分布外均分** |
| -------------- | --------------------- | --------------------- | -------------- |
| 初始版 \(H_0\) | 89.4                  | 86.9                  | 39.7           |
| Meta‑Harness   | **93.0**              | **89.2**              | 40.6           |
| AHE            | 90.7                  | 88.7                  | 39.2           |
| TTHE           | 91.1                  | 88.5                  | 38.0           |
| HarnessX       | 91.8                  | 89.1                  | 39.7           |
| RRSI           | 90.5                  | **89.2**              | **43.6**       |

分布外均分对 JobBench、GDPval、APEX‑Agents 的分数等权取平均。Meta‑Harness 在演化集上得分最高，RRSI 在分布外均分上最高。

#### 3.3 迁移实验

- **更换评测集，保留演化时使用的模型。** 冻结各领域的最终 harness。在每个留出评测集上，用相同模型分别运行初始版和冻结版。Harvey LAB 的 40 道留出题与演化题同属一个基准；其余五项使用不同基准。[论文 §4.2](https://arxiv.org/html/2609.24972v3#S4.SS2)

| **迁移方式** | **评测集**         | **指标**             | **初始版 → RRSI** | **增益** |
| ------------ | ------------------ | -------------------- | ----------------- | -------- |
| 同分布留出   | Harvey LAB，40 题  | 评分条目通过率       | 86.9 → 89.2       | +2.3     |
| 分布外       | SWE‑bench Verified | 问题解决率           | 82.0 → 83.8       | +1.8     |
| 分布外       | JobBench           | 加权评分细则得分     | 36.0 → 40.7       | +4.7     |
| 分布外       | GDPval             | 相对专家交付物的胜率 | 48.8 → 52.3       | +3.5     |
| 分布外       | APEX‑Agents        | `pass@1`             | 34.2 → 37.9       | +3.7     |
| 分布外       | Frontier‑Eng       | 奖牌分               | 17.7 → 22.0       | +4.3     |

- **更换演化模型，分别重新演化。** 从相同的 Terminus‑2 出发，分别用 **Claude Opus 4.8** 和 **Gemini 3.5 Flash** 在 Terminal‑Bench 2.1 上独立跑完整演化。随后冻结各自得到的 harness，搭配各自的模型评估 SWE‑bench Verified。前者从 **82.0 → 83.8**，后者从 **76.8 → 79.0**。[论文表 3](https://arxiv.org/html/2609.24972v3#S4.T3)
- **更换评估模型，保留同一个冻结版。** 取 Gemini 3.5 Flash 演化得到的编程 harness，直接交给搜索时未使用过的 **Gemini 3.1 Flash Lite**。在 Terminal‑Bench 2.1 上，两组评估都用 Flash Lite。搭配初始版得 **11.2**，搭配冻结版得 **14.6**。[论文表 4](https://arxiv.org/html/2609.24972v3#S4.T4)

#### 3.4 消融实验

**每组从同一个初始 harness 重新演化。** 实验使用 Harvey LAB 的 **120 道演化题**，固定模型、轮数和候选预算。分别关闭**提议侧约束**、**接受侧约束**，或同时关闭两侧。各组完成演化后，使用自己的最终版本跑同一批留出测试。[论文 §4.3](https://arxiv.org/html/2609.24972v3#S4.SS3)

| **评测版本**     | **Harvey LAB 演化集** | **Harvey LAB 留出集** | **分布外均分** | **成本（百万 token／次）** |
| ---------------- | --------------------- | --------------------- | -------------- | -------------------------- |
| 初始版 \(H_0\)   | 89.4                  | 86.9                  | 39.7           | 1.56                       |
| 同时移除两侧约束 | **92.8**              | 88.9                  | 40.3           | 3.80                       |
| 仅移除提议侧约束 | 90.7                  | 88.8                  | 41.9           | 2.69                       |
| 仅移除接受侧约束 | 91.5                  | 88.7                  | 41.0           | 3.59                       |
| 完整 RRSI        | 90.5                  | **89.2**              | **43.6**       | 2.42                       |

成本在 Harvey LAB 演化集上测量。**两侧约束都关掉时，演化集分数最高；完整 RRSI 的分布外均分最高，同时是四个演化组中推理成本最低的。**

### 4. Limitation & THINK

1. **`noise` 是选版阈值，搜索本身的稳定性仍缺少测量**；可以对接近阈值的候选和当前版各追加同等次数的复测。

2. **修改归因与剪枝依据，属于同一个候选的多项修改共用该候选的得分变化、成本变化和接受结果**；以同一 `harness[t]` 为基准，分别评估原版、仅加 A、仅加 B 和同时加 A＋B。



## 3. TTHE：测试时 harness 演化

### 1. PROBLEM

**训练阶段确定的 Harness 可能无法适应测试阶段出现的新需求和失败模式。**

- **训练阶段：** 根据任务执行反馈分析失败原因，调整提示词、控制流和工具调用逻辑，最终确定 Harness。
- **测试阶段：** Harness 保持固定，即使遇到新的任务需求或失败模式，也不会根据执行反馈进行调整。

**注：** TTHE 允许在测试阶段收集并利用执行轨迹，但不提供测试任务的真实答案或最终正确性反馈。

**进一步提出：**

1. 在没有最终正确性反馈时，什么证据能够支持适应？
2. 这些证据如何引导程序修改和候选方案选择？

### 2. METHOD



![TTHE 批次内演化与批次间传递流程](./TTHE/assets/TTHE_zh/figure_1.png)

1. **观测初始程序。** 在当前批次的每个任务实例上运行传入的 harness，缓存执行结果和轨迹。**代理信号**随任务类型而异，包括输出能否执行、输出格式或形状是否符合要求、根据输出重建的描述与原始输入的一致程度，以及公开测试的通过比例。提议器和评判器可以结合源码、轨迹和各项检查结果判断失败原因。
2. **迭代修改分支。** 从传入的 harness 初始化 `G` 个分支，共享首次执行记录。每轮中，各分支的提议器均可读取所有活跃分支的源码与执行记录，并各自修改本分支的父版本。若子版本有效且可加载，则用它替换父版本，并在当前批次上重新执行。若修改无效，则沿用父版本及其缓存。不同分支的角色设定分别侧重保守修复、探索其他方案或检验现有流程的薄弱环节。
3. **按批次选择候选程序。** 完成 `R` 轮修改后，评判器比较各分支末轮保留的程序，必要时在允许的环境中追加探查。选定一个程序后，外部评测器直接对该程序在整个批次上的缓存结果评分。缓存结果包括提交的交付物以及与评测有关的最终环境状态。评测分数不传入后续批次。[论文 §3.4](./TTHE/TTHE%20-%20Test-Time%20Harness%20Evolution.pdf#page=4) · [算法 1](./TTHE/TTHE%20-%20Test-Time%20Harness%20Evolution.pdf#page=21)

```python
# input
model           # 冻结的基础模型，供求解器、提议器和评判器调用
tasks           # 按顺序处理的无标签任务流
batch_size      # 每个批次的实例数
branch_count    # 每个批次的分支数
rounds          # 每个批次的演化轮数
harness         # 首个批次使用的初始 harness

for batch in BATCHES(tasks, batch_size):
    # 1. 本批次只观测一次传入的 harness，各分支共享第 0 轮的记录
    trace, output = OBSERVE(model, harness, batch)
    for g from 1 to branch_count:
        branches[0][g] = harness
        traces[0][g] = trace                  # 本批次的执行轨迹及代理信号
        outputs[0][g] = output                # 本批次所有实例的缓存输出

    # 2. 第 r 轮读取第 r-1 轮的全部分支，每个分支修改自己的父版本
    for r from 1 to rounds:
        children = PROPOSE(model, branches[r-1], traces[r-1])
        for g from 1 to branch_count:
            child = children[g]
            if VALID(child):
                branches[r][g] = child
                traces[r][g], outputs[r][g] = OBSERVE(model, child, batch)
            else:
                branches[r][g] = branches[r-1][g]
                traces[r][g] = traces[r-1][g]
                outputs[r][g] = outputs[r-1][g]

    # 3. 仅从末轮选一个分支，继承其程序并对其整批缓存输出评分
    selected = JUDGE(model, branches[rounds], traces[rounds], batch)
    harness = branches[rounds][selected]
    SCORE(outputs[rounds][selected], GOLD(batch))   # 分数仅用于外部评测
```



### 3. EXPERIMENTS

#### 3.1 实验设计

主实验在六个基准上分别构建固定评测集，骨干模型统一为 **DeepSeek V4 Flash**。对每个评测集，基线组始终使用该基准的初始 harness，TTHE 组从同一程序出发，在各无标签批次上适应。例如，SWE-bench Verified 的初始 harness 为 mini-swe-agent。两种方法分别在相同评测集上完整运行三次。TTHE 采用直推式评测，即当前批次既提供无标签适应证据，也用于评测适应后选定的程序。

BIRD 的执行准确率是预测 SQL 与参考 SQL 返回相同结果集的实例比例。LiveCodeBench、SWE-bench Verified、DS-1000 和 Terminal-Bench 2.1 报告任务成功率。claw-eval 按评分细则为各实例赋予分级得分，取平均后换算到 0–100 分。[附录 A](./TTHE/TTHE%20-%20Test-Time%20Harness%20Evolution.pdf#page=13) · [附录 C](./TTHE/TTHE%20-%20Test-Time%20Harness%20Evolution.pdf#page=16)

#### 3.2 对比实验

下表报告三次完整运行的均值 ± 样本标准差。实例数是每次运行使用的评测集规模。[论文表 6](./TTHE/TTHE%20-%20Test-Time%20Harness%20Evolution.pdf#page=13) · [表 10](./TTHE/TTHE%20-%20Test-Time%20Harness%20Evolution.pdf#page=22)

| 评测集 | 实例数 | 指标 | 固定 harness | TTHE |
| --- | ---: | --- | ---: | ---: |
| BIRD Mini-Dev 难例子集 | 50 | SQL 执行准确率（%） | 12.67 ± 1.15 | 48.67 ± 1.15 |
| LiveCodeBench 难例子集 | 60 | 任务成功率（%） | 29.44 ± 2.55 | 37.78 ± 2.55 |
| SWE-bench Verified 难例子集 | 40 | 任务成功率（%） | 21.67 ± 1.44 | 34.17 ± 1.44 |
| DS-1000 难例子集 | 50 | 任务成功率（%） | 34.67 ± 3.06 | 42.67 ± 1.15 |
| Terminal-Bench 2.1 | 89 | 任务成功率（%） | 55.06 ± 3.37 | 67.79 ± 2.83 |
| claw-eval 子集 | 30 | 平均分级得分（分） | 48.89 ± 5.34 | 69.42 ± 4.05 |

BIRD 的 50 个实例来自基线多次执行仍返回错误结果的样本。作者在运行 TTHE 前完成筛选。在这一子集上，TTHE 的平均执行准确率比固定基线高 **36.00 个百分点**。下文的 BIRD 消融实验与候选选择诊断采用论文指定的单次参照运行。该次运行中，基线与 TTHE 分别有 **6/50** 和 **25/50** 个实例的查询结果与参考结果一致。[论文 §5.3](./TTHE/TTHE%20-%20Test-Time%20Harness%20Evolution.pdf#page=6) · [附录 A](./TTHE/TTHE%20-%20Test-Time%20Harness%20Evolution.pdf#page=13)

#### 3.3 骨干模型与迁移实验

| 实验设置 | 控制条件与比较方式 | BIRD 执行准确率 |
| --- | --- | --- |
| 更换骨干模型并重新演化 | 固定评测集和演化配置，将求解器、提议器与评判器一并切换为目标模型。分别比较该模型使用固定基线与自行演化所得程序的表现 | MiMo V2.5 **32% → 52%**，Kimi K2.5 **28% → 48%** |
| 冻结程序后更换执行模型 | 保留 DeepSeek 为每个批次选定的 harness，由目标模型在对应批次执行。与目标模型使用固定基线时的结果比较 | MiMo V2.5 **32% → 56%**，GPT-5.5 **36% → 68%** |
| 跨数据库迁移与继续适应 | 固定 DeepSeek V4 Flash，按数据库划分同一难例子集。在三个数据库的 30 个实例上演化，接触留出数据库前冻结程序。在另外四个数据库的 20 个实例上比较三种设置 | 初始程序 **10%（2/20）**，直接使用冻结程序 **50%（10/20）**，从冻结程序出发在目标批次继续适应 **65%（13/20）** |

跨模型迁移沿用产生相应 harness 时的评测批次。跨数据库实验使用互不重叠的源数据库和目标数据库。其中，50% 衡量冻结程序的直接迁移表现，65% 衡量依次在两个目标批次上继续适应后，对各批次选定程序的缓存结果汇总评分所得的准确率。[论文表 4](./TTHE/TTHE%20-%20Test-Time%20Harness%20Evolution.pdf#page=7) · [表 5](./TTHE/TTHE%20-%20Test-Time%20Harness%20Evolution.pdf#page=8) · [表 9](./TTHE/TTHE%20-%20Test-Time%20Harness%20Evolution.pdf#page=18)

#### 3.4 消融实验

BIRD 参照运行将 50 个实例划分为 5 个批次，批次大小 `B=10`，分支数 `G=3`，演化轮数 `R=3`。各设置在该评测子集上完整运行一次，指标为 SQL 执行准确率。[论文 §5.3](./TTHE/TTHE%20-%20Test-Time%20Harness%20Evolution.pdf#page=6)

| 考察因素 | 实验条件 | 单次运行的执行准确率 |
| --- | --- | --- |
| 固定程序重复采样 | 对每个实例，固定程序执行一次，或执行十次并按 SQL 执行结果分组投票，再与 TTHE 比较 | 固定程序单次执行 **12%**，十次执行后投票 **16%**，TTHE **50%** |
| 跨批次继承 | 两组均在当前批次内演化。重置组每个批次使用初始程序，继承组在首批之后使用上一批次选定的程序作为起点 | 重置组 **44%**，继承组 **50%**。仅看最后一个批次，两组分别为 **60%** 和 **50%** |
| 分支数与演化轮数 | 分别在 `R=1` 和 `R=3` 时，将分支数从 1 增至 3 | `R=1` 时 **46% → 44%**，`R=3` 时 **40% → 50%** |
| 批次大小 | 固定 `G=3`、`R=3`，依次取 `B=5、10、25、50` | 依次为 **44%、50%、38%、44%** |

在参照配置下，每个实例在主搜索过程中执行一次初始 harness，最多再执行九个新生成的候选 harness。十次投票对照匹配的是这个名义执行预算。两组的 token 用量和工具调用数取决于各自的执行流程。TTHE 还需要调用模型提出修改和评判候选程序，评判器也可在选定程序前追加探查。跨批次继承组的总体准确率比重置组高 6 个百分点，第五批次的准确率则低 10 个百分点。分支数实验同时改变了提议器的角色配置。批次大小实验固定评测集规模，因此增大批次会减少程序更新的机会。[论文表 1](./TTHE/TTHE%20-%20Test-Time%20Harness%20Evolution.pdf#page=6) · [表 2–3、图 3](./TTHE/TTHE%20-%20Test-Time%20Harness%20Evolution.pdf#page=7)

### 4. Limitation & THINK

1. **代理信号对候选程序的区分能力有限。** 在 BIRD 单次参照运行中，评判器依据可见证据选择程序，该评测子集上的执行准确率为 **50%（25/50）**。作者事后使用参考结果，从每个批次的末轮候选中选取查询结果正确的实例数最多的一个程序，准确率为 **64%（32/50）**。将选择范围扩大至所有已执行的轮次后，同一事后规则达到 **70%（35/50）**。前 14 个百分点衡量实际选择与末轮最优选择之间的差距，后 6 个百分点衡量纳入早期候选后事后最优值的增量。两项比较均以该次运行实际生成的候选为限。
2. **修复规则可能把原本正确的结果改错。** 对按对错评分的任务，如果程序只在原结果确实有错时尝试修复，其他时候直接沿用原结果，修改后的平均正确率就至少与原程序持平。检查一条修复规则有没有用，可以在同一批任务上比较修改前后的结果。**数清有多少结果从错变对、多少从对变错，再看没有触发修复的任务输出是否也变了。**
3. **相同端到端成本下的收益仍待测量。** 重复采样对照按 harness 执行次数设置预算。各程序每次执行消耗的 token 和工具调用数可以不同，TTHE 还要承担提出修改和评判候选的成本。若比较相同资源预算下的执行准确率，应分别记录三个角色的 token 用量、工具调用次数和端到端耗时，并明确固定的是哪项预算。









## 4. Dream-RSI：用发现历史改进搜索策略

### 1. PROBLEM

**发现智能体负责写候选方案，探索策略决定有限的调用花在哪里。** 例如优化 GPU kernel 时，眼前最好的分支可能已经接近上限。继续打磨它、给暂时失败的分支一次修复机会，或者开一条新分支，都会改变后续能看到的方案。

1. **固定策略用同一套规则分配调用。** 如果每轮都用固定宽度、深度和停止条件，几轮前已经反复试过的方向仍可能占用预算。
2. **在线改策略的反馈来得慢。** 单个候选可以执行一次就打分。给一段探索策略打分，要让它连续安排很多次生成和评估，才知道它能多快找到好方案。每改一次策略都重新搜索，候选策略本身就很难多试。
3. **一次真实搜索已经留下可重用的结果。** 每次尝试都有父节点、执行记录和评估分数。只要策略要做的决定是选哪条已有分支、怎样并行、何时停止，就能用同一批记录试走多种路线。真实搜索负责产生新的结果，回放负责比较怎样取得已经记录的结果。[论文 §1–2](https://arxiv.org/pdf/2609.14858v2#page=1)

在 Dream-RSI 的 Terminal-Bench 实验里，**harness 是内层搜索的候选产物，探索策略决定在什么分支上生成下一批候选。** 一次策略更新会改变后续若干次候选生成的顺序和预算分布。[论文 §3](https://arxiv.org/pdf/2609.14858v2#page=4) · [§4.4](https://arxiv.org/pdf/2609.14858v2#page=9)

### 2. METHOD

![图 1。Dream-RSI 在线发现、构造回放世界、改写与部署策略的闭环](./assets/dream-rsi-v2-figure-1.png)

图 1 中，左侧每完成一次真实搜索，就向右侧的回放池增加一棵树。右侧改写并筛选出下一轮要部署的策略。**迭代的状态有两个，当前策略和逐轮累积的发现历史。** [论文图 1](https://arxiv.org/pdf/2609.14858v2#page=2)

#### 2.1 用同一套决策接口在线执行和离线回放

**先定义一次派工。** 根节点 $r$ 是初始工作区。每个非根节点记录一次“生成候选 → 执行评估”，保存父节点、工作区快照、上下文和分数。策略每次从根节点和当前叶节点中选一批互不重复的父节点，最多选 $W$ 个。选根是开新分支，选叶是沿该分支继续，空批次表示主动停止。同一批次的动作依据同一份已观测状态作出。[论文 §3](https://arxiv.org/pdf/2609.14858v2#page=4)

1. **在线探索。** 从只含根的树开始，固定当前策略。每个 worker 恢复选中父节点的工作区，由发现智能体生成一个新候选，再由固定评估器打分。把整个批次的新节点接到各自的父节点下。之前完成的搜索作为发现智能体参考的上下文。选出空批次或达到 $K_1$ 个决策轮后，冻结本轮树并加入回放池。[论文 §3 在线搜索](https://arxiv.org/pdf/2609.14858v2#page=4) · [附录 D.1](https://arxiv.org/pdf/2609.14858v2#page=22)
2. **离线回放。** 对每棵冻结树，每次都从根开始，只把已经揭示的观测交给候选策略。选根时，模拟器揭示按创建顺序最早的未见根子节点。选其他节点时，揭示它在原分支上的下一条记录。若该分支用完，动作返回空结果。非空批次计一个决策轮，即使该批没有揭示新节点。选出空批次、揭示整棵树或达到 $K_2$ 个决策轮时停止。回放只读取历史里的结果，因此省掉了发现智能体和评估器的调用。这是一次离策略评估（off-policy evaluation），即拿旧策略采集的数据试走新策略。[论文 §3 离线评估](https://arxiv.org/pdf/2609.14858v2#page=5)
3. **改写并部署。** 先回放当前策略，再由策略开发智能体逐次读分数和决策轨迹、改写策略代码。每个版本都在同一批历史树上跑同样的五档预算偏好 $\rho\in\{0,0.25,0.5,0.75,1\}$，衡量它从省调用到充分搜索时的折中。按所有世界的回放均分选最高的版本，部署到下一轮真实搜索。当前策略也参选，因此选出的版本在**同一回放池上**的均分至少持平。[论文 §3 策略改进](https://arxiv.org/pdf/2609.14858v2#page=6)

![图 2。两种候选策略在同一棵冻结发现树上揭示不同分支](./assets/dream-rsi-v2-figure-2.png)

读图 2 时，彩色区域是不同策略各自走到的节点。策略可以调整各分支走多深、各次尝试怎样分批、什么时候停止。模拟器沿已记录的父子顺序逐步提供结果。[论文图 2](https://arxiv.org/pdf/2609.14858v2#page=3)

#### 2.2 给回放策略打分

对某个候选策略，在第 $i$ 棵树上要回答两个问题。**能否用较少调用找到高分？这些调用能否尽量并行？**

- **质量和调用数。** $B_i$ 是整棵树的非根节点数，$S_i$ 是它的最高非根得分。一次偏好为 $\rho$ 的回放揭示了 $n_\rho$ 个非根节点，见到的最高分为 $s_\rho$。质量记作 $a_\rho=\operatorname{clip}(s_\rho/S_i,0,1)$，零调用时取 $s_\rho=0$。每档得到一个 $(n_\rho,a_\rho)$。去重后，若另一点花的调用更少且质量至少持平，或调用相同而质量更高，就删去被支配点。其余点按调用数排序，记作 $(\bar n_j,\bar a_j)$，共有 $L_i$ 个，设 $\bar a_0=0$。
- **并行程度。** $k_\rho$ 是该回放完成的非空决策轮数。假设同样揭示 4 个节点，分两批时 $k_\rho/n_\rho=1/2$，逐个执行时为 $1$。零调用在五档均值里贡献零。$\lambda$ 控制这一项的权重。

论文式 (1) 将两项合在一起。第一项对每一段新增质量乘以它距离穷举还省下的调用数，再除以 $B_i$。回放树需满足 $B_i>0$ 且 $S_i>0$。[论文式 (1)](https://arxiv.org/pdf/2609.14858v2#page=5)

$$
V_i=\frac{1}{B_i}\sum_{j=1}^{L_i}(\bar a_j-\bar a_{j-1})(B_i-\bar n_j)
-\frac{\lambda}{|\mathcal R|}\sum_{\rho\in\mathcal R,\ n_\rho>0}\frac{k_\rho}{n_\rho}.
$$

有 $t$ 棵可评分的树时，用 $V=\frac{1}{t}\sum_{i=1}^{t}V_i$ 排序。

**手算一次。** 假设 $W=2$。冻结树有三条分支，按 $a,b,c$ 的顺序开出。$a$ 的三个节点得分依次为 $4,6,7$，$b$ 的两个节点得分为 $5,5$，$c$ 只有一个节点，得分为 $10$。因此 $B_i=6$、$S_i=10$。下表假设同一个策略在五档偏好下依次发出这些批次，`+` 表示同一批并行。

| $\rho$ | 每轮选中的父节点 | 调用 $n_\rho$ | 决策轮 $k_\rho$ | 最高分 $s_\rho$ | 归一化质量 $a_\rho$ |
| ---: | --- | ---: | ---: | ---: | ---: |
| 0 | 立即停止 | 0 | 0 | 0 | 0 |
| 0.25 | `r` | 1 | 1 | 4 | 0.4 |
| 0.5 | `r` → `r + a1` | 3 | 2 | 6 | 0.6 |
| 0.75 | `r` → `r + a1` → `b1` | 4 | 3 | 6 | 0.6 |
| 1 | `r` → `r + a1` → `r + b1` | 5 | 3 | 10 | 1.0 |

第三档在第二轮同时看到 $b_1$ 的 5 分和 $a_2$ 的 6 分。第四档多试一次 $b$，最高分仍是 6，因此点 $(4,0.6)$ 被 $(3,0.6)$ 支配。第五档在第三轮同时揭示 $c_1$ 和 $b_2$，最高分变成 10。前沿面积为 $[0.4(6-1)+0.2(6-3)+0.4(6-5)]/6=0.5$。并行罚项仍使用所有五档，为 $(0+1+2/3+3/4+3/5)/5\approx 0.6033$。若设 $\lambda=0.1$，这棵树的 $V_i\approx 0.4397$。若另一棵树得 $0.36$，候选在这两棵树上的均分约为 $0.3998$，用该均分与其他候选比较。

#### 2.3 Python 伪代码

外层每次先取得一棵新树，再离线选版。下面按论文 §3 的树模型记账。`CHOOSE_BATCH` 只接收已揭示的树，`RECORDED_CHILD` 由模拟器读取冻结记录。`REWRITE_POLICY` 返回独立的新版本，已经评过的版本保留供最终选择。回放池中没有满足式 (1) 计分条件的树时，暂时沿用当前策略。

```python
from builtins import len as LEN, max as MAX, range as RANGE, sum as SUM


def REPLAY(policy, world, root, workers, replay_rounds, rho):
    visible = ROOT_TREE(root)
    trace = []
    for _ in RANGE(replay_rounds):
        if LEN(visible) == LEN(world):
            break
        batch = CHOOSE_BATCH(policy, visible, workers, rho=rho)
        if not batch:
            break

        revealed = []
        for parent in batch:
            # 根按创建顺序取下一个未见分支，其他节点取已记录的下一步
            child = RECORDED_CHILD(world, visible, parent)
            if child is not None:
                revealed += [child]
        visible = ADD_CHILDREN(visible, revealed)
        trace += [(batch, revealed)]

    # BEST_NONROOT_SCORE 在只有根节点时返回 0
    return LEN(visible) - 1, BEST_NONROOT_SCORE(visible), LEN(trace), trace


def WORLD_SCORE(world, runs, parallel_weight):
    capacity = LEN(world) - 1
    ceiling = BEST_NONROOT_SCORE(world)
    points = [(calls, CLIP(best / ceiling, 0, 1)) for calls, best, _, _ in runs]
    frontier = PARETO_FRONTIER(points)  # 去重，保留非支配点，按调用数升序

    area, previous_quality = 0, 0
    for calls, quality in frontier:
        area += (quality - previous_quality) * (capacity - calls)
        previous_quality = quality

    penalty = SUM(
        rounds / calls for calls, _, rounds, _ in runs if calls > 0
    ) / LEN(runs)
    return area / capacity - parallel_weight * penalty


def DREAM_RSI(policy, root, discovery_agent, evaluator, policy_agent,
              iterations, online_rounds, replay_rounds, workers,
              version_count, parallel_weight):
    history = []
    preferences = (0, 0.25, 0.5, 0.75, 1)

    for _ in RANGE(iterations):
        # 1. 当前策略在线派工，使用该版本自己的默认预算偏好
        tree = ROOT_TREE(root)
        for _ in RANGE(online_rounds):
            batch = CHOOSE_BATCH(policy, tree, workers, rho=None)
            if not batch:
                break
            children = RUN_ONLINE_BATCH(
                discovery_agent, evaluator, tree, batch, history
            )
            tree = ADD_CHILDREN(tree, children)

        # 2. 冻结发现树，同轮的各策略版本使用同一个回放池
        history += [FREEZE(tree)]
        worlds = [
            world for world in history
            if LEN(world) > 1 and BEST_NONROOT_SCORE(world) > 0
        ]
        if not worlds:
            continue

        # 3. 先评当前版，再根据反馈逐次改写、评估、选版
        candidate = policy
        revisions = []
        for version in RANGE(version_count):
            feedback = []
            for world in worlds:
                runs = [
                    REPLAY(candidate, world, root, workers, replay_rounds, rho)
                    for rho in preferences
                ]
                score = WORLD_SCORE(world, runs, parallel_weight)
                feedback += [(score, runs)]

            mean_score = SUM(score for score, _ in feedback) / LEN(worlds)
            revisions += [(mean_score, candidate, feedback)]
            if version + 1 < version_count:
                candidate = REWRITE_POLICY(policy_agent, candidate, revisions)

        policy = MAX(revisions, key=lambda revision: revision[0])[1]

    return policy, history
```

**对照实验实现。** 附录 D.2 把未开启分支的首个节点列为独立合法动作，可以在同一批里开启多个分支。它还先用 `plan_grid` 决定下一次在线搜索允许的宽度和深度，再由策略逐批派工。附录中对应 $\rho$ 的参数叫 `beta`，在一次回放或在线搜索中固定，采用新版本时可以重新选择默认值。发布代码的并行罚项对有调用的回放取均值，正文式 (1) 的分母则是全部偏好档位。复算上面的例子或伪代码时，以正文的五档分母为准。[附录 D.2](https://arxiv.org/pdf/2609.14858v2#page=23) · [发布代码中的回放评分](https://github.com/google-research/dream-rsi/blob/main/dream_rsi/learning/heuristic_search/eval.py#L500-L588)

### 3. EXPERIMENTS

#### 3.1 实验设计

科学发现任务的主要对照是 **Recursive Fixed Exploration**。两组用同一发现智能体、初始策略、评估器和单轮预算上限，都可参考过往搜索。公开复现流程让两组从同一份首轮记录出发。之后固定组保留初始策略，Dream-RSI 逐轮更新策略。每次离线阶段比较 **4 个版本**，即当前版加 3 次改写。表中的调用上限按分支数 × 每条分支的尝试上限计算，包含分支的第一步。实际调用量由策略决定。[论文 §4、附录表 3](https://arxiv.org/pdf/2609.14858v2#page=17) · [官方复现说明](https://github.com/google-research/dream-rsi#reproducing-the-paper)

| 领域 | 任务与发现模型 | 在线迭代数 | 最大并行数 | 每次在线搜索的调用上限 |
| --- | --- | ---: | ---: | ---: |
| 算法工程 | Lasso 正则化路径，Gemini 3.1 Pro | 5 | 10 | 110（10 × 11） |
| 算法工程 | 同一 Lasso 任务，Gemini 3.7 Flash | 5 | 32 | 640（32 × 20） |
| GPU kernel | VGG16、LayerNorm、ConvDiv、ConvMax，Gemini 3.1 Pro | 9 | 10 | 110（10 × 11） |
| 数学优化 | Sum–Difference、Autocorrelation、Circle Packing，Gemini 3.1 Pro | 10 | 10 | 110（10 × 11） |
| harness 优化 | Terminal-Bench 2.1，Claude Opus 4.8 | 9 | 4 | 16（4 × 4） |

**计分口径。** GPU kernel 先过数值正确性检查，再比较 $1/\mathrm{ms}$，越大表示执行越快。数学任务用各自的目标函数。Lasso 在独立实例上做正确性检查，每个正则化系数对应的目标值最多比 sklearn 高 $10^{-6}$。通过后，对合成计时实例的运行时间取几何均值，再取倒数打分。下游留出成绩单独报告六个数据集的平均耗时。harness 实验在 Terminal-Bench 2.1 全部 89 题上评估每个候选，每题独立执行两次。发现成本按累计**发现智能体调用数**记账。[论文 §4.1–4.4](https://arxiv.org/pdf/2609.14858v2#page=6) · [附录 B.3](https://arxiv.org/pdf/2609.14858v2#page=17)

#### 3.2 对比实验

**GPU kernel 对固定策略。** 图 3 用两种口径读取搜索曲线。VGG16 和 LayerNorm 对齐到可比的性能水平，比较达到该水平需要的调用。ConvDiv 和 ConvMax 在可比调用预算下比较性能。PACEvolve 也作为参考，搜索时间上限为 48 小时。[论文图 3](https://arxiv.org/pdf/2609.14858v2#page=7) · [附录 C](https://arxiv.org/pdf/2609.14858v2#page=21)

| 任务 | 比较口径 | Dream-RSI 相对固定策略 |
| --- | --- | --- |
| VGG16 | 性能相近时比较调用 | 用约 1/2.43 的调用 |
| LayerNorm | 性能相近时比较调用 | 用约 1/1.79 的调用 |
| ConvDiv | 调用预算相近时比较性能 | $1/\mathrm{ms}$ 为 2.09 倍 |
| ConvMax | 调用预算相近时比较性能 | $1/\mathrm{ms}$ 为 1.44 倍 |

**数学任务。** Sum–Difference 的目标是让归一化和集相对于差集更大。圆堆积最大化方形内互不重叠的圆的半径和。下表按论文报告的原始指标方向读取。Dream-RSI 在 Sum–Difference 提升、Circle Packing 持平、Autocorrelation 略弱于同模型固定策略。[论文表 1](https://arxiv.org/pdf/2609.14858v2#page=7) · [附录 B.3](https://arxiv.org/pdf/2609.14858v2#page=17)

| 任务 | 方向 | 固定策略 | Dream-RSI | 表中其他对照的最佳值 |
| --- | :---: | ---: | ---: | ---: |
| Sum–Difference | ↑ | 1.144047 | **1.145427** | 1.143975（SimpleTES） |
| Autocorrelation | ↓ | 1.456001 | 1.456375 | **1.453675**（SimpleTES） |
| Circle Packing | ↑ | **2.635983** | **2.635983** | **2.635983**（多种方法并列） |

**Harness 优化。** 以 Terminus-Kira 为初始候选，发现、改写策略和评估都使用 Claude Opus 4.8。搜索过程中保留的最高分从 **0.7247 升到 0.8090**，增幅为 **8.43 个百分点**。相同执行评估设置下，Claude Code 为 0.75，复现的 Meta-Harness 为 0.79。89 道题用于搜索期间的候选打分。论文因成本省略了固定探索策略对照，这组结果衡量完整系统的发现成绩。[论文 §4、图 5](https://arxiv.org/pdf/2609.14858v2#page=6) · [§4.4](https://arxiv.org/pdf/2609.14858v2#page=9)

#### 3.3 Lasso 留出数据与换模型实验

用 **17 个合成实例**搜索求解器，再在 **6 个留出数据集**上测同一个求解器的耗时。换用 Gemini 3.7 Flash 时，两种方法都在这一模型下重新搜索。每一行只比较同一发现模型内的受控结果，两行使用各自的预算上限。[论文图 4、§4.3](https://arxiv.org/pdf/2609.14858v2#page=8)

| 发现模型 | 固定策略调用 → Dream-RSI 调用 | 固定策略平均耗时 → Dream-RSI 平均耗时 | 在留出数据上的变化 |
| --- | ---: | ---: | --- |
| Gemini 3.1 Pro | 550 → **317** | 3,587.1 → **2,931.0 ms** | RCV1 从 19,550.1 降至 14,616.0 ms，驱动均值下降，其余五个数据集均变慢 |
| Gemini 3.7 Flash | 3,200 → **1,879** | 2,516.7 → **2,350.6 ms** | 六个数据集中五个变快 |

SimpleTES 报告 51,200 次生成。除以 Pro 的 317 次，得到约 **162 倍的调用数之比**。两者使用不同模型，调用数之比可以从图 4(a) 复算。两个 Dream-RSI 求解器的六集算术均值都低于 SimpleTES 原报告的 3,804.8 ms。附录 E.1 的实际产物将 strong-rule 筛选与 Cauchy–Schwarz KKT 剪枝组合，按需计算精确梯度，在剪枝效果下降时做全量刷新。[论文图 4、§4.3](https://arxiv.org/pdf/2609.14858v2#page=8) · [附录 E.1](https://arxiv.org/pdf/2609.14858v2#page=27)

#### 3.4 消融与行为分析

以下对照都在 **ConvDiv** 上做。第一个改变回放池的大小，第二个改变线上提示词使用历史的方式，第三个读完整方法本身的搜索记录。[论文 §5、表 2、图 6–7](https://arxiv.org/pdf/2609.14858v2#page=10)

| 考察因素 | 操作 | 观测结果 |
| --- | --- | --- |
| 累积历史 vs. 只回放当前轮 | 用全部已记录的树或仅用最新一棵树给候选策略评分 | 全历史 **1.90，786 次调用**。仅当前轮 **1.59，430 次调用** |
| 方向摘要作为提示 | 给固定策略与 Dream-RSI 各增加一个版本，把历史的方向摘要写入下一轮探索提示词 | 两种方法加入摘要后，最终 kernel 性能均下降 |
| 分轮调用量 | 记录完整 Dream-RSI 每轮的尝试数和轮内最优值 | E0 用 110 次得到 0.427，E4 用 50 次得到 1.488，E5 回升到 92 次得到 1.499，E8 用 86 次得到 1.898 |

### 4. Limitation & THINK

1. **离线高分要经得起新一轮真实搜索。** 回放用旧策略走出来的树评分，因此能测的是新策略如何调度这些已记录的节点。一条未尝试的分支、一次不同的代码生成，或不同的线上可见上下文，都可能改变真实结果。可冻结回放池，挑几版策略，用同样的调用上限和任务协议分别跑新的在线搜索，再量化离线排序与线上排序的一致性。[论文 §3](https://arxiv.org/pdf/2609.14858v2#page=5)
2. **全历史对照同时改变了实际调用量。** 表 2 的 1.90 与 1.59 分别对应 786 和 430 次调用。图 7 的全历史轨迹到 E4 已累计 437 次，已见最优为 1.488。若要检验累积历史是否提高等预算下的质量，可以对两组设相同的累计调用上限并重复独立搜索，比较每个成本节点的最优值。并行罚项的贡献也可用独立对照测量。只将 $\lambda$ 设为零，观察相同调用数下的质量和决策轮数。[论文 §5](https://arxiv.org/pdf/2609.14858v2#page=10)
3. **发现调用数只覆盖总成本的一部分。** 池中有 $t$ 棵可评分树时，一个离线阶段按主实验配置回放 $4\times5\times t$ 次，还要调用策略开发智能体改写三版代码。回放省掉了重新生成和评估候选的开销。要比较端到端效率，可分别记在线生成、评估、策略改写与回放的 token 或耗时，再按固定总预算比较发现质量。[论文 §3–4](https://arxiv.org/pdf/2609.14858v2#page=5) · [附录 B.2](https://arxiv.org/pdf/2609.14858v2#page=16)
