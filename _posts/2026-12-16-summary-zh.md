---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16
lang: zh
---

> 从 79 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [研究员未获 Apple 回应后公开 iOS 零日漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [Comma.ai 发布 OpenPilot 1.0，采用端到端学习](#item-tech-news-2) ⭐️ 8.0/10
3. [缺陷签名可恢复 678 个 Taproot 私钥，Ledger 另行修复随机数缺陷](#item-tech-news-3) ⭐️ 8.0/10
4. [Go 项目要求贡献者自行审查并理解代码](#item-tech-news-4) ⭐️ 7.0/10
5. [Anthropic 与 OpenAI Go SDK 致二进制增大约 75 MB](#item-tech-news-5) ⭐️ 7.0/10
6. [FBI 警告 ARTEX 类 AI 攻击工具加速利用安全欠账](#item-tech-news-6) ⭐️ 7.0/10
7. [Datasette Agent 借助 Fly Sprites 2.0 实现沙箱代码执行](#item-tech-news-7) ⭐️ 7.0/10
8. [Oracle 修复 Oracle24Shell 预认证命令执行漏洞](#item-tech-news-8) ⭐️ 7.0/10
9. [Bex 供应链攻击利用公开 GitHub Actions 日志外泄密钥](#item-tech-news-9) ⭐️ 7.0/10
10. [CISA 警告西门子 SENTRON 7KT PAC1261 存在严重 Linux 内核漏洞](#item-tech-news-10) ⭐️ 7.0/10
11. [CISA 警告 Schneider Electric 产品受 Brotli 严重漏洞影响](#item-tech-news-11) ⭐️ 7.0/10
12. [西门子 Private Mendix Platform 受 OpenJDK 高危漏洞影响](#item-tech-news-12) ⭐️ 7.0/10

**科技博客**
1. [MI355X 多节点分离推理扩展 Kimi K3.1 Pro](#item-tech-blog-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [研究员未获 Apple 回应后公开 iOS 零日漏洞](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

安全研究员 lostfnm 在 GitHub 公开发布了 iOS 零日漏洞项目 hotd0g，此前未收到 Apple 的回应。该研究员在讨论中表示，他没有持续跟进报告，但认为 Apple 有足够时间和资源处理其漏洞赏金项目；评论者则称，该问题可能让任意应用无需权限访问其他应用或“照片”“文件”等默认应用的数据，且 Lockdown Mode 等措施可能无法缓解。上述影响来自项目发布者及社区讨论，尚无独立技术分析验证，公开信息也未说明受影响的 iOS 版本或修复状态。

hackernews · edent · 12月15日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50906571)

**「背景」** iOS 通常依靠应用沙盒限制每个应用只能访问自身数据及用户授权的资源。据 CyberNews 报道，lostfnm 公开的 hotd0g 是一枚沙盒逃逸漏洞，可让应用绕过这些系统限制并获取其他应用的数据；MacRumors 报道称，该研究员是在向 Apple 报告后处理停滞的情况下选择公开的。

**「影响」** 据公开报道，hotd0g 是尚未修补的 iOS 沙箱逃逸漏洞，影响 iOS 15.0 至 iOS 27.3 RC。恶意应用一旦进入设备，便可能绕过系统限制读取或写入其他应用的数据，且无需获得单独权限。

**「社区讨论」** 评论区的核心争议在于公开披露是否合理以及 Apple 的响应：lostfnm 认为 Apple 资源充足却未及时处理，有评论者则认为 Apple 应支付赏金并道歉。有评论者关注普通用户可能面临的数据暴露风险，但这些关于影响范围和缓解措施的说法仍属社区判断，而非已证实结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cybernews.com/security/apple-zero-day-vulnerability-ios-apps/">iOS zero-day vulnerability hotd0g lets apps bypass Apple ...</a></li>
<li><a href="https://www.macrumors.com/2026/12/15/ios-zero-day-exploit-shared/">Frustrated Researcher Shares iOS Exploit Apple Hasn&#x27;t Fixed</a></li>
<li><a href="https://cybernews.com/security/apple-zero-day-vulnerability-ios-apps/">iOS zero-day vulnerability hotd0g lets apps bypass Apple ...</a></li>
<li><a href="https://appdevelopermagazine.com/iOS-Sandbox-Escape-Hotd0g-Goes-Public/">iOS Sandbox Escape Hotd0g Goes Public | App Developer Magazine</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#zero-day vulnerability`, `#Apple bug bounty`, `#responsible disclosure`, `#mobile privacy`

---

<a id="item-tech-news-2"></a>
### [Comma.ai 发布 OpenPilot 1.0，采用端到端学习](https://blog.comma.ai/openpilot1.0/) ⭐️ 8.0/10

Comma.ai 发布 OpenPilot 1.0，为其开源驾驶辅助平台引入端到端学习的驾驶模型。该公司称，该模型使用 1000 万分钟的人类驾驶数据训练。

hackernews · aghuang · 12月15日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=50909348)

**「背景」** 理解此次发布需要区分传统模块化驾驶辅助流水线与端到端学习：后者用单一学习模型从传感器输入直接生成控制指令，而不是把感知、规划和控制拆成独立的人工编写模块。OpenPilot 是 comma.ai 以开源方式提供的驾驶辅助平台，此次 1.0 版本将该类方法引入其系统。

**「影响」** 对依赖 openpilot 的车主和开发者来说，最直接的后果是监管审查与人为监督要求并不因端到端模型而改变：据媒体报道，美国 NHTSA 已于 2026 年 9 月 24 日对 comma.ai 的后装驾驶辅助设备启动正式初步评估，涉及五起车辆撞上本车道内静止或慢速车辆的事故，其中两起共造成三人死亡。在硬件层面，comma.ai 的发布说明仅提到可在 comma four 上体验 1.0，其他既有硬件的兼容与升级情况在现有材料中并未说明，用户需自行确认。

**「社区讨论」** 多位评论者分享了实际使用体验，称 Comma 能改善高速堵车通勤，或长期使用多个硬件版本并节省大量枯燥驾驶时间；也有人建议先将其作为提醒行人和路况的“驾驶教练”。安全争议同样突出：一名评论者援引 NHTSA 文件称，相关系统涉及至少两起事故和三起死亡，另一名评论者则担心 1000 万分钟训练数据不足以覆盖罕见边缘情况。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.comma.ai/openpilot1.0/">Introducing openpilot 1.0 - comma.ai blog</a></li>
<li><a href="https://electrek.co/2026/09/24/comma-ai-openpilot-nhtsa-investigation-crashes/">NHTSA investigates comma . ai &#x27;s openpilot over 5 crashes ... | Electrek</a></li>
<li><a href="https://www.hotcars.com/comma-ai-openpilot-nhtsa-investigation/">NHTSA Investigates Comma AI Openpilot After Fatal Crashes</a></li>

</ul>
</details>

**标签**: `#openpilot`, `#comma.ai`, `#autonomous driving`, `#driver assistance`, `#end-to-end learning`

---

<a id="item-tech-news-3"></a>
### [缺陷签名可恢复 678 个 Taproot 私钥，Ledger 另行修复随机数缺陷](https://thehackernews.com/2026/12/flawed-signatures-let-researchers.html) ⭐️ 8.0/10

一项已登在 arXiv 预印本、被 NDSS 2027 接收的研究检查了近 3.1 亿个 Taproot 签名，发现 678 个私钥产生的 202,103 个签名自 2022 年以来其一次性随机数（nonce）最低 6 位均为零；约 52 个此类签名即可恢复私钥，这些密钥在 8 月共持有约 102.83 BTC。研究者没有使用或公开这些密钥和地址，论文也未报告相关盗取，且尚未指明受影响软件。在覆盖七个来源、近 107 亿个签名的整体研究中，他们共恢复 410,566 个私钥，多数是 Cardano 上不含资金的单次使用密钥。与此同时，Ledger 另行发布技术报告，修复其设备操作系统中 cx\_bn\_rng\(\)随机数函数最低 6 位恒为 000001 的缺陷；该公司称部分应用直接将其用作 nonce，涉及低于 2.6.0 版本的比特币应用及另外七个应用。Ledger 报告与上述研究均未提及对方，也未证明两种模式相同；研究数据截至 8 月，无法显示 Ledger 在 11 月 12 日发布的 2.6.0 版改变 nonce 生成方式后该模式是否停止。

rss · The Hacker News · 12月15日 16:10

**「背景：BIP340 随机数与 Ledger 修复」** 比特币 Taproot 使用 BIP340 Schnorr 签名，签名时的一次性随机数（nonce）必须保持不可预测；若同一密钥的多条签名复用或带有可预测模式，私钥就可能被恢复。Ledger 此前警告其 Bitcoin 应用 2.6.0 之前版本及另外七款应用存在相关问题，并称 Ledger OS 的 \`cx\_bn\_rng\(\)\` 返回值最低 6 位恒为 \`000001\`，只有以随机 nonce 模式使用 Schnorr 签名的应用受影响。公司表示已于 12 月 11 日发布修复，但修复前已签名的地址仍然暴露。

**「影响」** 曾用低于 2.6.0 版本的 Ledger 比特币应用从 Taproot 账户发送过比特币的用户，应先更新应用，再立即将资金转至新的恢复短语，或至少转至不同的比特币账户或 bc1q 地址；仅更新应用或仅换到同一 Taproot 账户的新地址不能保护已暴露密钥。持有 Ordinals、Inscriptions 或 Runes 者需先用支持这些资产的钱包迁移到新恢复短语，以免永久丢失；仅接收过比特币的账户不受影响。其他 Taproot 持有者目前无法判断自己的密钥是否属于这 678 个，因为研究者未公布受影响软件名称或密钥清单。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://santala.io/research/ledger-taproot-nonce-bug-2026.html">Ledger Taproot Nonce Bug: How Bitcoin Keys Leaked, Who Is at Risk</a></li>
<li><a href="https://coinmarketcap.com/academy/article/ledger-os-random-number-flaw-taproot-keys">Ledger Traces Bitcoin Taproot Flaw to... | CoinMarketCap</a></li>
<li><a href="https://www.ledger.com/blog-os-randomness-signatures-technical-report">OS Randomness &amp; Signatures: A Technical Report | Ledger</a></li>

</ul>
</details>

**标签**: `#Bitcoin`, `#cryptography`, `#security vulnerability`, `#hardware wallets`, `#Taproot`

---

<a id="item-tech-news-4"></a>
### [Go 项目要求贡献者自行审查并理解代码](https://go.dev/blog/llm-era) ⭐️ 7.0/10

Go 项目发布文章表示，今后将要求贡献者在请求维护者审查代码或缺陷报告之前，先自行审查并完全理解自己的贡献。该要求面向 LLM 时代的 AI 辅助或生成式贡献，强调贡献者应对提交内容负责，而不是简单禁止使用 LLM。现有材料未说明具体的执行或处罚机制，因此这首先是项目对贡献者的行为预期，而非已经落地的技术检查。

hackernews · technics256 · 12月15日 14:53 · [社区讨论](https://news.ycombinator.com/item?id=50905666)

**「背景」** LLM 可以低成本生成代码和缺陷报告，但开源维护者仍要投入时间进行审查；因此，提交者是否已自行理解并检查改动，成为评审前的一个现实问题。Go 项目此次的声明把这一前置责任明确赋予提交者本人，并强调责任属于人，而不是 AI 或其他工具。

**「对贡献者的影响」** 贡献者提交前需要能够解释改动的目的、实现方式和限制，不能只把 AI 输出直接交给维护者审查；这可能提高首次提交的准备成本，但材料没有给出正式的拒绝标准或处理流程。

**「社区讨论」** 评论者总体认可“贡献者应先理解代码”的方向，但质疑其执行效果：有人认为善意审查者仍会先投入时间判断贡献是否为低质量 AI 输出，也有人认为开源项目可能需要声誉机制才能形成约束。另有观点认为，基础开源基础设施与面向用户的应用开发对 AI 代码的接受方式正在分化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://go.dev/blog/llm-era">Go Contributions in the LLM Era - The Go Programming Language</a></li>

</ul>
</details>

**标签**: `#Go`, `#open source`, `#LLM code contributions`, `#maintainer review`, `#AI policy`

---

<a id="item-tech-news-5"></a>
### [Anthropic 与 OpenAI Go SDK 致二进制增大约 75 MB](https://jo3-l.dev/posts/chonky-sdk/) ⭐️ 7.0/10

一篇技术文章称，Anthropic 和 OpenAI 的 Go SDK 会使包含它们的 Go 程序二进制体积增加约 75 MB，并对体积来源做了拆解。OpenAI API 团队的一名成员在评论中回应称，团队在文章发布后检查并立即削减了 20% 的二进制体积，同时正在评估进一步缩减方案，包括仅覆盖 Responses API 的端点专用包。该评论附有代码提交链接，但把端点专用包描述为仍在讨论的选项；材料未给出削减后的绝对体积、所用 Go 版本或 Anthropic 的回应。

hackernews · jo3\_l · 12月15日 16:19 · [社区讨论](https://news.ycombinator.com/item?id=50906767)

**「背景」** Go 链接器通常会剔除未引用的代码，但反射调用会妨碍方法裁剪。该帖讨论中有开发者报告，包级别的 go-cmp 比较器会调用 \`reflect.Type.Method\`，因此仅导入 genai 就会让 OpenAI 和 Anthropic SDK 中大部分未使用方法保留在二进制里；清理这些问题后，Juggler 的二进制从超过 120 MB 降到 80 MB。

**「对 Go 开发者的影响」** 即使只进行基础 LLM 调用，引入 Anthropic 或 OpenAI 的 Go SDK 也可能让二进制体积增加数十 MB；分析显示，暂时绕开 \`html/template\` 后，两者仍分别带来约 8 MB 和 25 MB 的增量（此前分别为 25 MB 和 51 MB）。开发者在发布前应检查链接器的死代码消除是否受阻，或评估直接调用 HTTP API 等更小的接入方式。

**「社区讨论」** 有开发者报告，自己的 Go 桌面应用同样包含这些 SDK，但通过处理那些导致方法裁剪失效的依赖，把各平台下载体积控制在约 30 MB；另一些评论者则主张绕过 SDK 直接调用 REST API，称其多供应商 Go agent harness 仅增加约 0.2 MB，并提到 Python 和 .NET SDK 的安装或功能滞后问题。这些评论属于个人项目经验和观点，并非统一结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50906767">The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB</a></li>
<li><a href="https://jo3-l.dev/posts/chonky-sdk/">The Anthropic and OpenAI SDKs blew up my Go binary size by 75 ...</a></li>
<li><a href="https://daily.dev/posts/the-anthropic-and-openai-sdks-blew-up-my-go-binary-size-by-75-mb-vntjyshua">The Anthropic and OpenAI SDKs blew up my Go binary size...</a></li>

</ul>
</details>

**标签**: `#Go`, `#SDKs`, `#binary-size`, `#OpenAI`, `#Anthropic`

---

<a id="item-tech-news-6"></a>
### [FBI 警告 ARTEX 类 AI 攻击工具加速利用安全欠账](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) ⭐️ 7.0/10

美国联邦调查局（FBI）近日加入多家安全公司的行列，警告利用 AI 自主渗透测试工具 ARTEX 及其衍生变种的自动化攻击激增；这些工具并非依靠新型“零日”漏洞，而是快速串联低级别配置错误、未修补漏洞和泄露凭据。ARTEX 于 2026 年 7 月首次在 GitHub 发布，开发者 10 月在媒体报道其被用于多起入侵后将其下线，但代码已被分叉成包括 CyberStrikeAI 和 Cairn 在内的数十个开源变种。攻击者只需用自然语言指定目标或目的，平台就会启动多个 AI 代理，探测目标及其供应商和合作伙伴中安全投入较少的边缘系统，并进行“密码喷洒”或翻查公开代码提交以寻找泄露的 API 密钥；使用门槛主要是接入大模型账号，尤其是护栏较少或更易被规避的中国大模型。一些攻击框架缺乏基本身份验证并公开暴露，安全公司发现不同威胁行为者会从同一主机发起行动，令攻击归因更加困难。

rss · Krebs on Security · 12月16日 03:00 · [社区讨论](https://news.ycombinator.com/item?id=50914441)

**「背景」** ARTEX 是一个在 GitHub 上公开发布的 AI 自主渗透测试框架：用户只需用自然语言下达目标，它便会启动多个 AI 代理自动完成漏洞枚举与利用。其开发者在 2026 年 10 月将该代码下线，但此前，该代码已被 fork 出数十个开源变体，包括 CyberStrikeAI 和 Cairn。FBI 已在 11 月发布通报，概述 ARTEX 的战术、技术与指标；并在 12 月 5 日发布公共服务公告，警告其被用于自动化攻击。

**「防御重点与归因压力」** 对企业防御者而言，直接影响是安全范围不能再只覆盖主站和旗舰应用：FBI 指出 ARTEX 类平台会专门寻找合作伙伴门户、移动后端、员工应用、遗留服务和第三方集成等安全投入较少的系统，并串联未修补漏洞、弱口令和泄露密钥。组织需要清点这些外围资产、修补遗留系统并轮换公开代码仓库中的密钥；同时，由于不同攻击者可共用主机和未加认证的攻击面板，共享基础设施会干扰日志归因和事件响应。

**「社区讨论」** 评论者担忧自动化攻击会让防御方长期处于被动：有从业者称，其所在机构不得不花费大量时间应急处置此类事件；也有人质疑，前沿网络安全模型多为闭源，限制了自动防御工具的发展，而且攻击数量比技术债务更易量化，因此 AI 未必会推动债务削减。另有评论者追问，在保持互联网开放连接的前提下，减少暴露面、隔离敏感系统或放弃云与第三方服务是否是长期出路。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ic3.gov/CSA/2026/261113.pdf">Threat Overview of ARTEX Autonomous Penetration Testing Framework</a></li>
<li><a href="https://cybersecuritynews.com/fbi-warns-artex-automated-cyberattacks/">FBI Warns Hackers Are Using ARTEX AI to Automate Cyberattacks ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/fbi-warns-artex-ai-hacking-tool-is-powering-global-cyberattacks/">FBI warns ARTEX AI hacking tool is powering global cyberattacks</a></li>
<li><a href="https://ai-threat.watch/aof/artex/">ARTEX : agentic offensive framework | AI Threat Watch</a></li>

</ul>
</details>

**标签**: `#AI security`, `#autonomous penetration testing`, `#cyberattacks`, `#tech debt`, `#vulnerability management`

---

<a id="item-tech-news-7"></a>
### [Datasette Agent 借助 Fly Sprites 2.0 实现沙箱代码执行](https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/) ⭐️ 7.0/10

Fly.io 发布了 Sprites 2.0 沙箱产品；Simon Willison 同日发布视频，演示全新的 datasette-agent-sandbox-sprites 插件，用 Fly Sprites 为 Datasette Agent 提供沙箱化的代码执行环境。该插件用于处理仅靠 SQL 无法完成的任务，例如导入任意数据以及执行数据清理操作。它是 Willison 计划中的通用 datasette-agent-sandbox 抽象层的第一个后端，目前展示的是这一新插件的演示。

rss · Simon Willison · 12月15日 23:54

**「背景」** Datasette Agent 需要沙箱化代码执行能力，以支持任意数据导入和无法仅用 SQL 表达的清理操作。作者曾在今年 1 月介绍过 Fly.io 的 Sprites，此次 Sprites 2.0 是其升级版本；新发布的 datasette-agent-sandbox-sprites 插件则是计划中的通用 datasette-agent-sandbox 抽象的首个后端。

**「影响」** 需要使用 Datasette Agent 处理非 SQL 数据导入和清理的开发者，现在有了一条基于 Sprites 沙箱的实验性路径；但该插件只是计划中的通用沙箱抽象层的首个后端，实际适用范围仍取决于后续抽象层和其他后端的进展。

**标签**: `#sandboxed code execution`, `#Datasette`, `#AI agents`, `#Fly.io`, `#developer tools`

---

<a id="item-tech-news-8"></a>
### [Oracle 修复 Oracle24Shell 预认证命令执行漏洞](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 7.0/10

甲骨文在 12 月月度安全更新中修复了 Oracle Database 的 XML DB 组件中一个可追溯至 2002 年 9.2.0.1 版的预认证漏洞（CVE-2026-127507，代号 Oracle24Shell）：具备数据库网络访问权限并知道数据库名的攻击者无需登录或用户交互，即可在该服务器上以运行数据库的 Oracle 操作系统账户执行命令，甲骨文将其评为 9.8 分。受影响版本为 19.3 至 19.32、21.3 至 21.24 和 23.4.0 至 23.26.3；19c 和 23ai 应分别升级至 19.33 或更高版本和 23.26.4 或更高版本，21c 由本次 12 月更新覆盖。发现方 Xint 表示，尽管公告将攻击途径列为 HTTPS，研究人员也能通过 TCP 1521 端口上的普通数据库监听器触达同一代码，并在 Oracle Database Free 23.26.3.0.0（64 位 Linux）上验证了该问题。公共公告未列出确切修补构建号，需查阅 My Oracle Support 的客户补丁文档，因此仅查看版本横幅不能确认修复已安装；截至报道时，发现方称尚无已知利用，且只发布了技术分析和演示，而非利用代码。

rss · The Hacker News · 12月16日 06:26

**「背景」** Oracle Database 内置的 XML DB 负责处理数据库收到的 Web 请求，并在核对身份前读取调用方发送的授权头，这使缺陷可在未登录状态下被触达。Xint 表示，同类错误自 2002 年发布的 9.2.0.1 版起就存在于 Oracle Database 中，2001 年的版本则没有；在更早版本中，有缺陷的代码位于另一条登录路径，且通过单独的 Web 端口默认启用。

**「应对建议」** 运行受影响版本的组织应尽快升级到对应修补版本；在补丁到位前，Xint 建议将 1521 端口的数据库监听器限制给可信客户端，并在没有应用依赖时阻断 XML DB 的 HTTP 路径，同时指出 Web 应用防火墙不能替代这些措施，因为它可能看不到发往数据库监听器的流量。由于漏洞代码在登录前运行，数据库登录记录无法判断是否被利用，应改为检查监听器连接和主机进程日志。

**标签**: `#Oracle Database`, `#vulnerability`, `#remote code execution`, `#security patch`, `#XML DB`

---

<a id="item-tech-news-9"></a>
### [Bex 供应链攻击利用公开 GitHub Actions 日志外泄密钥](https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html) ⭐️ 7.0/10

安全研究人员披露，拥有约 219 个 fork 和 2000 个 GitHub 星标的开源自托管部署平台 bex（bex-co/bex）遭到供应链攻击：恶意提交以维护者 Git 身份“puncsky”直接推送到 main，绕过拉取请求和审查，并在约两个半小时内分三阶段执行。第一阶段修改 scripts/fetch-app-kubeconfig.sh 和 scripts/restore-keyvalue.sh，将 runner 环境和生产 kubeconfig 发往 109.238.87\[.\]4:46001/i126；第二阶段修改另外四个 CI 脚本及 scripts/lib/public\_log.py，改为不建立网络连接，直接输出编码后的 Kubernetes Secrets，并修改仓库自身的日志脱敏器使其放行。第三阶段利用组织 GitHub App 身份 bex-co\[bot\] 创建短期分支并推送专门转储密钥的工作流，但 StepSecurity 称相关 8 次提交在 GitHub 上均无运行记录，且生产密钥已限制在受保护环境中，因此该阶段很可能失败。Socket 建议将所有可能被受影响工作流触及并符合收集条件的密钥视为已泄露。

rss · The Hacker News · 12月15日 16:22

**「背景」** GitHub Actions 对已注册密钥的遮蔽基于精确值匹配：只有密钥的完整原值出现在输出中时才会被替换为掩码，任何编码或变换后的形式都不会被识别。bex 仓库自身还在 CI 中运行日志脱敏脚本（scripts/lib/public\_log.py）来过滤敏感输出，并已将生产密钥限制在受保护的环境中；但前两个阶段的恶意提交运行在 main 分支的可信工作流内，因此绕过了这一环境限制。

**「影响」** 这一事件表明，在公开仓库中，GitHub Actions 构建日志可被当作无需出站连接的外泄通道：GitHub 只对精确匹配的已注册密钥做掩码，而 .HEX、.REV、.DOT 三种可逆编码都能绕过它。Socket 建议在整个生态的 CI 日志中搜索“EXFILB64::”和异常长的 Base64 字符串，并轮换受影响工作流可访问的所有生产凭证；第一、二阶段之所以能绕过受保护环境限制，是因为它们运行在 main 上的受信任工作流中。

**标签**: `#supply chain security`, `#GitHub Actions`, `#CI/CD security`, `#secrets exfiltration`, `#open source security`

---

<a id="item-tech-news-10"></a>
### [CISA 警告西门子 SENTRON 7KT PAC1261 存在严重 Linux 内核漏洞](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-11) ⭐️ 7.0/10

美国 CISA 发布工业控制系统安全公告 ICSA-26-349-11，指出西门子 SENTRON 7KT PAC1261 Data Manager 的所有版本均受 CVE-2026-98432 影响，CVSS 3.1 基础评分为 9.8（严重）。该漏洞是 Linux 内核 IPv4 TCP 连接处理中的释放后使用（use-after-free）：inet\_opt 与 ireq\_opt 在相关套接字释放时使用普通 kfree\(\) 而非 kfree\_rcu\(\)，并发处理重传 SYN 或请求套接字迁移时可能访问已释放内存，未经身份验证的远程攻击者或可造成内存破坏、拒绝服务，甚至执行任意代码。公告称目前没有可用修复，西门子正在准备补丁；在修复发布前，建议仅在受控网络区域内运行该产品，并将网络连接限制在该区域内的可信服务。

rss · CISA Advisories · 12月15日 12:00

**「背景」** 在 Linux 内核的 IPv4 TCP 处理中，\`tcp\_v4\_syn\_recv\_sock\(\)\` 会把请求套接字的 \`ireq\_opt\` 指针直接交给子套接字而不复制，而内核上游补丁指出：自提交 079096f103fa 将 \`syn\_recv\` 请求安装进 ehash 表后，请求套接字可不再持有监听锁被处理。若另一 CPU 同时为同一请求套接字构建重传 SYN 的 SYNACK，子套接字可能已被释放，而 \`inet\_sock\_destruct\(\)\` 与 \`tcp\_v4\_reqsk\_destructor\(\)\` 仍以普通 \`kfree\(\)\` 释放该选项结构，从而在 \`ip\_options\_build\(\)\` 等读路径上造成释放后使用。该补丁将这两处改为 \`kfree\_rcu\(\)\`，使释放等待一个 RCU 宽限期；请求套接字迁移（\`net.ipv4.tcp\_migrate\_req=1\` 或 BPF 程序）下的共享选项问题也由此得到覆盖，而 IPv6 的对应迁移问题被留待单独补丁处理。

**「实际影响」** 由于所有版本的 SENTRON 7KT PAC1261 Data Manager 都受影响，且西门子目前尚未发布修复程序，部署在能源或关键制造环境中的用户只能依靠网络隔离来降低风险：将设备限定在受控网络区域，并把连接限制在该区域内的可信服务。漏洞位于 Linux 内核的 IPv4 TCP 处理逻辑而非西门子的应用代码，因此后续修复很可能需要随内核更新提供；第三方报道称目前尚无已知的在野利用（西门子公告编号 SSA-427637）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.controlshield.co.uk/post/siemens-sentron-7kt-pac1261-data-manager-affected-by-critical-linux-kernel-flaw-no-fix-yet">Siemens SENTRON 7KT PAC1261 Data Manager affected by…</a></li>
<li><a href="https://productcert.siemens.com/productcert/html/ssa-427637.html">SSA-427637 - productcert.siemens.com</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#vulnerability`, `#Linux kernel`, `#industrial control systems`, `#Siemens`

---

<a id="item-tech-news-11"></a>
### [CISA 警告 Schneider Electric 产品受 Brotli 严重漏洞影响](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-03) ⭐️ 7.0/10

CISA 发布 ICSA-26-349-03 公告，警告 Schneider Electric 多款产品使用的 Google Brotli 解压库存在 CVE-2026-111497 漏洞；该漏洞为 CWE-787 越界写，影响 Brotli 1.0.3 至 1.2.0，CVSS 3 评分为 9.8。公告称，远程未认证攻击者可利用特制 Brotli 压缩流破坏相邻解码器状态内存，导致拒绝服务、泄露敏感信息，并可能执行任意代码。受影响范围包括 CIPOptimize、Modicon、EcoStruxure、Pro-face 等 20 项 Schneider Electric 产品，公告还提到 Node.js 和 Microsoft .NET 等第三方组件。Schneider Electric 表示多数产品的修复计划在未来版本中提供，当前建议通过网络分段和访问控制限制风险。

rss · CISA Advisories · 12月15日 12:00

**「漏洞背景」** CVE-2026-111497 是 Google Brotli 解码器 c/dec/decode.c 中的 CWE-787 越界写漏洞，根因与块类型 switch 处理有关，影响 1.0.3 至 1.2.0 版本；相关记录列出的修复版本包括 1.0.10、1.1.1 或 1.2.1。由于任何解压攻击者构造的 Brotli 流的应用都可能触发该漏洞，其风险面不限于某一宿主产品，而是覆盖所有接收不可信 Brotli 压缩数据的组件。

**「影响与行动」** 对使用上述产品的工业和关键基础设施运营方而言，在官方修复发布前应把工程工作站和设备通信限制在可信网络与授权用户内，并关注公告更新。公告对 EcoStruxure Machine Expert 用户另建议升级到 v2.6.1，并正确配置 Windows 身份验证及 Active Directory 或本地账户。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-111497">CVE-2026-111497 - Red Hat Customer Portal</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-111497">CVE-2026-111497 - Vulnerability Details - OpenCVE</a></li>

</ul>
</details>

**标签**: `#security advisory`, `#Brotli`, `#industrial control systems`, `#CISA`, `#vulnerability management`

---

<a id="item-tech-news-12"></a>
### [西门子 Private Mendix Platform 受 OpenJDK 高危漏洞影响](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-09) ⭐️ 7.0/10

CISA 公告称，Siemens Private Mendix Platform 的 V1.24、V2.8.0 和 V2.8.1 中低于 2.8.2 的版本受 OpenJDK HotSpot 漏洞 CVE-2026-114938 影响。OpenJDK 项目已于 2026 年 11 月 17 日发布安全更新；该漏洞位于硬件加速的 Base64 解码器，属于堆越界写（CWE-122），可使远程未认证攻击者造成内存损坏并可能执行任意代码，但利用条件被描述为“较难利用”，且需向相关组件 API 提供数据（如通过 Web 服务），不涉及不受信任的 Java Web Start 应用或 Applet。其 CVSS 3.1 基准分为 8.1，评级为高危，向量为 AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H。西门子建议拉取更新后的运行时基础镜像：V1.24 和 V2.8.0 使用 Private Cloud Registry（private-cloud.registry.mendix.com/app-building-blocks），V2.8.1 使用 OCI Registry（registry.mendix.com/private-cloud/app-building-blocks）。

rss · CISA Advisories · 12月15日 12:00

**「背景」** Private Mendix Platform 的运行时基础镜像包含 OpenJDK HotSpot JVM。此次问题源于 OpenJDK 项目于 2026 年 11 月 17 日修复的硬件加速 Base64 解码器堆越界写入漏洞 CVE-2026-114938（别称“Java4Shell”）；远程未认证攻击者可通过向相关 API 提供数据触发内存破坏，并可能执行任意代码。

**「影响与处置」** 受影响组织需要换用更新后的应用运行时基础镜像：V1.24 和 V2.8.0 部署应从 private-cloud.registry.mendix.com/app-building-blocks 拉取，V2.8.1 部署应从 registry.mendix.com/private-cloud/app-building-blocks 拉取，并在部署中启用新镜像。外部报道指出，该 Java4Shell 漏洞的利用要求 x86-64 处理器支持 AVX-512 VBMI，这可作为排查暴露面的条件，但不能替代上述修复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.securityweek.com/java4shell-exploitation-attempts-begin-as-vendors-rush-out-advisories/">Java 4 Shell CVE - 2026 - 114938 Exploited in the Wild - SecurityWeek</a></li>

</ul>
</details>

**标签**: `#security-advisory`, `#OpenJDK`, `#CVE-2026-114938`, `#Siemens-Mendix`, `#vulnerability-management`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MI355X 多节点分离推理扩展 Kimi K3.1 Pro](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) ⭐️ 8.0/10

rss · vLLM Blog · 12月16日 00:00

**「背景」** Kimi K3.1 Pro 是 2.8T 参数的 1M 上下文混合 MoE 模型，而智能体工作负载会反复重放 100K+ token 历史。作者指出，单节点 8 卡 MI355X 将 prefill 和 decode 耦合在同一并行布局与 HBM 池中，低并发时算力闲置，高多轮负载下 KV 容量耗尽。

**「方案」** vLLM 的分池方案让 prefill 固定为 TP8/DCP8+EP8，decode 则按批次形态分化：低 ITL 场景用 DCP1、草稿 K=7，经同轨 MoRI-IO 完成 DCP8→DCP1 交接；吞吐场景用 DCP8、K=4，并把单 D 序列上限提高到 16/96，使 P:D 比例随并发目标在 1P1D–2P3D 间重平衡。按作者使用的 InferenceX 参考价 $1.50/GPU-hr，多节点 DI 在重叠交互性点比单节点提升 21.9%–48.4% 的每 GPU 吞吐与 tokens/$，2P3D c264 达 63.1M tokens/$，1P1D c8 达 335.3 tok/s/user。系统还把约 1.8 TB/节点（2P3D 共约 9 TB）主机 DRAM 通过 MoRI-UMBP 组成共享 KV 缓存，在 c264 提供 62.2% 的查询 prefill token，并以 SPF 准入和负载感知路由在组件测试中降低恢复后等待 66.6%、P90 TTFT 11.7%。在 prefill 侧，去除 MegaMoE EP8 周边的 TP 集合通信，把 128K 基准从慢 11% 扭转为快 9.9%，再加 Large-M 4-bit MXFP4 后降至中位墙钟时间 −14.7%，同时通过显存去重与工作区治理保留 44.73 GiB（P）/72.60 GiB（D）可用 KV/GPU。

**「启示」** 作者由此认为，多节点 DI 的 TCO 收益来自按阶段匹配并行度和 P:D 比例、以主机 DRAM 替代 GPU 重算，以及同步回收集合通信和显存开销，而非单纯增加 GPU；但这些证据来自厂商主导的特定模型、硬件与基准配置。

**标签**: `#disaggregated inference`, `#vLLM`, `#AMD MI355X`, `#MoE inference`, `#KV cache optimization`

---