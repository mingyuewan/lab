# PACK 2026-11-30 google-antigravity-account-policy-blast

## 0. Meta
- Seed URL / post id: https://x.com/Paul__Walsh/status/2127132270763082224 (Paul Walsh summarizing Noah's case)
- Mode: research
- Status: COMPLETE
- Time window: 2026-11-28 to 2026-11-30
- What was skipped: full video of related demos (none critical), exhaustive reply mining beyond top threads

## 1. Question
Google 的 AI 产品（Antigravity / Gemini）政策违规的“爆炸半径”实际有多大？病毒式账号禁用事件是真因还是误报，第三方 harness 的真实风险在哪里？

## 2. Timeline
- 2026-11-28 ~23:08 UTC: Noah (@itsnoahd) 发帖称 Google 账号被禁用，附截图（账号禁用页，称多账号违规/可能机器人）。帖子迅速获超 200 万 views。
- 2026-11-28 ~23:19: Noah 补充，尝试为 Antigravity 做 ID 验证时被禁，验证前即触发。
- 2026-11-29 00:49: Logan Kilpatrick (@OfficialLoganK) 回复“will talk to team and fix”。
- 2026-11-29 15:35: Noah 更新：账号已解禁；原因是账号长期未使用 + 激活 gift trial，触发欺诈信号，**非** Antigravity 使用直接相关。
- 2026-11-29 15:41: Varun Mohan (@_mohansolo, Antigravity 团队) 明确澄清：与 inactivity + trial 相关，非 Antigravity。
- 2026-11-29 15:51+: Kilpatrick 进一步声明 Antigravity 不触发自动化全 Google 账号 enforcement；“your Google account will not be banned for using Antigravity”。
- 2026-11-29 20:07: Paul Walsh 发布总结帖（本种子），强调政策爆炸半径与数据所有权风险，获高互动。
- 持续：第三方工具（OpenClaw/OpenCode 等）使用 Antigravity OAuth 仍被 ToS 明确禁止，风险限于 Antigravity + Gemini CLI 账号。

## 3. Actors
- Noah (@itsnoahd): Railway 支持工程师，事件当事人。已澄清非 Antigravity 直接原因。
- Paul Walsh (@Paul__Walsh): 在线安全/隐私专家，OSINT，种子帖作者。强调单点故障与去 Google 建议。
- Logan Kilpatrick (@OfficialLoganK): Google AI Studio / Gemini 产品相关。公开承诺与澄清。
- Varun Mohan (@_mohansolo): Google DeepMind Antigravity 团队。直接澄清。
- Google: 政策制定者。ToS 与 FAQ 明确第三方访问限制。

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
|----|-------|----------|--------------|------------|----------------|
| C1 | Noah 的全账号禁用由 Antigravity ID 验证直接引起 | 初始帖 + 截图 | Noah 本人后续澄清 + Mohan/Kilpatrick 确认非此原因 | low (初始) → 已证伪 | 官方根因报告或新证据显示产品触发 |
| C2 | 禁用实际由账号 inactivity + gift trial 触发欺诈信号 | Noah 更新帖 | 多份独立报道引用其原文（CellCog, temperature2, i10X） | high | Noah 或 Google 撤回澄清 |
| C3 | 账号已恢复 | Noah + 多源 | 多篇 11-29 报道确认 | high | 无 |
| C4 | Antigravity 使用不会自动触发全 Google 账号禁用 | Kilpatrick 多次声明 | 与 ToS 文本一致（惩罚范围限于 Antigravity/Gemini CLI） | high | 新公开政策或大规模相反案例 |
| C5 | 第三方软件（如 OpenClaw + Antigravity OAuth）违反 ToS | 社区大量讨论 | Antigravity Additional Terms §6 明文；FAQ 明确 | high | Google 修改条款允许 |
| C6 | 第三方违规惩罚范围是 Antigravity 和/或 Gemini CLI 账号，非整个 Google 账号 | ToS 文本 + 员工声明 | 条款原文 + 多篇分析（New Runtime, Ground Truth） | high | 新条款扩大范围 |
| C7 | 官方支持路径：官方 App/IDE/CLI、agy -p 自有脚本/CI、官方 ACP；第三方用 API key | FAQ + 论坛回复 | GitHub issue #1493 与论坛官方回复 | high | 政策变更 |
| C8 | Google 员工承诺调查并“fix”，但无正式根因公告 | Kilpatrick/Mohan 帖 | 无独立官方博客/声明 | medium | 正式公告发布 |
| C9 | 政策允许因单一产品违规禁用整个账号（一般性） | Paul Walsh 帖 | Google ToS 一般条款支持材料性违约可禁用账号 | medium | 具体案例证实/否认 |
| C10 | 用户应使用独立账号跑 AI 产品 | Paul 建议 + 社区共识 | 多源实用建议 | high (作为实践) | 无 |

## 5. X fieldwork
- 主帖结构：Paul Walsh 长文 + 截图，强调爆炸半径、数据风险、建议分离账号与去云。
- 作者历史：安全/隐私专家，关注反竞争与单点故障。
- 相关：Noah 原帖高互动后澄清；Kilpatrick/Mohan 直接互动。
- 反方/对照：部分用户坚持“用第三方会被全禁”，但员工与条款文本不支持全账号级。
- 专家邻域：开发者社区（OpenCode/OpenClaw 用户）反复讨论 OAuth 风险。

## 6. Off-X fieldwork
- Antigravity Additional Terms §6：明确第三方访问（例 OpenClaw + OAuth）为违约，可暂停/终止 Antigravity 和/或 Gemini CLI 账号。
- FAQ：禁止在第三方 coding agents 中包装 agy；推荐 API key / Enterprise。
- GitHub antigravity-cli issue #1493：官方回复界定边界（交互式 ACP OK，第三方 harness 驱动不行）。
- 独立报道：CellCog、temperature2、i10X、New Runtime 等交叉验证澄清与条款。
- Google 一般账号禁用政策：支持因政策违规禁用全账号，但具体产品惩罚范围有限。

## 7. Contradictions
- 初始病毒叙事（Antigravity 导致全账号禁用）vs 当事人 + Google 员工澄清（非直接原因，欺诈信号）。
- 条款文本惩罚范围窄（产品账号）vs 社区恐惧全账号级爆炸半径。
- 员工“不会因使用 Antigravity 被禁” vs 第三方 harness 的真实 ToS 风险仍在。
- 快速解禁（公开压力）vs 普通用户可能缺乏同等响应。

## 8. Mechanism
Google 将消费级 AI 订阅（Antigravity/Gemini）与核心身份账号（Gmail/Drive）强绑定。滥用检测（多账号、自动化、第三方客户端签名）与一般欺诈检测（inactivity + trial）共享基础设施。ToS 故意限制第三方 harness 以保护配额与体验，但执行时可能触发更宽的账号系统。公开压力可加速人工审查，但根因透明度低。

## 9. Open questions
- 官方是否发布根因与预防措施？
- 第三方违规实际触发全账号禁用的比例有多高（vs 仅产品级）？
- API key 路径的成本与配额差异是否可接受？
- 其他厂商（Anthropic/OpenAI）类似政策的爆炸半径对比？

## 10. Do not write yet
1. 爆炸半径设计：AI 产品政策如何避免牵连核心身份。
2. 第三方 harness 的合规边界与开发者应对。
3. 从误报病毒到澄清的信息传播机制。
