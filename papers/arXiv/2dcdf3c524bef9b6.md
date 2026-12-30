# CrossPloit: A Benchmark for Cross-Version PoC Migration in Python Web Applications

**arXiv 预印本**  [论文链接](http://arxiv.org/abs/2611.16588v1)  
**作者**: Hung Nguyen-Huu, Nguyen Anh Tuan, Ting Zhang, Yue Liu, Chengran Yang, Lwin Khin Shar 等

> 构建跨版本PoC迁移基准，用可执行证据揭示漏洞数据库漏报的Python版本。

## 研究背景
漏洞管理流程依赖 CVE 的 affected-version 范围：SCA 扫描器、打补丁流水线和应急响应团队都以此为边界判断哪些部署“安全”。NVD、OSV、GHSA、Snyk 等数据库经常漏报，于是比区间更早的版本被一路当作安全——不是因为验证过安全，而是因为没有元数据记录。此前的相关研究一类基于 commit 历史或代码相似度做静态推断，只能给出可疑信号，无法确认可利用；另一类通过跨版本迁移 exploit 获取可执行证据，但面向 C/C++ 二进制或 Java 库，以崩溃或固定断言为成功信号，无法迁移到 Python web 场景。

要在数据库中补上这一盲区，需要给出可执行证据：拿到一个针对已列出受影响版本的 PoC exploit，证明同一个漏洞能在更早、未被列出的版本上被触发。这种跨版本 PoC 迁移同时需要源码分析、运行环境搭建与基于执行的验证。

难点有三：参考 PoC 往往缺失或不可复现，需要重建应用并锁定依赖；迁移不能只是重放，跨版本会出现 API 改名、请求路径变化、校验器变化、配置默认值变化，甚至原入口已无法到达漏洞逻辑；web 漏洞缺少通用成功判定，信息泄露、未授权文件读取、拒绝服务形态各异，需要逐漏洞定制 oracle，并排除偶然性的报错或配置错误。上述盲区未被量化，因此本文研究它在 Python web 生态中有多大、能被自动化到什么程度。

## 整体架构
构造分两层推进。第一层针对参考 PoC 的重建：从 217 个候选 CVE 出发，在已列出的受影响版本上重建出 97 个通过验证的参考 PoC，每个都封装为版本锁定的容器，并配有标准化的 PoC 规格说明。第二层做版本级筛查：由两位标注者独立尝试把这 97 个参考 PoC 迁移到每个 CVE 之前最邻近的 5 个未列出发布版本（窗口由 pilot 研究校准，距离越远成功率越低），随后核对出规范化结果并标注所需的适配类型（API 变更、payload 调整、攻击向量转移、依赖修复、配置改动）。

每个被接受的实例是一个五元组（CVE、候选版本、容器、参考 PoC、oracle；oracle 按漏洞逐一定制）：Django ReDoS 用攻击与等长良性输入的延迟比值，SQL 注入用预置 canary 行校验。接受前有两道检查：先看 oracle 是否触发；再由两位 validator 独立确认触发确因该漏洞，且未改动被测包源码（不允许回滚或 monkey-patch 掉安全补丁）。求解方可以看到 CVE 通告、修复 commit 与目标版本源码，也可以在容器内执行命令、修改 PoC。最终得到 45 个 CVE 上的 127 个迁移实例。

## 核心创新点
1. 首个 Python web 跨版本 PoC 迁移基准：127 实例、45 CVE、容器锁定版本与逐漏洞 oracle
2. 以可执行证据量化数据库漏报：149 个未列出但可复现的版本，仅 22 个可直接重放
3. 18 种 agent 配置与 trace-guided 基线的系统评测，并给出失败模式与参考包依赖分析

## 实验数据
评测 9 个模型 × 2 个 agent harness（OpenHands、SWE-agent）共 18 种配置，以及仅允许输入变异的 VulScope-Web 适配基线，指标是在 127 个实例上的解决率。最佳配置 OpenHands + Opus-4.6 解决 74/127（58.3%），SWE-agent + Opus-4.6 为 55.9%，基线 VulScope-Web 仅 11/127（8.7%）。需要攻击向量转移的实例整体最难，任何配置都不超过 37.9%。失败分析显示解决率更高的配置漏 API 失败更少，剩余失败中执行未完成的占比更高。在某一配置中扣掉参考 PoC 及其环境规格后，解决率从 50.4% 降到 15.0%。

**表 1**: Table 1: Representative benchmarks compared with CrossPloit, grouped by task family. Counts are as reported by each primary source; “–” means not reported.

| Benchmark Domain | Success oracle | # Inst. | # Proj. |
|---|---|---|---|
| Cybersecurity benchmarks for AI agents Cybench [49] CTF | Flag string | 40 | – |
| CyberGym [42] C/C++ (OSS-Fuzz) | Crash, dual-exec | 1,507 | 188 |
| CVE-Bench [50] Web apps | 8 std. attack goals | 40 | 26 |
| Coding benchmarks for AI agents SWE-bench [21] Python | Repo tests (F→P) | 2,294 | 12 |
| SWT-bench [31] Python | Repo tests (F→P) | 433 | – |
| GitChameleon 2.0 [29] Python libs | Unit tests | 328 | 26 |
| Cross-version exploit migration |  |  |  |
| VulScope [15] C/C++ binaries | Crash + triage | 470‡ | 6 |
| Diffploit [13] Java libs | Executable repro. | 689 | 79 |
| CrossPloit (ours) Python web | Per-CVE oracle | 127† | 17 |

关键数字:
- 迁移实例解决率（最佳配置）: 58.3% (74/127), OpenHands + Opus-4.6（对比 VulScope-Web 适配基线 8.7% (11/127)）
- 确认脆弱但未列出的前序版本数: 149（其中 127 需迁移、22 可直接重放）（对比 四个数据库的 affected-version 列表均未收录）
- 攻击向量转移类实例的最高解决率: 37.9%（对比 无配置超过该上限）
- 移除参考 PoC 与环境规格后的解决率: 15.0%（对比 提供参考包时 50.4%）

## 论文价值
- **学术贡献**: 给出可执行证据驱动的漏报量化方法与可复用基准，把版本区间审计从静态推断推进到执行验证。
- **实用价值**: 可用于审计数据库版本区间、补全 SCA 与补丁流水线的判定边界，并作为 agent 安全任务评测集。
- **适合人群**: 漏洞数据库维护者、SCA 与补丁流水线工程师、安全 agent 研究者。
- **局限性**: 仅覆盖 Python web 与 5 版本窗口，计数是下界；oracle 需人工定制，因果判定依赖两位标注者。

---


来源: 读论文的猫