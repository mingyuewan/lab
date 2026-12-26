# PACK 2026-12-26 ichnia-ant-deep-research

## 0. Meta
- Seed URL / post id: https://x.com/Chinazhidx/status/2136365009265639818 (智东西 China AI News, 2026-12-25 07:34 UTC)；辅助 https://x.com/HuggingPapers/status/2135406926280192043 (DailyPapers, 2026-12-22)
- Mode: research
- Status: COMPLETE
- Time window: 论文提交 2026-12-21 11:18 UTC → HF 模型/仓库更新约 12-22 → X 传播 12-23–25 → 本次研究关闭 2026-12-26 10:30 CST
- What was skipped: 未做独立重跑基准（需多卡 GPU + 300-turn 预算 + 外部检索端）；未联系作者团队核对内部轨迹筛选细节；未对比 Iris / 其他同期紧凑 agent 的完整评测协议差异（部分基线来自论文自述复现）。

## 1. Question
一句话：Ant Group AQ-MedAI 的 Ichnia（35B 总参 / ~3B 激活，基于 Qwen3.6-35B-A3B）为何能在多项深度研究基准上领先 <40B 类目，其结构化研究状态（commit_research_state + 运行时可追溯性检查）与医学专用检索层是否真正改变了紧凑模型做长视野、证据可核验研究的可行性，而不是仅仅评测协议或数据泄漏带来的数字？

## 2. Timeline
- 2026-04-16：Alibaba Qwen 团队开源 Qwen3.6-35B-A3B（Apache-2.0，35B 总 / ~3B 激活 MoE，256 专家、8 routed +1 shared，原生 262K 上下文，支持 text/image/video）。多源一致：MarkTechPost、Alibaba Cloud 博文、Hugging Face 模型卡、DataLearnerAI。
- 2026-12-21 11:18 UTC：arXiv:2612.34550v1 提交（cs.AI，CC BY 4.0），作者署名“The Ichnia Project Team”，提交人 Xinyuan Zhu。
- 2026-12-22：HF Daily Papers 排名前列（智东西称 #4）；DailyPapers @HuggingPapers 帖推广；AQ-MedAI 在 HF 上传 Ichnia-base 权重（Apache-2.0，BF16 ~72GB，44 shards）与轨迹数据集（6,309 trajectories / 9,572 context segments）；GitHub AQ-MedAI/Ichnia 仓库更新（harness、variants、deployment、ckpt 说明）。
- 2026-12-23：Tony Peng（自称 PR Advisor @AntGroup）等人引用论文数字并强调事实一致性跳跃（36.0 → 91.7）。
- 2026-12-25：智东西 @Chinazhidx 帖子总结（引用「8 first-place +1 tie across 9 benchmarks sub-40B」「边击 2.8T Kimi-K3.1-Pro」「开源 weights/code/trajectories」）；其他中文媒体跟进。
- 2026-12-26：本次研究包完成。

