# PACK 2026-12-13 openai-schanuel-abc-erh

## 0. Meta
- Seed URL / post id: https://x.com/danintheory/status/2131803672946630736 (Dan Roberts, OpenAI scientist, 2026-12-12 17:29 UTC；约 4.8k likes / 593 reposts / 1.3M views)
- Mode: research
- Status: COMPLETE
- Time window: 主事件 2026-12-12 约 17:28 UTC commit 至 2026-12-13 约 02:30 UTC；前史含 2026-11-20 Alpöge RH、2026-12-07 Alpöge abc/ERH 预告、2026-10-06 首批 722 稿、2026-11-24 张量几何
- What was skipped: 未在本机编译/复跑 Lean（依赖 Sutherland 公开日志）；未逐页读 12 份 PDF 全文（仅摘要与 Lean 范围文档）；Maria Smith SFT 审计视为低置信边角反方，未深挖其理论一致性；未看种子视频（种子是文字帖）。

## 1. Question
OpenAI 在 2026-12-12 投放的 12 份内部模型手稿里，对 Schanuel 猜想、abc 猜想与扩展黎曼假设（含经典 RH）的“已证明”说法，哪些能被仓库自述、Lean 形式化范围与 MIT Sutherland 独立核验钉死，哪些仍只是未独立审阅的主张，尤其与 Anthropic Alpöge 12-07 声明的重叠如何处理。

## 2. Timeline
- 2026-10-06：OpenAI 首批公开 722 份手稿 / 372 族（lab 已有 2026-10-07 pack）。来源：仓库 history 与 README。
- 2026-11-20：Levent Alpöge（Anthropic）宣布与 Claude 合作得到 RH / GRH 的 Lean 形式化证明（约 17M 行）。来源：Science/AAAS、Sutherland 早期验证页。
- 2026-11-24：OpenAI 投放张量几何与矩阵乘法指数等（family 379）。来源：history.md。
- 2026-12-04：OpenAI 投放 exotic four-spheres（family 381）。来源：history.md 与 @danintheory 帖。
- 2026-12-07 23:21 UTC：Alpöge 发帖宣布与同事用 Claude 得到 abc（数域上）、Vojta、ERH 等结果，并分享 Lean statements。来源：https://x.com/__alpoge__/status/2130080183470411888 。
- 2026-12-12 约 17:28 UTC：openai/math commit 2c4c41b “Add December 12 mathematics manuscripts and Lean formalizations”，新增 12 份手稿（families 382–384），总目录升至 748 稿 / 379 族。来源：history.md、GitHub commit。
- 2026-12-12 17:29 UTC：@danintheory 发种子帖。
- 2026-12-12 当日：Andrew Sutherland（MIT）在 math.mit.edu/~drew/ 发布三族 Lean 验证报告（erh/、abc/、schanuel/）。
- 2026-12-13：Wikipedia Schanuel 条目更新记录 OpenAI 主张与 Lean，但注明数学共同体尚未验证。

