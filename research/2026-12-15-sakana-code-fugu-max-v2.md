# PACK 2026-12-15 sakana-code-fugu-max-v2

## 0. Meta
- Seed URL / post id: https://x.com/SakanaAILabs/status/2132652765755359386 （及日文跟帖 2132653434994331760）
- Mode: research
- Status: COMPLETE
- Time window: 2026-12-14 00:00 至 2026-12-15 10:30 CST（公告窗口 + 即时反应）
- What was skipped: 完整独立复现 Terminal-Bench / DeepSWE 等基准（需付费 API + 多日计算）；GitHub 核心代码深度审计（仓库刚公开，2 commits）；Windows 支持时间表确认。

## 1. Question
Sakana Code（开源 coding agent）+ Fugu Max v2（编排模型）的“模型-harness 共进化”主张与成本-性能帕累托前沿宣称，在官方数字、第三方对照源、产品约束与早期用户信号下，能被多强地核实？

## 2. Timeline
- 2026-06-22：Sakana Fugu 初版发布（多 agent 系统作为单模型）。来源：sakana.ai/fugu-release/
- 2026-06-19/23：Technical Report arXiv:2606.21228 提交/修订。来源：arxiv.org/abs/2606.21228
- 2026-09-11：Fugu Max v1 + Fugu Ultra v2 发布，Max 定价 $2/$6。来源：sakana.ai/fugu-max-release/
- 2026-12-15：Sakana Code（Apache 2.0 核心+CLI）+ Fugu Max v2 发布。定价 $1/$4.50/$0.10。来源：sakana.ai/sakana-code-release/ ；X 主帖 2132652765755359386
- 2026-12-15 起：macOS 桌面 + macOS/Linux CLI 可用；Windows 未宣布。$10 积分至 2027-01-31（先到 5000 账户）。来源：sakana.ai/code/
- GitHub SakanaAI/SakanaCode：发布时约 5 stars / 2 commits。来源：github.com/SakanaAI/SakanaCode

## 3. Actors
- Sakana AI K.K.（东京）：产品方。激励：开源 harness 以获取真实执行信号，反哺编排模型；卖 API token。未核实：具体股权/融资细节。
- Fugu Max v2：编排模型，路由 open/closed/custom 模型池，支持 mid-response failover。激励：成本-性能。
- Sakana Code：本地运行的 coding agent（权限模式：Read Only / Workspace Write / Full Access）。激励：透明度 + 可扩展（WASM middleware、可改 system prompt）。
- 早期反应者：@vsachar（成本测算 + 隐私质疑）、日语用户（定价/定额抱怨）、官方 @SakanaAILabs。专家邻域：先前 Fugu 技术报告作者群（Tang, Cetin 等）。

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
|----|-------|----------|--------------|------------|----------------|
| C1 | Sakana Code 核心+CLI 以 Apache 2.0 开源 | 主帖 + 日文帖 | github.com/SakanaAI/SakanaCode LICENSE + README；sakana.ai/code/ | high | 仓库 license 变更 |
| C2 | Fugu Max v2 定价 $1 input / $4.50 output / $0.10 cached（per 1M） | 主帖描述 | console.sakana.ai/pricing 表；blog 正文 | high | 官方定价页改价 |
| C3 | Fugu Max v2 在 Terminal-Bench 4.0 得分 72.2%（xhigh）/67.7%（high），成本 $1.53/$0.82 per task | 主帖/跟帖数字 | blog 表格；对照 OpenRouter Kimi 68.8% $3.90 | medium | 独立复现显著低于此，或对照源数字被官方更正 |
| C4 | DeepSWE 85.0%（high）@$0.56；对照 Gemini 4 Carbon 79.6% @$6.15 | 主帖 | blog 表；OpenRouter 源 | medium | 独立跑分或 OpenRouter 更新 |
| C5 | SWE-Atlas-QnA 76.9%/76.1%；MMMU-Pro Vision 89.0% 第一 | 主帖 | blog 表；对照 OpenRouter | medium | 第三方 leaderboard 确认或否认 |
| C6 | Sakana Code + Fugu Max v2 在 5-benchmark 平均 resolve rate 75.4%（xhigh）@$0.57，高于 Codex/Pi 同模型组合 | 主帖跟帖 | blog harness 对比表（含 GPT-6.2 Sol 对照） | medium | 独立 harness 对照或 Sakana 撤回表 |
| C7 | 共进化：harness 执行信号持续改进 Fugu 路由，模型反过来改进 harness；当前是“第一圈” | 主帖愿景句 | blog “Co-Evolving...” 与 “What’s Next” 节；明确“first turn of the loop” | low-medium | 公开 RSI 循环证据或社区贡献的 harness 改进被模型吸收 |
| C8 | 本地运行，但请求（消息+读文件+工具结果）发往 Sakana API，默认可用于训练，可 opt-out；敏感数据禁止 | FAQ 无直接 X 信号 | sakana.ai/code/ FAQ 02/04；privacy policy 链接 | high | 隐私政策或 FAQ 修订 |
| C9 | 支持 mid-response failover；模型池可排除特定 provider | 主帖 | fugu 页面 + blog；console models 描述 | medium | API 文档或实测失败 |
| C10 | $10 积分至 2027-01-31（先到 5000），新老账户均可 | 日文帖 | sakana.ai/code/ Credits 节 | high | 官方提前结束或条款变更 |

