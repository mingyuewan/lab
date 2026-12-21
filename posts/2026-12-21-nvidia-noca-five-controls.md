---
title: NVIDIA NOCA：把计算机使用 Agent 的权威留在模型外面
date: 2026-12-21
status: draft
source_post: https://x.com/NVIDIAAI/status/2134419454968971293
---

NVIDIA 在 12 月 18 日公开了 NOCA（NVIDIA-Labs Open Computer Agent），一个开源研究框架。它的核心主张很直白：计算机使用 Agent 不能被信任自己限制自己，限制必须由模型外面的确定性代码强制执行。<grok type="render_inline_citation" citation_id="10" />

## 事件还原

官方帖由 @NVIDIAAI 发布，附带视频，互动量在 48 小时内达到约 7500 赞、900 转发、2800 收藏。帖文指向研究博客《Five Controls That Help Keep Computer-Use Agents Within Scope》和 GitHub 仓库 https://github.com/NVIDIA/NOCA。<grok type="render_inline_citation" citation_id="19" />

仓库采用 Apache 2.0 许可，CLI 用 Go 编写，Agent 用 Python（基于 Pydantic AI），目标机器上的控制器独立运行。Agent 本身运行在 NVIDIA OpenShell 沙箱内，凭证由主机服务持有，从不进入沙箱。<grok type="render_inline_citation" citation_id="41" />

## 背景：为什么需要模型外的控制

计算机使用 Agent 通过 GUI、浏览器和终端操作真实机器，而不是调用干净的 API。这意味着它能碰到几乎任何人类能用的软件，但同时也继承了目标账户的全部权限，并暴露在页面、邮件、文档里的恶意指令之下。模型幻觉或被误导时，损害范围取决于它能触达什么。<grok type="render_inline_citation" citation_id="40" />

NOCA 的前提是：安全不能只依赖模型“做出正确选择”。模型提出计划、动作和完成声明；模型外的代码决定它能触达什么、哪些提案生效、以及任务何时算完成。

## 架构拆解：四个部分与五项控制

部署被分成三个域：Host（CLI、模型路由、凭证）、OpenShell 沙箱（Agent 循环）、Target（桌面/浏览器/终端控制器）。每个域只持有自己的凭证。<grok type="render_inline_citation" citation_id="40" />

五项控制全部在模型外执行：

1. **权限分离（Separation of Authority）**：主机凭证（模型密钥、工具凭证、SSH）永不进入沙箱。中继调用被签名并绑定到精确参数。沙箱只能访问自己的目标控制器，网络出口有白名单。即使沙箱被完全攻破，损害仍被限制。

2. **观测绑定动作（Observation-bound actions）**：每个桌面观测有身份和版本。动作携带这些信息。控制器在执行前检查观测是否仍当前，并做焦点、几何、遮挡的实时预检。界面变了就拒绝，要求重新观测。这相当于乐观并发控制，防止 TOCTOU 竞态。

3. **对账而非重放（Reconciliation instead of replay）**：中断后动作结果未知时，不盲目重试（避免重复提交表单或传输文件）。运行时标记结果不确定，从目标的新观测中解决，或询问人类。

4. **精确调用审批（Exact-call approvals）**：人类审批绑定到具体调用及其参数（包括所选观测）。目标变化后，待审批失效。主机中继工具的审批只能使用一次。

5. **证据门控完成（Evidence-gated completion）**：模型声称完成不等于完成。规划器把请求分解成带明确要求的计划；评估器判断每个要求；运行时只在每个满足的要求都引用了运行中记录的合格观测、且没有未解决结果时，才接受成功。

这些控制对应三个条件：有界权威、仅预期效果、可验证结果。

## 数字与能力

NVIDIA 报告（自报，单次尝试，无 best-of-N）：

- OSWorld 1.0（360 任务，Claude Opus 5.5）：完全成功 88.1%（部分信用 90.8%）
- OSWorld 2.1（108 任务，Claude Opus 5.5）：完全成功 44.4%（部分信用 83.0%）
- WebArena-Verified（678/812 任务，Claude Opus 5.5）：通过率 76.4%
- MyPCBench（184 任务）：Claude Opus 4.8 完美任务 63.6%，GPT-5.6-sol 60.3%

独立观察者指出，OSWorld 2.1 完全成功与 Salesforce Darwinx + Claude Opus 4.8 持平，部分信用领先约 3.6 个百分点；排行榜标记为自报。<grok type="render_inline_citation" citation_id="42" />

## 争议与限制

NVIDIA 自己写明边界：

- Agent 继承目标账户的全部权限。限制一个界面不等于限制同一效果的其他路径（终端、浏览器、剪贴板）。
- 控制覆盖范围取决于运行方式。原生运行时有审批、对账和证据门控；其他入口（如 Codex 在自己的沙箱、Lite 模式）可能缺少部分控制。
- 安全实验仍在进行中：需要同时测量“完成授权任务”和“对抗者能通过同一环境达成什么”。

社区反应中，有人强调这是“模型外权威”的工程实践，而非又一个基准刷分。也有人注意到它依赖强模型（Claude 系列）才能拿到高分，且自报数字需要外部复现。

对照：Microsoft 的 agent-governance-toolkit 走更通用的策略引擎路线（OPA/Cedar、零信任身份、沙箱、审计），覆盖 OWASP Agentic Top 10，并提供 Claude Code / Codex 插件。NOCA 更专注于计算机使用场景的具体控制点。

## 可迁移的做法

- 把“权威”从模型里拿出来：凭证、审批、完成判定由确定性代码持有。
- 观测-动作绑定：任何 GUI 动作都携带它基于的屏幕状态版本，过期即拒。
- 不确定结果用对账而非重试。
- 完成必须有可引用证据，而不是模型口头声明。
- 为不同入口明确哪些控制生效，避免“以为有保护实际没有”。

## 未核验项

- OSWorld / WebArena 等数字为 NVIDIA 自报，独立完整复现尚未公开。
- 具体延迟、沙箱逃逸测试、对抗性评估的详细结果未在博客中给出完整数据。
- OpenShell 与 NOCA 的交互细节、生产级部署案例仍有限。
- 与其他计算机使用框架（如 Anthropic Computer Use、其他开源 harness）的直接对照实验较少。

主线来源：@NVIDIAAI 帖（2026-12-19）、研究博客（2026-12-18）、GitHub README 与架构文档。数字取自博客表格与第三方转述，均标注为自报。
