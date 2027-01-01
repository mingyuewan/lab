# PACK 2027-01-01 openai-math-dec31-cosmic-censorship

## 0. Meta
- Seed URL / post id: https://x.com/danintheory/status/2138766014485864878 (Dan Roberts, 2026-12-31 22:35 UTC)
- Mode: research
- Status: COMPLETE
- Time window: 2026-12-31 22:35 UTC 至 2027-01-01 10:30 CST；前史收到 2026-09 NS 强迫构造、2026-11 Alpöge-Buckmaster 无强迫声称、1991/1997 Hawking 赌约
- What was skipped: 未逐篇打开 45+ 份 PDF；未本地编译 Lean；未找到 Kip Thorne 本人对此次更新的原话；未深入计算复杂度证明与 semiclassical 部分的技术细节

## 1. Question
OpenAI 在 2026-12-31 向 openai/math 仓库投入的四组新结果（无强迫 3D Navier–Stokes 稳定有限时间爆发、真空中弱/强宇宙监督失效、算术张量曲线证明 Grand RH 与 Langlands、牛顿 N 体爆发与停机概率），哪些关键数字与“已证明”说法能被仓库 history.md、README、论文摘要与独立二手源钉死，哪些仅为营销转述，尤其是宇宙监督反例是否真能结算 Preskill–Thorne vs Hawking 1991/1997 赌约。

## 2. Timeline
- 1969：Roger Penrose 提出宇宙监督假设（奇点应被视界隐藏）。
- 1991-09-24：Hawking vs Preskill & Thorne 关于裸奇点的赌约（Hawking 赌经典物质不会产生裸奇点）。源：preskill.caltech.edu/old_naked_bet.html。
- 1997-02-05：Hawking 以“技术性”认输（基于 Choptuik 数值结果），同时下更强赌约。
- 1997-02-06：Hawking & Thorne vs Preskill 黑洞信息悖论赌约。
- 2026-09-08：OpenAI 声称强迫 3D NS 有限时间爆发（约 1 万 agent、88 小时），解决 Clay 陈述 C/D。OpenAI 不认领奖金。
- 2026-09-11：Clay 发声明称认问题“apparently been settled”，但流程“deliberately unhurried”。
- 2026-11-20：Alpöge & Buckmaster 发布无强迫 NS 爆发论文（Claude 辅助）+ Lean，但关键数值证书未公开。
- 2026-12-25：OpenAI 发布 BSD 全公式家族等。
- 2026-12-31 22:35 UTC：Dan Roberts 发帖“We made a singular update to our math repo.” 链接 history.md#december-31-2026。该帖约 4.9k likes / 1.03M views。
- 2026-12-31：GitHub commit / PR #12 合并，添加 family 388–391（约 45 份手稿）。
- 2027-01-01 01:18 UTC：John Preskill 发帖称若正确则结算其与 Thorne 对 Hawking 的宇宙监督赌约。

