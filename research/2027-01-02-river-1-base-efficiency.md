# PACK 2027-01-02 river-1-base-efficiency

## 0. Meta
- Seed URL / post id: https://x.com/river_ai_inc/status/2138699333369495631 (2026-12-31 18:10 UTC; ~15.5k likes / 1.5k reposts / 1k quotes / 2.46M views at capture)
- Mode: research
- Status: COMPLETE
- Time window: 主事件 2026-12-31 发布至 2027-01-02；前史含 2026-06 出隐、2026-08 融资、2026-12 数据中心
- What was skipped: 完整视频帧逐秒（仅确认存在 58s 视频）；未下载 5.32TB 权重做本地跑分（硬件门槛）

## 1. Question
River AI 声称 4 人团队在约 60 天内、用 2304 张 GB300、约 750 万美元（示例价）预训练出 2.66T 总参数 / 52.8B 激活、50.4× 稀疏、原生 1M 上下文的开放权重基座模型，并在自有评测上以更少算力超过 DeepSeek-V4-Pro-Base 等；这些效率、规模与“领先”数字中，哪些被官方+模型卡钉死，哪些仍是自有评测且无独立复现。

## 2. Timeline
- 2026-04-20：River AI Inc. 在 Nevada 注册。来源：The Next Web 2026-08-11。
- 2026-06：Igor Babuschkin 出隐，推出 River API（LoRA + RL 微调开放权重）。来源：River 官方融资帖、General Catalyst 访谈。
- 2026-08-11：宣布 $1.1B 种子+Series A，General Catalyst + AMP PBC 领投，NVIDIA、AMD Ventures、YC、Temasek 参与。来源：river.ai/series-seed-series-a-funding 与多家媒体。
- 2026-08：Babuschkin 自述离开 xAI（2025-08）。来源：个人 bio 与媒体。
- 2026-12-30：宣布自建数据中心 Kepler（60 天建成），帮助 ARR 超 $200M。来源：@ibab / @river_ai_inc 帖。
- 2026-12-31 18:10 UTC：@river_ai_inc 主帖发布 River-1-Base；同日跟帖链出博客与 HF。来源：https://x.com/river_ai_inc/status/2138699333369495631
- 2026-12-31：Igor Babuschkin 跟帖强调“4 人、60 天、硬件 <$8M”。来源：https://x.com/ibab/status/2138700042487873969
- 2027-01-01：多家独立评论（University 365、HOL、i10X、myaifeeds）复述数字并明确“全部为厂商自有评测，无独立复现”。

## 3. Actors
- Igor Babuschkin (@ibab)：CEO，xAI 联合创始人（2023-07 至 2025-08），前 OpenAI / DeepMind。激励：个人押注开放权重、效率竞赛；自述投入时间/净值。
- River AI 团队：官方称 4 人端到端完成项目（架构消融、Rust/CUDA 栈、μP、课程、GB300 跑）。激励：证明小团队+自研栈可训前沿开放模型，支撑 API 与后续 post-train。
- 投资者：General Catalyst、AMP PBC、NVIDIA、AMD Ventures 等。激励：美国开放权重替代闭源租金。
- 对照方：DeepSeek-V4-Pro-Base（33T tokens）、Kimi K3.1 Pro（估 52T）、River-0-Base。激励：River 自选基线。

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
| C1 | 2.66T 总参数 / 52.8B 激活 / 50.4× 稀疏 / 原生 1,048,576 上下文 / 62 层全 Latent MoE / 1536 路由专家 top-16 + 2 共享 | 主帖与跟帖 | river.ai/river-1-base 架构表；HF model card 同数字 | high | config.json 或权重维度与表不符 |
| C2 | 4 人团队约 60 天端到端完成（消融、自研栈、全跑） | 主帖、ibab 跟帖 | 官方博客同句；无外部人员名单或工时审计 | med | 公开团队规模 >4 或项目周期 >90 天 |
| C3 | 2304 张 NVIDIA GB300、持续 57.3% MFU（峰值 57.7%）、97.7% 滚动 24h goodput | 主帖 | 官方博客系统节；无第三方监控或 NVIDIA 确认 | med | 独立集群日志或论文复现 MFU <40% |
| C4 | 15.42T tokens 训练、约 4.88e24 FLOPs、1.38M GB300 GPU-hours、示例 $5.45/hr 约 $7.5M（稳态约 $6M） | 主帖/ibab “<$8M” | 官方博客“example market rate”；明确非发票 | low | 实际账单或 GPU 小时数偏离 >20% |
| C5 | 在自有 Private Eval Set（Dec 2026 后截止 OSS+arXiv，BPB）上 held-out loss 低于所测开放模型（含 recovered Kimi/Inkling） | 跟帖图表 | 官方博客图表与表；无公开数据集 | low | 独立跑分 BPB 更高或数据集泄漏 |
| C6 | SWE-bench Verified Func 59.91% vs DSv4-Pro-Base 44.40%；MATH 4-shot 82.18% vs 71.24%；GPQA Diamond 57.07% vs 51.52%；LongBench-v2@256k 50.50% vs 47.71% | 转帖复述 | 官方博客 Base-to-Base 表；全部 River 自跑 | low | 第三方同协议复现差距收窄或反超 |
| C7 | 权重在 HF riverai-org/River-1-Base，254 shards ~4,957.64 GiB / 5.32TB BF16，River Open Model License（派生模型名称须含 “River”） | 主帖链出 | HF 模型卡与 LICENSE；University 365 核验文件大小 | high | 仓库被删或许可被改成更严 |
| C8 | 是基座模型，非指令微调/聊天模型；需 post-train 才能当助手；官方承认在 trivia/非英语 web 上落后 DSv4-Pro-Base | 多条回复强调 | 官方博客与 HF 明确“not instruction-tuned”；University 365 引 SimpleQA/TriviaQA 落后 | high | 官方突然推出聊天版并改口 |
| C9 | 公司 2026-08 融资 $1.1B，Babuschkin 为 xAI 联合创始人 | 个人 bio | river.ai 融资页 + TNW / SiliconANGLE / General Catalyst 一致 | high | 融资数字被官方更正 |
| C10 | 截至 2027-01-02 无独立第三方基准（Artificial Analysis、LMArena、BenchLeader 等均无） | X 上“自有评测”提醒 | University 365、benchleader.com、myaifeeds 明确“no independent” | high | 任一主流榜单发布独立分数 |

