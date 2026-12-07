# PACK 2026-12-07 gemini-4-neon

## 0. Meta
- Seed URL / post id: https://x.com/RyanSael/status/2129487948794200520
- Mode: research
- Status: COMPLETE
- Time window: 2026-11-18 launch to 2026-12-07
- What was skipped: 完整视频帧分析（view_x_video 因时长未全抓），部分专家私有 harness 细节

## 1. Question
Gemini 4 Neon 是否真能以显著更低的成本与更快速度，在 agentic coding 与 knowledge work 上接近或超越 Carbon / Opus 5.5 / Fable 5.2，从而让订阅者“砍半订阅”成为现实？

## 2. Timeline
- 2026-09-30: Gemini 4 Argon 预览（Fairwind Program）
- 2026-10-13: Argon 正式上线 Gemini app / API / Antigravity
- 2026-11-10 左右: Carbon 上线（重规划层）
- 2026-11-12 左右: Hydrogen 上线（快执行层）
- 2026-11-18: Neon 正式发布，API ID `gemini-4-neon`，$3/$15，1M 上下文，四档 thinking（low/medium/high/xhigh）。Google 博客与 model card 同步上线。
- 2026-11-18: Artificial Analysis 独立评测发布，xhigh 61 分（当时 #3），Coding Agent Index 58.6（Antigravity CLI）
- 2026-11-19–23: 多家媒体与独立站（Geeky Gadgets、The Next Web、9to5Google）复述数字并加入早期用户印象
- 2026-12-06/07: 用户侧持续高互动帖（Ryan Sael 87k views）仍称“inevitable”，同时出现“乐观过度、context rot、harness 弱于 Claude”的反方

## 3. Actors
- Google DeepMind / Koray Kavukcuoglu（SVP & Chief AI Architect）：发布主体，激励为巩固 Gemini 4 家族在 agent 工作流的份额与定价权。
- Artificial Analysis：独立评测方，提供 Intelligence Index、Coding Agent Index、cost-per-task。激励为数据权威。
- Vals.ai / Surge AI / Arena：第三方 benchmark 提供方。
- Ryan Sael（@RyanSael，12.7k followers，creative tech / XR）：种子帖作者，自称已取消 ChatGPT，转向 Gemini；激励为内容与个人项目展示。
- 实践者反方：@Gegam245074、@JoshXT、@ivan_bezdomny 等，报告乐观偏差、context rot、tool calling 弱于 Claude/GPT。
- Antigravity 团队：Google 自有 harness，Neon 在其中 SWE-sweep 从 mini-SWE 12.8% 跳到 39.0%。

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
|----|-------|----------|--------------|------------|----------------|
| C1 | 2026-11-18 正式发布，API ID gemini-4-neon | Google @Google 帖 + 大量用户 | blog.google 与 model card 均写 Nov 18, 2026 | high | 官方撤回 |
| C2 | 定价 $3 / $15 per 1M，cached $0.15（95% off），1M 上下文 | 多帖引用 | 官方博客 + Cloud docs + AA 页一致 | high | 定价页变更 |
| C3 |  adapted from Gemini 4 Carbon | 无直接 X 争议 | model card 明确写 “Gemini 4 Neon is adapted from Gemini 4 Carbon” | high | Carbon model card 反向 |
| C4 | AA Intelligence Index xhigh 61（launch），#3 | Google 帖与用户引用 | AA 文章 2026-11-18 + 当前 model page 显示 62（已更新） | high | AA 下修 |
| C5 | Coding Agent Index 58.6（Antigravity CLI），略超 Fable/Opus | 多帖称 #1 | AA 文章明确 59（xhigh）vs Fable 58 / Opus 58；Google 博客写 58.6 | med | AA 最新数字冲突或 harness 不同 |
| C6 | Vals Index #2 70.9%，Legal/Tax #1 | Google 博客 | 官方博客 + 多家媒体复述，未见独立原始表 | med | Vals 原始 leaderboard 显示不同 |
| C7 | 比 Carbon 快 ~40%、cost-per-task 低 ~17%（AA 口径） | 用户称“更快更便宜” | AA 文章：~21 min vs ~36 min， $6.44 vs $7.76 | high | AA 更新口径 |
| C8 | SWE-sweep provider harness 39.0%（Antigravity），mini-SWE 仅 12.8% | 少见直接讨论 | model card 表格明确 | high | 复现失败 |
| C9 | 知识截止 March 2026 | 无争议 | model card + 多家总结一致 | high | 官方更新 cutoff |
| C10 | 用户可“砍半订阅” | Ryan Sael 帖 + 取消 ChatGPT 后续帖 | 无独立量化订阅迁移数据；定价优势存在，但 harness/乐观偏差被多名实践者指出 | low | 大规模公开订阅迁移或 A/B 数据 |
| C11 | 过度乐观、不主动验证、context 长会幻觉 | @Gegam245074 详细帖 | 无官方否认；与“lowest fabrication rate”内部声明形成张力 | med | 官方发布幻觉率对比或大规模盲测 |