## 3. Actors
- Dan Roberts（@danintheory，OpenAI Scientist，领导 Frontiers / 前 Foundations of RL）：发帖人。背景为 MIT 理论物理博士（黑洞/量子引力）、IAS 博后、FAIR。激励：展示内部模型科学能力。
- OpenAI：发布方。仓库由 dr-openai 提交。模型未公开。
- John Preskill（@preskill，Caltech）：赌约一方，发帖声称可能结算。
- Kip Thorne：赌约另一方（本次未发声）。
- Roger Penrose：宇宙监督提出者（诺贝尔奖）。
- Levent Alpöge（Anthropic）与 Tristan Buckmaster（NYU）：无强迫 NS 先前声称者。
- Clay Mathematics Institute：奖金机构，目前仍列 NS 为 Active。

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
| C1 | 2026-12-31 OpenAI 向 openai/math 添加 family 388–391，约 45 份手稿 | https://x.com/danintheory/status/2138766014485864878 | https://raw.githubusercontent.com/openai/math/main/history.md 明确列出四组新结果 | high | 仓库撤回或 history.md 修正 |
| C2 | Family 390 Paper I 构造四维时空中开集的光滑真空初始数据，使弱与强宇宙监督均失效；最大柯西发展中无黑洞，从任意高曲率区域的光线在有限 last Bondi time 前到达每一方向无穷远 | Roberts 帖与大量引用 | history.md 与 https://github.com/openai/math/blob/main/preprints/Vacuum-gravitational-collapse-I-Failure-of-weak-and-strong-cosmic-censorship-in-vacuum-December-30-2026/README.md 摘要逐字一致 | med | 独立物理家发现构造缺陷或稳定性估计错误 |
| C3 | Family 388 Paper IV 给出在每个正粘度下、在 ℝ³ 上的稳定有限时间爆发构造（小扰动不破坏），无外部强迫 | 多人引用 | history.md 与 OfficeChai 转述 | med | 与 Alpöge-Buckmaster 构造冲突或审查失败 |
| C4 | Family 389（29 篇）称证明 Grand Riemann Hypothesis 与 GL_n 上的 Generalized Ramanujan Conjecture，并给出全局 Langlands 群与 reciprocity/functoriality | Roberts 帖 | history.md 明确列出，并加 N.B. “某些结果也在其他地方被证明，我们不主张优先权” | low | 张量曲线框架缺陷或与已有 Alpöge RH 证明冲突 |
| C5 | Family 391 Paper I 结算 Simon 猜想：从六体起有限时间逃逸具有正相体积；Paper IV 称六等质量高斯初值下存活到时间 1 的概率等于普遍停机概率 | 引用帖 | history.md | med | 形式化失败或物理解释错误 |
| C6 | 所有手稿由未公开内部模型生成，平均每个结果使用 3 小时 ChatGPT Pro thinking compute，共提出约 4000 个问题 | 无直接 | https://raw.githubusercontent.com/openai/math/main/README.md “How the results were produced” | high | README 修订 |
| C7 | 仓库称约 42% top-line results 有 Lean 形式化；未形式化结果可能有问题 | 无 | README.md | high | 形式化比例更新 |
| C8 | Preskill 2027-01-01 发帖称若正确则结算其与 Thorne 对 Hawking 的宇宙监督赌约 | https://x.com/preskill/status/2138807056434188412 | https://www.preskill.caltech.edu/old_naked_bet.html 与 NYT 1997 报道证实赌约存在 | high | Preskill 后续澄清赌约具体条款 |
| C9 | Clay 至少至 2026-12-23 仍列 NS 为 Active，未颁奖，要求期刊发表 + 2 年 + 社区接受 | 无 | https://www.claymath.org/news/millennium-prize-problems-update-2/ 与 https://mathatlas.app/navier-stokes/the-state-of-the-problem | high | Clay 正式更新状态 |
| C10 | 2026-10 OpenAI 因符号错误撤回 3 篇手稿并修订 14 篇 | 多人提及 | history.md 旧版本与 explainx 记录 | high | 仓库无此记录 |

## 5. X fieldwork
主帖：Dan Roberts 2026-12-31 22:35 UTC 发布“We made a singular update to our math repo.” 链接 history.md#december-31-2026。约 4.9k likes、553 reposts、367 quotes、1.03M views。紧接着发了一张“Happy New Year!”图片。

引用与反方：大量账号（@singularity_bly、@rishabhkio、@App0zai 等）快速解读为“打破爱因斯坦”“裸奇点”“无限多未来”。反方主要来自警惕：未审查、十月有符号错误撤回记录、与已有 Alpöge RH 证明可能重叠。没有强反对线程直接否认构造，多为“需要核查”。

专家邻域：John Preskill 本人发帖（约 383 likes），语气谨慎：“I’m not completely sure, but (if correct)…” 并提到 Kip 说赌约是对下一代物理家的挑战。无 Thorne 或其他广义相对论专家即时反驳。