## 3. Actors
- Dan Roberts（@danintheory，OpenAI Scientist，lead Frontiers；前 MIT CTP Visiting Scientist，合著《The Principles of Deep Learning Theory》）：种子帖作者，历史多次发仓库更新帖。激励是展示内部模型数学进展、回应社区与竞品节奏。
- OpenAI（仓库维护者 dr-openai 等）：发布方。激励是模型评估饱和后转向开放问题、与 Anthropic 竞速。模型名、prompt、算力细节仍未给（与 10 月一致）。
- Levent Alpöge（@__alpoge__，Anthropic 数学家）：12-07 预告者。激励是公开 Claude 辅助结果。
- Andrew V. Sutherland（MIT Senior Research Scientist，计算数论；LMFDB 管理编辑等）：独立 Lean 核验者。激励是提供可复现的机器检查收据，明确“检查形式陈述 ≠ 审阅论文”。
- 数学共同体：Wikipedia 与新闻强调“尚未被数学共同体验证”。激励是审慎。
- Maria Smith（独立，SFT 理论倡导者）：边角反方，声称结构复用/公理问题。置信低，除非有主流数学家背书。

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
| C1 | 2026-12-12 OpenAI 新增 12 份手稿，声称证明 Schanuel、abc、扩展 RH 等 | @danintheory 种子帖 + 大量转帖 | history.md December 12 节明确列出 12 份；README 更新至 748/379 | high | 仓库撤回或 commit 历史对不上 |
| C2 | 手稿由未公开内部模型产生，部分有 Lean，未形式化结果可能有问题 | 转帖复述 | README 原文：“produced by an unnamed internal OpenAI model”；“Some of the unformalized results could have issues”；“raw research data, rather than polished academic papers” | high | 公司发布模型名与完整 prompt 日志且无矛盾 |
| C3 | Schanuel 猜想有 Lean 形式化（约 1.41M 行 / 5993 模块），导出检查全过，但模块级内核复跑因内存中断 | 部分转帖称已验证 | math.mit.edu/~drew/schanuel/ ：所有 9 个挑战导出检查 pass；内核 replay 停在 1896/5993 与 1177/5993，无拒绝；lean/docs/382.md 确认范围 | high（机器检查层）/ medium（完整内核） | 完整内核复跑失败或发现陈述弱化 |
| C4 | 扩展 RH（含经典 RH、GRH）Lean 全过（1081 模块 / 199k 行），公理仅标准三 | 转帖与新闻 | math.mit.edu/~drew/erh/ “Current state: all pass”；challenge 文件引用 Clay Millennium 陈述；docs/384.md | high | 独立复跑失败或形式陈述与论文主张不符 |
| C5 | abc 猜想 Lean 主体（ClassicalABC、EffectiveABC）全过，一个辅助挑战（MinimalFourTermException）因证明项不匹配被 Comparator 拒 | 较少直接讨论 | math.mit.edu/~drew/abc/ ：3/4 全过；失败原因为辅助 instance 证明项不同（陈述相同，证明无关性）；docs/383.md | high | 主定理复跑失败 |
| C6 | 方法基于 11-24 张量几何发展出的“arithmetic tensor geometry” | 种子帖与 history 自述 | history.md：“builds on the theory of the Euclidean geometry of tensors from our November 24 announcement”；Schanuel 摘要提及 periods 估计 | medium-high | 独立分析显示与张量工作无实质联系 |
| C7 | 与 Alpöge 12-07 声明在 abc/ERH 上重叠，OpenAI 称独立分享自己的方法 | history 备注 + 转帖 | history.md 明确引用 Alpöge 帖并写“We wanted to share our own approach” | high（重叠事实）/ low（真正独立性） | 公开比较显示方法实质相同或 OpenAI 知悉细节 |
| C8 | Wikipedia 记录主张但注明尚未被数学共同体验证 | — | en.wikipedia.org/wiki/Schanuel%27s_conjecture 2026-12-13 更新：“The results have not yet been verified by the mathematical community.” | high | 主流期刊或知名数学家公开接受 |
| C9 | 平均每结果约 3 小时 ChatGPT Pro thinking，评估约 4000 题（与 10 月口径一致） | 转帖 | README “On average, each result used three hours of ChatGPT Pro thinking compute” | medium（公司自述） | 外部日志或账单显示差异大 |
| C10 | 形式化覆盖约 42% top-line results（仓库整体） | 转帖 | README 明确 “~42% top-line results formalized” | high | 清点 formalization.yaml 不符 |

## 5. X fieldwork
种子帖为短帖，链接直指 history.md#december-12-2026。互动以转帖/引用为主。高赞回复包括 Tim Sweeney 希望证明/反驳 Schanuel 以评估可计算实数。

作者史：@danintheory 多次发仓库更新（10 月、12-04 exotic、本次 transcendent）。Bio 与 danintheory.com 确认 OpenAI Frontiers lead、MIT CTP 背景、合著深度学习理论书。

