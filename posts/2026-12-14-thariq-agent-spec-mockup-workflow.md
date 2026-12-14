---
title: 先写 spec、再做 HTML mockup：Thariq 的 agent 构建工作流
date: 2026-12-14
status: draft
source_post: https://x.com/trq212/status/2132202069406994826
---

# 先写 spec、再做 HTML mockup：Thariq 的 agent 构建工作流

一句话判断：从 Claude Code 跳到 OpenAI 的 Thariq 拿出来的不是新模型，而是一套抵制「one-shot」的工作流——详细 spec + 模型面试 + 交互 HTML mockup + 分片构建，失败就丢弃重来。

## 事件还原

2026 年 12 月 13 日，Thariq（@trq212）发了一条简短帖子，当天交互约 9400+ 赞、500+ 转、400+ 回复。核心建议：

- 写一份详细 spec，让模型面试你；
- 做交互 HTML mockup 覆盖核心流程和设计，迭代到感觉对；
- 把这些上下文交给 agent，分解工作，一块一块构建；
- 按需迭代；
- 如果跑偏太多，直接丢掉重来，把新学到的信息写进新一轮。

他明确说：从 spec 甚至 prompt 一次性构建（one-shot）仍然很差，即使模型能做，他也常后悔。

后续回复里，他补充：这里的「spec」更像「高熵任务的长提示」；mockup 本身也可以当成 spec，尤其前端；子 agent / swarm 分解单一任务不太有用，主线程就能做，但分离独立工作线程有价值。

对照帖：同期还有多条 Anthropic 「Building Effective Agents」图解版热贴（约 3000+ 赞），重点是从单 agent 开始，再加复杂度；以及 lauren（@poteto，当时在 SpaceXSI/Grok 相关）回复偏好「不写 spec、保持流动迭代，尽快拿到可触反馈的东西」。

## 作者与产品背景

Thariq Shihipar 是 Claude Code 团队前技术成员，主要贡献在 skills 系统、上下文工程和 AskUserQuestion 类工具上。他是团队里在 X 上对外解释最多的人之一。2026 年 10 月 24 日离开 Anthropic，11 月 25 日公开加入 OpenAI，并将 bio 改为「at your service @openai, formerly Claude Code @anthropicai」。多个独立来源（他自己的帖、MLQ.ai、OfficeChai 等）确认了这段转职。

这条建议是他从 Claude Code 日常实践带过来的，而非官方产品公告。Anthropic 早期「Building Effective Agents」文章（2024 年 12 月）已强调简单、透明规划、好的 agent-computer interface；Thariq 这里把「人类提前对齐意图」这一步抽得更具体。

## 方法论拆解

这套流程可以看成四层：

1. **对齐意图**：详细 spec + 模型面试。让模型主动问问题，把模糊地方补全。高熵任务（「做一个带青蛙的 Mario Kart」这类）需要更长的描述。
2. **可触反馈的中间产物**：交互 HTML mockup。在写真实代码前，先对流程和视觉感觉达成一致。多人在回复里认同这一步，说它比纯文字计划更能控制最终输出。
3. **受控分解与构建**：把已对齐的上下文交给主 agent，按片实现。避免一次性生成大量代码后无法审查。
4. **失败成本管理**：明确允许丢弃重来。跑偏太多时，不要继续补丁，而是把学到的东西写进新一轮 spec。

这与 Anthropic 官方模式一致：先用简单的增强 LLM / 单 agent / prompt chaining，只有证明不够时才加 orchestrator 或多 agent。Thariq 反对在单一任务上滥用 swarm，但认同并行独立工作线程。

## 争议与反方

主要反方来自两边：

- **流动迭代派**：lauren 回复说自己几乎不写 spec，保持流动，尽快做出可触的东西再反馈。她认为过程中学到的比前置 spec 更多。
- **one-shot 乐观派**：同期围绕 Astra 6.3 做游戏的讨论里，有人宣称长提示一次性生成复杂游戏。Thariq 和支持者认为那是例外或后悔率高。
- **spec 过时**：有回复提到 spec 容易过时、不鼓励写进仓库。Thariq 后续回复认同这一点，但对原创性工作仍坚持要写更多。

本质是控制与发现的权衡：前置对齐降低跑偏成本，后置迭代允许学习。两者都有人用，取决于任务是否高熵、是否已有清晰验收标准。

## 可迁移的做法

- 复杂新项目先做一轮「模型面试 + HTML mockup」，再写代码。把感觉对了的中间产物作为 agent 的主上下文。
- 主线程负责规划与集成，独立工作线程用子会话并行，而不是在每个小任务上启动 swarm。
- 设置明确的「丢弃重来」阈值：跑偏超过预期就重启，把学到的写进新 spec，而不是无限补丁。
- 与 Anthropic 模式结合：先单 agent / prompt chaining + 好的验证，只有测量证明需要时才加多 agent。

## 未核验项

- Thariq 在 OpenAI 的具体职责与工作内容未公开；这条建议是否直接来自他新岗位的实践，或仍是 Claude Code 经验，未明确。
- 「丢掉重来」在大型项目中的实际成本与成功率缺乏公开数据。
- HTML mockup 的具体工具链与迭代轮数未在原帖展开。
- 与同期游戏生成讨论（Astra 6.3 / Spawn 等）的具体对照实验尚无独立复现。
