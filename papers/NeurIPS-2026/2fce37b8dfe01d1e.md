# Learning to See Through Language: An Exploration of Language Modeling's Effect on Visual Representations

**NeurIPS 2026**  [论文链接](http://arxiv.org/abs/2612.06676v1)  
**作者**: Mark Endo, Shiye Su, Yuhui Zhang, Serena Yeung-Levy

> 系统探针分析语言建模如何重塑 MLLM 视觉表征，并提出轻量 SLIM 适配器把冻结 MLLM 变成视觉骨干。

## 研究背景
多模态大模型（MLLM）已成为视觉问答、视觉推理、机器人控制和 computer-use agent 的主流范式。其典型结构是：预训练 vision encoder 把像素编码为视觉表征，经 projector 送入 LLM，并在图像-文本数据上以 next-token prediction 端到端训练。但现有评测几乎只看模型最终生成的答案，难以把“视觉特征本身变好”与“LLM 更善于抽取和表达这些特征”区分开；规模化研究也多依赖训练损失或 VQA 分数，因此语言建模究竟是在真正提升视觉，还是仅仅把视觉特征改造得更适合语言对齐，仍缺乏清晰答案。

论文围绕三个问题展开：语言建模目标能否产生强通用视觉学习器；MLLM 内部视觉特征应如何最有效地提取与聚合；这些特征能否支撑传统 CV 之外的下游系统（如图像生成与逆动力学建模）。为此作者提出以表征为中心的评测视角，试图把 MLLM 当作潜在视觉基础模型来考察，而不仅是看图答题的接口。

## 整体架构
核心工具是 ProbeBench：对每个 MLLM 在五个流水线阶段提取冻结特征——vision encoder 输出（VE）、projector 输出（Proj）以及约 25%、50%、75% 深度处的三个 LLM 层（Early、Mid、Late），在其上训练轻量任务头（分割用单线性层，深度与表面法向用 4 层 decoder），对应任务采用零样本协议，并与初始化该 MLLM 的独立 vision encoder 做同架构、同分辨率（native tiling 固定为单 tile）的对照。评测覆盖四个模型族（PerceptionLM-8B、SAIL-VL2-8B、LLaVA-OneVision-1.5-8B、Molmo2-O-7B，含四种 vision encoder、三种 LLM 家族）与五个稠密任务（ADE20K 分割、NYUv2 深度与表面法向、SPair-71k 语义对应、NAVI 几何对应）。规模实验则固定 vision encoder，在 PerceptionLM 1B/3B、SAIL-VL2 2B/8B、LLaVA-OV1.5 4B/8B 与 InternVL3.5 1B–14B 上比较 LM 大小的作用。

在聚合问题上，作者先做朴素组合：从喂入 LLM 的 VE 层出发，分别叠加更早 4 层 ViT、叠加 Proj+三层 LLM、或叠加全部九阶段。由于拼接会随阶段数线性膨胀特征维度（PerceptionLM-8B 可达约 24k 维）且需按任务手工挑选组合，作者提出 SLIM：以一组空间网格查询（spatial latent）通过共享投影对多阶段 MLLM 特征做 cross-attention，并学习逐位置 gate 剪掉冗余的 LLM token，再接入下游任务头，从而在不增加特征维度的前提下聚合跨阶段信息。

## 核心创新点
1. 提出 ProbeBench：在 MLLM 五个流水线阶段训练轻量探针，与初始化视觉编码器同架构对照，隔离语言建模对视觉表征的影响
2. 发现语言建模的增益高度任务依赖：语义任务明显变好，单目深度等几何任务常退化；固定视觉编码器放大 LM 可一致提升表征质量
3. 提出 SLIM：用共享投影的空间潜变量跨阶段交叉注意力加逐位置门控，剪掉冗余 LLM token，把冻结 MLLM 变成高效视觉骨干

## 实验数据
在四个 MLLM 家族、五个稠密任务上逐阶段探针：语义分割与语义对应在多数阶段优于 pre-MLLM vision encoder，几何对应改善，而 NYUv2 深度普遍变差；多数任务以 vision encoder 特征最强，分割的最佳表征出现在 Early–Mid LLM 层。固定 vision encoder 扩展 LM（1B→16B 量级）在四族、五任务上均一致提升探针质量，但族间差距常大于族内扩展收益。SLIM 在 PerceptionLM-8B 上把分割从最佳 MLLM 阶段的 45.8 提到 50.6，并仅保留约 60% 的 LLM token；不过即便最佳 MLLM 特征仍全面落后 DINOv3 ViT-7B。

**表 1**: Table 1: Performance of SLIM on ProbeBench tasks across three MLLMs. Spatial latents improve over the best MLLM stage on every task and model, and over the standalone vision encoder in all but one setting, becoming competitive with strong general-purpose vision encoders. Our learned gate prunes most

|  | Sem. Seg. (ADE20K) ↑ | Sem. Corr. (SPair) ↑ | Geom. Corr. (NAVI) ↑ | Normals (NYUv2) ↓ | Depth (NYUv2) ↓ |
|---|---|---|---|---|---|
| General-purpose vision encoders |  |  |  |  |  |
| SigLIP2 g/16 | 41.0 | 58.7 | 45.7 | 31.4 | 0.378 |
| Web-SSL DINO 7B | 40.0 | 62.4 | 51.7 | 29.6 | 0.314 |
| DINOv3 7B | 53.2 | 74.7 | 58.0 | 28.4 | 0.295 |
| PerceptionLM-8B Pre-MLLM VE MLLM best stage | 39.9 45.8 | 46.0 57.7 | 43.1 46.0 | 31.1 29.5 | 0.321 0.355 |
| SLIM (ungated) | 50.9 (+5.1) | 60.5 (+2.8) | 48.2 (+2.2) | 28.9 (−0.6) | 0.336 (−0.02) |
| SLIM (pruned) | 50.6 (60%) | 61.2 (75%) | 45.9 (84%) | 28.8 (65%) | 0.353 (100%) |
| SAIL-VL2-8B Pre-MLLM VE MLLM best stage | 34.3 38.8 | 37.4 48.4 | 38.1 42.4 | 33.8 32.9 | 0.398 0.426 |
| SLIM (ungated) | 48.5 (+9.7) | 50.5 (+2.0) | 43.6 (+1.2) | 31.1 (−1.8) | 0.395 (−0.03) |
| SLIM (pruned) | 48.2 (58%) | 50.2 (73%) | 42.7 (82%) | 31.5 (97%) | 0.377 (99.8%) |
| LLaVA-OneVision-1.5-8B Pre-MLLM VE 38.8 MLLM best stage 42.4 |  | 41.7 49.8 | 39.3 42.9 | 36.0 32.5 | 0.426 0.373 |
| SLIM (ungated) | 49.5 (+7.2) | 55.4 (+5.6) | 45.7 (+2.8) | 30.1 (−2.4) | 0.337 (−0.04) |

关键数字:
- 语义分割 ADE20K mIoU: SLIM (pruned, 保留60% token) 50.6（对比 PerceptionLM-8B 最佳 MLLM 阶段 45.8（pre-MLLM VE 39.9））
- 语义对应 SPair PCK@0.1: SLIM (pruned, 保留75% token) 61.2（对比 PerceptionLM-8B 最佳 MLLM 阶段 57.7）
- 单目深度 NYUv2 RMSE（越低越好）: SLIM (ungated) 0.336（对比 PerceptionLM-8B 最佳 MLLM 阶段 0.355）
- 语义分割 ADE20K mIoU（与自监督编码器对比）: 最佳 MLLM 45.8（对比 DINOv3 ViT-7B 53.2）

## 论文价值
- **学术贡献**: 把 MLLM 评测从答案层面下移到表征层面，给出语言建模如何按任务类型重塑视觉特征的实证结论，并提出可复用的跨阶段聚合模块。
- **实用价值**: 无需重训大模型，即可用 SLIM 把现成冻结 MLLM 转为视觉骨干，在分割等任务上接近专用编码器并显著省算力。
- **适合人群**: 研究 MLLM 表征、视觉基础模型与高效适配器的研究生和算法工程师。
- **局限性**: 最佳 MLLM 表征仍全面落后 DINOv3 ViT-7B；门控在深度任务上几乎不剪枝，收益任务相关；结论基于四个模型族与五个任务。

---


来源: 读论文的猫