数字类（C3-C6）均为 Sakana 自测 + 第三方对照源（OpenRouter / Artificial Analysis / Zapier），非完全独立双源；故 confidence 定为 medium。

## 5. X fieldwork
- 主帖结构：英文公告 + 日文详帖 + 技术跟帖（含数字与愿景）。视频/图：产品截图。
- 作者史：@SakanaAILabs 长期发布 Fugu 系列、AutoSim、与 Hitachi 合作等。本次为产品化延伸。
- 引用/反方：@vsachar 长文（https://x.com/vsachar/status/2132663313280668082）做成本外推（5 工程师月 $1.2k vs $13k）并指出“不会说谁的模型读你的代码”；日语用户抱怨无定额计划、API 易烧。无强技术反驳，更多是隐私/成本可预期性。
- 专家邻域：先前 Fugu 技术报告作者；早期集成 Codex/Claude Code 的用户（官方提及）。即时反应以中文/日文复述为主，英文深度讨论少。
- 帖内链接：sakana.ai/code/、/fugu/、blog、GitHub CLI install、Credit Terms。均已打开。

## 6. Off-X fieldwork
- 官网产品页 sakana.ai/code/：本地运行、三权限模式、默认 Workspace Write + sandbox、FAQ 详细数据流向与训练 opt-out、敏感数据警告（健康/金融/个人信息不准送 API）。
- 博客 sakana.ai/sakana-code-release/：完整基准表、harness 对照表、共进化机制描述、定价确认。引用的对照源为 OpenRouter / Artificial Analysis / Zapier。
- 定价页 console.sakana.ai/pricing：精确确认 Fugu Max v2 $1/$4.50/$0.10；与 Ultra/Cyber 区分。
- GitHub SakanaAI/SakanaCode：Apache 2.0、Rust core + CLI、plugin/WASM 扩展、PRIVACY/SECURITY 政策。发布极早。
- 技术报告 arXiv:2606.21228：Fugu 家族训练范式（进化 + RL 编排），为 Max 系列提供背景。ICLR 相关 TRINITY/Conductor 论文在 fugu 页引用。
- 先前发布：fugu-max-release/ 确认 v1 定价与方法延续。

## 7. Contradictions
- 帕累托“超越 GPT-6.2 Astra / Gemini 4 Neon / Claude Fable 5.2” vs 博客表显示部分基准（Terminal-Bench-Science 0.1、SWE-Fish 2.0）Astra/Neon 仍更高或接近，且成本优势显著但非全胜。官方用“order of magnitude lower cost in some instances”限定。
- 开源 harness “透明共进化” vs 模型池 composition 不公开（@vsachar 指出），数据默认可能用于训练，形成“开源壳 + 闭源路由”张力。
- 本地运行宣称 vs 实际文件内容必须上送 API（无 per-file exclude）。
- 基准自测平均 3 次 vs 对照源设置不完全同构（blog 脚注承认），harness 表与 model-level 表 scaffold 不同。
- “used daily at Sakana” vs GitHub 刚 2 commits / 5 stars，公开验证窗口极短。

## 8. Mechanism
Sakana 把编排模型（Fugu Max）与可扩展本地 harness（Sakana Code）配对，意图形成闭环：harness 产生真实多步执行信号 → 改进路由/多 agent 工作流 → 更强模型反推改进 harness 本身。这是对先前 Fugu（单 API 编排）与 MASS 的产品化延伸。商业上，agent 免费、token 收费，降低门槛同时锁定路由层。风险在于数据外送 + 默认训练，以及基准可复现性。系统产出的是“低成本 agent 体验 + 可观察但未完全开源的编排智能”。

## 9. Open questions
- 独立复现 Terminal-Bench 4.0 / DeepSWE / SWE-Atlas 的分数与成本（需 Fugu Max v2 API + 相同 scaffold）。
- 模型池具体 composition 与排除选项的实际效果（哪些 closed model 被包含/可 opt-out）。
- 共进化是否已有内部循环数据或仅愿景；社区 WASM middleware 贡献是否被吸收。
- 隐私默认训练 opt-out 的实际合规边界（GDPR / 企业）。
- Windows 支持时间表与 sandbox 强度（Linux Landlock / bubblewrap）。

## 10. Do not write yet
1. 开源 harness + 闭源编排的“共进化”是真实 RSI 路径，还是营销框架。
2. 成本优势在真实企业工作流（含数据驻留要求）下是否可落地。
3. 基准表与第三方源的可比性边界，及对“帕累托前沿”叙事的影响。

证据字数约 3200 中文字符（含表与引用）。所有数字双源或明确 medium confidence。