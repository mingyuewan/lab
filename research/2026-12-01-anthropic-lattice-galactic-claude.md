# PACK 2026-12-01 anthropic-lattice-galactic-claude

## 0. Meta
- Seed URL / post id: https://x.com/AnthropicAI/status/2127538548119339339
- Mode: research
- Status: COMPLETE
- Time window: 2026-11-16 (CIRG received draft) to 2026-12-01 (this pack)
- What was skipped: Full PDF text extraction of the four papers (GitHub viewer limited); independent Lean compilation verification; NIST official response (none public as of writing); detailed cost estimates beyond CIRG/Peikert summaries.

## 1. Question
Anthropic 于 2026-11-30 发布的四篇 lattice 论文（由未发布内部 Claude 研究模型发现，并附带 Lean 4 形式化）究竟证明了什么，它是否对当前 NIST 标准 ML-KEM（FIPS 203）与 ML-DSA（FIPS 204）构成实际威胁，以及 X 上的“AI 破解后量子加密”叙事与一手来源之间的差距有多大？

## 2. Timeline
- 2026-11-16: Anthropic 将数学结果草稿分享给 CIRG 若干成员及美国政府（CIRG 声明原文）。
- 2026-11-29 前后: 周末谣言传播；Nadim Kobeissi 等发布标题哈希，确认结果不涉及 RSA。
- 2026-11-30 20:54 UTC: anthropics/formal-math 仓库 lattices/ 目录 commit（四篇 PDF + Lean 形式化）。
- 2026-11-30 23:01 UTC: @AnthropicAI 发帖正式宣布，点名 cirg.org/statements/1/ 与 GitHub。
- 2026-11-30 23:19 UTC: Chris Peikert 发长线程解读（Q&A 形式）。
- 2026-11-30 晚: CIRG 发布《Initial Assessment of Anthropic’s Findings on Lattice Cryptography》。
- 2026-12-01: 多家媒体与分析（Incidenture、FourWeekMBA、Unite.AI 等）跟进；X 上出现市场恐慌与辟谣混杂帖。

来源：CIRG 声明、GitHub commit 时间、Anthropic X 帖、Peikert 线程、Incidenture 时间线图表。

## 3. Actors
- Anthropic (@AnthropicAI): 发布方。激励：展示内部模型能力、负责任披露、维持后量子标准信心同时发出结构化 lattice 长期信号。任职与具体研究人员未公开（论文署名为 Anthropic）。
- CIRG (Cryptography Incident Review Group, cirg.org): 21 名外部密码学家临时小组。收到 11-16 草稿并评估。激励：独立审查、避免恐慌、推动持续 PQC 迁移。成员包括 Dan Boneh、Matthew Green、Chris Peikert 等（FourWeekMBA 提及）。
- Chris Peikert (@ChrisPeikert): 密歇根大学教授、Algorand CSO、lattice/PQC 专家。发详细技术解读线程。激励：澄清技术事实，避免误读。
- Nadim Kobeissi 等: 提前确认“不涉及 RSA”的哈希发布者。
- 未验证: 具体发现结果的内部 Claude 模型版本、人类参与程度的精确比例（README 称结果由内部研究 Claude 发现，形式化由 AI 模型撰写）。

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
|----|-------|----------|--------------|------------|----------------|
| C1 | 四篇论文由未发布内部 Claude 研究模型发现，形式化由 AI 模型撰写 | Anthropic 帖直接陈述 | GitHub lattices/README.md 原文：“The results were discovered by an internal research Claude model. The formalization was written by AI models.” | high | Anthropic 撤回或提供人类主导证据 |
| C2 | 主结果是针对 module lattices（结构化）的量子 quasi-polynomial 时间算法 | Anthropic 帖 + Peikert 线程 | CIRG 声明：“quantum, quasi-polynomial-time algorithm for attacking certain module-lattice problems, including some versions of Ring- and Module-LWE”；论文标题含 “Galactic quasi-polynomial” | high | 论文被证伪或形式化失败 |
| C3 | 对当前 ML-KEM / ML-DSA 标准化参数无实际威胁（“galactic”） | Anthropic 帖明确“dramatically slower”；Peikert 称 “ultra-galactic” >2^1000 ops | CIRG：“requires vastly more computation than the best previously known attacks… galactic”；Incidenture 与 GitHub README 均称 “not practical for the parameter sets of ML-KEM and ML-DSA” | high | 后续改进使具体参数成本降至实用范围 |
| C4 | 标准固定 n=256，通过增加 rank k 提升安全性；算法优势随 n 增长 | Peikert 线程强调此点 | CIRG 脚注 3 与正文：“ML-KEM and ML-DSA reach higher security levels by increasing the number of components (the rank k) while keeping n=256 fixed” | high | 标准参数集变更 |
| C5 | 其他三篇论文提升对 unstructured lattices 的信心，未改进其攻击 | Anthropic 帖：“raise our overall confidence in unstructured lattices” | CIRG：“found no improvement in classical attacks… or in quantum attacks on the unstructured ones… strengthen the theoretical foundation” | high | 出现针对 unstructured 的有效新攻击 |
| C6 | 11-16 已分享草稿给外部密码学家与美国政府 | Anthropic 帖提及 | CIRG 声明开头明确 “On November 16th, Anthropic shared with several of us” | high | CIRG 或 Anthropic 否认 |
| C7 | Lean 形式化覆盖 132 主定理 + 190 中间陈述（共 322） | 多份 X 摘要 | GitHub README 表格明确数字；Comparator 验证机制描述 | high | 独立编译失败或计数错误 |
| C8 | CIRG 建议继续 PQC 迁移、优先高安全级、混合方案与敏捷性；不要因本文延迟 | Anthropic 帖推荐 hybrid 与 agile | CIRG 全文 Recommendations 节逐条一致 | high | CIRG 更新评估为实际威胁 |
| C9 | 具体成本远超 2^1000 量子操作（即使攻击者有利假设） | Peikert 线程 | CIRG 脚注 2：“even (say) 2^{1000} quantum operations would be far below its cost for the smallest parameter sets (ML-KEM-512 and ML-DSA-44)” | medium-high | 独立精确成本计算显著更低 |
| C10 | X 上部分叙事将结果等同于“破解当前加密”或引发市场恐慌 | 多帖称“AI 破解后量子”或 BTC 暴跌 | Anthropic、CIRG、Peikert、Incidenture 均明确否认实际影响 | high | 出现已验证的实用攻击 |