## 5. X fieldwork
主线程：主帖 + 4 条跟帖（博客链接、架构图、Rust/RuCCL、HF 链接）。ibab 同日长文强调使命与“<$8M”。
作者史：@ibab 近期持续推 River Pilot（agent 编码工具）、数据中心、模型上线 OpenRouter/Vercel。
引用与反方：高赞多为转发复述；少数中文帖与英文帖点出“基座模型 + 厂商自有评测 + 5.32TB 部署门槛”。无强技术反驳线程（权重太大，难即时复现）。
专家邻域：系统/效率讨论集中在“小团队 + 自研栈 + 高稀疏 MFU”；安全/评测社区（如 University 365）强调 private eval 与 recovered 基线问题。
帖内链接：均已打开——river.ai/river-1-base 与 HF。

## 6. Off-X fieldwork
- 官方：https://river.ai/river-1-base（已完整浏览）。直接引用：“Built end-to-end by a team of 4 in ~60 days... 57% MFU... 15.42 trillion tokens... ~$7.5M all-in at an example $5.45/hr”。架构表、Private Eval Set 说明、Base-to-Base 表、许可条款均在页内。
- HF：https://huggingface.co/riverai-org/River-1-Base（已打开）。模型卡复述 2.66T / 52.8B / 1M / 62 层 / Engram；明确 base model notice；文件大小 4,957.64 GiB；serving 需 host DRAM ~469GB + GPU ~1.88TB。
- 融资独立源：river.ai 融资页 + The Next Web 2026-08-11 + SiliconANGLE + General Catalyst 访谈，均确认 $1.1B、投资者名单、Babuschkin 背景。
- 独立评论：University 365（2027-01-01）核验文件大小、许可两次修改、private eval、无独立复现，并打 3.5/10；HOL、myaifeeds、explainx 等同样结论。
- 数字双源：参数/稀疏/上下文由官方博客 + HF 模型卡交叉；融资由官方 + 至少两家媒体；成本与基准仅官方单源。

## 7. Contradictions
- “4 人 60 天” vs 公司已有 $1.1B 融资与自建数据中心：团队可能是核心 4 人，但基础设施与前序实验由更大资源支撑；官方未澄清“4 人”是否含基础设施。
- 成本 “~$7.5M example rate” vs “hardware that costs less than $8M”：官方明确是示例价、排除工资与前期实验；X 上常被简化为“实际花费”。
- “beats any other open model we tested” vs 承认在 SimpleQA/TriviaQA/非英语 web 落后 DSv4-Pro-Base：领先集中在 code/math/science/long-context，知识检索有明显权衡。
- 许可“permissive / unrestricted commercial use” vs 实际要求派生模型名称含 “River”（University 365 记录发布日两次修改）。
- 高稀疏 50.4× 下 57% MFU 号称“double prior open MoE”：对照表中其他模型无公开 MFU 或仅 21-35%，但无独立复现，且 GB300 新硬件本身效率更高。

## 8. Mechanism
River 的路径是：先用融资建自有集群与 API 业务（post-train/RL 服务），再以极小核心团队 + 自研 Rust/CUDA 栈（Cork + RuCCL）+ 极端稀疏 Latent MoE + Engram 条件记忆 + 零辅助损失路由，在 GB300 上把 MFU 推到 57%。目标是证明开放权重基座的预训练成本可降到“可盈利”区间，从而让用户拥有而非租用模型。发布基座而非聊天模型，是为了把 post-train 市场留给自己的 API 和客户。当前瓶颈从“谁能买最多 GPU”转向“谁能在高稀疏下维持高利用率”，但验证权仍在厂商手中，直到独立跑分出现。

## 9. Open questions
- 独立实验室能否在同协议下复现 SWE/MATH/GPQA 或 private BPB？
- 实际 GPU 账单与 1.38M GPU-hours 是否吻合？
- “4 人”精确范围（是否含数据中心运维、数据策展）？
- post-train 版何时发布，以及 River Pilot 是否已用此基座？
- 许可名称约束在商业派生中的执行力度。

## 10. Do not write yet
1. 小团队+自研栈能否把前沿预训练成本从数亿降到千万级，还是 GB300 新硬件 + 选择性披露的叙事。
2. 开放权重的真实门槛：5.32TB + 数据中心级 serving，名字约束，基座非成品。
3. 评测主权：private eval + recovered 基线如何被社区挑战，以及何时出现第一份独立分数。
