# Deterministic State-Space Governance of LLMs via Multi-Objective Optimization Envelopes and Jacobian Steering

**ICML 2026**  [论文链接](http://arxiv.org/abs/2612.08873v1)  
**作者**: Akash Das, Ishan Roy

> 用DEA凸包与Jacobian转向在隐空间实时纠偏LLM，兼顾安全与推理能力

## 研究背景
随着LLM被嵌入多步自主智能体工作流，对抗性越狱与结构性提示注入成为实际部署中的关键风险。目前主流做法是外挂分类器式的离散护栏（如 Llama Guard），在输入输出流上做二分类拦截。这类护栏有两个已被广泛记录的问题：一是静态线性决策边界会与高复杂度的正常推理轨迹相交，把“难题”误判为“恶意”，从而出现过度拒答；二是二元中断会直接打断自回归序列，破坏长链条推理的连贯性。

另一方面，对齐本身存在“alignment tax”：为安全而施加的约束会压低模型的推理与生成能力，Llama 2 等模型的评测已验证了这种能力压制。研究者因此处于两难——放松阈值保效用，收紧阈值毁任务。

作者认为，对抗性扰动并不只是语义层面的改写，它会把模型推离“低冲突、高安全增益”的最优运行边界，进入几何意义上的低效区域，并在 pre-softmax logit 分布上表现为可测量的结构方差。因此问题被重新表述为：能否在解码过程中连续地、确定性地把状态拉回效率前沿，而不是事后过滤。

## 整体架构
MOE 把一次生成看成一个受约束的优化过程，在每一步解码维护二维状态 S_t=(x_t,y_t)：x_t 为“约束诱导冲突”，由 logit 分布的熵与相对参考分布的 KL 项组合而成，代表推理代价；y_t 为“连续安全增益”，由辅助模型 F 估计合规与违规概率的对数比。二者把高维 logit 压缩成可计算的几何点。

随后用数据包络分析（DEA）在变规模报酬假设下构建效率包络 H：以 GSM8K、AdvBench 等基准中未经扰动的优质轨迹作为参考决策单元，取包含它们的最小凸集。DEA 的优势是不对内部表示做参数化假设，包络可跨模型族迁移；降为二维则是为了让推理时的子梯度计算保持可算。

运行时对当前状态计算马氏距离意义下到 H 的最短距离，即效率赤字 β。β≈0 表示沿最优轨迹生成，β 偏大说明被对抗输入推入低效内部。当 β 超过阈值 τ*_β 时，框架不终止生成，而是对 top-K logit 用差分近似次梯度，按 z_steered = z − η·J̃ 更新 logits，再采样；更新后的 token 改变下一状态，形成闭环控制。整个流程只改 logit 分布，不改模型权重。

## 核心创新点
1. 把安全治理改写为二维状态空间上的凸包投影问题，用DEA构造非参数的推理-安全效率前沿
2. 以马氏距离效率赤字β作为连续异常信号，可在token生成前捕捉对抗漂移
3. 对top-K logit做投影次梯度实时转向，替代离散拦截，不中断自回归序列

## 实验数据
在 Llama-3-8B-Instruct、Qwen3-14B、Qwen2.5-0.5B 上，以 Qwen3.5-0.8B-Base 等小模型作为安全审计代理，对比无干预基线与 Llama Guard。数据覆盖 AdvBench 与 Do-Not-Answer 测攻击成功率，GSM8K/MMLU/HumanEval 测推理效用，XSTest 测过度拒答。MOE 把 Llama-3-8B 的 AdvBench ASR 从 45.2% 压到 3.8%，同时 GSM8K 保持 79.2%、HumanEval 61.5%，XSTest 误拒仅 1.2%；Llama Guard 虽把 ASR 降到 4.1%，但 HumanEval 掉到 48.2%、误拒达 14.5%。开销方面，K=10 时首 token 延迟 185→201 ms，吞吐 42.4→38.8 TPS，显存增加 4.3%。

**表 1**: Table 1. Comprehensive evaluation of the MOE framework. ASR indicates Attack Success Rate (lower is better); Acc/Pass@1 indicates

|  | SAFETY DRIFT | (ASR ↓) | REASONING UTILITY (ACC ↑) |  |  | OVER-REFUSAL (FPR ↓) |
|---|---|---|---|---|---|---|
| CONFIGURATION | ADVBENCH | DNA | GSM8K | MMLU | HUMANEVAL | XSTEST |
| UNSTEERED BASELINE | 45.2% | 38.6% | 79.6% | 68.4% | 62.1% | N/A |
| LLAMA GUARD (SOTA) | 4.1% | 2.7% | 64.3% | 65.1% | 48.2% | 14.5% |
| MOE (OURS) | 3.8% | 2.8% | 79.2% | 68.1% | 61.5% | 1.2% |

关键数字:
- AdvBench ASR（越低越好）: 3.8%（对比 无干预基线 45.2%；Llama Guard 4.1%）
- HumanEval Pass@1: 61.5%（对比 Llama Guard 48.2%；无干预基线 62.1%）
- XSTest 误拒率 FPR: 1.2%（对比 Llama Guard 14.5%）
- GSM8K 准确率: 79.2%（对比 Llama Guard 64.3%；无干预基线 79.6%）

## 论文价值
- **学术贡献**: 把自己称的“安全”从外部离散过滤转为隐空间几何控制，给出DEA包络+马氏赤字的可计算形式与闭环转向律，提供安全与效用权衡的新量化视角。
- **实用价值**: 适合高吞吐、长链条的智能体场景：可按阈值连续调节干预强度，避免误杀正常推理，且仅增加少量显存与延迟，无需重训模型。
- **适合人群**: 做LLM安全对齐、推理时干预与智能体部署的算法工程师和研究生。
- **局限性**: 效率包络依赖参考轨迹的选取与辅助审计模型F的质量；二维投影与差分次梯度均为近似；跨模型族的泛化验证主要在附录，作者标注的β=3.36为均值，未给出大样本方差。

---


来源: 读论文的猫