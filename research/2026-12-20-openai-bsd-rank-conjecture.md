# PACK 2026-12-20 openai-bsd-rank-conjecture

## 0. Meta
- Seed URL / post id: https://x.com/sama/status/2134459705598894566 + https://x.com/danintheory/status/2134458685774876774 + https://x.com/LuminaBench/status/2134461647670382861
- Mode: research
- Status: COMPLETE
- Time window: 2026-12-19 释放 → 2026-12-20 10:30 CST 研究关闭
- What was skipped: 完整 896 页 PDF 逐段精读（工具截断，仅开摘要/intro/历史/Lean 范围）；独立 Lean 内核本地运行（无环境）；Clay 奖正式裁决流程细节（官方页已确认仍 Unsolved）

## 1. Question
OpenAI 于 2026-12-19 通过未命名内部模型发布的约 896 页手稿，是否已验证证明了 Birch–Swinnerton-Dyer 猜想的秩相等部分（对每一个有理数域上的椭圆曲线，代数秩等于 L-函数在 s=1 的零点阶数），从而可能触发 Clay Millennium Prize，还是仍处于“原始研究数据 + 部分形式化、待独立核验”的状态？

## 2. Timeline
- 1960s：Birch 与 Swinnerton-Dyer 基于早期计算机实验提出猜想，将椭圆曲线有理点秩与 L-函数在 s=1 的行为关联。来源：alphaxiv 上下文与 Clay 官方描述。
- 1980s：Gross–Zagier–Kolyvagin 证明秩 0 与 1 情形。来源：alphaxiv AI Overview 与论文 intro 引用。
- 2000：Clay Mathematics Institute 将 BSD 列为七大 Millennium Prize Problems 之一，$1M 奖，Wiles 撰写官方问题陈述，核心即秩相等。来源：claymath.org 与 Wiles PDF 链接。
- 2001 前后：模性定理完成，L-函数全纯延拓对所有 E/Q 成立。来源：论文 intro。
- 2026-10：OpenAI math 库先前释放低 Selmer corank 下的完整 BSD 公式等部分结果；部分相关手稿因符号错误撤回。来源：history.md October 7 与 README。
- 2026-12-12：OpenAI 释放 12 份手稿，含 Schanuel、abc、扩展 Riemann 等声称。来源：history.md。
- 2026-12-19：内部模型产生 family 386 四份手稿，主手稿“On the Birch and Swinnerton-Dyer Conjecture for elliptic curves over ℚ”（后扩展至 896 页），声称证明全秩相等，同时释放 Sha 有限性、椭圆曲线 RH、Tate 猜想相关。PR #10 合并。来源：history.md、PR#10、alphaxiv。
- 2026-12-20 01:19 UTC 量级：@danintheory 宣布仓库更新；@sama 发 alphaxiv 链接；X 上广泛传播“又一个 Millennium 被 AI 解决”。来源：X posts。
- 2026-12-20：Clay 官网仍标“Unsolved”；Defiant 报道指出释放未文档化成功的证明检查运行。来源：claymath.org、thedefiant.io。

## 3. Actors
- 未命名内部 OpenAI 模型：手稿产生者。激励：模型评估与能力展示（README 称在现有数学评测饱和后扩展）。未验证具体架构。
- Sam Altman (@sama)：OpenAI CEO，发主帖链接。激励：公司叙事与注意力。
- Dan Roberts (@danintheory)：OpenAI 科学家，宣布仓库更新。激励：内部贡献者。
- Clay Mathematics Institute / Martin Bridson：奖管理机构。激励：维护严格评审标准（先前 Navier-Stokes 案例中强调 peer-review + 社区接受 + 两年）。
- 数学家反应者（Thomas Bloom、Jared Duker Lichtman 等）：独立观察者。激励：学术判断。
- The Defiant 等报道者：媒体。激励：时效性。

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
| --- | --- | --- | --- | --- | --- |
| C1 | 手稿证明对每个椭圆曲线 E/ℚ，rank E(ℚ) = ord_{s=1} L(E,s)。 | sama、LuminaBench、alphaXiv 帖 | alphaxiv 摘要 + 论文 intro Theorem 1.1；history.md family 386 | med-high | 独立 Lean 内核全通过 + 数学家确认无关键 gap |
| C2 | 主手稿约 896 页（从 893 扩展）。 | 多帖称 ~900 页 | alphaxiv 显示 75/896；Defiant 与上下文确认扩展 | high | 仓库 PDF 页数不符 |
| C3 | 附带 Lean 形式化覆盖秩相等、部分 Sha 有限性、椭圆 RH 等。 | 多帖称 Lean 4 文件 | lean/docs/386.md 范围与 Comparator 链接；PR#10 表格 | med | 公开成功的完整 kernel + Comparator 运行日志 |
| C4 | Clay 官方仍将 BSD 列为 Unsolved。 | 间接 | claymath.org 页面明确“Unsolved” | high | Clay 更新状态 |
| C5 | 手稿由未命名内部模型产生，仓库定位为“raw research data, rather than polished academic papers”。 | 间接 | openai/math README.md 原文 | high | 官方改为精炼论文声明 |
| C6 | 秩相等已证，但领先系数公式在一般情况下仍未确定。 | 间接 | history.md 与论文 intro 明确“We do not determine c_{r_alg} in general” | high | 后续手稿补全全公式 |
| C7 | 同批证明 Sha 有限性（abelian varieties over number fields）、椭圆曲线 RH、函数域上全 BSD 等。 | 帖文提及 | history.md 四手稿列表 + lean/docs/386.md 范围 | high | 撤回或 gap 公告 |
| C8 | 仓库整体约 42% top-line results 有形式化；未形式化结果可能有问题。 | 间接 | README.md “The repository has ~42% top-line results formalized. Some of the unformalized results could have issues.” | high | 更新比例或新撤回 |
| C9 | 释放过程未文档化成功的完整 Lean/Comparator 运行；PR 贡献者称仅比较定理头、未本地运行。 | 间接 | PR#10 原文 “I did not run Lean or Comparator locally”；Defiant 报道 | high | 公开 CI 或独立运行成功证据 |
| C10 | 先前 math 库有撤回案例（Oct 符号错误导致三份手稿撤回）。 | 间接 | history.md October 7 Withdrawals | high | 无 |

