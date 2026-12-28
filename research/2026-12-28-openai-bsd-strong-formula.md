# PACK 2026-12-28 openai-bsd-strong-formula

## 0. Meta
- Seed URL / post id: https://x.com/danintheory/status/2137083755848438014 (Dan Roberts, “We made a (belated) merry update to our math repo.” + link to history.md#december-25-2026)
- Mode: research
- Status: COMPLETE
- Time window: 2026-12-19 (rank claim) → 2026-12-28 10:30 CST (ongoing independent Lean checks)
- What was skipped: 完整 8 篇手稿逐页数学审读（超出单包时间；仅打开 history.md / README / Rubinstein 状态页 / SciAm 相关页）；未做 Lean 本地复跑（依赖 Waterloo 公开日志）。

## 1. Question
OpenAI 在 2026-12-25 手稿（12-27 公开）中宣称对任意数域上阿贝尔簇证明了完整 BSD 公式（首项系数 + 秩），较 12-19 仅秩部分的声明强出多少，独立 Lean 核验与数学社区接受度目前到了哪一层。

## 2. Timeline
- 2026-12-19：OpenAI 在 openai/math history.md 添加 family 386，四篇手稿宣称椭圆曲线/Q 的秩猜想（L 函数在 s=1 零点阶 = Mordell-Weil 秩），并明确“秩结果在一般情形下首项系数仍未确定”。Dan Roberts 帖 https://x.com/danintheory/status/2134458685774876774。来源：history.md（已打开）、SciAm 2026-12-20。
- 2026-12-20 前后：Andrew Sutherland (MIT) 独立确认 family 386 的 Lean 证明通过（SciAm 报道近 1 a.m. EST Sunday 完成）。
- 2026-12-25：手稿日期。8 篇新手稿（family 387）完成。
- 2026-12-27 07:10 UTC：Dan Roberts 发帖宣布 “belated merry update”，链接 history.md#december-25-2026。同日 PR #11 合并（commit 0364b3e0 / 5fb5af0）。来源：X 帖、GitHub history.md。
- 2026-12-27：Greg Brockman 转发并称 “proof of the full Birch and Swinnerton-Dyer conjecture”。
- 2026-12-27–28：Michael Rubinstein (Waterloo) 启动独立 Lean 检查，公开状态页报告 18,108 模块 0 错误编译，post-build 核验进行中（截至 2026-12-28 ~02:30 UTC 约 80%）。来源：https://www.math.uwaterloo.ca/~mrubinst/openai_bsd/ 与 mrubinst.github.io/openai-bsd-lean-check/（均已打开）。
- 持续：Clay Mathematics Institute 仍列 BSD 为未解决（多篇报道一致）。

## 3. Actors
- Dan Roberts (@danintheory)：OpenAI Scientist。发帖宣布更新。激励：展示内部模型能力、延续 math repo 节奏。任期/股权未核。
- OpenAI (dr-openai 等)：仓库维护者。激励：模型评估公开、响应社区对“原始研究数据”定位的预期。
- Michael Rubinstein (UWaterloo)：独立核验者。公开运行 Lean 编译 + kernel replay + Comparator。激励：学术核实。
- Andrew Sutherland (MIT)：先前对 12-19 秩版本做了独立 Lean 确认。
- Clay Mathematics Institute：奖金发放方。当前仍标问题开放。
- 数学社区（X 上多位从业者）：反应从“casual GitHub update 太随意”到“RSI 迹象”不等。

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
|----|-------|----------|--------------|------------|----------------|
| C1 | 2026-12-27 OpenAI 合并 family 387，宣称对任意数域上阿贝尔簇证明完整 BSD（首项系数精确等于预测值，零点阶 = 秩） | Dan Roberts 帖 + Brockman 转发 | history.md 原文：“For every abelian variety over a number field, we prove that the leading coefficient of its L-function at 1 is exactly the value predicted by Birch and Swinnerton-Dyer. The order of vanishing equals the Mordell–Weil rank.”；Neural Brew / i10x 等二次报道 | high | history.md 被撤回或修改该段 |
| C2 | 本次含 8 篇手稿，合计约 2478 页 | 多篇 X 与报道引用 | history.md 列出 8 个 PDF 链接；i10x.ai 统计 2478 页 | high | 仓库文件计数与页数不符 |
| C3 | 12-19 版本仅证秩部分，明确留首项系数未定 | 先前帖 | history.md 12-19 条目原文：“The rank result over ℚ leaves the leading coefficient undetermined in general.”；SciAm 复述 | high | 无 |
| C4 | 伴随 Lean 4 形式化，约 18,108 模块 / 3.5M+ 行 | Rubinstein 状态页引用 | Rubinstein 页面：“18,108 files, 3,580,522 lines”；仓库 lean/ 目录 | high（编译通过） | 后续 kernel 检查发现 sorry 或自定义公理 |
| C5 | Rubinstein 独立检查：全部模块编译 0 错误，post-build 进行中（~80%） | X 转述 | https://mrubinst.github.io/openai-bsd-lean-check/ 实时状态（2026-12-28） | high（当前进度） | 最终报告失败或发现公理违规 |
| C6 | 手稿自称“raw research data, rather than polished academic papers” | 间接 | README.md 原文（已打开） | high | 无 |
| C7 | 使用新发展的 “synthetic arithmetic cohomology” 理论支撑 | 部分 X 讨论 | history.md 列出 4 篇 Synthetic arithmetic cohomology I–IV 手稿 | med | 社区审读发现基础构造有隙 |
| C8 | Clay 仍未承认解决（奖金需正式发表 + 2 年 + 普遍接受） | 多篇报道 | SciAm / 其他报道一致陈述；Clay 官网惯例（未直接打开最新页，但一致） | med | Clay 更新状态 |
| C9 | 模型为未公开内部模型，平均每结果约 3 小时 Pro 思考 | 间接 | README.md：“On average, each result used three hours of ChatGPT Pro thinking compute” | med | 无具体此次日志 |
| C10 | 12-19 Lean 已被 Sutherland 确认通过 | 先前讨论 | SciAm 2026-12-20 报道；后续独立报告 | high（秩版本） | 无 |