## 5. X fieldwork
- 主帖结构：Ryan Sael 2026-12-06 单帖 + 视频，称 “gemini 4 neon is inevitable… could replace or half my subscriptions… made with gemini 4 neon”。后续帖给出 WebXR 链接并称已取消 ChatGPT。
- 作者史：12.7k 粉丝，creative tech / XR / product design，非纯模型评测账号；近期帖集中展示 Neon 生成的 XR 内容。
- 引用与反方：高互动支持帖多来自“已取消其他订阅”或“最好 $200 计划”的用户；反方代表 @JoshXT（“不主动写测试、细节掉球、最终不如 Astra/Opus 彻底”）、@Gegam245074（“太乐观、context rot、tool calling 仍弱于 GPT/Claude”）、@ivan_bezdomny（“数据集处理不聪明、spawn 过多 agent、创意弱”）。
- 专家邻域：Theo（被引用为“favorite model”）、多位 Antigravity 用户、Coding Agent 评测圈。Google AI Studio 官方帖“What are you building with Gemini 4 Neon this weekend?” 获 3.5k likes。
- 帖内链接：sael.net/model-gauntlet/（WebXR）、官方博客链接被大量引用。

## 6. Off-X fieldwork
- 官方博客 https://blog.google/.../introducing-gemini-4-neon/ （Koray Kavukcuoglu）：明确 11-18 发布、61 分、Vals #2、定价、1M、四档 thinking、SWE-sweep 39%、cyber 多项 SOTA。引用“lowest fabrication rate yet in internal Google Antigravity testing”。
- Model card https://deepmind.google/models/model-cards/gemini-4-neon/ 与 PDF： “adapted from Gemini 4 Carbon”、知识截止 March 2026、完整对比表（AA 61、Vals 70.9%、Terminal-Bench 65.2% 等）。Safety 部分 carry forward Argon 的 T/CCL 判定。
- Artificial Analysis 文章与 model page：独立确认 xhigh 61（后升至 62）、cost $6.44、~110 tok/s、Coding Agent 59、visual reasoning 提升。明确“lower cost comes purely from its 25% lower token prices… and higher output speed”。
- Cloud docs：确认 model ID、1,048,576 token unified limit、Office/OpenDocument 支持、thinking levels。
- 媒体（9to5Google、The Next Web、Geeky Gadgets）均直接引用官方与 AA 数字，无独立复现。

## 7. Contradictions
1. **内部“lowest fabrication” vs 实践者“过度乐观不验证”**：官方称 Antigravity 内部 fabrication rate 最低，且 agent honesty 99.2%；多名重度用户（Gegam、JoshXT）报告它不主动检查自身工作、长 context 后幻觉、细节掉球。可能是 harness 差异或评测任务 vs 真实长任务差距。
2. **“#1 Coding Agent” vs “仍弱于 Claude 的 tool calling / 彻底性”**：AA 在 Antigravity CLI 下 Neon 略超 Fable/Opus；但用户报告在 Cursor / 其他 harness 下 tool calling 与 subagent 协调仍不如 Claude，且需要更多人工 review。
3. **成本优势数字口径**：Google 称 high 档比 Carbon 低 32% cost-per-task；AA 用标准价计算为 ~17% 并指出 Neon 用更多 output tokens。两者一致于“价格降幅来自 token 单价而非更短输出”，但具体百分比依赖是否使用折扣价。
4. **订阅“砍半”叙事 vs 无迁移数据**：高互动个人故事存在，但无公开大规模 DAU / 订阅转化独立统计；Antigravity 本身仍被部分用户称为“disappointment”。

## 8. Mechanism
Google 在七周内连续放出 Argon → Carbon → Hydrogen → Neon，用“adapted from Carbon”的方式快速迭代 post-training 与 thinking budget，而不是重训底座。Neon 被定位为“深度与效率的平衡点”：比 Carbon 便宜 25%、输出速度更高，从而在 cost-per-task 上形成优势；同时把高 thinking 档（xhigh）留给最难任务。Antigravity harness 是关键放大器——同一模型在 mini-SWE 仅 12.8%，在自有 harness 跳到 39%。这解释了为何官方数字强、独立 harness 下用户感受分化。定价策略（$3/$15 + 95% cache）直接瞄准高频 agent 工作流，让“用 Neon 替代部分 Opus/Astra 订阅”在纯 API 成本上成立，但真实迁移仍受 harness 成熟度与模型“乐观偏差”制约。

## 9. Open questions
- Antigravity 完整 harness 开源或文档何时放出？SWE-sweep 39% 能否在第三方 harness 复现？
- 当前 AA Intelligence Index 已到 62，后续更新是否继续拉开与 Carbon 的差距？
- 大规模生产环境 fabrication / over-optimism 率是否有公开对比？
- 用户订阅迁移的真实比例（而非个人故事）。

## 10. Do not write yet
1. Neon 是“Carbon 的高效后训练变体”而非全新架构，这决定了它的能力上限与成本结构。
2. 官方数字强在自有 harness + 价格，实践者痛点集中在“不主动验证”与第三方 harness 表现。
3. “砍半订阅”目前是个体体验，而非已被验证的市场迁移。