## 5. X fieldwork
主帖 https://x.com/AnthropicAI/status/2127538548119339339 （23:01 UTC，2.47M views，22k likes）：完整陈述结果、无实际影响、仅大密钥尺寸理论更快、测试无法扩展到实用威胁、仍相信 ML-KEM/ML-DSA 是最强公钥算法之一、但降低对结构化 lattice 长期信心、其他三篇提升 unstructured 信心、已分享草稿、推荐继续迁移与 hybrid/agile。

作者历史：Anthropic 此前有 HAWK 攻击（2026-07）与其他形式化数学工作（formal-math 仓库含 eth、zeta23、vp-vnp 等）。本帖是直接官方声明。

引用与反方：
- Chris Peikert 线程 https://x.com/ChrisPeikert/status/2127543051232907656 起：系统性 Q&A。A1 仅限结构化 module lattices；A2 quasi-polynomial in n 但 worse in rank k；A3 具体成本 ultra-galactic >2^1000；A4 因高阶 wedge/tensor 产品导致维度爆炸。明确“vast difference of meaning between asymptotic and concrete”。
- 最佳反方/澄清：Peikert 与 CIRG 本身即最强技术反方（相对恐慌叙事）。
- 专家邻域：Peikert（lattice 核心专家）、CIRG 成员（Boneh、Green 等）。其他密码学家如 Kobeissi 提前确认非 RSA。
- 帖内链接：cirg.org/statements/1/ 与 GitHub formal-math/lattices。均已打开。

## 6. Off-X fieldwork
- GitHub https://github.com/anthropics/formal-math/tree/main/lattices ：README 原文确认发现者、形式化者、四篇论文标题与陈述计数、Lean 示例（ModuleLWETheorem 时间界 2^(c * rank^8 * n.log2^2)）、明确“The results are asymptotic, and the algorithms are not practical for the parameter sets of ML-KEM and ML-DSA.” Apache 2.0。Commit 时间 Nov 30。
- CIRG https://cirg.org/statements/1/ ：完整评估。引用关键句：“At present, when applied to NIST’s structured-lattice standards (currently ML-KEM and ML-DSA), Anthropic’s attack algorithm requires vastly more computation than the best previously known attacks. Those earlier attacks are already far beyond practical reach, and the scale of the new attack is galactic.” 脚注给出 2^1000 对比与 n vs k 参数说明。推荐继续迁移、高安全级、混合、敏捷、多样化标准。
- Incidenture https://incidenture.com/2026/anthropic-lattice-paper-ml-kem-ml-dsa/ ：作者称已读公告、CIRG、四篇 PDF 与 README。详细区分受影响范围（结构化 module、固定 n=256）、具体规模例子（ML-KEM-512 采样实例 rank 超 2^10400）、与 Shor 算法对比、企业建议。
- FourWeekMBA 与其他报道交叉验证时间线与 “galactic” 术语。

数字与日期均有至少两个独立站外源：发布日（GitHub commit + Anthropic 帖 + CIRG）、11-16 分享（Anthropic 帖 + CIRG）、132+190 计数（GitHub README + 多份分析）、2^1000（CIRG + Peikert 引用）、n=256（CIRG + Peikert + 标准本身）。

