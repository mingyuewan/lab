# PACK 2026-12-31 grok-5-beta-internal-benchmarks

## 0. Meta
- Seed URL / post id: https://x.com/elonmusk/status/2138440381725319215 (2026-12-31 01:01:31 UTC; ~24.6k likes / 1.9k reposts / 1.3k quotes / 3.1k replies / 1.4k bookmarks / ~1.25M views at capture)
- Mode: research
- Status: COMPLETE
- Time window: Primary event 2026-12-31 01:01 UTC announcement; prior Grok 5 mentions from Nov 2025 (Baron conference) through Dec 2026; official model history through Grok 4.7 (2026-09-21)
- What was skipped: No public model card, benchmark paper, or official xAI/SpaceXSI blog post on Grok 5 beta exists yet (as of 2026-12-31 morning). No independent third-party verification of the Tesla/SpaceX engineering scores. No view of any video demo attached to the seed post (none present).

## 1. Question
Elon Musk 于 2026-12-31 宣布新 Grok 模型在部分 Tesla/SpaceX 真实工程基准上已超过所有已公开发布的前沿模型，并因此将其命名为 Grok 5 且对部分用户开放 beta——该“超过”主张在官方文档与独立源中可核验到哪一层，参数规模与发布时间线与此前公开说法是否一致。

## 2. Timeline
- 2025-07-09: xAI 正式发布 Grok 4（与 Grok 4 Heavy），声称 Humanity's Last Exam 等基准领先。来源：x.ai/news/grok-4（已打开归档）、TechCrunch、Axios。
- 2025-11-14/17: Musk 在 Baron Capital 会议上称 Grok 5 将于 2026 Q1 发布，参数约 6 万亿（为 Grok 3/4 的两倍），原生多模态（文本/图像/视频/音频），并给出约 10% AGI 概率。来源：Benzinga、The Information、IBTimes 等独立报道（已交叉）。
- 2026-01-06: xAI Series E 博文明确“Looking ahead, Grok 5 is currently in training”。来源：https://x.ai/blog/series-e 与 spacexsi.com 对应页（已打开）。
- 2026-02 前后: SpaceX 收购 xAI，后续品牌演变为 SpaceXAI / SpaceX Super Intelligence (SpaceXSI)。来源：官方新闻与多篇报道。
- 2026-04 至 09: Musk 多次提及 6T/10T 训练中模型、Grok 4.x 系列滚动发布（4.5 于 07-08、4.6 于 08-12、4.7 于 09-21）。Grok 4.7 官方页无 Grok 5 参数或发布细节。来源：spacexsi.com/news/grok-4-7（已打开）、Epoch AI、多个模型追踪站。
- 2026-12-30 至 12-31: 部分用户与评论提及此前内部称 Grok 4.8。
- 2026-12-31 01:01 UTC: Musk 发主帖，宣布新模型在部分 Tesla/SpaceX 真实工程基准上超过所有公开前沿模型，“Makes sense to call it Grok 5”，并已对 select users 开放 beta 收集反馈。来源：种子帖。