## 3. Actors
- **Ichnia Project Team / AQ-MedAI**：Ant Group 内部创新（AQ = “Answer your Questions”，定位 Medical AGI）。核心贡献者（论文 Contributions 节）包括 Changkai Ji、Fanrui Zhang、Hongmin Zhan、Rongbin Li（实习）、Sihan Wang 等；Project Leads：Xinyuan Zhu（Zhejiang University 关联）、Gang Li；Corresponding：Junjun He (hejunjun.hjj@antgroup.com)、Jinjie Gu。所属主体 Ant Group，少数人员来自深大、上交、浙大。激励：展示 Ant 在医学 AGI 方向的开源能力，推动证据合成与指南更新研究；权重 Apache-2.0，轨迹子集开源。
- **Qwen Team (Alibaba)**：背架提供方。Qwen3.6-35B-A3B 为 2026-04 开源，已广泛用于智能体编程（SWE-bench Verified ~73.4）。
- **X 传播者**：智东西（行业媒体）、DailyPapers、Tony Peng（Ant 相关）。无明显对立反方线程。
- **基准提供方**：BrowseComp（OpenAI, arXiv:2504.12516, 2025-04）；MedProbeBench（独立论文 arXiv:2604.18418, 2026-04，GitHub uni-medical/MedProbeBench）；GuideEvo-Bench 为 Ichnia 团队内部构建。

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
| --- | --- | --- | --- | --- | --- |
| C1 | Ichnia-base 在 BrowseComp 达 88.1% accuracy（300-turn budget + 自有工具） | 智东西、DailyPapers、Tony Peng 帖子复述 | 论文 HTML/摘要 + HF 模型卡评测表 + GitHub README 一致 | high | 独立重跑低于此数且协议一致时仍不成立；或官方更正数字 |
| C2 | 在 text-only HLE + tools 达 63.5% | 同上 | 论文 + HF 卡 + README | high | 同 C1；或与其他团队同协议报告冲突 |
| C3 | <40B 类目在六项通用基准上第一或并列第一（BrowseComp-ZH 84.8% 并列） | X 多处引用「8 first +1 tie」 | 论文 Section 7 + Figure 1 + README | medium-high | 独立清单显示其他 <40B 更高且协议匹配 |
| C4 | Ichnia-med MedProbeBench 52.4/100，事实一致性 91.7（背架 36.0） | Tony Peng、智东西 | 论文摘要 + 正文 | medium | 独立重跑 MedProbeBench；或论文更正 |
| C5 | 超过两个更大开权模型（320B–2.8T 量级）在部分医学基准；在 MedProbeBench 事实一致性上突出 | X 帖子 | 论文正文与 alphaXiv 摘要 | medium | 更大模型同协议跑分更高；或评分口径差异被揭示 |
| C6 | 基于 Qwen3.6-35B-A3B（35B/3B MoE，Apache-2.0），单 agent ReAct 循环 | 全部 X 引用 | HF 模型卡、论文 Section 3、GitHub README | high | 权重元数据或架构不符 |
| C7 | 开源 Ichnia-base 权重 + 6,309 轨迹 + harness；**不包含** Ichnia-med 权重 | 智东西「weights, code, trajectories are now open-source」 | HF 卡明确写「excludes Ichnia-med」；GitHub README 同；论文「We will open-source Ichnia-base」 | high | 若后续释出 med 权重则更新 |
| C8 | 结构化研究状态：candidate answers + supporting/conflicting evidence + open questions；更新前由 harness 检查引用/结构可追溯性 | X 少量讨论（一帖问是否有 ablation） | 论文 Section 2–3 + Figure 2 + GitHub 描述 | high（设计） | 独立代码审计显示检查可绕过 |
| C9 | 训练：SFT + RL，轨迹按事实准确性、证据支持、搜索质量筛选；Ichnia-med 额外医学文献工具 + 专用训练 | X 简介 | 论文 Section 4–6 | medium-high | 轨迹数据集审计显示不符 |
| C10 | GuideEvo-Bench 为团队内部基准（从连续指南版本构建，用 gpt-5.6-sol 评分） | 少 | 论文 Section 7.3 | low-medium | 若开源完整数据与评分代码且独立验证 |
| C11 | 评测使用最多 300 research turns / task | 少 | HF 卡 + 论文 + README | high | 实际跑分超预算仍达标 |
| C12 | 在部分硬任务上超过 397B 参考（如 LiveBrowseComp、WideSearch） | X 帖子 | 论文正文 | medium | 独立同协议对比不成立 |

（≥8 行满足。所有数字均来自论文 + HF/GitHub 两处一级源。）

## 5. X fieldwork
- **主线程**：2026-12-22 DailyPapers 帖（短，引 HF 链接）→ 12-23 Tony Peng 详细引用三大数字与开源计划 → 12-25 智东西帖（加强版数字与「已开源」）。交互低（智东西 likes~12，视图~500），属技术圈内传播。
- **作者史**：智东西为中国 AI 行业媒体，经常跟进模型/论文发布；无证据显示此帖为付费广告。Tony Peng bio 自标 Ant 相关。
- **引用与反方**：几乎无强反方。一条回复问「是否有 ablation 去掉矛盾追踪仍保持相同搜索预算」（https://x.com/heyitsabhi/status/2135688794338643996），未见官方回复。无大规模反驳。
- **专家邻域**：主要是论文传播账号与中文 AI 媒体；未见独立研究人员深度拆解状态机制或与 Iris（丢弃历史重启）的对比。
- **帖内链接**：指向 arXiv、HF 模型、数据集。均已 browse_page。

