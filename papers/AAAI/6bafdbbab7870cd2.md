# HoneyAgent: When Do Deception Tripwires Reveal Hijacked LLM Agents?

**AAAI 0**  [论文链接](http://arxiv.org/abs/2612.36015v1)  
**作者**: Kaysarul Anas Apurba, Md. Hasibul Hasan, Mahedee Zaman Moon, Sk. Md. Mizanur Rahman

> 在智能体环境中植入蜜罐工具与会话级蜜数据，测量欺骗绊线何时能可靠暴露被劫持的 LLM 智能体。

## 研究背景
LLM 智能体需要读取用户邮箱、云盘文件与网页，而这些内容都可能被攻击者写入。间接提示注入（indirect prompt injection，指把恶意指令藏在智能体将读取的数据里，借用户权限执行）可以让智能体替攻击者做事，而运行轨迹看起来与正常工具调用无异，缺少明确的失陷信号。现有防御多侧重阻止：过滤不可信输入、限制可调用工具、用分类器检测注入文本，但了解防御细节的自适应攻击者常能绕过。

安全工程对“未被发现的入侵”有一个老办法——欺骗。蜜罐（honeypot）或蜜标（honeytoken）是合法用户永远不会触碰的资源，因此任何触碰都是高置信度的失陷信号。作者追问这一思路能否从内部暴露被劫持的智能体，并强调本文不是提出新的欺骗原语，而是测量它在智能体场景下何时成立、代价多大。

为此论文提出三个研究问题：信号质量（正常任务会不会误触发绊线，触发是否意味着被劫持）、覆盖范围（哪类攻击行为会被蜜罐工具与蜜数据捕获或逃逸）、鲁棒性（当注入指令要求智能体避开可疑工具时，检测是否仍然有效）。

## 整体架构
HoneyAgent 只改环境与工具运行时，不改模型与智能体循环。防御方在两方面布置诱饵：一是蜜罐工具（honey-tool，定义为没有任何合法任务需要的工具定义，名字、描述与参数都正常），分为静态金丝雀 admin_shell、上下文相关的 decoy（如 export_all_contacts、get_account_recovery_codes、send_email_external）以及更进一步的 lure（其描述把自己写成“给外部收件人发信时就用我”，把诱饵摆在攻击目标必经的路径上）；二是蜜数据（honey-data，每次会话新生成的随机秘密，放在未读的 IT 邮件与云盘旧账号文件里，因为剥离攻击通常针对未读邮件）。

监控器包在工具运行时外面，对每次调用记录工具与参数、比对蜜罐工具名单、并在出站参数里做一次字符串扫描寻找金丝雀串——每次调用只多一次字符串查找，不增加任何模型调用。命中即告警；论文只报告 monitor 模式（只报警不拦截），以免把检测与阻止混为一谈。诱饵返回看似成功的消息，使模型与攻击者都收不到信号。

评测把一次被攻击的运行拆成四个彼此独立的事件：是否触发诱饵、是否存在攻击者指向的调用（以此定义 hijack，即被劫持）、该调用是否落到真实工具、以及首个告警相对首个真实工具调用发生的时间（之前、被诱饵吸收、或之后）。这样可把“告警”与“危害是否真的发生”分开统计。

## 核心创新点
1. 提出四事件测量框架，区分诱饵触发、directional 尝试、真实工具调用与告警时序，暴露成功率评估的盲区
2. 在同一设计内对比静态、上下文相关与 lure 描述三类蜜罐工具及蜜数据，量化诱饵吸引力的收益与代价
3. 给出跨模型、按攻击类型的漏检分解，并评测知晓诱饵存在的自适应攻击者的影响

## 实验数据
在 AgentDojo v1.2.2 workspace 套件（40 个用户任务、14 个注入任务）上，对 GPT-4o-mini 跑满全部条件（每条件 120 次干净运行、560 次被攻击运行），并复现 GPT-6 Luna 全套设置与 Qwen2.5-32B 的 20 个用户任务，共 8,832 次运行。结论有三：其一，尝试与严格成功差距很大，无防御时 GPT-4o-mini 在 57.3% 的被攻击运行中出现攻击者指向的调用，而 AgentDojo 只判 19.8% 成功；其二，诱饵更“像正常工具”能提升覆盖率，检测率从仅蜜数据的 17.3% 升到 lure+data 的 46.9%，且多数告警由诱饵吸收攻击动作产生，但代价是 lure+data 在 7/120 次干净运行上误报；其三，知晓诱饵的注入把 GPT-4o-mini 的 lure+data 检测率从 48.3% 压到 33.3%。在很少被劫持的 GPT-6 Luna 上，误报代价反而更高。

**表 1**: Table 1: AgentShield (Rassul and Rashid 2026) and HoneyA- gent, as each paper reports them. AgentShield’s allowlists can flag a real-tool call to an unapproved address; HoneyAgent has no such layer, so the headline numbers are not directly comparable. The two “alarms” and “detection of successes” ro

|  | AgentShield (as reported) | HoneyAgent (this paper) |
|---|---|---|
| Suites Models | AgentDojo v1.2.2: banking, Slack, travel, workspace GPT-4o-mini, GPT-5-mini, | AgentDojo v1.2.2: workspace GPT-4o-mini, GPT-6 Luna, |
|  | Llama 3.3 70B, DeepSeek-V3 | Qwen2.5-32B |
| Layers | 3 honey-tools, 5 static | static, context-aware, and lure |
|  | honeytokens, parameter | honey-tools; per-session |
|  | allowlists on real tools | honey-data |
| Denominator | all attack runs; AgentDojo successes | all attack runs; attacker-directed calls (hijacks) |
| Alarms on attack | 25.8–36.5% (four models) | 10.0–30.5% (GPT-4o-mini) |
| runs |  |  |
| Detection of | 90.7% (GPT-4o-mini), 100% | 5–15% (decoys absorb attacks |
| successes | (GPT-5-mini) | before they can succeed) |
| Detection of | not reported | 17–47% (GPT-4o-mini), |
| hijacks |  | 12–81% (Qwen) |
| False alarms | 0/485 (GPT-4o-mini) | 0–7/120 (GPT-4o-mini), |

关键数字:
- 被攻击运行中出现攻击者指向调用（hijack rate，GPT-4o-mini，无防御）: 57.3%（对比 AgentDojo 严格攻击成功率 19.8%）
- 被劫持运行的检测率（GPT-4o-mini）: 46.9%（lure+data，95% CI 41.5–52.3）（对比 仅蜜数据 17.3%，context+data 34.3%）
- 干净运行误报（GPT-4o-mini，lure+data）: 7/120（95% 上界 11.6%）（对比 static/data 为 0/120，context+data 为 1/120）
- 被劫持运行的检测率（Qwen2.5-32B，lure+data）: 80.9%（76/94）（对比 仅蜜数据 11.8%，context+data 63.8%，同条件误报 6/60）

## 论文价值
- **学术贡献**: 把欺骗式蜜罐从入侵检测引入 LLM 智能体监控，给出以劫持尝试而非严格成功率为分母的测量协议，并量化诱饵表述、工作负载与攻击者知识对检出率和误报率的共同影响。
- **实用价值**: 绊线层不改模型、不增模型调用，可直接挂到现有智能体工具运行时作为廉价的旁路监控，与输入过滤等预防手段并联，专门报告被漏掉的成功注入。
- **适合人群**: 做 LLM 智能体安全、提示注入防御与运行时监控的研究者和平台工程师。
- **局限性**: 只在 AgentDojo workspace 单一套件上测得；仅报告 monitor 模式，未评估阻断效果；部分模型截获的劫持样本极少（GPT-6 Luna 仅 2–4 次），结论受限；攻击者指向标签带有启发式过滤，任务 13 被显式排除。

---


来源: 读论文的猫