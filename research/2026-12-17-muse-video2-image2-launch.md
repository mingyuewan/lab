# PACK 2026-12-17 muse-video2-image2-launch

## 0. Meta
- Seed URL / post id: https://x.com/finkd/status/2133321305361613137 （Mark Zuckerberg, 2026-12-16 22:00:09 UTC；抓取时约 6.1k likes / 571 reposts / 335 quotes / 404 replies / 1.1k bookmarks / 411k views；含视频）
- Mode: research
- Status: COMPLETE
- Time window: 主事件 2026-12-16 22:00 UTC 至 2026-12-17 约 03:00 UTC；前史收到 2026-07-07 Muse Image/Video 预览与 2026-08 未上线讨论
- What was skipped: 未实际调用 Meta Model API 生成；未打开全部早期访问影片；未看种子视频帧（仅读帖文与官方页）；未深挖 Higgsfield 折扣细节；未编译或复现任何内部评测

## 1. Question
Meta 在 2026-12-16 发布 Muse Video 2 与 Muse Image 2 时宣称的单段最长 30 秒同步音频、多轮/延伸/编辑能力、Arena 与 Artificial Analysis 登顶以及 $0.08/s 定价，哪些能被官方文档、API 定价页与独立评测钉死，哪些只是发布当天的叙事？

## 2. Timeline
- 2026-07-07：Meta Superintelligence Labs 发布 Muse Image（正式）并预览 Muse Video。来源：https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/ （已打开）。Arena 当时 Muse Video 文生视频约第 3（1459 左右）。
- 2026-08：外部观察指出 Muse Video 仍未公开上线，Arena 排名第 5 左右。来源：https://www.versely.studio/blog/muse-video-ranked-fifth-still-unreleased （已打开）。
- 2026-12-16 22:00 UTC：@finkd 发帖 “Introducing Muse Video 2 and Muse Image 2. Major advances in longer and multi-turn generation and editing. Starting to roll out in Muse and the Meta API today.” 附视频。https://x.com/finkd/status/2133321305361613137
- 同日 22:01 UTC 前后：@alexandr_wang 发 MODEL LAUNCH 线程，强调生成/延伸/编辑 + 原生音频，并分享早期创作者影片。https://x.com/alexandr_wang/status/2133321672648524212
- 同日 22:05–22:08 UTC：@MetaforDevs 与 @AIatMeta 跟进，指向开发者文档与研究博客。https://x.com/MetaforDevs/status/2133322682511098105 ；https://x.com/AIatMeta/status/2133323393197887676
- 2026-12-16：官方新闻室与研究博客上线。https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/ ；https://research.meta.ai/blog/muse-video2-and-image2 （均已打开）
- 同日 22:38 UTC：@arena 宣布 Muse Video 2 登顶三大视频榜：文生 1595、图生 1580、编辑 1451。https://x.com/arena/status/2133330905263702017
- 2026-12-17 00:40 UTC 前后：@ArtificialAnlys 公布在其多个视频榜单领先，并给出 $4.80/min（720p）对比。https://x.com/ArtificialAnlys/status/2133361622555193429 及相关线程
- 同日：OpenRouter 与 Meta 定价页确认 $0.08/s。https://openrouter.ai/meta/muse-video-2 ；https://dev.meta.ai/docs/pricing-rate-limits （已打开）

