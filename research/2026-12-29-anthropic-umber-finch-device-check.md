# PACK 2026-12-29 anthropic-umber-finch-device-check

## 0. Meta
- Seed URL / post id: https://x.com/ns123abc/status/2137731837992562709 (NIK @ns123abc, 2026-12-29 02:06 GMT, likes≈155/views≈4.5k at capture); primary official update https://x.com/addyosmani/status/2137717905844519226 (Addy Osmani, 2026-12-29 01:10 GMT, likes≈778/views≈145k) linking https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
- Mode: research
- Status: COMPLETE
- Time window: 主事件 2026-12-15 测试启动至 2026-12-29 官方完整说明与移动端确认；逆向公开 2026-12-25/27；移除版本 20.3155.2 于 2026-12-28
- What was skipped: 未做实时抓包复现（依赖公开证据仓）；未审查完整 Android APK 反编译细节（引用报告摘要）；未联系 Anthropic 官方以外人员访谈

## 1. Question
Anthropic 在 2026 年 12 月中下旬向 Claude Desktop（及移动端）部分个人账户静默推送的加密设备检查模块 Umber Finch，到底收集了哪些硬件/系统/行为信号、覆盖比例与时长如何、官方事后承认的“比测试所需更宽”与逆向实测 153 查询/136 字段之间差多少，以及这是否构成未披露的设备指纹/反欺诈遥测。

## 2. Timeline
- 2026-12-15 左右：测试开始（官方支持页：Desktop 从 12-15 至 12-27，覆盖 <10% Free/Pro/Max/Ultra 个人账户）。来源：https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude （已打开）。
- 2026-12-16：LiteLoaderCC 作者称自己 Ultra 账户被封，动机之一。来源：https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/README.en.md （已打开）。
- 2026-12-25：LiteLoaderCC 在 Windows 20.3155.1 1p 登录后抓到 device_check_token 响应，取得 grant，离线解密 umber-finch.bin 并跑 wasm。公开完整拆解于 LINUX DO 等。来源：https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.md （已打开）。
- 2026-12-27：Addy Osmani 首次在 X 确认“test on some Claude Desktop accounts to catch account farms and people who resell access… didn’t read your chats and we’ve turned off the test”。逆向报告扩散。来源：X 帖与 Decrypt 等跟进。
- 2026-12-28：Anthropic 上传 20.3155.2，LiteLoaderCC 与独立复核确认 Windows/macOS 包中 umber-finch.bin 及标识消失。来源：https://github.com/LiteLoaderCC/claude-risk-control-report/tree/main/evidence/umber-finch （已打开）。
- 2026-12-29：官方支持页更新，明确 <10%、日期窗口、收集字段类别、删除数据、代码比测试所需更宽、移动端也有相关代码已关、未来更新移除。NIK 等帖扩散至移动端。来源：支持页 + https://x.com/ns123abc/status/2137731837992562709。

## 3. Actors
- Anthropic / Claude Desktop 团队：发布方。激励是反账户农场/转售（违反政策）。承认测试、关闭、删除数据。Addy Osmani（Claude Code 工程师）公开回应。未披露具体覆盖人数或完整字段列表。
- LiteLoaderCC / WJZ-P：独立逆向者。动机含自身账户被封后建插件框架+反检测。发布证据仓（加密载荷、解密脚本、wasm、报告）。项目明确“Fuck Claude!”，非中立。激励是暴光与插件推广。
- NIK (@ns123abc)：独立报道者，放大移动端确认。激励是前沿 AI 新闻。
- 普通用户/评论者：大量称“spyware”、信任破裂；少数接受反欺诈必要性。

