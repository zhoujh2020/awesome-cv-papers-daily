# ICLR 2027 论文精选（共 13 篇）

> 更新日期: 2026-12-25

### 1. Ansight: Answer-Sensitive, Spatially Diverse Visual Token Pruning

- **作者**: Peyman Gholami, Robert Xiao, Leonid Sigal
- **单位**: 不列颠哥伦比亚大学 & Vector Institute for AI
- **链接**: [论文](http://arxiv.org/abs/2612.29796v1) | [PDF](https://arxiv.org/pdf/2612.29796v1)
- **一句话**: 以冻结VLM自身答案的Gradient×Activation为监督，蒸馏轻量问题条件选择器，并按区域配额做多样性选token，5%预算保留94.9%性能。

### 2. Beyond Selection: Recycling Noisy Real-World Preference Data for Post-Training

- **作者**: Junmo Kang, Wei Xu, Alan Ritter
- **单位**: 佐治亚理工学院
- **链接**: [论文](http://arxiv.org/abs/2612.31639v1) | [PDF](https://arxiv.org/pdf/2612.31639v1)
- **一句话**: 把被质量筛选丢弃的真实用户噪声偏好样本当作内容源重造成新任务，回收出的监督优于原始监督。

### 3. Can language models forecast inductively?

- **作者**: Liv G. d'Aliberti, Lillio Mok, Kate Sieck, Manoel Horta Ribeiro
- **单位**: 普林斯顿大学 & 丰田研究院
- **链接**: [论文](http://arxiv.org/abs/2612.33534v1) | [PDF](https://arxiv.org/pdf/2612.33534v1)
- **一句话**: 通过预测市场与合成环境的行为实验，检验语言模型能否归纳地推断、使用并迁移证据与结果之间的预测关系。

### 4. ForceWorld: A Force World Simulator with Visual and Force Feedback

- **作者**: Yefei Chen, Yaxuan Li, Zhongyi Zhou, Junjie Wen, Jinming Li 等
- **单位**: Current Robotics & 华东师范大学 & 上海大学
- **链接**: [论文](http://arxiv.org/abs/2612.30334v1) | [PDF](https://arxiv.org/pdf/2612.30334v1)
- **一句话**: ForceWorld：联合预测多视角视频与双臂关节力矩的世界模型，用于力感知策略的闭环评估。

### 5. KKT-DPO: Direct Preference Optimization with Optimality-Derived Per-Prompt $β$

- **作者**: Minming Ye, Chen Yang, Pengbo Zhang, Yue Liu
- **单位**: 上海交通大学 & 阿里巴巴(高德)
- **链接**: [论文](http://arxiv.org/abs/2612.30260v1) | [PDF](https://arxiv.org/pdf/2612.30260v1)
- **一句话**: 把 DPO 的 β 看作逐 prompt KL 约束的拉格朗日乘子,由 KKT 条件导出 β_i∝奖励标准差,并提出 KKT-DPO

### 6. MANTA: Information-Adaptive Context Compression via Matryoshka Tokens and Tolerance-Conditioned Allocation

- **作者**: Jianhan Liao, Fanhu Zeng, Yu Bao, Yikang Li
- **单位**: 上海创智学院 & 复旦大学 & 帝国理工学院
- **链接**: [论文](http://arxiv.org/abs/2612.32455v1) | [PDF](https://arxiv.org/pdf/2612.32455v1)
- **一句话**: 用Matryoshka tokens与容忍度条件分配器,实现按内容自适应的上下文压缩

### 7. PATH-GRPO: Placement-Aware Teacher Hinting for Data-Scarce Multi-Turn Agents

- **作者**: Shubhashis Roy Dipta, Xiaohu Xie, Daniel Bis, Lichao Wang, Benjamin Z. Yao
- **单位**: 马里兰大学巴尔的摩分校 & Amazon Alexa AI
- **链接**: [论文](http://arxiv.org/abs/2612.32529v1) | [PDF](https://arxiv.org/pdf/2612.32529v1)
- **一句话**: PATH-GRPO 让教师在死组中选重启轮次并写洞察，更新前剥离洞察，提升少数据多轮智能体 RL。

### 8. PhyMem: Retrieved Predictive Memories for Physically Plausible Video Generation

- **作者**: Tianyi Li, Zhengyu Fang, Xiaoge Zhang, Kaiyu Tang, Huiyuan Chen 等
- **单位**: 凯斯西储大学 & 德州农工大学
- **链接**: [论文](http://arxiv.org/abs/2612.38532v1) | [PDF](https://arxiv.org/pdf/2612.38532v1)
- **一句话**: PhyMem：用检索到的真实视频的V-JEPA2预测表示作为键值与值记忆，引导冻结的视频扩散模型生成物理上更合理的视频。

### 9. Query-Free Adversarial Face Generation via Reference-Conditioned Composition

- **作者**: Chanwoo Hwang, Seunghun Paik, Changjin Kim, Jae Hong Seo
- **单位**: 汉阳大学
- **链接**: [论文](http://arxiv.org/abs/2612.38662v1) | [PDF](https://arxiv.org/pdf/2612.38662v1)
- **一句话**: 无查询条件下，按参考相似度组合目标属性类图库表示，生成改变种族/性别仍被接受的人脸

### 10. ReTranDrive: A Reinforced Transition-Aware Framework for Vision-Language-Action Autonomous Driving

- **作者**: Rongjing Wang, Ji Song, Hao Chen, Yanghui Lin, Liang Zheng 等
- **单位**: 华东理工大学 & Afari Intelligent Drive
- **链接**: [论文](http://arxiv.org/abs/2612.38559v1) | [PDF](https://arxiv.org/pdf/2612.38559v1)
- **一句话**: 把驾驶规划的优化目标从单帧轨迹质量改为相邻两帧计划之间的转换一致性, 用可微项与强化奖励落地。

### 11. Senior SWE-bench: Evaluating Coding Agents as Senior Software Engineers

- **作者**: Henry R. Ehrenberg, Vincent Sunn Chen, Austin W. Hanjie, Gabriel Orlanski, Devjeet Raj Roy 等
- **单位**: Snorkel AI & 普林斯顿大学 & 威斯康星大学麦迪逊分校
- **链接**: [论文](http://arxiv.org/abs/2612.35119v1) | [PDF](https://arxiv.org/pdf/2612.35119v1)
- **一句话**: 提出 Senior SWE-bench：用自适应验证代理与品味评审，对欠指定任务做行为与质量双重打分。

### 12. SonoArena: Formulating and Benchmarking Agentic Decision-Making in Ultrasound Examination

- **作者**: Anjie Le, Zhiyuan Zhu, Can Peng, Jacques Souquet, Xin Yang 等
- **单位**: 牛津大学 & 深圳大学 & eSonic Imaging
- **链接**: [论文](http://arxiv.org/abs/2612.30897v1) | [PDF](https://arxiv.org/pdf/2612.30897v1)
- **一句话**: 将超声检查建模为 POMDP,提出交互式基准 SonoArena,评测 24 种 LLM 策略的采集与报告决策。

### 13. W$^4$Mem: Relevance, Reliability, and Timing for Long-Horizon Video World Memory

- **作者**: Bonan Ding, Abdelrahman M. Shaker, Mubarak Shah, Salman Khan, Fahad Shahbaz Khan
- **单位**: 穆罕默德·本·扎耶德人工智能大学（MBZUAI）& 中佛罗里达大学 & 林雪平大学
- **链接**: [论文](http://arxiv.org/abs/2612.35621v1) | [PDF](https://arxiv.org/pdf/2612.35621v1)
- **一句话**: W4Mem从相关性、可靠性与时机三方面组织长时视频世界记忆，提升长程场景一致性与推理效率。


---

## 关于 读论文的猫

- 公众号: **读论文的猫1**（微信搜索关注，每天推送顶会论文精读）
- 读论文的猫·计算机视觉研习社: https://t.zsxq.com/OYl7P
- 读论文的猫·具身智能研习社: https://t.zsxq.com/uuC1H
- 读论文的猫·大模型Agent研习社: https://t.zsxq.com/dIiTv

由「读论文的猫」自动整理，每天更新。