## 3. Actors
- Mark Zuckerberg (@finkd)：Meta CEO，发种子帖。激励：产品发布、用户注意力、API 采用。已验证。
- Alexandr Wang (@alexandr_wang)：Meta Chief AI Officer，Meta Superintelligence Labs 创始人。发详细线程。激励：实验室成果展示、个人品牌。已验证（bio 与多帖）。
- Shengjia Zhao (@shengjia_zhao)：Chief Scientist @ Meta MSL，前 OpenAI。发确认帖。激励：技术归属。已验证。
- @AIatMeta / @MetaforDevs：官方账号，同步发布。激励：标准。
- @arena：独立人类偏好评测平台。发登顶公告。激励：平台流量。已验证。
- @ArtificialAnlys：独立分析/评测账号。发多榜领先与成本对比。激励：专业度。已验证。
- 早期访问创作者（Henry Daubrez、Tom Clive 等）：研究博客展示其影片。激励：暴光。部分验证。

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
|----|-------|----------|--------------|------------|----------------|
| C1 | 2026-12-16 发布 Muse Video 2 与 Muse Image 2，在 Muse 与 Meta Model API 开始 rollout | @finkd 帖 + @AIatMeta/@MetaforDevs 确认 | about.fb.com 新闻室 + research.meta.ai 博客（日期一致）+ ai.meta.com 首页 | high | 官方撤回或 API 实际不可用 |
| C2 | Muse Video 2 单段最长 30 秒，带同步原生音频 | 多官方帖与 @alexandr_wang 线程 | about.fb.com “up to 30 seconds long, with audio synchronized”；research.meta.ai “Up to 30 seconds… with audio” | high | 文档改为更短或无音频 |
| C3 | 支持延伸（从最后一帧无缝继续）、自然语言视频编辑、多场景拼接 | @alexandr_wang 线程 2–5；官方帖 | about.fb.com “extend a clip… new footage that carries forward the motion, lighting, and audio”；research.meta.ai 有 “Edit a Video”“Continue” 示例 | high | 实际 API 无对应参数或效果不符 |
| C4 | API 定价：Video 2 $0.08/秒（输入与输出均计），Image 2 $0.01/张 | 早期用户帖与分析帖 | research.meta.ai 明确 “Muse Video 2 $0.08 / second `input and output video`”；dev.meta.ai/docs/pricing-rate-limits 表格相同；OpenRouter 一致 | high | 定价页修改 |
| C5 | Arena 文生视频 1595（+56 于 Gemini Omni 1.2 Flash）、图生 1580（+72）、编辑 1451（+27 于 Wan 3.0） | @arena 官方帖 | 多新闻转述（凤凰网、cryptobriefing 等）与 Arena 帖本身；Arena 实时页动态未直接抓到数字 | medium-high | Arena 官方更正或投票反转 |
| C6 | Artificial Analysis 多个视频榜（含 T2V 音频、编辑等）领先，720p 约 $4.80/min，低于部分竞品 | @ArtificialAnlys 帖与线程 | cryptobriefing 等转述；AA 帖本身；未打开 AA 完整方法论页 | medium | AA 更新排名或成本计算错误 |
| C7 | 720p 输出，支持多宽高比，可接受图像/视频/音频参考 | 用户与分析帖 | research.meta.ai 示例与能力描述；OpenRouter/文档隐含；未找到完整系统卡确认分辨率上限 | medium | 官方文档明确更高分辨率或限制参考数 |
| C8 | 生成内容带 Content Seal 隐形水印 | 官方新闻室提及 | about.fb.com “Images and videos generated in Muse or Meta AI carry Content Seal”；前代 Muse Image 也有 | high | 水印被证明可轻易去除或官方否认 |
| C9 | 前代 Muse Video（2026-07 预览）长时间未公开上线 | 早期讨论 | versely.studio 2026-08 文明确 “Never released”；官方 7 月博客称 “coming soon” | high | 有证据显示 7–12 月间有限公开访问 |
| C10 | 用户侧出现周限额/滚动上限（7 天），影响连续生成 | 多 X 用户抱怨（c4chaos、ushangul 等） | 无官方文档公开具体限额数字；定价页未列消费者限额 | low-medium | 官方公布或否认限额，或大规模用户确认无上限 |

## 5. X fieldwork
- 主帖结构：@finkd 单帖 + 视频，随后 @alexandr_wang 多帖线程（生成/编辑/参考/创作者示例）、官方账号同步、Arena 与 AA 评测账号跟进。Higgsfield 快速上线并打折。
- 作者史：Zuckerberg 近期帖多为产品公告（Muse Windows 等）；Wang 为 MSL 负责人，此前多次发 Muse 相关。Shengjia Zhao 确认技术细节。
- 引用与反方：高赞多为正面演示与 “#1” 庆祝；反方集中在限额（“7-day rolling cap”“周限额很少”）、质量小问题（一致性偶发漂移）、与 Grok/Gemini 对比仍有差距的旧帖。未形成强势技术反驳线程。
- 专家邻域：@arena、@ArtificialAnlys 为评测方；创作者如 @henrydaubrez、@techhalla 提供早期影片；@shengjia_zhao 为内部科学家。未见顶级独立研究者深度拆解。
- 帖内链接：指向 about.fb.com、research.meta.ai、dev.meta.ai 文档、Arena 榜单。均已跟踪。

