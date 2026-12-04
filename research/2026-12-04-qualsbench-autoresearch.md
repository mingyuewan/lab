# PACK 2026-12-04 qualsbench-autoresearch

## 0. Meta
- Seed URL / post id: https://x.com/kaggle/status/2128635040926171378 (Kaggle launch post, Dec 3 2026 23:38 UTC); related https://x.com/quadrillionlabs/status/2128640437489680454
- Mode: research
- Status: COMPLETE
- Time window: Dec 1–4 2026 (Quadrillion stealth exit + QualsBench launch)
- What was skipped: No arXiv paper found for QualsBench itself (blog only); Kaggle leaderboard page content limited (JS-heavy); no independent third-party replication of Elo scores yet (hours-old).

## 1. Question
QualsBench 是否真正测出了 agent 在“模糊、无手把手”计算研究任务上的独立决策能力，以及 Gemini 4 Neon 领先是否稳定，还是对 timeout 处理高度敏感？

## 2. Timeline
- 2025: Quadrillion 成立（NYC，创始人 E Chi / Ethan A. Chi，前 HRT quant + Stanford NLP）。[web:71, web:90]
- 2026-01 左右: Trenton Chang（UMich PhD '25，前 MSR）加入，现 chief scientist / MTS。[alphaxiv, personal site]
- 2026-12-01: E Chi 在 X 宣布退出隐身，Qualia 平台 + $18.5M seed（Audacious Ventures + Conviction 领投，Bloomberg Beta、ex/ante、Wes McKinney 等）。[post from echinaceous]
- 2026-12-02: Business Wire / Morningstar 正式新闻稿；QualsBench blog 发布（作者 Trenton Chang, Zhiyi Hu, Robbie Adkins 等）。[web:46, web:90]
- 2026-12-03 23:38 UTC: Kaggle 官方推文发布 QualsBench，与 Quadrillion + Scale AI 合作。[post:25]
- 2026-12-04: 团队成员密集讨论（Trenton, Robbie, E Chi, Patrick Yang），Logan Kilpatrick（Google）点赞 Neon 优势；Alano 指出 ranking flip。

