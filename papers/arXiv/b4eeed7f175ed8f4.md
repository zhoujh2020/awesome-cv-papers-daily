# RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents

**arXiv 预印本**  [论文链接](http://arxiv.org/abs/2612.25122v1)  
**作者**: Weiye Hu, Baijun Chen, Zhangzheng Tu, Chen Jing, Zeming Yang, Zihuan Peng 等

> 提出 RoboRSIBench 基准，用三层技能依赖 DAG 与 Playground–Exam 协议，区分具身 RSI 的可迁移能力与单任务过拟合。

## 研究背景
基础模型让具身智能体可以在模型权重不变的前提下，通过反复交互改写自己的代码、技能库或记忆，这一能力被称为递归自我改进（recursive self-improvement, RSI）。但在同一个任务上反复练习后成功率上升，未必说明智能体掌握了可复用的能力：它可能只是记住了某条固定轨迹（例如熟悉货架上该往哪里伸手），而不是学会根据物体位姿调整抓取。

现有基准部分覆盖了这个问题：LIBERO 考察终身任务序列上的迁移，CALVIN 与 RoboTwin 2.0 关注桌面操作与场景变化，EmbodiedCLBench 用离线状态转移图和离散动作考察组合迁移。但它们大多没有在连续物理仿真中系统性地改变“练习历史”，因而难以把直接练习带来的收益与经验向未练习任务的迁移分开。

本文要回答的是：同一目标操作任务，在零样本、直接练习该任务、只练习其前置任务这三种情形下，表现如何变化，以及练习得到的经验究竟形成了可复用技能，还是脆弱的特化。

## 整体架构
RoboRSIBench 构建在 NVIDIA Isaac Sim 上，包含 Kitchen、Biological Laboratory、Supermarket 三个领域，每个领域 10 个任务（5 个 Level A 基础原子技能、3 个 Level B 约束扩展任务、2 个 Level C 多阶段组合任务），共 30 个任务。每个领域内部用有向无环图（DAG, directed acyclic graph）刻画技能依赖：有向边 (u, t) 表示练习 u 的经验预期对 t 有帮助，对任意目标 t 可由其直接父节点递归求出全部祖先任务集合，DAG Transfer 即只允许练习该祖先集合后再测 t。所有任务共享统一观测与动作接口，可输出关节目标、末端位姿与夹爪指令或底盘速度。

环境保留四个物理特性：智能体推理时仿真继续推进（物体沉降、液体流动、计时器走时）；部分任务取决于运动过程而非终态（如倒油量与倾回时机）；存在硬时限（实验室 C1 需在 1 秒仿真时间内把样品管完全移出混匀仪）；以及移动操作中底盘停位与臂可达性、扫描视野的耦合。宿主端独立验证器跟踪物理状态、事件顺序与时间，输出 0–100 进度分与二值成功，使未完成任务也能得到分阶段反馈。

评测采用两阶段 Playground–Exam 协议：Playground 中智能体在 6,000 控制步的共享预算内反复尝试已见任务，获得分级重置反馈并迭代修订经验；随后经验被冻结为带版本的快照（技能、代码、记忆、教训）；Exam 在未见种子上做隔离的单次尝试，无重置、无在线验证器反馈、无经验回流，最终由验证器打分。

## 核心创新点
1. 在连续仿真中构建三领域 30 个动态、时限、移动操作任务，并用三层技能依赖 DAG 显式定义可迁移路径。
2. Playground–Exam 隔离协议：固定 6,000 控制步练习预算，经验冻结为版本快照，Exam 单次盲测且无反馈回流。
3. 宿主端细粒度物理验证，跟踪物理状态、事件顺序与时间，给出 0–100 进度分而非仅二值成功。

## 实验数据
实验在三个领域对比 Zero-Shot、Direct Practice 与 DAG Transfer 三种设定，测试对象为两个代表性 RSI 智能体 EmbodiedEvo 与 RPent，每个练习任务有 6,000 控制步预算，考试阶段对每个 held-out seed 仅给一次尝试且不给验证器反馈。结果显示：练习阶段的峰值分数可能掩盖过拟合，即反复练同一任务的高分并不等于可迁移能力；仅练习前置任务（DAG Transfer）在两个智能体上都使平均任务完成率提升 5.3 个百分点，但部分目标任务的完成率出现回退；两个智能体的提升都来自在各自固定学习流程内修订代码或记忆，而非权重更新。

**表 1**: Table 1 | Evaluation protocols for embodied manipulation. The clock column describes how simulation time advances while the agent chooses its next action.

| Benchmark | Simulation | Task coverage | Transfer or gener- | Scoring | Execution | Test feedback and |
|---|---|---|---|---|---|---|
|  | clock |  | alization |  | setup | retries |
| LIBERO | Step-driven | Tabletop | Lifelong task se- | Task success | — | Ends on success |
| CALVIN | Step-driven | Tabletop | quences Seen or held-out | Mean chain | — | Next instruction on |
|  |  |  | scenes | length (of 5) |  | success |
| RoboTwin 2.0 | Step-driven | Bimanual table- | Clean and random- | Task success | Policy server | — |
| RoboDojo | Step-driven | top Bimanual, sim | ized scenes Held-out tasks | Success and | Policy server | Double-blind video |
| CaP-Bench (CaP- | (sim) Suite-specifci | and real Single-arm, bi- | (Open split) Zero-shot tasks | subtask credit Task success | Python sandbox | grading (real) Pass@1, no reset. |
| X) Embodied CLBench | Offline state graph | manual, mobile Household tasks | Basic tasks to un- seen compositions | Task success | Discrete action choices | Multi-turn feedback New view per step, stops at goal or limit |
| Embodied First Exam | Paused in Stan- dard, live in | Dynamic, mo- bile, whole- | — | Task pass/fail | Separate con- tainers | Hidden grader, reset rules by mode |
| RUIBench | Realtime Fixed 8 s of sim | body Dynamic, time- | Held-out missions | Task success | Program sand- | Verdict withheld |
| RUABench | time per reply 3 live modes, 1 | critical Dynamic, time- | Held-out composi- | 0–100 mile- | box Policy adapter | — |
|  | paused | critical | tions | stones |  |  |

关键数字:
- 前置任务练习带来的平均任务完成率提升: +5.3 个百分点（两个智能体各自）（对比 Zero-Shot / Direct Practice）
- DAG Transfer 相对 Zero-Shot 的平均分差（EmbodiedEvo / RPent）: +8.3 pts / +3.7 pts（对比 Zero-Shot）
- Playground 练习控制步预算: 6,000 control steps（对比 —）
- 任务规模: 30 个任务（3 领域 × 10 任务，5 A / 3 B / 2 C）（对比 —）

## 论文价值
- **学术贡献**: 把“练习历史”变成可控变量，提供了在连续物理仿真中度量具身 RSI 迁移性的基准与协议，为区分能力增长与轨迹记忆提供方法。
- **实用价值**: 可用于评估代码/记忆自改写类具身智能体，帮助团队判断练习预算应投在目标任务还是前置技能上，并识别脆弱的过拟合收益。
- **适合人群**: 具身智能与机器人学习研究者、做智能体自改进与技能库构建的算法工程师。
- **局限性**: 仅在仿真中评测且覆盖两个 RSI 智能体，无真机验证；全文被截断，各领域细分成绩与失败模式分析未完整呈现。

---


来源: 读论文的猫