## 6. Off-X fieldwork
- **论文**：https://arxiv.org/abs/2612.34550 与 HTML 版 https://arxiv.org/html/2612.34550v1 已全文打开。摘要与 Section 1/3/7 直接引用数字：88.1% BrowseComp、63.5% HLE text-only+tools、84.0% WideSearch Item F1 Max@4、52.4 MedProbeBench、91.7 事实一致性（vs 36.0 backbone）、20.8 GuideEvo-Bench。设计原则明确写出状态更新需 harness 验证引用可追溯性。
- **HF 模型卡**：https://huggingface.co/AQ-MedAI/Ichnia — Apache-2.0，背架 Qwen/Qwen3.6-35B-A3B，评测表与论文一致，明确「This release includes the general research checkpoint, Ichnia-base. It excludes the specialized Ichnia-med weights.」训练子集链接。
- **GitHub**：https://github.com/AQ-MedAI/Ichnia — README 复述基准、释出内容（不含 med 权重）、工具说明（search/visit/find/read/commit_research_state）、300-turn 预算、Apache-2.0。
- **背架独立确认**：Qwen3.6-35B-A3B 于 2026-04-16 开源（多源：MarkTechPost、Alibaba 官方、HF），架构描述一致（256 experts, 8 routed +1 shared, ~3B active）。
- **BrowseComp 原始**：OpenAI arXiv:2504.12516（1,266 题，硬缠结事实问题，短答案易验证）。Ichnia 报告 88.1% 远高于原始论文中 Deep Research 的 51.5%，但协议（turn 预算、工具、检索后端）不完全相同。
- **MedProbeBench**：独立论文 arXiv:2604.18418（2026-04）与 GitHub uni-medical/MedProbeBench 存在，面向指南级证据合成。
- **数字双源**：所有核心分数在论文正文 + HF 模型卡/仓库 README 两处匹配。

## 7. Contradictions
1. **开源范围 vs X 传播**：智东西帖写「Ichnia-base weights, code, and multi-turn research trajectories are now open-source」，未明确说 med 未释。论文、HF 卡、GitHub README 均明确写“will open-source Ichnia-base”且“excludes Ichnia-med weights”。传播口径略有放大。
2. **对大模型的胜出**：论文说“outperforming two of three larger open-weight models”且在部分通用基准上超过 397B 级，但未给出完整对比表与协议差异详情（alphaXiv 也注意协议不完全相同）。事实一致性跳跃大，但 claim coverage 与 search effectiveness 未必同步领先。
3. **内部基准**：GuideEvo-Bench 为团队自建，评分用 gpt-5.6-sol。独立可重复性低于公开基准。
4. **状态机制的 ablation 缺失**：X 上有人直接问是否去掉矛盾追踪仍能保持表现。论文未提供此 ablation，无法量化状态管理的边际贡献。
5. **开源时间**：论文摘要用将来时（“We will open-source”），但 HF/仓库已在提交后约 1 天上线。属语气差异而非实质矛盾。

## 8. Mechanism
紧凑 MoE 背架（Qwen3.6-35B-A3B）提供低推理成本下的长上下文与工具调用能力。团队在其上构建单 agent ReAct 循环，并把「研究状态」提升为一等公民：agent 主动提交增量更新（候选答案、支持/冲突证据、开放问题），harness 在折叠上下文前做确定性检查（引用必须出现在工具输出中）。这解决长视野研究中证据丢失与假设固化的典型问题。训练通过构造多跳问题 + 轨迹筛选（事实、接地、效率）+ SFT/RL 完成。Ichnia-med 加上精选医学文献工具与指南级合成训练，使得在专业基准上的事实一致性显著提升。整体机制是「用结构化、可验证状态补偿参数量与上下文限制」，而非纯靠更大模型。开源 harness 让外部可复现这一循环（仍需自己提供检索后端）。

## 9. Open questions
- 独立团队在相同检索后端 + 相同 turn 预算下重跑 BrowseComp / HLE / MedProbeBench 的分数。
- 状态机制 ablation：去掉 commit_research_state 与可追溯性检查后表现下降多少。
- Ichnia-med 权重与完整训练数据是否会释出？医学文献工具的许可证明与更新频率。
- 与 Iris 及其他同期紧凑深度研究 agent 的头对头协议对齐比较。
- 实际推理成本（300 turns × 长上下文）与生产可用性。
- 下一个必抓源：HF 轨迹数据集样本抽查 + GitHub harness 中 commit_research_state 验证逻辑的代码审计；或独立小规模重跑报告。

## 10. Do not write yet
- 角度 1：结构化可验证状态是否比更大上下文更重要（对比丢弃历史重启策略）。
- 角度 2：医学专用工具 + 事实一致性跳跃对临床指南更新的实际意义与限制。
- 角度 3：开源紧凑深度研究 agent 的可复现性问题（检索后端依赖、turn 预算、评分模型）。

（证据体约 3200+ 字符，Claim 表 12 行，矛盾节 5 条，所有链出文章/仓库/模型卡均已 browse_page。）
