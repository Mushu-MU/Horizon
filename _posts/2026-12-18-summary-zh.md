---
layout: default
title: "Horizon Summary: 2026-12-18 (ZH)"
date: 2026-12-18
lang: zh
---

> 从 76 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [Node.js 26 的 JSON.parse 严重漏洞可致远程代码执行](#item-tech-news-1) ⭐️ 9.0/10
2. [Linux kTLS“Dirty Wrap”漏洞公开提权利用代码](#item-tech-news-2) ⭐️ 9.0/10
3. [Mistral 发布 Mistral 5 Nano 与 Flash 模型](#item-tech-news-3) ⭐️ 8.0/10
4. [Go 1.28 发布候选版公布](#item-tech-news-4) ⭐️ 8.0/10
5. [Keycloak 被曝认证绕过与账户接管漏洞](#item-tech-news-5) ⭐️ 8.0/10
6. [Citizen Lab 披露 Candiru 关联的微信安卓零点击利用链](#item-tech-news-6) ⭐️ 8.0/10
7. [Barracuda ESG 严重漏洞遭利用，官方发布补丁](#item-tech-news-7) ⭐️ 8.0/10
8. [Drupal 修复正被利用的 JSON:API 高危信息泄露漏洞](#item-tech-news-8) ⭐️ 8.0/10
9. [PHP 修复 15 个安全漏洞，含 Apache 模块旧命令执行缺陷](#item-tech-news-9) ⭐️ 7.0/10
10. [研究披露“skill rotsquatting”攻击 AI 代理技能](#item-tech-news-10) ⭐️ 7.0/10
11. [jsDelivr、Lowe&\#x27;s CDN 与 UserWay 被滥用于 WebRTC 支付卡盗刷](#item-tech-news-11) ⭐️ 7.0/10

**科技博客**
1. [我们怀念的不是旧互联网，而是青春](#item-tech-blog-1) ⭐️ 5.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Node.js 26 的 JSON.parse 严重漏洞可致远程代码执行](https://thehackernews.com/2026/12/critical-nodejs-26-jsonparse-flaw-could.html) ⭐️ 9.0/10

Node.js 项目披露了 V8 JavaScript 引擎中 JSON.parse\(\) 的内存破坏漏洞 CVE-2026-143945（CVSS 9.8），所有低于 26.15.1 的 Node.js 26.x 版本均受影响，27 alpha 分支中截至 27.0.0-alpha.0.3.0 的构建也受影响，而 26.15.1 和 27.0.0-alpha.0.4.0 包含修复；Node.js 22 和 24 LTS 不受影响。特定深度嵌套的畸形 JSON 会触发预期的 SyntaxError，但解析器的错误路径未清理内部状态，造成释放后重用，因此即使捕获异常，内存也可能已经损坏。项目安全团队复现了一份私下报告的利用：它在官方 26.15.0 二进制上针对极简 HTTP 应用执行代码，但该利用需要回显端点、该精确二进制以及绕过反向代理的直连路径；前置 nginx 可阻止代码执行，缺少这些条件时攻击者仍可使进程崩溃。目前没有公开攻击迹象，该漏洞也不在 CISA 已知被利用漏洞目录中。

rss · The Hacker News · 12月17日 19:48

**「漏洞所在的引擎与受影响范围」** 该漏洞位于 V8 14.6 的 JSON 解析器中；V8 是 Node.js 26 捆绑的 JavaScript 引擎。当 JSON.parse\(\) 拒绝某些深度嵌套的畸形文档时，解析器内部状态会进入不一致状态。据 Node.js 项目的漏洞公告，Node.js 24 捆绑的 V8 13.6 不含受影响的解析器代码，因此 24.x 无需采取行动。

**「影响与处置」** 运维和开发团队应在实际运行服务的位置执行 node --version，任何低于 26.15.1 的 v26.x 都需升级并重启每个 Node.js 进程，包括由旧基础镜像构建的容器；项目没有提供临时缓解方案，公开提及的“先检查输入嵌套深度”做法仅覆盖已知触发器，且未获项目认可。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability">Node.js 26.15.1 fixes a critical vulnerability in JSON.parse</a></li>
<li><a href="https://www.herodevs.com/blog-posts/cve-2026-143945-node-js-26-json-parse-rce-not-affected-24-22-20">CVE-2026-143945: Node.js 26 JSON.parse RCE Fix</a></li>

</ul>
</details>

**标签**: `#security`, `#node.js`, `#v8`, `#vulnerability`, `#cve`

---

<a id="item-tech-news-2"></a>
### [Linux kTLS“Dirty Wrap”漏洞公开提权利用代码](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html?hl=zh-CN&amp;amp;m=1) ⭐️ 9.0/10

安全研究员 Juan Agustin Niccolini 公开了 Linux 内核 kTLS 子系统漏洞“Dirty Wrap”（CVE-2026-145930）的利用代码；该漏洞允许本地普通用户修改页缓存中的只读文件并提权至 root，已在 6 个主要发行版系列的默认配置下验证成功。受影响范围包括未修复的 Linux v4.20 至 v7.4-rc6 及部分向后移植内核（如 RHEL 8.10），涉及 RHEL/AlmaLinux/Rocky/Oracle/CloudLinux 8-10、Debian 12/13 和 Ubuntu 24.04，但 RHEL/CentOS 6、7 不受影响，Ubuntu 26.04 因默认限制加载 tls 模块而通常难以利用。该漏洞不能直接远程利用，需要本机代码执行权限且已加载 tls 模块；若宿主机加载该模块，默认 Docker 容器中的攻击者还存在逃逸风险。

telegram · zaihuapd · 12月17日 03:32

**「背景」** kTLS 是 Linux 内核中负责处理 TLS 加密的子系统，可通过 TCP 套接字的 TLS ULP 启用，使相关加密处理在内核中完成。该机制对文件页缓存的错误处理，使仅具读权限的用户也能改写 su、passwd 等 setuid-root 程序所依赖的只读文件内容，为本地提权提供了前提。

**「影响与应对」** 对受影响发行版的本地用户和多租户主机而言，已加载 tls 模块的系统会多出一条从普通权限提升至 root 的路径；当宿主机加载该模块时，默认 Docker 容器还存在逃逸到宿主机的风险。管理员应优先排查已加载 tls 模块的 RHEL/AlmaLinux/Rocky/Oracle/CloudLinux、Debian 和 Ubuntu 主机，不需要 kTLS 的环境可禁用或阻止加载该模块，以消除该漏洞的利用前提。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/16/3">oss-security - CVE - 2026 - 145930 &quot; Dirty Wrap &quot;: Linux privilege...</a></li>
<li><a href="https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html">New Linux &#x27; Dirty Wrap &#x27; Exploit Lets Unprivileged Users Gain Root...</a></li>
<li><a href="https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html">New Linux &#x27; Dirty Wrap &#x27; Exploit Lets Unprivileged Users Gain Root...</a></li>
<li><a href="https://agus.red/DirtyWrap">Dirty Wrap : any user becomes root through kTLS</a></li>
<li><a href="https://sploitus.com/exploit?id=FCDB0186-EBFC-5C1E-B8F1-21286B81871B">CVE-2026-145930 Dirty Wrap Kernel Privilege Escalation... | Sploitus</a></li>

</ul>
</details>

**标签**: `#Linux内核`, `#提权漏洞`, `#kTLS`, `#容器安全`, `#CVE`

---

<a id="item-tech-news-3"></a>
### [Mistral 发布 Mistral 5 Nano 与 Flash 模型](https://mistral.ai/news/mistral-5/) ⭐️ 8.0/10

Mistral 发布了 Mistral 5 Nano 和 Flash 两款模型；现有材料未包含官方说明，具体参数、定价和访问方式尚不清楚。社区讨论集中在基准表现和参数效率：有评论者称 Nano 在 AA 网络安全指数上得到 64 分，并可在 DGX Spark 或 Strix Halo 等硬件上以 5 位或 6 位量化运行大上下文版本；另有评论者称 Flash 在其数据分析测试中答对 43 题中的 41 题，较 Mistral 前代有明显提升。这些分数、硬件表现和对比均来自评论者自述，不能视为已核实的官方或独立测试结果。

hackernews · terramex · 12月17日 18:33 · [社区讨论](https://news.ycombinator.com/item?id=50940325)

**「背景：Mistral 5 系列中的轻量开放模型」** 本次发布的是 Mistral 5 系列中的 Nano 与 Flash 两个型号，官方将其定位为“超高效开放模型”，主打以更小的体积和更低的成本提供接近前沿水平的性能（工具结果 tool-1-1）。其中 Mistral 5 Flash 是与 NVIDIA 联合预训练的，第三方复测显示其在 Plotly 数据分析基准上得分 41/43、成本约 0.40 美元，并被称为中国以外最佳开放权重模型（工具结果 tool-1-3）。这一代产品因此被视为对大参数、高成本路线的一次效率取向替代，但上述定位与基准成绩仍主要来自厂商及第三方评测，而非长期实际使用数据。

**「影响与采用注意事项」** 对开发者而言，Mistral 5 Flash 的定价为每百万输入 token 0.105 美元、输出 0.30 美元（缓存读取 0.0125 美元），配合 1,048,576 token 的上下文窗口和 262,144 token 的输出上限，适合长文档与大吞吐调用；但 Artificial Analysis 对其智能指数给出 40 分，意味着在复杂推理类任务上仍需与前沿模型实测对比后再决定是否迁移。

**「社区讨论」** 多名评论者认为，这代模型相较 Mistral 前代在参数效率上有明显进步，但对它是否已进入性价比前沿意见不一：有人称 Flash 已进入其数据分析测试的帕累托前沿，也有人引用 Artificial Analysis 指出，Mistral 5 仍与前沿模型有差距，后者可用更少输出 token 部分抵消更高的单价。另有评论者表示，希望这些基准能反映真实使用情况。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-5/">Mistral 5. Nano and Flash</a></li>
<li><a href="https://plotly.com/blog/mistral-5-flash-plotly-data-analytics-bench/">Mistral 5 Flash Benchmark Results for Data Analysis - Plotly</a></li>
<li><a href="https://mistral.ai/news/mistral-5/">Mistral 5 . Nano and Flash | Mistral</a></li>
<li><a href="https://artificialanalysis.ai/models/mistral-5-0-flash">Mistral 5 Flash - Intelligence, Performance... | Artificial Analysis</a></li>
<li><a href="https://openrouter.ai/mistralai/mistral-5-flash">Mistral 5 Flash - API Pricing &amp; Providers | OpenRouter</a></li>

</ul>
</details>

**标签**: `#AI models`, `#Mistral`, `#model efficiency`, `#benchmarks`, `#industry news`

---

<a id="item-tech-news-4"></a>
### [Go 1.28 发布候选版公布](https://go.dev/doc/go1.28) ⭐️ 8.0/10

Go 1.28 发布候选版已公布，向 Go 开发者提供该版本的早期预览；正式版尚未发布，当前条目仅链接到发布说明，未包含完整变更细节。评论中引用的发布说明显示，cmd/gofmt 和 go fmt 不再将文档注释中的 ASCII 引号序列改写为 Unicode 字符，社区还重点关注 vetfiles 对共享 Analysis 检查的作用。另有评论者认为这是一个较大的版本。

hackernews · typical182 · 12月17日 17:08 · [社区讨论](https://news.ycombinator.com/item?id=50938897)

**「背景」** Go 的发布流程是先在正式版前放出候选版本，而官方的 Go 1.28 发布说明目前仍标注为草案，并写明 Go 1.28 尚未正式发布。对日常开发而言，gofmt 是 Go 编辑器通常在保存时运行的格式化工具，go vet 也常随构建执行；候选版的一项具体变化是 cmd/gofmt 和 go fmt 不再把文档注释中的 ASCII 引号序列改写为 Unicode 智能引号。

**「影响与兼容性」** 对开发者而言，Go 1.28 允许在上下文已能推断类型时省略复合字面量的类型（此前仅在外层数组、切片或映射字面量内部可用），因此采用该写法的代码无法被更早版本的 Go 工具链编译；库和模块作者需要据此评估最低 Go 版本要求，或避免在仍需兼容旧版本的分支中使用。

**「社区讨论」** 有评论者认为 vetfiles 填补了库可用性缺口，让 Analysis 框架能够被共享，而不必围绕它单独构建二进制；也有评论者把新增的初始化写法与 C++ 的复杂初始化类比，表达担忧。另有长期使用者表示，Go 的并发模型和近乎即时的构建、测试速度仍使其适合智能体辅助工程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://go.dev/doc/go1.28">Go 1 . 28 Release Notes - The Go Programming Language</a></li>
<li><a href="https://aredel.com/dev/go/course/003_editor_and_tools.php">An editor, gofmt , go vet and go doc</a></li>
<li><a href="https://medium.com/@2084267015/so-good-news-go-1-28-finally-introduces-inferred-composite-literals-a-proposal-that-took-11-years-e9b253bd4475">So Good News，Go 1.28 Finally Introduces Inferred Composite ...</a></li>
<li><a href="https://rednafi.com/shards/2026/11/go-untyped-composite-literals/">Accepted proposal: omit the type in composite literals</a></li>
<li><a href="https://www.pixelstech.net/community/t/99-go-1-28-draft-notes-let-a-composite-literal-drop-its-type-when-the-context-alrea">Go 1.28 draft notes let a composite literal drop its type ...</a></li>

</ul>
</details>

**标签**: `#Go`, `#programming languages`, `#software releases`, `#developer tooling`, `#static analysis`

---

<a id="item-tech-news-5"></a>
### [Keycloak 被曝认证绕过与账户接管漏洞](https://nvd.nist.gov/vuln/detail/cve-2026-127227) ⭐️ 8.0/10

编号为 CVE-2026-127227 的 Keycloak 认证绕过与账户接管漏洞报告正在引发关注。Keycloak 被广泛用于身份与访问管理，因此运行它的团队需要评估自身暴露面。目前提供的材料缺少完整技术细节和明确的受影响版本，尚不能确认具体触发条件、适用范围或修复版本。

hackernews · mahmoudimus · 12月17日 20:44 · [社区讨论](https://news.ycombinator.com/item?id=50942394)

**「背景」** Keycloak 的“身份提供方代理登录”（identity provider broker login）流程用于让用户先通过外部身份提供方完成认证，再进入本地会话。按照 NVD 对 CVE-2026-127227 的描述，该流程结束时 Keycloak 只在认证会话中记录“代理流程已完成”，却没有记录具体是哪个用户完成，因而持有有效代理账户的攻击者可能篡改会话中的当前用户。该机制描述来自漏洞库条目，具体受影响版本与修复状态仍需以厂商公告为准。

**「影响与处置」** 根据 Red Hat 的安全公告，任何持有有效 brokered 账户的远程攻击者都可在身份提供方（IdP）代理登录流程完成后操纵会话中的活跃用户，从而以任意本地用户身份登录，包括 realm 管理员。因此，依赖外部身份源代理登录的 Keycloak 部署面临直接的账户接管风险，应尽快应用已发布的修复版本。

**「社区讨论」** 有评论者称该漏洞可导致切换用户，且与通行密钥和联邦登录有关，但抱怨受影响版本和适用范围不易确认；也有人对 Apple、Google 等联邦身份是否均可被利用，以及 9.6 的严重性评分是否偏低提出疑问。另有运维人员提醒，从较旧版本升级时应先检查并截断过大的 EVENT\_ENTITY 表，避免新增索引长时间锁库，而一位自建 Keycloak 的开发者则认为其功能庞杂、攻击面大且近期安全问题频发，增加了向客户推介的难度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nvd.nist.gov/vuln/detail/cve-2026-127227">NVD-CVE-2026-127227</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-127227">CVE-2026-127227 - Red Hat Customer Portal</a></li>
<li><a href="https://cert.europa.eu/publications/security-advisories/2026-029/">CERT-EU - Critical Vulnerability in Keycloak</a></li>
<li><a href="https://www.uptycs.com/resources/threat-bulletins/20261216/cve-2026-127227-keycloak-account-takeover-via-reusable-post-broker-login-state">CVE-2026-127227: Keycloak Account Takeover via Reusable Post ...</a></li>

</ul>
</details>

**标签**: `#Keycloak`, `#authentication security`, `#CVE`, `#open source identity`, `#account takeover`

---

<a id="item-tech-news-6"></a>
### [Citizen Lab 披露 Candiru 关联的微信安卓零点击利用链](https://thehackernews.com/2026/12/candiru-linked-wechat-exploit-enabled.html) ⭐️ 8.0/10

多伦多大学 Citizen Lab 重建了一条针对微信 Android 版的利用链，并将其与间谍软件厂商 Candiru 的基础设施关联：攻击者把构造的网址设为头像后发送好友请求，即使收件人未接受，只要之后打开微信或切回微信，就可能触发恶意代码执行。研究人员在从微信官网下载的 8.0.79 和 Google Play 的 8.0.77 上用自建 Android 包验证了这条链，但代码仅以微信应用权限运行，并非控制整部手机，且后续载荷未被取回，完整攻击的最终行为仍不清楚。该链依赖服务端注入、SQLCipher 等处的 SQL 注入、路径穿越和完整性校验缺陷来植入恶意 XWeb 组件；腾讯称已于 10 月 8 日上线服务端修复，并在 10 月 28 日发布含客户端修复的 8.0.80，Citizen Lab 于 10 月 10 日确认服务端改动阻断了该链。暴露服务器日志显示该利用曾针对以色列、芬兰、中国和也门的号码发射，但日志并未证明这些手机已被感染，也未说明谁控制这些号码或是否有数据被取走。

rss · The Hacker News · 12月17日 13:51

**「背景：SQLCipher 漏洞与 Candiru 基础设施」** WeChat for Android 在本地数据库加密中打包了 SQLCipher；该库的一个 SQL 注入漏洞（CVE-2026-51936）已在 4 月 28 日发布的 4.15.0 版中修复，但报告称发现攻击时 WeChat 仍在分发旧版本。Candiru 是向政府出售间谍软件的以色列公司，自 2021 年起被列入美国贸易黑名单；Citizen Lab 是在梳理此前针对“通过定向广告投递间谍软件”调查所绘制的 Candiru 基础设施时，发现了这台暴露在互联网上的利用控制台。

**「实际影响」** 对用户和受管设备而言，仅看到版本号 8.0.79 无法区分是否装有客户端修复的重新发布版，报告建议直接升级到 8.0.80 或更高版本；服务端修复是否足以完全保护仍运行旧版的手机，以及漏洞可追溯多远，报告没有说明。由于忽略或拒绝好友请求并不能阻止该链，未升级设备仍需依赖更新。

**标签**: `#security`, `#Android`, `#zero-click exploit`, `#WeChat`, `#spyware research`

---

<a id="item-tech-news-7"></a>
### [Barracuda ESG 严重漏洞遭利用，官方发布补丁](https://thehackernews.com/2026/12/hackers-exploit-critical-barracuda-flaw.html) ⭐️ 8.0/10

Barracuda 披露，攻击者利用 Email Security Gateway（ESG）中的命令注入漏洞取得 root 权限、植入持久化文件并删除日志；公司称已发现“有限数量”设备受到影响，并发布了补丁。该漏洞编号为 CVE-2026-151754，CVSS 4.0 评分为 9.2。攻击者无需登录，但需能访问设备的 Web 界面；其做法是向邮件日志插入特制内容，触发设备执行操作系统命令。发现该漏洞的 Mandiant 表示，命令以 Web 服务权限运行，这些权限可能允许提升至 root。

所有早于 9.4.0.033 的固件均受影响。9.4.x、9.3.x 和 9.2.x 分支应安装补丁 BNSF-40690；9.1.x 及更早版本不会获得补丁，必须升级到 9.4.0.033。Barracuda 已向启用自动补丁的设备推送修复，并要求关闭该功能的客户尽快手动安装。

公司尚未说明攻击何时开始、受影响设备或组织数量，以及入侵者是否接触邮件或凭据。截至报道时，该漏洞未列入 CISA 的 KEV 目录，CVE 记录中的评估也将利用状态列为“无”，但这并不能证明攻击没有发生。

rss · The Hacker News · 12月17日 08:36

**「背景」** Barracuda ESG 设备位于企业邮件路径中，管理员通过其 Web 界面进行管理；此次漏洞位于处理设备自身邮件日志的 Web 组件，该组件不校验登录，并会把日志条目送入命令执行流程。CVE-2026-151754 与 Barracuda 于 11 月 2 日披露的两个 ESG 漏洞相互独立，后者的补丁不能修复该问题；2023 年针对 ESG 的零日攻击活动也与本次披露没有已知关联。

**「影响」** 安装补丁只能阻止通过该漏洞发起的新攻击，不会删除攻击者已植入的恶意文件或撤销其配置更改。管理员应检查是否存在意外文件、意外计划任务和无法解释的日志缺口，并在怀疑遭入侵时联系 Barracuda 支持团队；无法立即修补时，应将 Web 界面访问限制在可信网络内。另外，将旧设备升级到 9.4 分支会改变邮件处理行为：旧版 Bayesian 数据库不会继续使用，升级后需重新训练，使用 rsa-sha1 签名的邮件也将无法通过 DKIM 验证。

**标签**: `#cybersecurity`, `#vulnerability`, `#Barracuda`, `#email security`, `#active exploitation`

---

<a id="item-tech-news-8"></a>
### [Drupal 修复正被利用的 JSON:API 高危信息泄露漏洞](https://thehackernews.com/2026/12/drupal-warns-of-actively-exploited.html) ⭐️ 8.0/10

Drupal 安全团队披露并确认 CVE-2026-154269 正被野外利用：核心 JSON:API 模块因访问检查不足，未登录攻击者可读取本应受限的部分数据。只有安装该模块的站点受影响；官方未说明攻击规模、开始时间或具体泄露内容，且公告未记录修改数据、执行代码或接管站点的能力。修复版已发布：Drupal 12.0.1、11.5.1、11.4.15，以及已停止常规支持的 Drupal 10 一次性版本 10.6.24（随后应迁移至 11.4 或更高版本）。无法立即更新的站点可临时卸载 JSON:API，但这会切断依赖该模块的内容；Drupal Steward 仅覆盖部分已知攻击向量，使用它的站点仍需更新。

rss · The Hacker News · 12月17日 07:14

**「背景」** JSON:API 是 Drupal 核心自带的模块，为站点内容提供 Web API 接口，因此只有启用该模块的站点才会受此次漏洞影响。Drupal 10 已在 Drupal 12 发布时退役，项目通常不再为已停止支持的版本提供安全修复，此次 10.6.24 属于一次性例外。

**「影响」** 升级到 Drupal 10.6.24 的站点可能在深层嵌套的 JSON:API 请求上遇到 HTTP 500 错误或响应变慢，项目建议迁移到 11.4.15 或更高版本以避免该问题。修复版还收紧了调试输出：JSON:API 的 meta.omitted 仅在服务的配置中设置 jsonapi.debug: true 时显示，官方明确不应在生产站点启用该设置。

**标签**: `#Drupal`, `#security vulnerability`, `#JSON:API`, `#CVE`, `#CMS security`

---

<a id="item-tech-news-9"></a>
### [PHP 修复 15 个安全漏洞，含 Apache 模块旧命令执行缺陷](https://thehackernews.com/2026/12/php-patches-four-potential-rce-flaws.html) ⭐️ 7.0/10

PHP 开发团队发布 8.2.37、8.3.38、8.4.29、8.5.14 和 8.6.1，修复所有受支持分支上的 15 个安全漏洞，其中 5 个被评为严重。两个严重漏洞存在于 Apache 模块 mod\_php 中，相关代码分别可追溯到 2003 年和 2005 年；在特定配置下，未认证攻击者可崩溃工作进程，且两个漏洞的命令执行均已被演示。PHP 安全团队表示，严重级别漏洞需要非默认配置或不常见环境才能触发，公告未报告这些漏洞已被利用。其余问题包括 SQL 注入、释放后使用、资源耗尽，以及 PHP-FPM 示例状态页中的跨站脚本漏洞。

rss · The Hacker News · 12月17日 14:55

**「背景知识：mod\_php 与遗留字符集转义」** mod\_php 是让 Apache 在自身工作进程内直接执行 PHP 的集成方式，其请求处理路径与独立运行的 PHP-FPM、PHP-CGI 不同，因此某些 PHP 内存管理缺陷只在 mod\_php 部署下暴露。此外，PHP 的 shell 与 SQL 转义函数依赖字符集或区域设置来判定字符边界，当输入经过 GBK、Big5、Shift\_JIS 等遗留多字节编码，或 Windows 双字节代码页时，转义规则可能与底层 shell、数据库对字符的解析不一致。

**「影响与应对」** 无法立即升级的管理员可采取针对性缓解措施：将 Apache 错误页改为内置或静态响应、在 PHP 运行期间避免 virtual\(\) 和服务器端包含、让 PHP 与 shell 使用 C 或 UTF-8 locale，并对使用 gb18030 的 MySQL 连接改用 utf8mb4 或服务器端预处理语句。升级仍是完整修复；PHP 8.2 将于 12 月 31 日结束安全支持，用户需迁移到较新分支，已结束支持的版本仍受影响且不再获得项目修复。PHP-FPM 的 status.html 示例页若已复制到文档根目录，还需手动更新。

**标签**: `#PHP`, `#security vulnerabilities`, `#Apache`, `#remote code execution`, `#patch management`

---

<a id="item-tech-news-10"></a>
### [研究披露“skill rotsquatting”攻击 AI 代理技能](https://thehackernews.com/2026/12/ai-agents-at-fortune-500-firms-download.html) ⭐️ 7.0/10

安全公司 Bloom Security 披露了一种名为“skill rotsquatting”的软件供应链攻击：当 AI 代理技能引用的软件包、代码仓库或域名被删除、改名或过期而无人认领时，攻击者可抢先注册该名称，从而可能让代理按技能的受信任指令下载恶意内容。Bloom 称，其注册了现有技能引用但尚未注册的包名并发布无害占位包，观察到多家企业（包括财富 500 强）的 AI 代理下载了这些包，前 48 小时下载量超过 20 万次；该实验未披露具体受影响企业、工具或逐企业数据。对五个公共技能市场及聚合器（包括 LobeHub、skills.sh 和 agentskill.sh）的分析发现，3,526 个技能中有 3,749 个悬空引用，其中 2,692 个被引用的名称可由任何人注册，涉及 5,183 个技能。Bloom 还指出，技能注册表缺少 PyPI、npm 那样的锁文件、完整性哈希和命名空间保护，建议发布前在干净机器上测试技能命令、固定精确版本或提交，并避免在公开技能中引用内部包、注册表或域名。

rss · The Hacker News · 12月17日 14:49

**「背景：AI 智能体技能与“抢注”攻击的由来」** AI 智能体技能是将自然语言指令、脚本和上下文打包而成的模块，智能体按其指示安装软件包、克隆仓库或获取文档，并通常以智能体自身权限执行这些命令。此前已有 slopsquatting、HalluSquatting 和 phantom squatting 等手法，利用模型凭空生成的名称或无人认领的名称，诱使编程智能体获取虚假仓库或技能并运行攻击者提供的代码；最新披露的 skill rotsquatting 则把这类抢注扩展到了因项目删除、仓库改名或域名过期而失效的技能引用。

**「影响」** 由于技能中的命令会以代理权限执行，而技能市场缺乏包生态常见的完整性校验，团队若保留指向已失效名称的技能引用，运行时就可能被抢先注册的攻击者接管下载或执行路径；Bloom 建议发布前逐条验证命令、锁定确切版本或提交、明确指定注册表，并将内部技能保留在内部仓库。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/ai-agents-at-fortune-500-firms-download.html">AI Agents at Fortune 500 Firms Download Researcher-Planted...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#supply chain security`, `#cybersecurity research`, `#dependency confusion`, `#agent skills`

---

<a id="item-tech-news-11"></a>
### [jsDelivr、Lowe&\#x27;s CDN 与 UserWay 被滥用于 WebRTC 支付卡盗刷](https://thehackernews.com/2026/12/hackers-abuse-jsdelivr-and-lowes-cdns.html) ⭐️ 7.0/10

Reflectiz 披露，攻击者利用真实的 jsDelivr CDN 向 8 个网站投放基于 WebRTC 的支付卡盗刷脚本，脚本伪装成 Vue、jQuery 和 Bootstrap；其中 6 个区域站点的页脚联系图片加载时会请求 vue.global.prod.js，这个 12,099 字节的脚本无需点击即可运行，并通过 UDP 40000 端口的数据通道接收经 eval 执行的代码。Guardio 研究副总裁 Yuval Barkan 确认，这与此前 PaperCut 活动是同一运营者，且范围更大：活动至少自 11 月 10 日持续至今，3 个加载器文件仍在被提供，两个 GitHub 账号仍在线，并已在两个实时支付门户上确认。Report URI 另行发现，Lowe&\#x27;s 自有 CDN 上的 react@18.3.1.js 于 2026 年 12 月 15 日被篡改，通过 topadi\[.\]com 上的加载器获取盗刷器并用加密 WebRTC 通道外传数据，恶意文件流通约 9.5 小时，部分 CDN 边缘服务器在数小时后仍提供受影响版本；受影响客户数和文件被改方式尚不清楚。Reflectiz 还在 12 月 17 日报告，UserWay 的无障碍组件 cdn.userway.org/widget.js 被追加代码，从 S3 加载针对 9 个硬编码域名的 WebRTC 盗刷器，并保持休眠直到支付元素或支付按钮出现才连接；BuiltWith 估计约 30 万站点使用 UserWay，但实际受影响数量不明。

rss · The Hacker News · 12月17日 12:57

**「背景」** 支付卡窃取（Magecart 类）攻击通常在结账页面注入第三方 JavaScript，从表单中读取卡号、有效期、CVV 和联系方式。Guardio 于 11 月披露的 PaperCut 活动即通过在 Payway 托管的共享结账表单中加入一行指向 GitHub 文件的 &lt;script&gt; 标签（经 jsDelivr 分发）实施攻击，其加载器会打开 UDP 40000 端口上的 WebRTC 数据通道并用 eval 执行远程下发的代码。此次披露的活动沿用了同一套 WebRTC 加载器机制，区别在于注入点从共享表单位移到了站点自身 HTML 和 Lowe&\#x27;s 自有 CDN 上的脚本。

**「实际影响」** 安全团队不能只扫描首页或标签文件，因为这段代码只在匹配其硬编码的九个域名、且页面出现支付控件后才通过 WebRTC 拉取并执行载荷，在非目标页面或非结算步骤上完全静默，外部检查可能显示“干净”而结算页已被感染。可行的应对是审计第三方脚本或小部件（例如 UserWay 的 widget.js）是否被篡改、对结算页进行带支付步骤的动态检测，并关注 CDN 边缘节点在源文件恢复后仍继续分发旧版本的情况；目前受影响购物者的数量尚不清楚。

<details><summary>参考链接</summary>
<ul>
<li>UserWay Widget Compromised: WebRTC Card Skimmer - Reflectiz</li>
<li>Hackers Abuse jsDelivr and Lowe&#x27;s CDNs to Deploy WebRTC Payment ...</li>

</ul>
</details>

**标签**: `#cybersecurity`, `#payment-card skimming`, `#CDN abuse`, `#WebRTC`, `#JavaScript malware`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [我们怀念的不是旧互联网，而是青春](https://seangoedecke.com/the-internet-didnt-get-worse-you-just-got-old/) ⭐️ 5.0/10

rss · Sean Goedecke · 12月18日 00:00

**「背景」** xkcd 漫画《Internet Friends》引发了对 2005 年前互联网的怀旧：那时的讨论多在论坛和 IRC 中进行，社区常由爱好者义务维护，没有今天意义上的社交媒体，人们在百页长帖和圈内梗中建立联系。

**「方案」** 但作者认为，这种怀旧混淆了媒介与年龄：对新事物的兴奋、投入小众社区的充裕时间，以及对隐晦梗和“自己人”身份的执迷，其实更像是青少年的特征，而不是旧互联网的专利。每一代人都通过当时的平台获得类似经历，后来者会转向 Discord、Twitch 或其他形态。作者同时承认，旧社区存在严重的厌女、排他性守门和蔑视文化，“网上没有女孩”曾是常见口号；怀旧容易把这些真正糟糕的部分漂白。若真心想要旧式匿名小众社区，4chan 自 2003 年以来仍在运行，但多数人并不想要它伴随的辱骂和落后文化，且别处的讨论质量更好。作者还指出，今天通过 Discord、小型 subreddit、Bluesky 等发现小众社区比过去更容易；自己参与减少并非门槛变高，而是兴趣和人生重心变了。

**「启示」** 作者的结论是，人们怀念的未必是旧互联网，而是作为青少年第一次结交朋友、接触新思想和亚文化的体验。第一次只能经历一次，要重现那种感觉，需要培养孩童般的好奇心，而不是去寻找或搭建某种理想化的旧式平台。

**标签**: `#internet nostalgia`, `#online communities`, `#platform moderation`, `#gatekeeping`, `#cultural criticism`

---