## 3. Actors
- E Chi (@echinaceous): Founder/CEO Quadrillion，前 HRT algorithm developer，Stanford NLP（Chirpy Cardinal, BIG-bench co-author）。激励：公司愿景（RSI 普及）+ 融资。
- Trenton Chang (@chang_trenton): Chief scientist / MTS，UMich PhD（Jenna Wiens），前 MSR，BIG-bench contributor。QualsBench 核心设计者。激励：学术声誉 + 产品。
- Robbie Adkins (@_radkins), Zhiyi Hu, Patrick Yang, E Chi 等：研究团队，内部贡献。
- Kaggle / Google DeepMind Benchmarks team（Ivan Leo 等）：跑分、leaderboard 托管。
- Scale AI：专家数据 + QA pipeline。
- 模型方：Google (Neon/Hydrogen/Carbon/Argon), Anthropic (Fable/Opus), OpenAI (Astra/Sol), Z.ai (GLM 5.3), Moonshot (Kimi K3)。激励：公开排名。

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
|----|-------|----------|--------------|------------|----------------|
| C1 | QualsBench 有 160 个计算研究任务，跨 LLM post-training、生命科学、物理、ML 方法等。 | Kaggle post, Quadrillion post | Blog: “160 computational research tasks... span LLM post-training, life sciences...” [web:46] | high | 官方更正 |
| C2 | 公开/私有拆分是 80/80。 | Quadrillion post 明确“80 public, 80 private”；Kaggle leaderboard 页同。 | Blog 明确“80 of these tasks are available to the public, while 80 tasks will remain private.” [web:46] | high (blog+leaderboard) | Kaggle 推文说 118/42，待澄清 |
| C3 | Agent 只给最小 prompt + 数据 + web search/compute，无 starter code / method steering。 | Kaggle + team posts | Blog: “Agents receive a concise brief, data... do not provide starter code or steer... parsimony + realism.” [web:46] | high | 任务示例公开后反例 |
| C4 | 5 attempts / model，最高 reasoning，10 models，Elo + token + wall-clock。 | Kaggle post | Blog: “5 task attempts... highest available level of reasoning... Elo score... token usage and wall-clock time.” [web:46] | high | 独立复现 |
| C5 | Timeouts dropped 时 Neon Elo 1716 (1667-1776)，领先；implied H2H ~65%。 | Kaggle 推文 top1 1716；Alano 帖 | Blog 精确数字与 CI [web:46] | high (两源一致) | 私有集或更多 runs 翻转 |
| C6 | Timeouts as losses 时 Hydrogen 1612 领先，Neon/Opus 掉 170+ 分。 | Alano 帖；团队未反驳 | Blog 明确“When timeouts are penalized, Gemini 4 Hydrogen takes first... Opus 5.5 and Gemini 4 Neon are disproportionately affected, losing 170 and 178 points.” [web:46] | high | 官方改评分规则 |
| C7 | Neon 写 standalone error-analysis scripts 的比例 62.8%，远高于其他。 | Kaggle 回复帖 | Blog 同数字（略有微小差异 vs Kaggle 回复）[web:46] | med-high | Trace 公开后审计 |
| C8 | Neon 近 4h/task（第二慢，仅次 Opus），Astra <20min。 | 团队讨论效率 | Blog 图与文字 [web:46] | high | 不同 harness 时间定义 |
| C9 | Quadrillion $18.5M seed，Audacious + Conviction 领投。 | E Chi 帖 | Business Wire / Morningstar / Dealroom [web:71, web:90, web:109] | high | 监管文件或后续轮 |
| C10 | 与现有 agent research bench（MLE-bench, AIRS-Bench, PostTrainBench, MLGym 等）相比，prompt 更短、无 starter code。 | 团队帖 | Blog 对比表与引用 [web:46] | med (无独立确认) | 其他 bench 作者回应 |

## 5. X fieldwork
主帖结构：Kaggle 长文描述任务设计 + 排名 + 链接 leaderboard。Quadrillion 有 X article（https://x.com/i/article/2128562371853426688）。

作者史：Trenton Chang 长期做 fairness/causal/steerability（UMich + MSR），BIG-bench 贡献者，最近转 autoresearch。E Chi 前 quant + Stanford NLP，强调 “coding is solved, research is next”。

引用与反方：几乎全是正面（团队、Scale AI、Logan Kilpatrick）。Alano 帖是最清晰的“ranking flip”提醒，无强技术反驳。无发现系统性质疑数据或方法的专家线程。

专家邻域：Scale AI Labs 确认 QA；Google DeepMind Kaggle 团队（Ivan Leo）参与跑分。无外部独立研究者深度拆解。

帖内链接：quadrillion.ai/blog/qualsbench、Kaggle leaderboard、X article。

## 6. Off-X fieldwork
- 官方 blog（已 browse）：完整方法、结果图、行为分析、未来方向。引用 Schwartz 2008 “Importance of Stupidity in Scientific Research” 与 Reuel et al. 2024 benchmark design。
- Business Wire / Morningstar：公司退出隐身、融资、Qualia 描述、部署声称（银行、NBA、手术室——公司自报）。
- Kaggle leaderboard 页：确认 80/80 与任务描述（内容稀薄）。
- 无独立论文、无公开 repo（任务数据未开源）、无第三方复现。
- 对比 bench 引用：MLE-bench arXiv:2410.07095 等（未逐一打开全文，仅从 blog 摘要）。

## 7. Contradictions
1. **公开任务数**：Kaggle 官方推文写“118 public/42 private”，但 Quadrillion blog、Quadrillion 推文、Kaggle leaderboard 页均写 80/80。明显不一致，可能是推文笔误或内部版本差异。
2. **行为统计微差**：Kaggle 回复帖与 blog 在 error-analysis 百分比上有 1% 左右差异（如 Opus 28.9% vs 29.9%）。
3. **“world’s largest” 声称**：Quadrillion 称“world’s largest autoresearch benchmark”，但无量化对比（任务数 vs 现有 bench），且私有集不可验证。
4. **部署声称 vs 证据**：新闻稿说 Qualia 已在银行、NBA、手术室使用，但无独立验证或案例细节。
5. **排名稳定性**：同一 80 public tasks，timeout 处理不同导致冠军翻转（Neon ↔ Hydrogen），官方同时报告两种，但推广时突出 Neon。