## 4. Claim table
| ID | Claim | X signal | Off-X record | Confidence | Flip condition |
| C1 | 测试窗口 Desktop 12-15 至 12-27，覆盖 <10% Free/Pro/Max/Ultra 个人账户（非 Team/Enterprise/API/Claude Code 终端） | Osmani 帖 + 支持页链接扩散 | 官方支持页明确陈述；LiteLoaderCC 版本记录匹配 | high | Anthropic 撤回或精确数字公开且不符 |
| C2 | 未读取聊天、文档或输入内容 | Osmani 与支持页多次强调 | 支持页“What we did not collect”；逆向报告未发现聊天查询路径 | high | 证据仓或后续审计发现聊天相关查询 |
| C3 | 收集设备标识（Machine ID、硬件序列、TPM 公钥哈希）、硬件（CPU/内存/GPU/磁盘）、系统安全（OS 版本、磁盘加密、防病毒状态）、网络（VPN/代理）、区域、设备管理状态、特定工具存在 | 支持页列表 + 逆向帖 | 支持页详细列表；LiteLoaderCC 报告表格与 153 查询/136 字段离线实测 | high | 官方否认具体项且证据仓哈希不符 |
| C4 | 代码比测试所需更宽，可能允许访问未实际收集的数据 | 支持页承认 | 支持页原文：“this code was broader than the test required, and could have allowed for access to data that we did not collect” | high | 无 |
| C5 | Windows 离线测试：153 原生查询、136 字段报告、8291 字节输出 | 多帖引用 | LiteLoaderCC 报告明确；独立媒体（Decrypt、DataStudios 等）复述；证据仓含 wasm/解密脚本 | high | 无法复现解密或查询计数 |
| C6 | 5 秒键鼠事件计数（仅次数，非按键内容/坐标） | 逆向帖与媒体 | 报告与支持页未否认；代码路径确认 | med | 官方澄清为纯存在性检查或不同实现 |
| C7 | 移动端 iOS/Android 也有相关反欺诈测试代码，已关闭、数据删除中、未来更新移除 | NIK 帖 + 支持页 FAQ | 支持页明确：“Our iOS and Android apps also included code related to a similar test. Those are also turned off… Upcoming iOS and Android app updates will remove the related code” | high | 无 |
| C8 | 20.3155.2 已移除 umber-finch.bin 及标识（Windows/macOS） | 多帖确认 | LiteLoaderCC 证据目录 verification.json + 独立包检查（ShiftDelete 等） | high | 新版本重新出现 |
| C9 | 远程开关控制，无用户本地开关；仅 1p 登录触发 | 逆向帖 | 报告：远程 gate 4002574122、无个人开关 | high | 无 |
| C10 | 数据正在删除（法律例外除外） | 支持页 | 支持页：“we are deleting the information collected… except in limited circumstances where we’re legally required to keep it” | high | 无删除证明或保留声明扩大 |

## 5. X fieldwork
主线程：Osmani 帖（支持页链接）获高互动（778 likes/530 replies 量级），回复以信任破裂、“spyware”、法律质疑为主；少数技术讨论。NIK 帖扩展至移动端，引用支持页。引用链包括 LiteLoaderCC 报告扩散。反方：接受反账户农场必要性，但批评未披露与代码过宽。专家邻域：安全研究者（LiteLoaderCC）、媒体（Decrypt、Android Authority）、独立开发者复现包检查。作者史：Osmani 为 Anthropic Claude Code 公开工程师；LiteLoaderCC 作者有账户被封背景。帖内链接均已打开（支持页、GitHub 证据）。

## 6. Off-X fieldwork
- 官方：https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude — 全文打开。关键引：“We've updated Claude Desktop to remove a recent fraud prevention test we ran across fewer than 10% of Free, Pro, Max, and Ultra accounts… The test did not read your chats, documents, or anything you typed… this code was broader than the test required… Our iOS and Android apps also included code related to a similar test.”
- 逆向证据：https://github.com/LiteLoaderCC/claude-risk-control-report — README 与 evidence/umber-finch 打开。引：“153 次原生系统查询，生成一份含 136 个字段的报告… 5 秒键鼠计数真的只数次数。”解密脚本与哈希可复核。
- 独立媒体：Decrypt（已打开）、DataStudios、ShiftDelete、Android Authority 等复述官方与逆向数字，确认移除。
- 版本检查：LayoutXML/Umber-Finch-check 等工具与包比对确认 20.3155.2 移除。

## 7. Contradictions
- 官方“limited data to prevent abuse” vs 逆向离线 153 查询/136 字段能力 + 官方承认“broader than the test required”。实际发送字段受远程点名限制（live 一次见 26 项），但能力过宽且无用户告知。
- “didn’t read chats” 高一致，但键鼠计数、TPM 公钥、环境变量、用户名等仍可构建强设备指纹，与“只防欺诈”叙事张力。
- 覆盖“fewer than 10%” 为官方数字，无独立审计；移动端确认较晚，初始讨论聚焦 Desktop。
- LiteLoaderCC 有明确反 Anthropic 动机（账户封禁 + “Fuck Claude”），报告技术细节可复核但解读偏向暴光。

## 8. Mechanism
账户农场与转售（被封用户或受限地区购买/共享）驱动反欺诈需求。Anthropic 在 Desktop（及移动）嵌入加密 WASM 模块，服务器按需下发 grant 密钥与检查点名，本地解密执行原生查询后上报。无用户开关、静默、代码能力大于实际测试使用，导致逆向暴光后快速关闭+移除+承认过宽+承诺更透明。系统产出：信任成本高、用户自检工具出现、反欺诈与隐私平衡重新公开辩论。

## 9. Open questions
- 精确覆盖账户数与实际发送字段分布（官方仅 <10% 与类别）。
- 移动端具体收集项与 Play Integrity/Sift 交互细节。
- 数据保留例外范围与删除完成证明。
- 未来类似测试的透明机制是否落地。
- 是否存在其他未公开遥测通道。

## 10. Do not write yet
1. 反欺诈设备指纹的边界：何时从“必要安全”变成未披露间谍软件。
2. 逆向者动机与证据可复核性如何影响叙事可信度。
3. AI 客户端对本地系统访问的默认权限模型与用户同意缺口。
