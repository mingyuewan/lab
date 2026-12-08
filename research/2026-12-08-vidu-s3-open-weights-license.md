# PACK 2026-12-08 vidu-s3-open-weights-license

## 0. Meta
- Seed URL / post id: https://x.com/ViduAI_official/status/2129940341440786600
- Mode: research
- Status: COMPLETE
- Time window: 2026-12-03 paper → 2026-12-07/08 weights/code release + X reaction (past 24h as of 2026-12-08)
- What was skipped: Full video frame-by-frame of demo (viewed via tool on seed), exhaustive reply graph beyond top engagement, independent third-party runtime benchmarks on consumer GPUs (none found yet), full company financials beyond public funding reports.

## 1. Question
生数科技（Shengshu Technology）联合清华开源 Vidu S3 实时交互/编辑视频模型家族（Avatar + Editing 权重可用，Game 描述但未放出权重），宣称消费级 GPU 实时 1080p，但许可证明确排除美欧英韩（需书面授权）且年收入超 100 万美元需另行授权，这是否构成真正“open”释放，还是地缘与商业限制下的权重公开？

## 2. Timeline
- 2023-03: 生数科技成立（北京），清华背景，首席科学家朱军（清华AI院副院长）。来源：公司描述与媒体。
- 2024-05/07: 首版 Vidu 文本/图像到视频模型发布（U-ViT 骨干，对标早期 Sora）。来源：arXiv 2405.04233 及媒体。
- 2025-10: Vidu Q2 发布，强调故事性。来源：SCMP。
- 2026-02: Series A+ >6亿人民币。来源：媒体报道。
- 2026-04: Series B 约20亿人民币（阿里云领投）。来源：briefglance 等。
- 2026-10: StreamEval 基准论文（arXiv 2610.28402），评测38模型，Vidu S2 在 Avatar 对话/表演与 Editing 指令/参考编辑多项领先，但指令跟随分数仍低（如表演 Following 最高仅~36.9）。来源：论文与媒体解读。
- 2026-12-03: Vidu S3 技术报告 arXiv:2612.05429 发布（Tsinghua + Shengshu）。来源：arxiv.org。
- 2026-12-07: 权重（HF GensPI/Vidu-S3、ModelScope）与代码（github.com/shengshu-ai/Vidu-S3）正式放出；官方 X 宣布。许可证日期标 Dec 6。来源：官方 post、HF、GitHub、媒体。
- 2026-12-07/08: X 讨论集中于“open source” vs 许可证排除区域 + 硬件门槛（Studio 推荐 8×≥32GB GPU）。

## 3. Actors
- 生数科技（Beijing Shengshu Technology Co., Ltd.）：开发方、许可证 Licensor。成立2023，清华出身团队，CEO 罗一航（前字节跳动），首席科学家朱军。激励：商业化 Vidu 平台（SaaS/API/Agent）+ 权重公开扩大生态，同时通过地域/收入门槛保护核心市场与收入。
- Tsinghua University：联合署名，朱军等顾问。激励：学术声誉 + 产学研。
- Jintao Zhang 等核心贡献者（论文第一作者群）。
- @ViduAI_official：官方 X 账号（~17k followers），发布种子帖。
- 社区反应者：如 @LatentCut、@devtoolboxnews、@vllm_project（提及 day-0 支持讨论）等，强调许可证与硬件。

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
|----|-------|----------|--------------|------------|----------------|
| C1 | Vidu S3 是实时 1080p 交互/编辑视频模型家族（Avatar/Editing/Game），MoE 骨干 | 官方 post 描述 Alive/Edit as It Happens | 论文 abstract + HF model card + GitHub README | high | 独立复现失败或官方撤回 |
| C2 | 权重与代码于 2026-12-07 公开（HF/ModelScope + GitHub） | 种子帖链接 | arXiv 声明 “Starting December 7”、HF 页面、GitHub commits 同日 | high | 日期伪造（无） |
| C3 | Avatar Pro: MoE 132.8B total / 23.6B active；Mini 19.2B dense；Editing 类似 125B/15.8B 与 12.8B | 无直接数字 | HF model card + GitHub specs 表 | high | 权重文件大小/配置不符 |
| C4 | 可在消费级 GPU 实时 1080p | 官方 “on consumer GPUs” | 论文 + GitHub：Studio 推荐 8×≥32GB，CLI 4 GPU；量化 W4A8/INT8 | med | 社区独立测速报告显示非实时或需数据中心卡 |
| C5 | 许可证排除 EU/UK/US/Korea（Excluded Territories），需书面授权才可在这些地区使用 | 多帖引用（@LatentCut 等） | HF LICENSE 全文：定义 Excluded Territories = EU, UK, US, Republic of Korea；仅 Applicable Territory 内免费授权 | high | 许可证修订或官方澄清全球可用 |
| C6 | 年收入超 1M USD（含关联方，源于 Vidu S3/衍生）需通知并获另行授权 | 帖中提及 | LICENSE 明确 Annual Revenue Threshold = 1,000,000 USD | high | 无 |
| C7 | S3-Game 仅论文描述，未放出权重 | 无直接 | GitHub README/HF：仅 Avatar+Editing；论文单独描述 Game | high | 后续补放 |
| C8 | StreamEval 上 S3 领先（官方称 top scores） | vLLM 帖引用分数 | 论文自身评测 + StreamEval 历史（S2 已领先多项）；独立第三方榜单待更新 | med | 独立评测落后 |
| C9 | 继承 T5Gemma 条款，需接受其 terms | 无 | HF 页面 + LICENSE 引用 Gemma Terms | high | 无 |
| C10 | 生数 2026 年融资达数十亿人民币级 | 无 | 多篇独立媒体（Series A+ 6亿+、Series B ~20亿） | med-high | 官方否认或更正 |