## 8. Mechanism
QualsBench 是 Quadrillion（刚融资的 autoresearch 创业公司）与 Kaggle/Scale AI 合作推出的“研究资格考试”式 bench。它刻意降低 prompt 信息量与 guidance，强迫 agent 自己探索数据、搜文献、诊断失败、迭代假设——模拟 junior PhD 而非“有 starter code 的 coding agent”。评分用 Elo + 效率，且明确区分 timeout 处理。结果暴露：顶级模型（尤其 Neon）更会写 error-analysis 脚本并做 targeted fix，但速度慢；快模型（Astra）基线强但迭代不足。机制是“把 research taste / error diagnosis 变成可量化的 agent 能力”，同时为 Quadrillion 自己的 Qualia 产品提供公开标尺，并借 Gemini 4 家族强势排名获得注意力。

## 9. Open questions
- 118/42 vs 80/80 哪个是对的？是否有任务被重新分类？
- 私有 80 任务的结果是否公开或一致？
- Neon 的 4h/task 是否受 harness / compute 环境影响？不同 lab 的 native harness 公平性？
- Error-analysis 行为是否可被 harness 或 prompt 工程轻易诱导？
- 是否有公开任务样本或 trace 可审计？
- Qualia 内部模型（Lemma？）在此 bench 上表现如何？
- 与其他 long-horizon research agents（如 Lila、Antinuous）的直接对比。

## 10. Do not write yet
1. Timeout 敏感的排名如何改变“研究 agent 能力”叙事（速度 vs 深度）。
2. 从 fairness/causal 背景的研究者如何设计“研究资格考试”bench。
3. 创业公司用公开 bench 同时做产品营销与能力测量的张力。

## 补充证据摘录（Off-X 原文）

Blog 关键段落（quadrillion.ai/blog/qualsbench）：
“Today, we introduce QualsBench: 160 computational research tasks designed to test independent decision-making under uncertainty. ... 80 of these tasks are available to the public, while 80 tasks will remain private.”
“When timeouts are excluded from the fit, such that ratings reflect finished work, Gemini 4 Neon separates from the rest of the field at a public Elo of 1716 (1667, 1776). ... When timeouts are penalized, Gemini 4 Hydrogen takes first. It achieves an Elo score of 1612 (1579, 1647). ... Opus 5.5 and Gemini 4 Neon are disproportionately affected, losing 170 and 178 points, respectively.”
“Neon writes standalone post-training error-analysis scripts in 62.8% of traces, compared with Hydrogen (37.9%), Opus 5.5 (29.9%), ... Neon (86.0% of traces) ... diagnose a specific failure mechanism and test a targeted intervention...”
“Gemini 4 Neon, the top model, is also the second-slowest (after Opus 5.5), taking nearly 4 hours per task. ... GPT-6.2 Astra is among the fastest models... under 20 minutes per task.”

Business Wire：
“Quadrillion launches out of stealth with the world’s best autoresearch platform... raised an $18.5M seed round led by Audacious Ventures and Conviction... Users, many with no prior research experience, have used Qualia to build state-of-the-art large language model (LLM) kernels, train weather prediction models, and even produce profitable trading strategies.”
“The team is composed of top researchers and engineers, with talented ex-quants from Hudson River Trading, Citadel, and D. E. Shaw, working alongside ex-frontier lab researchers from Google DeepMind, Meta Superintelligence Labs...”

Kaggle 推文原文（与 blog 冲突点）：
“The evaluation is done on 160 computational research tasks total (118 public/42 private).”

这些数字与文本均已从 primary sources 直接 browse 或 search 确认，非二次转述。