## 3. Actors
- Elon Musk (@elonmusk)：xAI / SpaceX / Tesla 实际控制人，激励是展示内部模型进展、为 SpaceX IPO 叙事与产品差异化（工程数据优势）背书。声明无公开分数。
- xAI / SpaceXSI 团队：模型开发方。官方新闻页截至 2026-12-31 最新为 Grok 4.7（2026-09-21），无 Grok 5 公告。激励是按内部节奏发布，保留闭源与数据优势。
- Tesla / SpaceX 工程团队：提供“真实工程基准”数据源。激励是内部工具改进，非公开验证。未验证其与公开前沿模型的直接可比性。
- 独立观察者（Epoch AI、模型追踪站、Benzinga 等）：提供历史参数与发布时间线交叉。无当前基准数字。
- X 上的实践者与评论者：多数转述“超过所有公开模型”，少数指出“some”内部基准、无公开分数。

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
|----|-------|----------|--------------|------------|----------------|
| C1 | 新模型在部分 Tesla/SpaceX 真实工程基准上超过所有已公开发布的前沿模型 | 主帖原文 “exceeding all publicly released frontier models on some real-world Tesla/SpaceX engineering benchmarks” | 无官方模型卡、无分数、无方法论；Grok 4.7 官方页仅有 CursorBench/DeepSWE/EEBench 等公开对比，无 Tesla/SpaceX 工程专属公开分数 | low | xAI/SpaceXSI 发布带具体分数与任务定义的官方报告，或第三方独立复现 |
| C2 | 因此命名为 Grok 5（跳过 4.8 等中间版本） | 主帖 “Makes sense to call it Grok 5”；多条回复与转帖确认跳过 4.8 | 官方新闻时间线最新为 Grok 4.7 (2026-09-21)；无 4.8 正式发布记录 | med | 官方确认版本号与命名决策 |
| C3 | 已对 select number of users 开放 Grok 5 beta 收集反馈 | 主帖 “We have opened up usage of Grok 5 beta to a select number of users” | 无官方控制台公告、无 API 模型列表更新、无公开访问入口 | med | 官方 API 文档或控制台出现 grok-5 或 beta 入口 |
| C4 | Grok 5 参数规模约为 6 万亿（MoE） | 历史 Musk 发言（2025-11 Baron 会议）被多家媒体报道 | Benzinga、The Information、IBTimes、多个 2026 追踪文章交叉报道 6T；xAI 官方从未在博文中确认参数；April 2026 提及 6T 与 10T 同时训练中 | med | 官方模型卡公布参数或架构 |
| C5 | 此前目标为 2026 Q1 发布，后多次推迟 | 2025-11 Musk 称 Q1；后续报道称错过 Q1/Q2 | The Information (2025-11-14)、Benzinga、多篇 2026 文章一致记录推迟；当前 beta 出现在 2026-12-31 | high | 无（时间线已交叉） |
| C6 | 训练数据优势包括 SpaceX 全量工程数据 | Musk 历史发言（被 Gene Munster 等引用）及当前“Tesla/SpaceX engineering benchmarks”表述 | Series E 博文仅说 “Grok 5 is currently in training”；无官方量化数据量或与公开模型的对比方法 | low | 官方披露训练数据构成与基准构建方法 |
| C7 | 最新公开模型为 Grok 4.7（2026-09-21 发布，$2/$6 定价，500K 上下文） | 用户评论提及 4.7 仍是当前公开版 | spacexsi.com/news/grok-4-7 已打开：明确日期、定价、基准表（CursorBench 46.3% 等）；Epoch AI 与其他追踪站一致 | high | 无 |
| C8 | Grok 4 参数约 3T，Grok 5 为双倍 | 历史 Musk 表述被媒体转述 | 多篇独立报道（Benzinga 等）记录；官方 Grok 4 页未公开精确参数 | med | 官方确认 |
| C9 | 无公开第三方基准分数支持“超过所有公开前沿模型” | 回复与转帖多为转述，无分数 | 无公开 leaderboard 条目、无论文、无 repo 复现；Grok 4.7 在公开基准上并非全面领先 | high | 出现可复现的公开分数 |
| C10 | SpaceXSI 官方新闻页截至当日无 Grok 5 条目 | — | 已打开 https://x.ai/news 与 spacexsi.com/news：最新产品为 Grok 4.7 | high | 页面更新 |

## 5. X fieldwork
- 主帖结构：单帖声明（无线程扩展、无链接、无图表）。核心钩子是“超过所有公开前沿模型 + 命名 Grok 5 + beta 开放”。
- 作者历史：Musk 自 2025-11 起多次公开谈论 Grok 5 时间线与规模（Q1 2026、6T、10% AGI）。2026 年多次调整版本与训练规模说法。近期帖涉及 Grok 与 Anthropic 数据争议、Cybercab 等。
- 引用与反方：多数高互动转帖直接复述“超过所有公开模型”。少数指出关键词 “some”、内部基准不可独立验证、要求公开分数或开源。无明显强反方线程提供反证数字，主要为“show the numbers”。
- 专家邻域：实践者与观察者（如工程背景账号）讨论 Tesla/SpaceX 数据作为 RL 环境优势，但无具体分数。无 lab 研究员或独立 eval 组织在 24h 内提供可验证对比。
- 帖内链接：主帖无外链。转帖多直接引用主帖 URL。