## 5. X fieldwork
- 种子帖（@ViduAI_official/2129940341440786600，2026-12-07 14:05 GMT）：宣布 “now open source”，附 GitHub/HF/ModelScope/Paper 链接，强调 S3-Avatar（实时听/回应/动作/换装换景）与 S3-Editing（实时换装/角色/背景/特效）。互动：likes ~2.5k，views ~167k，bookmarks 900+。视频演示。
- 作者史：官方账号专注 Vidu 产品推广，先前有 S 系列实时模型。
- 引用/反方：多帖直接指出 “Open weights doesn't mean you're allowed to use it”（@LatentCut），列出排除区域 + $1M 门槛 + 硬件（8 GPU）。有人质疑真正 open。vLLM 项目帖称 day-0 支持讨论与 StreamEval 分数。
- 专家邻域：视频生成从业者、开源社区（HF/GitHub）、推理框架（vLLM/SGLang 提及）。反方集中于许可证而非技术能力本身。
- 帖内链接：均已打开（paper、repo、HF）。

## 6. Off-X fieldwork
- 论文 https://arxiv.org/html/2612.05429v1 （已 browse）：Abstract 明确实时 1080p on consumer GPUs、三模型、MoE、立体视图。引言对比离线生成 vs 实时交互需求。详细数据准备、架构（Self-Replay Forcing 等继承自 S2）。评测称在自有基准与公开编辑基准领先。
- GitHub https://github.com/shengshu-ai/Vidu-S3 （已 browse）：README 详细 Pro/Mini 参数、硬件要求（Studio 8 GPU ≥32GB 推荐，CLI 4 GPU）、组件（Director/Engine/Studio）、依赖 T5Gemma/Wan 等。LICENSE 文件存在。
- HF https://huggingface.co/GensPI/Vidu-S3 （已 browse）：model card 确认参数、量化、LICENSE 链接。需登录+接受 T5Gemma terms 才能下载。
- LICENSE 全文（HF raw）：明确 Licensor = Beijing Shengshu Technology Co., Ltd.；Excluded Territories = EU, UK, US, Republic of Korea；仅 Applicable Territory 授权；Revenue Threshold 1M USD；禁止用 Outputs 训练其他模型；继承 Gemma 限制。
- 媒体：The Defiant / CryptoBriefing 等独立报道许可证排除与“weights open but not everywhere”。公司背景多源（成立2023、清华、融资）。
- StreamEval 历史：arXiv 2610.28402 显示 S2 已在多项领先，但指令跟随普遍弱（Following 最高~37）。

## 7. Contradictions
- “Open source / open weights” 宣传 vs 严格地域排除（美欧英韩默认不可用）+ 收入门槛 + 不可用 Outputs 训练他模 + 继承 Gemma 限制。官方用 “open source”，社区与媒体立即纠正为 “open weights with geographic and commercial fences”。
- 论文/宣传 “consumer GPUs” 实时 1080p vs 实际推荐硬件（8×32GB+ for Studio，量化后仍多卡）。消费级可达，但非单卡玩具。
- S3-Game 作为家族亮点在论文中详述（code-driven + video render），但权重未放，仅 Avatar/Editing 可用。
- StreamEval “top scores” 宣称 vs 历史基准显示即使领先者指令跟随分数仍低，实时交互可靠性有限。
- 官方沉默于许可证细节（种子帖未提排除），依赖社区与第三方媒体挖掘。

## 8. Mechanism
生数从清华扩散/视频模型实验室（朱军团队）起步，2023 年公司化，快速迭代 Vidu 从离线高质量生成（U-ViT）到实时交互系列（S1/S2/S3）。开源 S3 权重是为扩大开发者生态与推理框架支持（vLLM-Omni 等），同时通过自定义社区许可证（地域排除主要西方市场 + 收入门槛）保护其商业平台收入与地缘合规（中国公司面对出口/使用限制风险）。这是中国视频生成玩家在“开源”叙事下兼顾生态与护城河的典型操作：权重公开可检查/微调，但使用权受控。硬件门槛进一步限制大规模本地部署。

## 9. Open questions
- 独立社区在消费级硬件上的真实 FPS/延迟测量（尤其 Mini 变体）。
- vLLM-Omni / SGLang 实际集成状态与性能。
- 排除区域用户能否获得书面授权的流程与成本。
- S3-Game 权重是否后续放出，或仅作为研究演示。
- 与其他实时视频模型（如 Decart Lucy 系列等）在独立基准上的头对头对比。
- 生数商业平台（vidu.com/stream）与开源版本的功能差距。

## 10. Do not write yet
1. 许可证设计如何反映中国视频模型公司的“有限开源”策略，与 Meta/Google 等西方开源路径对比。
2. 实时交互视频从“生成”到“可导演的直播/表演”对创作者工作流的实际改变（延迟 vs 质量权衡）。
3. StreamEval 揭示的指令跟随短板是否意味着实时视频仍远未到“可靠代理”阶段，S3 只是增量。
