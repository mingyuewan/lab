---
title: "单 Agent 几乎总是更好的起点：拆解 AI Agent 与 Agentic AI 的真实成本差"
date: 2026-12-28
status: draft
source_post: https://x.com/undefinedKi/status/2136853813923385738
---

# 单 Agent 几乎总是更好的起点：拆解 AI Agent 与 Agentic AI 的真实成本差

**判断**：在大多数生产任务上，先把单 Agent 的工具数量和上下文控制住，比一上来就搭多 Agent 编排更划算。多 Agent 只在「一个 Agent 明确撞墙」时才值得付那 15 倍 token 账单。

## 事件还原

2026 年 12 月 26 日，@undefinedKi（Yarchi）发了一条高互动帖《AI Agent vs Agentic AI》。帖子核心是一组可操作的架构选择：单 Agent 是「一个模型 + 工具循环」；Agentic AI 是围绕它的编排层、共享外部状态和专家子 Agent。帖子引用了 Anthropic、Vercel、Meta 的具体数字，并给出了设置建议。互动数据（截至检索时）：约 956 赞、1109 书签、100 回复。

帖子不是纯观点，它把几家公司已经公开的工程结论压缩成了决策规则。

## 作者与产品背景

Yarchi 是持续输出 AI 工程实践的研究者/工程师账号，近期连续写过「8 个能真正学会 AI 的项目」和「前沿团队如何 AI-native 建系统」。这条帖子是他系列里对「Agent 粒度」最具体的一次拆解。

核心外部事实来自三份一手材料：

- Anthropic 2025 年 6 月 13 日工程博客《How we built our multi-agent research system》
- Vercel 2025 年 12 月博客《We removed 80% of our agent’s tools》
- Meta Engineering 2026 年 10 月 19 日《The Thin Orchestrator》

## 方法论与架构拆解

### 1. 单 Agent 的真实成本

Anthropic 在其研究系统文章中直接写：agents typically use about 4× more tokens than chat interactions。这是 usage data 层面的观察，不是实验室最优情况。

Vercel 内部 text-to-SQL agent（d0）提供了更干净的对照实验。原系统有约 17–18 个专用工具，在 5 个代表性查询上成功率 80%（4/5），平均耗时 274.8 秒，token 约 102k。砍到只剩沙箱里的 bash（+ SQL 执行）后：成功率 100%（5/5），平均耗时 77.4 秒（约 3.5×），token 约 61k（降 37%）。他们明确说，这能成立是因为 Cube semantic layer 已经是结构化的 YAML/Markdown/JSON 文件，模型可以用 `grep`/`cat`/`ls` 自己探索。

单 Agent 会在两处崩：

- **工具膨胀**：多个 MCP server 可能一次性注入几十个工具 + 数万 token 的 schema。重叠工具会让模型选错。
- **上下文腐烂**：历史变长后召回下降。Meta 在单 Agent 上观察到，有手写 prompt 时成功率 70–80%，去掉后掉到 10–20%。

### 2. 多 Agent 的真实成本与收益

Anthropic 同一篇文章给出：multi-agent systems use about 15× more tokens than chats。他们的 Research 系统（Opus 4 作为 lead，Sonnet 4 作为 subagents）在内部 research eval 上比单 Opus 4 高出 90.2%。并行子 Agent 把复杂查询的等待时间最多削减 90%。

关键条件也写在同一段：多 Agent 只在任务价值高到能覆盖多出来的 token、且任务本身高度可并行、信息量超出单上下文时才划算。大多数 coding 任务并行度不够，且写操作容易产生冲突假设。

Meta 的做法更极端：用约 1300 行确定性代码做「thin orchestrator」，路由 20+ 工作流到 14 个上下文隔离的专家子 Agent。7 步协议里只有 1 步调用 LLM（发生在子 Agent 内部），其余 6 步是纯代码。配置准备从人工 3–4 天降到 1 小时以内。

### 3. 读写分离与外部状态

帖子里一个常被忽略的点：读重型任务（研究）适合并行子 Agent，因为每个子 Agent 返回 1k–2k token 的干净摘要；写重型任务（编码）更安全的做法是把写操作留在单个 Agent 里，避免多个 Agent 对同一状态做冲突假设。

共享状态建议用文件或 Redis 存大输出，只把引用传回去，而不是把完整聊天历史塞进每个子 Agent。

## 争议与反方

术语本身有分歧。Anthropic 在《Building effective agents》里把「agentic systems」当作伞状词，底下分 workflows（预定义代码路径）和 agents（模型动态决定工具使用）。Vercel 的解释页也承认，有学术 taxonomy 把「agentic AI」更窄地定义为多 Agent 协作系统。所以「Agentic AI」在业界不是一个稳定术语。

多 Agent 的收益高度依赖任务类型。Anthropic 自己写：most coding tasks involve fewer truly parallelizable tasks than research。对强依赖共享上下文或步骤间有大量依赖的任务，多 Agent 目前并不合适。

Vercel 的工具削减实验也有边界：他们强调 semantic layer 必须已经写好。如果底层数据是混乱的未文档化文件，bash 只是让错误发生得更快。

Tool Search / 按需加载工具的数字（Anthropic 内部 MCP eval 上 Opus 4 从 49% 到 74%，token 定义减少约 85%）是内部测试结果。第三方复现有时会看到成功率和延迟的权衡，不能直接当成通用保证。

## 可迁移的做法

1. **默认从单 Agent 起步**。工具控制在清晰分离的少数几个，输出尽量 lean，循环轮次设硬上限（OpenAI Agents SDK 的 `maxTurns` 默认是 10）。
2. **工具数量或 schema token 超过阈值时，改按需加载**，而不是一次性塞进 prompt。
3. **读/写工具按风险分级**。不可逆动作（发邮件、改生产数据、部署）强制 human approval。
4. **编排器用确定性代码写**，而不是再套一个 LLM 当 router。Meta 的 7 步协议里 6 步是纯代码，是可参考的极端。
5. **子 Agent 给全新上下文窗口 + 明确边界和输出格式**。大结果落盘，只传引用。
6. **模型分层 + prompt caching**。规划用强模型，子任务用便宜模型；缓存固定前缀。

## 未核验项

- 帖子里「五个 MCP server 可注入 58 个工具 + 55K tokens」是具体数字，未在公开来源中找到对应原帖或论文，可能是作者观察或内部数据。
- Meta 单 Agent「70–80% → 10–20%」的成功率对比，来自 Meta Engineering 文章的定性描述，具体评测集大小和精确数字未在公开摘要中完全展开。
- Anthropic 的 4× / 15× 是「typically / in our data」，不是所有任务的固定倍数；90.2% 是内部 research eval，评测集规模与评分方法未完全公开。
- OpenAI Agents SDK `maxTurns` 默认 10 已在官方文档确认，但不同版本（尤其是 Codex runtime 的 alpha）行为可能有差异。
- 作者历史中引用的 X Article 链接未完整展开验证。

---

**主要来源**

- Anthropic, "How we built our multi-agent research system", 2025-06-13
- Vercel, "We removed 80% of our agent’s tools", 2025-12
- Meta Engineering, "The Thin Orchestrator", 2026-10-19
- Vercel, "AI agents vs agentic AI: Key differences"
- OpenAI Agents SDK running agents 文档（maxTurns 默认 10）
- 原始帖：https://x.com/undefinedKi/status/2136853813923385738