引用与反方：
- 传播层：大量中文/英文转帖强调“尚未验证”“生研究数据”。
- 竞品对比：多帖指出与 Alpöge 12-07 的时间邻近。
- 边角反方：Maria Smith 相关帖声称结构复用 Nov-24 Family 379、经典公理使用、零引用等。未见主流数学家当夜长帖深度反驳。
- 专家邻域：Sutherland 以网站日志而非 X 长帖为主；Alpöge 12-07 帖本身是关键前史。

帖内链接：仓库 history。

## 6. Off-X fieldwork
已打开并引用原句：

- history.md（https://github.com/openai/math/blob/main/history.md）：明确列出 Transcendence (family 382，含 Schanuel、p-adic Schanuel、Mumford-Tate、Leopoldt 等)、Diophantine (383，abc、Vojta、Zilber-Pink)、Extended RH (384)。备注：“N.B. on December 7, 2026, Levent Alpöge announced...”
- README.md：未命名内部模型、raw research data、unformalized 可能有问题、~42% formalized、平均 3 小时、约 4000 题。
- lean/docs/382.md：Lean 证明复杂 Schanuel、p-adic 版本、e 与 π 代数无关、四指数猜想等；明确不覆盖一般张量界、Mumford-Tate、实指数域可判定性等。
- math.mit.edu/~drew/schanuel/ 、erh/ 、abc/ ：详细检查日志、公理审计（仅 propext, Classical.choice, Quot.sound）、沙箱构建、导出比较。均声明“The statements checked are those in OpenAI’s challenge files; whether they say what the papers claim is a separate question, not settled by these checks.”
- Wikipedia Schanuel：主张记录 + “not yet been verified by the mathematical community.”
- Schanuel 论文摘要（web 搜索摘录）：“We prove Schanuel’s conjecture.” 并给出具体独立集。

数字两源：行数/模块数同时出现在 Sutherland 页与 MLQ.ai 报道（后者引用前者）；commit 时间与目录数出现在 GitHub 与多篇新闻。

## 7. Contradictions
- 机器检查 vs 人类理解：Sutherland 明确形式陈述检查通过 ≠ 论文主张被接受。Wikipedia 与 OpenAI 自身“raw data / could have issues”与部分 X 转帖“AI 解决了”形成张力。
- 完整内核 vs 导出检查：Schanuel 家族因内存只完成部分模块内核 replay（无拒绝），而导出检查全过。完整性存疑。
- 独立性 vs 时间邻近：OpenAI 在 Alpöge 12-07 声明 5 天后发布重叠主题结果，并主动备注。方法是否独立未公开比较。
- 形式化范围 vs 论文主张：docs/382.md 明确 Lean 不覆盖 Mumford-Tate、一般张量界、可判定性等论文中的部分主张。
- 历史撤回：10 月已有符号错误导致 3 稿撤回、14 稿修订，提示大规模投放存在质量风险。
- Maria Smith 等边角审计声称结构复用与公理问题，与“新突破”叙事冲突（置信低，待主流确认）。

## 8. Mechanism
系统是封闭模型评估饱和后转向开放数学问题的批量投放，配合 Lean 形式化作为机器收据。竞品（Anthropic/Alpöge）公开节奏加速了 OpenAI 的响应。独立核验者（Sutherland）提供快速机器层检查，但数学共同体审阅、陈述匹配与人类理解仍是瓶颈。仓库设计为“raw data”而非期刊论文，降低了即时背书压力，同时保留模型不公开。

## 9. Open questions
- 完整 Schanuel 内核 replay 是否能在更大内存下完成且全过？
- 形式陈述是否与论文主张完全匹配（尤其 ERH 与 Clay 表述、abc 显式常数）？
- 与 Alpöge 方法的实质异同（需公开比较或提示工程细节）？
- 主流数论专家（非 Sutherland）何时给出论文层面审阅？
- 模型名、prompt 与算力日志是否会公开？

## 10. Do not write yet
1. 机器收据（Sutherland 日志）与数学接受（共同体审阅）之间的鸿沟。
2. OpenAI 与 Anthropic 在同一批数论难题上的竞速时间线与方法声明。
3. Lean 覆盖范围（docs/*.md）如何系统性地弱于论文主张，以及这对“已证明”叙事的含义。