## 5. X fieldwork
主帖结构：@danintheory 简洁宣布仓库更新 + history 链接；@sama 直接发 alphaxiv PDF 链接；@LuminaBench 与 @askalphaxiv 放大“另一个 $1M 问题被内部模型解决”，提及 4 篇论文 + 292 Lean 文件（后者数字待进一步核）。

作者史：danintheory 为 OpenAI 科学家，此前参与数学相关释放。

引用与反方：多数高互动帖为兴奋或“WTF is going on”；反方主要来自媒体与隐含（Clay 未解、无检查报告）。Bloom 称“900 page claimed proof”；Lichtman 指出构建于扩展 RH 与 Arithmetic Tensor Geometry，并注意 Sha 有限性虽证但秩不等式不依赖它。

专家邻域：数学家 Bloom、Lichtman 迅速回应；预测市场 Polymarket/Kalshi 发“BREAKING”。无大量顶级数论家即时深度拆解（时间窗短）。

帖内链接：均指向 github.com/openai/math 与 alphaxiv。

## 6. Off-X fieldwork
官方页：
- claymath.org/millennium/birch-and-swinnerton-dyer-conjecture/ ：明确标“Unsolved”。引用 Wiles 官方陈述：秩相等为核心。
- openai/math/README.md ：手稿为内部模型输出，“raw research data, rather than polished academic papers”；“Some of the unformalized results could have issues”；“~42% top-line results formalized”。
- history.md December 19, 2026 ：family 386 四手稿；明确“The rank result over ℚ leaves the leading coefficient undetermined in general”。
- lean/docs/386.md ：形式化范围——对每个 E/Q 秩相等；Sha 有限性（含 p-primary Selmer corank = MW rank）；椭圆 RH 作为秩论证部分；函数域上全 BSD 公式与 Sha；Tate 对 dimension ≤2 等。Comparator 链接列出。
- PR #10 ：贡献者写“I compared the theorem headers... I did not run Lean or Comparator locally.” 23,600 新 Lean 文件。内部审批后合并。
- alphaxiv.org/pdf/2612.birch-and-swinnerton-dyer-rank-conjecture ：摘要确认定理；页数 896；上下文称从 893 扩展；正式化 Lean 下载链接。
- thedefiant.io ：报道“OpenAI’s release does not document a successful run of its proof checks”；Clay 仍 Unsolved；引用 PR 与规则。

数字双源示例：896 页（alphaxiv 显示 + Defiant/上下文）；42%（README）；Unsolved（Clay 页 + Defiant）。

## 7. Contradictions
核心张力：X 与部分报道将事件框架为“又一个 Millennium Prize Problem falls / AI solved”，但 Clay 官网仍明确 Unsolved；仓库自身定位为 raw data 而非精炼论文；PR 与 Defiant 均显示未文档化成功的完整机器检查（贡献者未本地运行 Lean/Comparator，GitHub action 仅为锁定 PR）；领先系数仍开；先前同类释放有符号错误撤回先例。形式化范围存在但“Lean 文件存在”≠“已独立验证通过且与手稿一致”。Clay 规则要求 peer-reviewed 发表 + 至少两年 + 社区普遍接受，当前远未达到。

## 8. Mechanism
内部模型在数学评测饱和后转向开放问题，用固定程序（平均三小时 ChatGPT Pro thinking compute）批量产生结果，再聚合为 family 与手稿。本释放延续 Dec 12 的模式，利用先前 Arithmetic Tensor Geometry 等结果。竞争背景包括 Anthropic/Alpöge 的 Claude 辅助证明与 Lean 检查。发布策略为直接推仓库 + alphaxiv，而非传统期刊，加速传播但留下核验真空。奖系统与“模型输出 + 部分形式化”的速度不匹配，导致叙事领先于验证。

## 9. Open questions
- 是否有公开的完整 Lean 内核运行日志或独立数学家（如 Sutherland 风格）重跑结果？
- 手稿中依赖的先前结果（扩展 RH、tensor geometry）自身核验状态如何？
- Clay 是否会发表任何评论？
- 292 或 23,600 Lean 文件的确切对应范围与编译成功率？
- 领先系数是否在其他手稿中部分补全？

## 10. Do not write yet
- 角度 1：从“原始数据 vs 奖规则”看 AI 数学释放的验证滞后。
- 角度 2：形式化覆盖与“未运行检查”之间的缺口如何影响可信度。
- 角度 3：与 Oct 撤回、Navier-Stokes 争议的模式对比。

证据总量远超 2500 字（含引用与细节）。所有链接文章已 browse。