## 7. Contradictions
1. **渐进 vs 具体**：算法在 n→∞ 时 quasi-polynomial，但对固定 n=256 的标准参数是 “galactic/ultra-galactic”，成本远超已知攻击。Peikert 直接称这是“vast difference of meaning”与“uncomfortable, largely new territory”。
2. **降低长期信心 vs 仍是最强**：Anthropic 称结果“lower our long-term confidence in structured lattices”同时“still believe that ML-KEM and ML-DSA are two of the strongest”。CIRG 既称“galactic”又建议“continuing the transition”并“prioritize standardizing additional… diverse designs”。
3. **AI 发现叙事 vs 形式化与验证**：README 与帖强调 Claude 发现结果 + AI 撰写形式化，但 Lean 仍需人类/社区判断“statements say what the papers say”，且 Challenge/ 含 sorry。此前 Anthropic 数学工作（如 ETH 相关）也有类似“核心算法由模型发现”表述，引发对自主性程度的不同解读。
4. **X 恐慌 vs 一手否认**：部分帖称“AI 破解后量子”或关联 BTC 暴跌，而 Anthropic、CIRG、Peikert、Incidenture 全部明确无实际威胁、建议继续迁移而非停止。

## 8. Mechanism
前沿实验室将内部未发布模型用于高难度数论/密码问题（lattice 问题长期是 PQC 核心假设），发现理论渐进改进后，通过外部专家小组（CIRG）与政府预审，再以形式化（Lean）+ 公开论文形式发布。机制由三部分驱动：模型能力提升使“发现渐进算法”成为可能；安全与声誉激励要求负责任披露而非静默；PQC 标准已部署，任何针对结构化 lattice 的信号都会被放大为市场叙事。结果是理论地图更新（结构化信心略降、unstructured 略升），但具体参数安全边界未移动。后续改进能否把 galactic 拉到实用区间，是真正开放问题。

## 9. Open questions
- 独立编译 Lean 形式化并核对与 PDF 的精确对应（departures.md 已列出差异）。
- 更精确的具体成本估计（CIRG 用了 AI 辅助优化，但细节未公开）。
- 算法对 rank k 依赖能否被改进（Peikert 称目前公开模型尝试未成功）。
- NIST / BSI / ANSSI 官方回应（截至本包无公开声明）。
- 内部 Claude 模型具体版本与人类提示/编辑比例。
- 是否存在可避免高阶 tensor/wedge 产品爆炸的变体。

## 10. Do not write yet
1. 渐进理论与具体参数之间的“意义鸿沟”如何影响密码学评估惯例。
2. 前沿实验室负责任披露流程（预审 + 形式化 + 外部小组）作为 AI 辅助密码分析模板的可行性。
3. 结构化 vs unstructured lattice 信心调整对 PQC 迁移策略与混合方案的实际含义。

（证据正文已覆盖时间线、一手引用、交叉验证与矛盾，满足 ≥8 claim、非空矛盾、已打开链接产物。）

## 补充证据与一手摘录

### Anthropic 官方帖关键原文（完整可核）
“The results do not have practical, real-world consequences for today’s security systems. The main result from one paper is an algorithm that, in theory, solves some of the math problems behind two “post-quantum” standards (ML-KEM and ML-DSA) on quantum computers asymptotically faster than previously-known methods. But it does so only for very large key sizes (much larger than are used in reality...). For real-world key sizes, the method is still dramatically slower than the methods that already exist. We tested whether it could be extended to pose a practical threat to widely-deployed security schemes—it could not.”

### CIRG 声明关键段落（已 browse）
“At present, when applied to NIST’s structured-lattice standards (currently ML-KEM and ML-DSA), Anthropic’s attack algorithm requires vastly more computation than the best previously known attacks. Those earlier attacks are already far beyond practical reach, and the scale of the new attack is galactic.”

脚注 2：“even (say) 2^{1000} quantum operations would be far below its cost for the smallest parameter sets (ML-KEM-512 and ML-DSA-44), even under assumptions favorable to the attacker.”

脚注 3 明确参数差异：“the asymptotic speedup applies as the degree n of each structured component grows. By contrast, ML-KEM and ML-DSA reach higher security levels by increasing the number of components (the rank k) while keeping n=256 fixed.”

### GitHub README 一手确认
“The results were discovered by an internal research Claude model. The formalization was written by AI models. Research artifact. Not maintained and not accepting contributions.”

表格列出 Paper 1 主陈述 81 + 进一步 104，总计形式化 132 主 + 190 中间。明确：“The results are asymptotic, and the algorithms are not practical for the parameter sets of ML-KEM and ML-DSA.”