帖内链接：主链接为 GitHub history.md，已 browse_page。Preskill 帖中论文链接为仓库内 PDF。

## 6. Off-X fieldwork
仓库一手：
- history.md（raw）明确列出 family 388（NS 五篇）、389（算术张量曲线 29 篇）、390（宇宙监督六篇）、391（牛顿五篇），并给出每篇 PDF 路径。
- README.md：“raw research data, rather than polished academic papers”；“Some of the unformalized results could have issues”；“~42% top-line results formalized”；生产方式为未公开内部模型，平均 3 小时 Pro thinking，约 4000 问题。
- Vacuum gravitational collapse I README 摘要：“We construct an open set of smooth vacuum data in four spacetime dimensions for which weak and strong cosmic censorship both fail. No black hole forms in the maximal Cauchy development. Light from arbitrarily large curvature reaches every direction at infinity before a finite last Bondi time in that direction.” 并提到连续统级不等价延拓。

赌约一手：
- https://www.preskill.caltech.edu/old_naked_bet.html 记录 1991-09-24 赌约原文：Hawking 赌经典物质/场不会产生裸奇点；1997-02-05 以技术性认输。
- NYT 1997-02-12 报道确认 Choptuik 数值结果导致 Hawking 认输。

二手：
- OfficeChai （2027-01-01）详细转述四组家族并回溯九月强迫争议与十月撤回。
- explainx.ai 博文对比 claimed vs verified，确认无独立确认。
- Clay 2026-12-23 更新仍持谨慎立场，未颁奖。

## 7. Contradictions
- 强度差异：X 上大量帖子称“打破爱因斯坦”“物理学改写”，但仓库 README 自称“raw research data”且“未形式化结果可能有问题”；Preskill 本人用“if correct”保留空间。
- 优先权与重叠：Family 389 明确声明对某些结果不主张优先权（指向先前 Alpöge 等工作），与部分引用帖的“一次性解决”语气冲突。
- NS 版本差异：OpenAI 9 月强迫版、Alpöge-Buckmaster 11 月无强迫声称（证书未公开）、12-31 稳定无强迫版三者并存，尚未有公开比较。
- 赌约精确性：Preskill 发帖指向宇宙监督，但 1997 认输的是 1991 赌约的技术性版本；新赌约条款与本次构造是否完全匹配尚未澄清。
- 历史可靠性：仓库自身在 2026-10 因单一符号错误撤回 3 篇并修订 14 篇，使得“未审查即可信”的说法弱化。

## 8. Mechanism
OpenAI 内部模型在大规模强化学习 + 长思维链上对开放问题进行批量探索，平均每个结果约 3 小时 Pro compute。输出被聚合为 family 后以“raw research data”形式推送到公开 GitHub 仓库，配以 Lean 形式化比例约 42%。这个机制产生了高密度声称，但同时把审查瓶颈从“生成”移到“人类/社区核验”。对宇宙监督而言，“开集”与“真空”条件使得反例若成立则强度高于传统细调反例；对 NS 而言，稳定无强迫版本若成立则直接对应 Clay 问题的核心形式。

## 9. Open questions
- 宇宙监督系列中哪些定理已有 Lean Comparator 形式化？稳定性估计是否可机器检查？
- Preskill 所指的赌约精确条款（1991 技术性认输后的更强版本）是否与本次开集真空反例匹配？
- Alpöge-Buckmaster 无强迫 NS 证书是否已释放？与 OpenAI 构造的关系？
- 张量曲线框架与先前 RH 证明的重叠程度？
- 是否有独立 GR 专家（非 Preskill）已开始核查 Paper I？

## 10. Do not write yet
- 角度一：“裸奇点”从细调反例到开集真空反例的强度跳跃，与可预测性破坏的具体含义。
- 角度二：NS 从强迫到无强迫到稳定无强迫的迭代，与 Clay 审查周期的错位。
- 角度三：原始数据仓库模式下，“下一代物理家”是模型还是审查模型的人。
