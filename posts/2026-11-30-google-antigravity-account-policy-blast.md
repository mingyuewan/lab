---
title: Google 账号禁用的爆炸半径：一次病毒误报与 Antigravity 的真实政策边界
date: 2026-11-30
status: draft
source_post: https://x.com/Paul__Walsh/status/2127132270763082224
---

Google 的 AI 工具不会因为你正常用一下就把整个 Gmail 和 Drive 锁掉，但第三方 harness 确实能把你的 Antigravity 和 Gemini CLI 账号搞废。这是过去 48 小时里最容易被讲错的一件事。

11 月 28 日，Railway 的支持工程师 Noah 发了一张截图：他的 Google 账号被禁用了。页面写着“看起来这个账号被创建或与其他多个账号一起用来违反 Google 政策，可能是机器人”。他补充说，是在尝试为 Antigravity 做身份验证时，还没提交就触发了。帖子迅速冲到两百多万 views。Paul Walsh 随后发长文，把这件事总结成“一个 AI 产品的政策违规可以锁掉你整个数字生活”，建议单独开账号跑 AI、尽量把数据迁出 Google。互动很高。

第二天澄清来了。Noah 自己更新：账号已解禁，原因是这个账号长期没用，又激活了一个 gift trial，触发了欺诈信号，并不是 Antigravity 使用本身。Antigravity 团队的 Varun Mohan 和 Logan Kilpatrick 都公开确认了这一点。Kilpatrick 说 Antigravity 不会触发自动化的全 Google 账号 enforcement，并承诺“用 Antigravity 不会让你的 Google 账号被禁”。

这件事真正值得拆的，不是单次误报，而是 Google 把消费级 AI 订阅和核心身份账号绑在一起后的政策设计。

Antigravity Additional Terms 第 6 条写得很清楚：不能用第三方软件、工具或服务去访问服务。例子直接点名“用 OpenClaw 配合 Antigravity OAuth”。违规可能导致暂停或终止你的 Antigravity 和/或 Gemini CLI 账号。FAQ 进一步说明，把 agy headless 包装进 Claude Code、OpenCode 这类第三方 agent 里，消费计划不支持；想用第三方 coding agent，就走 Google AI Studio API key 或 Gemini Enterprise。官方 App、IDE、CLI、自有脚本/CI 的 agy -p、以及官方 ACP 客户端是允许的。

条款文本把惩罚范围限定在产品账号，而不是整个 Google 账号。员工声明也对齐这一点。但社区仍然害怕，因为：1）Google 一般 ToS 确实允许因材料性违约禁用全账号；2）历史上有过产品级违规扩散的报告；3）一次公开事件就足以让人重新评估“所有东西挂在一个 Google 身份上”的风险。

可迁移的做法很具体：

- 跑 AI 实验或第三方 harness 时，用一个不放 Gmail、照片、工作文档的独立账号。
- 第三方工具一律走 API key，而不是消费订阅的 OAuth。
- 官方客户端和自有脚本保持在允许范围内。
- 重要数据做本地或跨厂商备份，别假设云端永远可访问。

未核验项：Google 是否会发布正式根因报告；第三方违规实际触发全账号级禁用的真实比例；以及 Kilpatrick 提到的“December 2nd we take the first step”具体会开放什么。

一次病毒帖把“AI 产品政策爆炸半径”推到台前。澄清之后，真正该记住的不是“Google 会随便封号”，而是：当你把核心身份和实验性 AI 工具绑在一起时，任何共享的滥用检测系统都会让边界变得模糊。分离账号、走合规路径、保留数据出口，是目前成本最低的应对。