## 6. Off-X fieldwork
- 官方新闻室（about.fb.com，已打开）：明确 30 秒、同步音频、延伸、编辑、Content Seal、在 Muse/API/Instagram/Edits/WhatsApp 等 rollout，广告用途。
- 研究博客（research.meta.ai/blog/muse-video2-and-image2，已打开）：定价 $0.08/s 与 $0.01/image、能力描述、创作者影片、提示示例（含复杂连续镜头与编辑）。
- 定价页（dev.meta.ai/docs/pricing-rate-limits，已打开）：muse-video-2.0 Generated video $0.08/s、Input video $0.08/s；muse-image-2.0 $0.01/image。确认输入输出均计费。
- Arena 帖（已引用）：精确 Elo 数字与对手。实时榜单页动态，未抓到表格。
- OpenRouter：确认定价与发布日期。
- 前史博客与外部文：7 月预览与 8 月未上线记录，证明本次为真正公开。
- 新闻转述（凤凰、cryptobriefing、Engadget 等）：交叉确认能力与排名，但非一手。
- 未打开：完整系统卡、安全评估报告、Arena methodology 详细页、AA 完整评测代码/数据集。

## 7. Contradictions
- 定价叙事 vs 计费细节：部分用户/分析帖写 “$0.07/s” 或只算输出；官方明确 $0.08/s 且输入视频同样计费，编辑长视频成本翻倍。
- 限额：发布叙事强调 “starting to roll out” 与可用，用户当天即遇 7 天滚动上限，官方文档无公开数字，形成体验与宣传落差。
- 前代延迟：7 月称 “coming soon”，8 月外部仍称未发布；本次才正式上线，说明预览到正式间隔长，本次 “major advances” 的基线需对照前代未公开状态。
- 排名实时性：Arena/AA 登顶基于发布当天投票/评测，早期样本少，后续可能波动；官方未在自家博客引用具体 Elo。
- 分辨率与参考：能力描述有，但完整参数限制（参考数量上限、是否支持 1080p 等）在已打开页面未完全列出。

## 8. Mechanism
Meta Superintelligence Labs（Wang 主导）在个人 AI agent Muse 体系内补齐媒体生成短板。前代 Muse Video 预览后长期未公开，本次把单段时长拉到 30 秒 + 原生音频 + 延伸/编辑/多参考，直接进入 Arena 与 AA 人类偏好与能力榜，形成 “登顶” 叙事。同时开放 API（$0.08/s）并接入自家应用与广告工具，意图把生成能力变成 Muse 的闭环创作与商业化入口。限额与计费细节（输入也计费）显示成本控制与容量管理仍是约束。整体是产品-评测-API 三位一体的快速发布，而非纯研究论文。

## 9. Open questions
- Arena 实时完整榜单、投票量、方法论与置信区间。
- Meta 系统卡或安全/水印评估细节。
- 消费者侧（Muse app）精确限额、重置规则与付费套餐差异。
- 实际生成延迟、失败率、长镜头一致性的独立大规模测试。
- Image 2 在 Arena 图像榜的成绩（Arena 帖称即将公布）。
- 与 Seedance、Kling、Gemini Omni、Grok Imagine 等在特定风格（物理、唇同步、文化）的对照。

## 10. Do not write yet
1. 从 “预览到正式” 的半年延迟看，Meta 如何用评测登顶弥补产品节奏。
2. 输入输出双计费 + 用户限额，如何影响 “多轮编辑” 的真实成本与可用性。
3. 把生成能力嵌入 Muse agent 与广告工具，是否比纯模型竞赛更关键。

（证据正文约 2800 字）