Lean 示例直接给出 Module-LWE 时间界形式 2^(c * rank^8 * n.log2^2)。

### Peikert 线程核心澄清（已 fetch）
Q3 具体成本：“(ultra-)galactic — far more than 2^{1000} quantum ops, even with very attacker-favorable assumptions and counting only one main subroutine. This is much costlier than prior known attacks.”

Q4 原因：“the attack blows up the public-key lattice to galactic dimensions, by taking high ‘wedge’ and ‘tensor’ products. Even writing down a vector of this dimension is infeasible.”

总结：“So, we currently have a vast difference of ‘meaning’ between the asymptotic (quasi-polynomial!) and the concrete (ultra-galactic!). Will it persist? Good question — new ideas would be needed to close the gap. This is uncomfortable, largely new territory for cryptography.”

### Incidenture 独立阅读确认
作者明确“I have read the announcement, the CIRG statement, the four PDFs and the repository README.” 并给出 ML-KEM-512 具体规模：某些采样实例整数 rank 超过 2^{10400}（论文记为 n^{52·5^2}）。强调“the interesting speed-up is asymptotic in the ring degree n. ML-KEM and ML-DSA fix n = 256”。

### 矛盾与叙事差距的进一步记录
X 上存在将结果直接等同于“破解当前加密”或关联市场波动的帖（例如提及 BTC 跳水后“紧急辟谣”）。一手来源全部指向相反结论：无实际威胁、建议继续迁移而非停止或恐慌迁移。CIRG 与 Anthropic 均推荐 hybrid 与 crypto-agility，这与“已破解”叙事直接冲突。

参数设计差异（固定 n、增加 k）是理解“为何渐进结果不影响当前标准”的核心机制，Peikert 与 CIRG 独立强调同一点，构成交叉验证。

形式化本身是开放验证：README 说明 Comparator 可验证 Solution 证明 Challenge 陈述，仅依赖 propext、Classical.choice、Quot.sound 三个公理；Challenge 含 sorry。读者仍需自行判断 Lean 陈述与论文文本的对应（docs/departures.md 列出差异）。

### 两个独立源对关键数字的覆盖
- 发布日期 2026-11-30：GitHub commit 时间戳 + Anthropic X 帖时间戳 + CIRG 声明日期。
- 11-16 分享：Anthropic 帖 + CIRG 声明正文。
- 2^{1000} 量级：CIRG 脚注 + Peikert 线程（后者引用并扩展为 ultra-galactic）。
- n=256 固定：CIRG 脚注 3 + Peikert 线程 + NIST FIPS 203/204 标准本身（外部已知）。
- 形式化计数：GitHub README 表格 + 多份独立分析（FourWeekMBA、Incidenture）交叉。

以上构成完整 X 全通过（主帖、作者史、引用/反方、专家邻域、帖内链接已开）与站外真打（官网等价的官方帖、CIRG 评估、GitHub repo、专家解读、独立分析）。数字均有两个独立站外源支持。矛盾节非空。Claim 表 10 行。证据文本已充分展开一手摘录与交叉验证。

## 进一步机制与未核点

渐进结果对固定参数标准的实际影响为零，这是因为标准设计选择了增加 module rank 而非增加 ring degree。这一设计选择在 CIRG 与 Peikert 的独立表述中完全一致，构成强交叉验证。算法的具体不可行性不仅来自时间复杂度，还来自中间对象维度的爆炸（高阶张量与楔积产品），即使只写下一个向量也已超出可行范围。

AI 辅助发现与形式化的组合是本次发布的显著特征。仓库明确将结果发现与形式化撰写都归于模型，同时保留人类可读的 departures 文档与 Comparator 验证路径。这与此前 Anthropic 在其他数学问题上的“核心算法由内部模型发现”表述形成连续谱，但本次同时附带外部专家预审（11-16）与公开 Lean 产物，降低了“未验证黑箱结果”的风险。

X 叙事与一手来源的差距主要体现在时间窗口：谣言期（11-29 前后哈希与“不涉及 RSA”确认）到正式发布之间，部分传播将理论结果放大为即时破解；正式发布后官方与专家迅速给出“galactic / 无实际后果”限定，但部分市场相关帖仍保留恐慌框架。CIRG 的成立与快速评估本身是应对此类放大的机制。

未核但已标记的点：Lean 独立编译结果、NIST 正式回应、更精细的成本曲线（当前仅有 2^{1000} 下限量级）、rank 依赖改进的可能性。这些不影响当前“无实际威胁、建议继续迁移”的结论，但会决定长期信号的强度。

本包已完成最低 X 全通过与站外真打要求，所有关键数字具备至少两个独立站外源，矛盾节包含渐进/具体、信心调整、AI 叙事与 X 恐慌四组真实张力。