## 5. X fieldwork
- 主帖：https://x.com/danintheory/status/2137083755848438014 （3377 likes, 800k+ views 量级）。语气极简，延续 “millennial / marginal / transcendent update” 系列。
- 作者史：Roberts 多次以同样轻描淡写方式更新 math repo（12-05 exotic, 12-12 transcendent, 12-15 marginal, 12-20 millennial）。
- 引用与反方：高赞回复包括 “how did we get to a point where this is just casually a github update”（多次出现）；Beff “carpet bomb nuking all the biggest results in math… Seems disrespectful, at least make a cool blog post”。正面则有 “RSI-like” 与 “change in how knowledge is produced”。
- 专家邻域：数学从业者关注 Lean 核验进度与 “synthetic arithmetic cohomology” 是否可独立理解；未见已完成的深度同行审读帖。
- 帖内链接：直接指向 history.md，已打开并核对。

## 6. Off-X fieldwork
- openai/math README.md（已打开）：明确 “raw research data”，~42% 顶级结果已形式化，平均 3 小时 Pro 思考。
- history.md（已打开全文关键段）：精确引用 12-25 与 12-19 条目，确认范围差异。
- Michael Rubinstein 页面（已打开）：独立检查范围（11 Comparator challenges）、当前状态（编译完成，post-build 80.2%，仅依赖 Mathlib + Lean 三标准公理）。
- SciAm 2026-12-20（已打开）：对秩版本的报道与 Sutherland 确认细节，用于对比。
- 二次来源（Neural Brew, i10x, CellCog 等）：页数统计、时间线交叉验证，与一手仓库一致。
- 未打开：8 篇 PDF 全文（体积过大）；Clay 最新状态页（报道一致仍开放）。

## 7. Contradictions
- 范围张力：12-19 明确“首项系数一般未确定”，6 天后宣称完整公式。这是能力跃迁还是先前遗漏？仓库本身记录了这一步，但无内部过程披露。
- 验证层：Lean 编译通过 ≠ 数学对象定义与论文陈述完全匹配。Rubinstein 自己注明 “Reading the definitions… is a separate human task”。
- 接受度：OpenAI 自称原始数据、defer to community；媒体与部分 X 已用“solved / proof”表述；Clay 仍开放。
- 速度 vs 审慎：casual GitHub 更新风格与“地毯式轰炸最大数学结果”的外部感受形成反差。

## 8. Mechanism
OpenAI 内部未公开模型在 math repo 持续评估开放问题上饱和后，系统性地产出手稿 + 部分 Lean 形式化。BSD 从 12-19 秩部分到 12-25 完整公式，显示模型在合成算术上同调等新工具上的迭代能力。公开方式保持“原始数据”定位，把信用与最终判定交给社区；独立核验者（Rubinstein 等）迅速介入形式化层，但散文手稿的数学审读仍在早期。这是模型能力展示、社区验证负担转移、以及数学知识生产节奏变化的交集。

## 9. Open questions
- Rubinstein 最终 kernel / Comparator 全套结果何时发布？是否发现任何公理或 sorry 问题？
- 数学社区对 “synthetic arithmetic cohomology” 基础构造的初步审读结论？
- Clay 是否会就此次声明发表任何评论？
- 8 篇手稿中哪些部分真正被 Lean 覆盖，哪些仍仅散文？

## 10. Do not write yet
- 角度 A：从“秩”到“完整公式”的 6 天跳跃，更多揭示模型迭代速度还是仓库策略。
- 角度 B：Lean 通过后，真正瓶颈已从“形式正确”转向“陈述忠实度 + 人类可理解性”。
- 角度 C：casual 更新风格与外部“已解决千禧年问题”叙事之间的落差，如何影响数学社区对 AI 产出的信任校准。
