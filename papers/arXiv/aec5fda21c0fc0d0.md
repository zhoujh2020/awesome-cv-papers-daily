# InterHarness: Agentic Synthesis of Diverse Dexterous Humanoid Loco-Manipulation

**arXiv 预印本**  [论文链接](http://arxiv.org/abs/2612.29980v1)  
**作者**: Yufei Zhu, Runyi Yu, Yinhuai Wang, Xingyu Chen, Tao Huang, Mengyang Li 等

> 用编码智能体组合可复用技能，在仿真中自动合成人形机器人灵巧全身操作数据

## 研究背景
具备五指灵巧手的人形机器人若要在人类环境中完成取物、搬运、拖地等全身操作，需要大规模、多样化且包含手-物接触的交互数据，用于训练视觉运动策略或作为全身控制器的参考轨迹。

现有数据来源各有短板：遥操作在机器人本体上直接记录，但每个片段都需要熟练操作员实时参与，效率受限；动作捕捉或视频重建的人体数据再重定向到机器人时，由于比例、臂展和手的结构不同，容易把人的接触关系强加到机器人身体上，表现为手指穿入物体、脚底打滑。近期的组合式合成方法虽能减少示范依赖，但多局限于单一本体或只按最终结果筛选，对腕部弯折、指尖穿模、脚底滑动等细微错误缺少逐项检查。

因此，问题在于：能否不依赖每个任务的人工示范，让智能体在机器人自己的身体上自动合成可验证、可组合、跨本体复用的全身灵巧操作数据。

## 整体架构
InterHarness由两个基础工具和其上的技能库构成。Tool I 针对目标本体的手部直接合成候选抓取，并在MuJoCo中做物理保持测试，只保留能稳定抓住物体的抓取，同时记录物体相对手的沉降位姿，使手腕锚点与真实接触对齐。Tool II 为每个本体训练稀疏全身跟踪器，输入躯干、左右手腕位姿和左右脚踝位置，输出全身关节运动；在楼梯等场景下叠加有幅值限制的弹簧阻尼辅助力，避免踩空。

技能库中的每个技能都在机器人自身形态上规划运动学参考：行走、上下楼梯、下蹲、坐、抓取、放置、推拉等。技能检索Tool I的抓取，把稀疏关键点交给Tool II，并携带可执行检查。编码智能体把自然语言任务写成程序，按顺序组合技能，并通过状态交接传递末端构型与物体状态，程序采样场景后运行。

检查失败时返回最差值、出错帧和关节或接触对，智能体据此修改程序。视觉语言评论员查看渲染的rollout并指出异常，编码智能体把每条评论转成新的可复用检查，后续所有程序共享，从而让通过检查的程序无需人工看守即可批量生成。

## 核心创新点
1. 无需任务示范的智能体合成框架：把任务写成可复用技能组合程序，并迁移到G1、H2与SMPL-X。
2. 评论到检查闭环：VLM观看渲染rollout，每条评论都被转成可执行检查并随技能库累积。
3. 机器人原生抓取与可执行检查：在自身手上做物理抓取筛选，逐项约束接触、平衡与关节极限。

## 实验数据
在Unitree G1（Revo2手）与H2上，与经UMR重定向的GRAB、OMOMO动作捕捉数据对比，并在SMPL-X上做对照；统一评价指标包括手-物穿透超过2 mm的帧占比、穿透深度、物体悬浮帧占比、运动抖动与脚底滑动。接触伪影方面，G1在GRAB上Pen2mm为0.5%（UMR 45.5%），穿透深度0.04 cm（0.28 cm），物体悬浮0.0%（10.4%）；在OMOMO上Pen2mm为0.9%（UMR 29.6%），悬浮1.0%（34.9%），抖动从207降至41 m/s³。运动质量方面，GRAB的多样性从0.82升至0.86，但人类相似性由5.0降至4.8。作者称一周内为G1/H2/SMPL-X写出60余个任务程序，G1单独产出70余小时数据。

**表 1**: Table 1: Recent works that produce humanoid-object interaction data. No task demo: requires no human teleoperation, motion capture or reference video per task. Dexterous hands: the fingers follow individual targets and do not only open or close. Skill reuse: composes reusable skills to synthesize ne

| Data | Properties |  |  |  | Capabilities |  |  |  |
|---|---|---|---|---|---|---|---|---|
| Method | Source | Embodiments | No Task Demo | Dexterous Hands | Cross- Embod. | Skill Reuse | Agent- Written | Growing Checks |
| LocoMan [50] | Teleop | G1 | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| HUMANO [9] | Teleop | G1 | ✗ | ✓ | ✗ | ✗ | ✗ | ✗ |
| HumanoidDojo [11] | Teleop | G1 | ✗ | ✓ | ✗ | ✗ | ✗ | ✗ |
| HumanoidMimicGen [23] | One demo | G1 | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| OmniContact [45] | Mocap | G1 | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| InterMimicGen [49] | Mocap | G1, T1, K1, Vega | ✗ | ✓ | ✓ | ✗ | ✗ | ✗ |
| GRAIL [43] | Gen. video | G1 | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| RoboHome [48] | Gen. video | G1, RP1, Luna | ✗ | ✗ | ✓ | ✓ | ✓ | ✗ |
| ReEnact [8] | Video | G1 | ✗ | ✓ | ✗ | ✗ | ✓ | ✗ |
| MOTIO [34] | Video | G1 | ✗ | ✓ | ✗ | ✓ | ✓ | ✗ |
| HuScale [5] | Synthesis | G1 | ✓ | ✓ | ✗ | ✓ | ✓ | ✗ |
| InterHarness (ours) | Synthesis | G1, H2, SMPL-X | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

关键数字:
- G1在GRAB上的Pen2mm帧占比: 0.5%（对比 UMR重定向 45.5%）
- G1在OMOMO上的物体悬浮帧占比: 1.0%（对比 UMR重定向 34.9%）
- G1在OMOMO上的Jerk: 41 m/s³（对比 UMR重定向 207 m/s³）
- GRAB运动多样性: 0.86（对比 Mocap 0.82）

## 论文价值
- **学术贡献**: 提出跨本体、免示范的智能体数据合成框架，将VLM评论沉淀为可执行检查，实现可扩展的灵巧交互数据生成。
- **实用价值**: 降低人形机器人全身灵巧操作的数据采集成本，可直接产出仿真轨迹用于策略训练与场景回放。
- **适合人群**: 人形机器人、灵巧手操作与数据合成方向的研究者和算法工程师。
- **局限性**: 依赖仿真器和按本体单独训练的跟踪器；深蹲、坐姿等由运动学拼接；真实世界迁移与接触力精度尚未验证。

---


来源: 读论文的猫