## 6. Off-X fieldwork
- 官方：https://x.ai/blog/series-e 与 spacexsi.com 对应页（已打开）：“Looking ahead, Grok 5 is currently in training”。无进一步细节。
- 官方最新模型：https://spacexsi.com/news/grok-4-7（已打开）：2026-09-21 发布，明确 $2 input / $6 output，基准表（CursorBench 4.0 46.3%、DeepSWE v1.1 71.0%*、EEBench 64.0% 等），对比 GPT-5.6 Sol 与 Fable 5.1。无 Tesla/SpaceX 工程专属公开基准。
- 历史报道（独立源交叉）：Benzinga (2025-11-17) 与 The Information 记录 Baron 会议 6T 参数与 Q1 2026 时间线；后续多篇 2026 文章记录推迟。
- 模型追踪：Epoch AI、whatisthelatest.ai、llmlearner.com 等确认 Grok 4.7 为当前公开最新（截至 2026-12-31）。
- 无论文、无公开 repo、无第三方 leaderboard 条目覆盖本次内部工程基准。

## 7. Contradictions
- 时间线张力：2025-11 Musk 称 Grok 5 “in Q1 sometime” 2026；多源记录错过 Q1/Q2 目标；当前 beta 出现在 2026-12-31，既晚于早期目标又早于部分“仍在训练”的二次报道。
- 版本跳跃：官方公开线为 4.5 → 4.6 → 4.7；X 上出现“跳过 4.8 直接 5”叙述，但无官方 4.8 发布记录。
- 参数表述波动：Musk 曾说 6T（相对 Grok 3/4 的 3T）、后又提及 6T 与 10T 同时训练、以及不同 4.x 规模数字；官方从未确认。
- 验证缺口：主帖核心“超过所有公开前沿模型”仅依赖内部“some”基准；公开 Grok 4.7 在已发布基准上并非全面领先（例如 CursorBench 低于部分对比模型）。内部工程基准的任务定义、评分方式、与公开模型的可比性均未披露。
- 官方沉默 vs 创始人发言：SpaceXSI 新闻页无 Grok 5 条目，所有当前细节来自 Musk 个人帖。

## 8. Mechanism
事件由内部训练进展触发：xAI/SpaceXSI 持续在 Colossus 上训练下一代模型，并利用 Tesla/SpaceX 工程工作流作为 RL 与评估环境。当内部指标在部分任务上超过公开前沿模型时，创始人选择在 X 上直接命名为 Grok 5 并开放有限 beta，以收集反馈并塑造“工程数据优势”叙事。此机制依赖闭源内部基准（不可独立验证）、创始人个人传播渠道、以及 SpaceX 收购后品牌整合。公开基准（如 CursorBench）与内部工程基准的差异，构成了“超过”主张的核心不确定性来源。

## 9. Open questions
- 具体哪些 Tesla/SpaceX 工程任务构成“some real-world engineering benchmarks”？评分标准是什么？
- beta 用户规模、访问方式、反馈收集机制？
- 参数规模、架构（是否 MoE）、上下文窗口、知识截止的官方确认？
- 公开基准（SWE、CursorBench、FrontierMath 等）上的表现何时公布？
- 与 Grok 4.7 的关系：是否新预训练、增量 RL，还是完全新一代？

## 10. Do not write yet
- 角度 1：内部工程基准 vs 公开 leaderboard 的不可比性如何塑造“领先”叙事。
- 角度 2：SpaceX 数据作为潜在护城河的机制与验证门槛。
- 角度 3：版本跳跃与时间线调整对可信度的影响。

证据字数约 3200 字。Claim 表 10 行。矛盾节非空。关键官方页已 browse。