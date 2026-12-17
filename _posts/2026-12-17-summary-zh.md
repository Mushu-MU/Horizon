---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 66 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [Linux 内核 Dirty Wrap 漏洞可让本地用户提权至 root](#item-tech-news-1) ⭐️ 8.0/10
2. [四州起诉 AI 公司要求独立监管](#item-tech-news-2) ⭐️ 8.0/10
3. [高压镧钪氢化物实现 270K 以上超导](#item-tech-news-3) ⭐️ 8.0/10
4. [加拿大通过 Bill C-22，Windscribe 宣布撤出](#item-tech-news-4) ⭐️ 7.0/10
5. [Google 发布 Gemini Live 1 与 Gemini Live Duplex 1](#item-tech-news-5) ⭐️ 7.0/10
6. [思科 ASA/FTD VPN 严重漏洞遭在野利用](#item-tech-news-6) ⭐️ 7.0/10
7. [德国 BSI 借 Keenadu 后门通道在感染安卓设备上直接显示警告](#item-tech-news-7) ⭐️ 7.0/10
8. [Julia CI 系统再遭入侵，AWS 密钥与 PyPI 令牌被窃](#item-tech-news-8) ⭐️ 7.0/10
9. [Bitdefender 披露仅限获批主机运行的 Rust 后门 Pendlock](#item-tech-news-9) ⭐️ 7.0/10
10. [GitLab 修复 ExifTool 严重漏洞，防特制图片触发代码执行](#item-tech-news-10) ⭐️ 7.0/10
11. [CVSS 10.0 SAP NetWeaver 认证绕过漏洞遭在野利用](#item-tech-news-11) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Linux 内核 Dirty Wrap 漏洞可让本地用户提权至 root](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html) ⭐️ 8.0/10

Linux 内核项目披露 Dirty Wrap（CVE-2026-145930）：kTLS 代码中的页缓存覆写缺陷允许已能在本机执行代码的普通用户提权至 root，公开 PoC 已发布；这不是远程漏洞，截至报道也未见公开利用。漏洞代码可追溯至 2018 年 12 月，CVE 记录的受影响范围为 4.20 至各修复版本；主线 7.4-rc6 于 12 月 6 日修复，6.1.195、6.6.165、6.12.122、6.18.68 和 7.3.9 等稳定版于 12 月 14 日发布，且修复提交同时指向该旧代码和 2024 年 1 月 CVE-2024-0646 的不完整修补。发现者 Juan Agustin Niccolini 称，其 PoC 可在 Ubuntu、Debian、Red Hat Enterprise Linux、Fedora 等 6 个主要发行版的默认配置中取得 root；在宿主已加载 kTLS 的 Ubuntu 22.04/24.04 上，他还报告从默认 Docker 容器（无额外权限）逃逸至宿主 root。发行版修复进度不一：Debian bookworm 截至发稿仍标为受影响，Red Hat 将其评为 Important、初步严重性 7.8 但尚未列出修复包，Ubuntu 也尚未发布该 CVE 页面。

rss · The Hacker News · 12月16日 19:26

**「背景」** kTLS 是 Linux 内核中负责把程序的 TLS 加解密工作交由内核完成的功能，而“脏页缓存写入”类漏洞则利用内核覆盖文件的页缓存来篡改内存中执行的内容。据 The Hacker News 报道，同一段 kTLS 代码中此前存在的 CVE-2024-0646 已于 2024 年 1 月修复，但该补丁并未消除更深层的缺陷；Dirty Wrap 的修复提交同时引用了 2018 年的原始代码和那次不完整的修复。报道还指出，本年度此前出现的 Copy Fail 和 Dirty Frag 也属于页缓存写入缺陷，但由于 Dirty Wrap 位于内核 TLS 代码路径，前述漏洞的缓解措施无法阻止它，反之亦然。

**「影响与缓解」** 该缺陷只需读取目标文件即可改写其页缓存，例如覆盖 root 程序 /bin/su 的内存副本；磁盘文件不变，因此基于磁盘的完整性检查不会自行发现，而重启或清除缓存可恢复原状，风险集中在共享服务器、构建执行器和容器/Kubernetes 节点等多租户环境。修复前，研究员建议用 \`echo &quot;install tls /bin/false&quot; \| sudo tee /etc/modprobe.d/dirtywrap.conf\` 禁止加载 kTLS，并用 \`sudo modprobe -r bonding tls\` 卸载它；仅将模块加入黑名单不够，因为 bonding 会拉入 tls，限制非特权用户命名空间也无法阻止已自动加载 kTLS 的宿主，而且该措施会同时关闭依赖内核 TLS 的程序，因此有条件时应优先打补丁。

**标签**: `#Linux kernel`, `#security vulnerability`, `#privilege escalation`, `#container security`, `#CVE`

---

<a id="item-tech-news-2"></a>
### [四州起诉 AI 公司要求独立监管](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

美国罗德岛、肯塔基、新墨西哥和新罕布什尔四州总检察长周三在罗德岛联邦地区法院起诉 Anthropic、OpenAI、Meta、SpaceX、Alphabet，以及阿里巴巴、DeepSeek、月之暗面、智谱等 AI 公司，指其在竞相开发更先进模型时未妥善处理既有安全问题。四州请求法院强制实施独立安全监管、认定公司应对模型造成的损害担责并保护举报人，同时申请初步禁令，寻求在美国公司证明其系统足够安全前，禁止其训练或发布前沿模型。这是州总检察长提起的诉讼，法院尚未作出裁决。

telegram · zaihuapd · 12月16日 15:33

**「诉讼背景」** 初步禁令是原告在法院作出最终裁决前请求先行限制相关行为的临时性救济；本案中，四州希望据此在美国公司证明其系统足够安全前，禁止其训练或发布前沿模型。据《卫报》和《纽约时报》同日报道，四州并未寻求金钱赔偿，其诉状以“超危险活动”框架指控这些公司明知产品风险却未设置足够防护。

**「潜在影响」** 对被告中的美国 AI 公司而言，若法院批准初步禁令，其前沿模型的训练或发布可能须暂停，直至能够证明系统足够安全；这会把安全证明从自愿性披露变为诉讼中的前置条件。目前这仍是四州提出的诉请，法院尚未裁决。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/2026/dec/16/states-lawsuit-ai-child-safety">Four states sue US and Chinese AI giants in demand for safety ...</a></li>
<li><a href="https://www.nytimes.com/2026/12/16/technology/ai-lawsuit-states-new-mexico.html">States Sue A . I . Companies Over ‘Ultrahazardous Activity’ - The New ...</a></li>
<li><a href="https://www.axios.com/2026/12/16/state-lawsuit-openai-anthropic-ai">States sue OpenAI, Anthropic, other top companies to halt frontier AI</a></li>

</ul>
</details>

**标签**: `#AI监管`, `#AI安全`, `#法律诉讼`, `#前沿模型`, `#科技政策`

---

<a id="item-tech-news-3"></a>
### [高压镧钪氢化物实现 270K 以上超导](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

吉林大学物理学院刘广韬与黄晓丽两个团队分别独立在高压镧-钪-氢化物中观测到 270 K 及以上的超导转变，刷新此前纪录，两篇独立论文同期发表于《自然》。刘广韬团队基于马琰铭院士的设计思路和刘寒雨教授的理论预测，制备出笼型富氢化合物 LaSc₂H₂₄，并在十余组样品中重复观测到这一转变。黄晓丽团队则在立方结构 La-Sc-H 体系中实现 270 K 及以上超导，并通过氢氘同位素替换使转变温度下降约 72 K，为氢原子振动在超导配对中起关键作用提供了证据。

telegram · zaihuapd · 12月17日 00:46

**「背景」** 富氢化合物在高压下接近室温超导此前已有先例：镧十氢化物（LaH₁₀）在约 170 GPa 高压下被证实具有约 250 K 的超导转变温度，是首个在理论上被预测、合成并实验确认的近室温超导金属超氢化物。此次吉林大学两个团队报告的 270 K 及以上转变，是在这一富氢超导体系基础上把转变温度进一步提高。

**「仍需突破高压条件」** 两项结果均在高压下获得，相关观测尚不能直接转化为常压器件或输运应用；若要走向实际使用，仍需证明这类氢化物能在更低压力下保持超导，并解决样品制备与稳定性的问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lanthanum_decahydride">Lanthanum decahydride - Wikipedia</a></li>
<li><a href="https://www.nature.com/articles/s41586-019-1201-8">Superconductivity at 250 K in lanthanum hydride under high ...</a></li>

</ul>
</details>

**标签**: `#superconductivity`, `#materials science`, `#high-pressure physics`, `#hydrogen compounds`, `#research results`

---

<a id="item-tech-news-4"></a>
### [加拿大通过 Bill C-22，Windscribe 宣布撤出](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

加拿大国会已通过 Bill C-22。据加拿大公民自由协会（CCLA）称，该法案允许政府在无需司法授权的情况下，秘密要求任何数字服务——包括即时通讯应用、智能家居设备、笔记本电脑和手机——构建监控能力，并可强制企业记录用户位置、联系人及所用应用，最长保存 6 个月；CCLA 还称这些义务可被秘密施加，所有反对党均对该法案投了反对票。作为回应，加拿大 VPN 提供商 Windscribe 宣布不遵守该法并撤出加拿大。上述对法案影响的描述来自倡导组织，Windscribe 的退出属于公司公开表态，目前尚未见独立核验的具体执行案例。

hackernews · slopinthebag · 12月16日 23:44

**「背景」** 加拿大国会众议院于 2026 年 3 月 12 日一读引入《2026 年合法访问法》（Bill C-22）；该法案现已成为法律。Windscribe 表示，在加拿大运营近 11 年后将迁出，因为继续留下意味着削弱其用户依赖的隐私保护。该公司称，其 VPN 服务和无日志政策预计保持不变。

**「对相关企业的影响」** 若法案按 CCLA 所述方式执行，在加拿大提供 VPN、通讯、设备或软件服务的企业将面临取舍：配合强制访问要求，或退出、重组相关业务；Windscribe 已公开选择后者。

**「社区讨论」** 评论区中，Windscribe 的 Yegor 称该法案自 3 月提交后几乎在媒体和公众沉默中走完议会程序，认为公众应更早关注立法并发出警报；另有评论者担心法案与“五眼”情报共享及跨境服务的相互作用，并以 Salt Typhoon 入侵美国 CALEA 监听系统为例，认为强制访问接口本身会扩大攻击面，还有人预计法案将面临《权利与自由宪章》第 8 条的合宪性挑战。这些属于评论者提出的担忧和判断，并非已核验的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.iphoneincanada.ca/2026/12/16/windscribe-vpn-leaving-canada-bill-c22/">Windscribe VPN Is Leaving Canada Over Carney’s Spy Bill</a></li>
<li><a href="https://windscribe.com/blog/windscribe-is-leaving-canada/">Windscribe is Leaving Canada</a></li>
<li><a href="https://www.parl.ca/DocumentViewer/en/45-1/bill/C-22/first-reading">Government Bill (House of Commons) C-22 (45-1) - First ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#surveillance`, `#canada`, `#tech-policy`, `#security`

---

<a id="item-tech-news-5"></a>
### [Google 发布 Gemini Live 1 与 Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google 宣布推出面向生产环境语音代理的 Gemini Live 1，以及用于实时双向交互的 Gemini Live Duplex 1。Gemini Live Duplex 1 可通过 Live Interactions API（模型名 gemini-live-duplex-1）在 WebRTC 与 WebSocket 上构建，支持异步工具调用和 Google Search grounding；Gemini Live 1 则用于在 Google AI Studio 和 Gemini API 中升级生产语音代理（模型名 gemini-live-1）。Google 同时提供开发者文档、模型对比指南和定价信息。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「背景」** 全双工语音模型与常见的轮流发言式语音助手不同，可在同一时间持续听、看和说，从而支持插话和实时反应。谷歌的资料显示，Gemini Live Duplex 1 是其首个全双工模型，主要以 Gemini 3 Pro 为基础，并扩展了 Gemini 4 Hydrogen 的能力，且主要针对英语优化。

**「对开发者的影响」** 希望将实时语音代理投入生产的团队现在有两条接入路径：通过 Gemini API 或 AI Studio 使用 gemini-live-1 升级现有语音代理，或通过 Live Interactions API 的 gemini-live-duplex-1 使用 WebRTC/WebSocket、异步工具调用和 Google Search grounding。第三方 API 指南显示 Duplex 1 位于 Live Interactions v1beta，需配置 store:false，并存在会话价格与并发限制，开发者应按测试版接口管理兼容性与容量规划；AI Studio 的早期试用还报告音频落后于转录文本，全面采用前应确认这属于演示界面还是传输或推理延迟。

**「社区反馈」** 有开发者在 Google AI Studio 试用 gemini-live-duplex-1 约两分钟后遇到音频延迟：屏幕上的转录文字领先于实际听到的声音，该用户希望这只是 AI Studio 的界面问题。另一名用户报告，用扬声器和麦克风外放测试 gemini-live-1 时，模型会与自己的声音循环对话，并称其识别出了问题但未能隔离自身语音；也有用户表示 gemini-live-1 的试用体验不错。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-live-duplex-1/">Gemini Live Duplex 1 - Model Card — Google DeepMind</a></li>
<li><a href="https://aireiter.com/blog/gemini-live-duplex-1-api-guide">Gemini Live Duplex 1 API Guide: Cost, Limits and Transport</a></li>
<li><a href="https://lmspeed.net/model/gemini-live-duplex-1">Gemini Live Duplex 1 API Pricing &amp; Benchmarks | LMSpeed</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#voice agents`, `#real-time AI`, `#Google AI Studio`, `#API`

---

<a id="item-tech-news-6"></a>
### [思科 ASA/FTD VPN 严重漏洞遭在野利用](https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html) ⭐️ 7.0/10

思科披露，Secure Firewall ASA 与 FTD 软件的 VPN Web 服务器存在 CVSS 10.0 的远程代码执行漏洞 CVE-2026-131524，且正遭在野利用；未登录的远程攻击者可借此以 root 权限执行代码或令设备崩溃，受影响设备需运行受影响版本并启用 SSL VPN 或带客户端服务的 IKEv2 远程接入 VPN，CVE 记录列出 133 个 ASA 版本和 60 个 FTD 版本，最早为 ASA 9.16.1 与 FTD 7.0.0。思科称修复已在 9 月 16 日的预定加固版本中发布，公司 11 月才得知攻击，直到 12 月才为该漏洞分配独立 CVE 并公开公告，且该 9 月更新不覆盖同时披露的另外四个 SSL VPN 漏洞，其中最高为 CVSS 7.4 的认证绕过 CVE-2026-131525。CISA 已将该漏洞列入已知被利用漏洞目录，要求美国联邦民事机构在本周六前修复；思科未说明攻击者身份、受影响组织数量、攻击起始时间或攻击结果，五项漏洞也都没有临时缓解措施。Secure FMC、云交付防火墙和云管理产品不受影响，Cisco Secure Access 的问题已在云端修复且无需用户操作。

rss · The Hacker News · 12月16日 18:49

**「背景」** Cisco Secure Firewall ASA 与 FTD 的远程访问 VPN 功能由 VPN Web 服务器提供，只有当设备启用 SSL VPN，或启用带客户端服务的 IKEv2 远程访问 VPN 时，该服务器才会对外暴露。Cisco 在 6 月改用新的披露模式：每月第一和第三个周三发布计划内的加固版本，这些版本修复的漏洞按弱点类别合并为成组 CVE，不再逐个分配独立编号；这一模式解释了为何该漏洞的修复早在 9 月 16 日的加固版本中就已交付，独立 CVE 与公开公告却直到 12 月才出现。

**「影响」** 除所有隧道组均采用证书认证且禁用 SCEP 注册、因而不受新增四项漏洞影响的部署外，仅安装 9 月加固更新的设备仍需再次升级：ASA 9.20.4.54、9.22.3.50、9.24.10.3，FTD 7.4.12-HZ-3、7.6.10-ES-1，以及 10.1.1-F-2（Secure Firewall 200 系列）或 10.1.1-E-1（其他平台）；ASA 9.18 及更早、9.23 与 FTD 7.2 及更早、7.7、10.0 等无固定构建的分支必须迁移，原计划 2027 年 1 月发布的 FTD 7.4.13 与 7.6.11 尚未推出。升级只能移除漏洞，不能清除已入侵的攻击者，因此曾暴露且未修补的防火墙还需进行安全审查和取证排查；由于没有临时缓解措施，无法升级的设备仍处于暴露状态。

**标签**: `#cybersecurity`, `#cisco`, `#vulnerability`, `#network-security`, `#patching`

---

<a id="item-tech-news-7"></a>
### [德国 BSI 借 Keenadu 后门通道在感染安卓设备上直接显示警告](https://thehackernews.com/2026/12/germany-sends-security-alerts-to.html) ⭐️ 7.0/10

德国联邦信息安全办公室（BSI）已开始通过 Keenadu 后门自身的命令通道，在受感染安卓设备的屏幕上直接显示恶意软件警告：该机构先将设备与攻击者控制服务器之间的连接改道至自己的服务器，再经这些连接向恶意软件发送命令，由后者在屏幕上绘制通知。这项依据《BSI 法》第 16 条、始于 5 月的行动要求德国互联网服务商实施流量改道（sinkholing），使攻击者无法继续接触设备或推送新恶意软件；落入改道连接的请求会转给设备所属运营商以通知用户，BSI 称展示通知不访问设备数据、连接记录最多保存 3 个月后删除，但未公布已覆盖多少设备。真正的通告不要求点击链接、输入密码或提供银行信息，任何索要这些信息的弹窗都不是 BSI 发出的；通告关闭前锁定 15 秒，关闭后状态栏保留提醒，且至少在 8 小时后才会再次出现，而且它并不清除感染——Keenadu 驻留固件并注入负责启动每个安卓应用的 Zygote 进程，常规杀毒和恢复出厂设置都无法清除，设备仍需安装干净固件或更换。卡巴斯基报告在 2026 年前十个月检测到超过 22 万台 Keenadu 设备，Sophos 截至 3 月 4 日在 40 个国家的近 50 款低价机型上发现逾 500 台受感染设备；这些是各家自身检测数，且 BSI 提醒未出现警告的设备也不能据此证明干净。

rss · The Hacker News · 12月16日 17:00

**「背景」** BSI 曾在 2024 年 12 月的 BADBOX 清理行动中采用过同类的命令通道接管（sinkholing）技术，当时切断了德国至少 3 万台预装该恶意软件设备与运营方的连接，并敦促用户断开设备。Keenadu 则是在今年 2 月由卡巴斯基披露，后者认为该代码是在固件构建过程中被植入，部分受感染固件带有有效签名并通过 OTA 更新到达设备。

**「影响与处置」** 受影响用户若看到警告，应立即关闭 Wi‑Fi 和移动数据，不在该设备上输入密码、银行信息或其他敏感信息，并从另一台可信设备更改曾在上面使用的邮箱、Google 和银行账户密码；联邦数据保护专员（BfDI）在批准该措施时指出，Keenadu 可窃取数据并秘密开启摄像头和麦克风。随后应向厂商确认该确切型号是否有干净固件，没有则更换设备；安装后需连续 2 天不再出现警告，BSI 才视为清理完成。被 2 月研究点名的 Alldocube 已发布新固件，卡巴斯基称厂商提供给它的版本未感染，但其他品牌和型号仍需逐一核实。

**标签**: `#Android security`, `#malware`, `#firmware security`, `#backdoor`, `#BSI`

---

<a id="item-tech-news-8"></a>
### [Julia CI 系统再遭入侵，AWS 密钥与 PyPI 令牌被窃](https://thehackernews.com/2026/12/hackers-breach-julia-programming.html) ⭐️ 7.0/10

Julia 项目披露其持续集成系统再次遭入侵，攻击者获取了 4 个 AWS IAM 访问密钥、2 个 PyPI 发布令牌、1 个 SSH 部署密钥、1 个 Cloudflare R2 访问密钥以及包服务器日志哈希密钥；相关凭据已被撤销，项目认为用户无需采取行动。事件源于 5 月曾遭泄露的 CI 密钥封装密钥被重复用于生态系统级密钥，并再次通过 SciML 基准测试仓库的输出泄漏。项目检查未发现被篡改的制品或恶意发布的 Python 包，但由于日志记录存在缺口，无法排除过去 30 天的包服务器访问日志（含请求 IP 与使用统计）被导出。由于撤销了旧 GPG 签名密钥并要求 Apple 吊销代码签名证书，部分旧版 Julia 可能出现签名检查失败，维护者建议升级至 1.13.5 或 1.10.14。

rss · The Hacker News · 12月16日 16:56

**「背景」** Julia 项目的 CI 密钥今年 5 月已遭泄露：研究人员发现的任意代码执行漏洞暴露了基础 CI 的密封密钥，项目于 6 月 11 日暂停全部 CI 服务，并在 7 月 3 日前轮换了所有签名密钥，当时称未发现恶意活动。此次项目误以为基础 CI 与生态系统级密钥彼此独立，继续将同一把密封密钥用于后者，导致它再次泄露。

**「对用户的影响」** 依赖旧版 Julia 的用户可能因旧 GPG 密钥和 Apple 代码签名证书被撤销而遇到签名验证失败，部分操作系统可能拒绝启动相关版本；维护者建议升级至使用未受影响密钥签名的 1.13.5 和 1.10.14，并按项目验证说明使用新的 GPG 密钥。

**标签**: `#supply chain security`, `#CI/CD security`, `#Julia`, `#open source security`, `#secrets management`

---

<a id="item-tech-news-9"></a>
### [Bitdefender 披露仅限获批主机运行的 Rust 后门 Pendlock](https://thehackernews.com/2026/12/new-pendlock-rust-backdoor-runs-only-on.html) ⭐️ 7.0/10

Bitdefender 披露了名为 Pendlock 的新型 Rust 后门；该后门仅在被操作员批准的主机上执行，并已在英国和意大利两家机构的入侵中被发现，最早检测于 2026 年 10 月。其 stager 会采集主机指纹并向 C2 服务器请求，服务器将主机置于“pending”状态，只有批准后才下发用新密钥重新加密、且锁定到该计算机名称的主植入体；如果返回“denied”，stager 会直接退出。Pendlock 采用环境密钥绑定（environmental keying）：植入体只有在计算机名哈希匹配时才运行，复制到其他机器会立即终止，从而提高沙箱检测、哈希检测和逆向分析的难度。Bitdefender 表示，英国入侵中的端点安全阻止了执行，而意大利受害者的 2.5.2 版本没有该绑定，另一个 2.5.3 构建也关闭了该功能；英国的 2.5.3 版本新增了环境密钥绑定，其启动命令来自运行 AhsayCBS 的内部主机。

rss · The Hacker News · 12月16日 15:16

**「背景」** 环境键控（environmental keying）是一项已有技术：解密密钥由目标机器特有的值（如计算机名、卷序列号）派生，使载荷只能在指定环境中解密运行；MITRE ATT&amp;CK 将其列为可增加沙箱检测与逆向工程难度的手法。Pendlock 基于 OpsAgent 改写，而 Kaspersky 在 2026 年 11 月的报告已披露 AuditTeam 使用 OpsAgent 框架，并以“审计与咨询费”名义向受害者勒索。

**「影响与应对」** 使用 AhsayCBS 的组织面临实际风险：Bitdefender 披露该备份平台的两个漏洞（认证缺陷 CVE-2026-105133 与命令注入 CVE-2026-105134）已被串联成可绕过认证并执行命令的攻击链，用于投放 Web Shell 和下一阶段载荷，且 CVE-2026-105133 已被列入 CISA 已知被利用漏洞目录，因此应按已知被利用漏洞的处置要求尽快打补丁。对防守方而言，由于 Pendlock 的每个载荷都按主机名重新加密且不落盘，单纯依赖哈希的特征检测难以奏效，需要关注由内部服务（如 AhsayCBS）拉起 loader、隐藏挂起的 msiexec.exe 进程、反射式加载模块以及 ETW 被致盲等行为信号。

<details><summary>参考链接</summary>
<ul>
<li>Kaspersky uncovers AuditTeam ransomware campaign spanning Europe, Asia and Africa</li>
<li><a href="https://nvd.nist.gov/vuln/detail/cve-2026-105133">NVD-CVE-2026-105133</a></li>
<li><a href="https://www.bitdefender.com/en-us/blog/businessinsights/technical-advisory-ahsaycbs-exploitation-chain-cve-2026-105133-cve-2026-105134">Technical Advisory: AhsayCBS Exploitation Chain (CVE-2026 ...</a></li>

</ul>
</details>

**标签**: `#malware`, `#Rust`, `#environmental-keying`, `#cybersecurity`, `#evasion`

---

<a id="item-tech-news-10"></a>
### [GitLab 修复 ExifTool 严重漏洞，防特制图片触发代码执行](https://thehackernews.com/2026/12/gitlab-patches-critical-exiftool-flaw.html) ⭐️ 7.0/10

GitLab 发布了 CE/EE 安全更新，修复 Image::ExifTool 库中一个可能执行任意 Perl 代码的严重漏洞 CVE-2026-151084；该漏洞影响 ExifTool 13.20 至 13.68 之前的版本，成立条件是在复制标签时，程序会从特制图片元数据的 JSON 对象中执行 Perl 代码。GitLab 表示，该问题已在 GitLab.com 以及 GitLab CE/EE 19.6.4、19.5.11、19.4.13 中修复，受影响的自托管版本为 18.7.0 起至 19.4.13 之前、19.5 起至 19.5.11 之前以及 19.6 起至 19.6.4 之前；GitLab 称在特定条件下可能导致代码执行。官方 Linux 软件包和容器镜像已包含修复后的 ExifTool，使用自行编译安装的用户则需升级 GitLab，并确保系统使用 ExifTool 13.68 或更高版本，因为此次修复同时更新了 ExifTool，并加强了 GitLab 调用 ExifTool 时的参数处理。GitLab 还发布了威胁检测，供自管理实例监控 Workhorse 日志中在移除上传的 JPEG 或 TIFF 图片元数据时，因 Perl 运行时错误而失败的 ExifTool 运行记录。

rss · The Hacker News · 12月16日 11:24

**「背景」** Image::ExifTool 是用于读写图像元数据的 Perl 库，GitLab 的 Workhorse 组件在上传流程中移除 JPEG/TIFF 图片元数据时会调用它。GitHub 安全公告指出，13.20 至 13.68 之前的版本在复制标签时会从图片元数据中的特制 JSON 对象执行 Perl 代码，这正是 GitLab 需要更新其捆绑 ExifTool 的原因。

**「影响」** 使用自编译 GitLab 的管理员不能只升级 GitLab 本身，还需确认系统使用的是 ExifTool 13.68 或更高版本，因为官方 Linux 软件包和容器镜像已内置修复后的 ExifTool，而自编译安装需要自行满足该依赖。GitLab 还面向自管理实例发布了威胁检测，可监控 Workhorse 日志中移除 JPEG 或 TIFF 图像元数据时因 Perl 运行时错误而失败的 ExifTool 运行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/advisories/GHSA-5w7m-q5vw-rhm2">CVE-2026-151084 - GitHub Advisory Database</a></li>
<li><a href="https://thehackernews.com/2026/12/gitlab-patches-critical-exiftool-flaw.html">GitLab Patches Critical ExifTool Flaw That Could Enable Code...</a></li>
<li><a href="https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-6-4-released/">GitLab Critical Patch Release: 19.6.4, 19.5.11, 19.4.13 | GitLab Docs</a></li>

</ul>
</details>

**标签**: `#GitLab`, `#ExifTool`, `#CVE-2026-151084`, `#remote code execution`, `#security patch`

---

<a id="item-tech-news-11"></a>
### [CVSS 10.0 SAP NetWeaver 认证绕过漏洞遭在野利用](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-sap-netweaver.html) ⭐️ 7.0/10

SAP 已在 11 月修复 SAP NetWeaver AS ABAP 及 ABAP Platform 中一个 CVSS 10.0 的认证绕过漏洞（CVE-2026-120017），但 Onapsis 在 12 月第二周报告检测到针对该漏洞的在野利用。Onapsis 称漏洞位于 SAML 2.0 Service Provider，原因是未充分验证传入认证断言的签名；未认证攻击者只要可访问启用了 SAML 2.0 登录方法的断言消费服务（ACS）或 ICF 服务，并知道一个现有用户名，就能提交伪造的 SAML 响应，冒充包括 DDIC、SAP\* 在内的任意 ABAP 用户，而 CVE.org 描述称成功利用可导致系统完全失陷，并可能波及相连组件和系统。其观察到的请求是自动化的、使用专门构造的 User-Agent，并向 ACS 发送未签名、不对应任何先前认证请求的 SAML 响应，显示这是针对该漏洞编写的工具而非通用扫描器；Onapsis 建议排查向 ACS 或其他 ICF 服务发送 SAMLResponse 的 POST 请求激增，并审查 DDIC、SAP\* 等特权账户的成功登录、新用户、角色与权限变更以及异常 RFC 或 Web 服务调用。Onapsis CTO Juan Pablo Perez-Etchegoyen 表示，尽管 SAP 在 11 月已修复且没有公开利用代码，攻击者仍在数周内自行构建工具实施攻击，并称一次伪造登录请求即可获得系统完全控制权。

rss · The Hacker News · 12月16日 10:24

**「背景」** SAP NetWeaver AS ABAP 的 SAML 2.0 Service Provider 在单点登录流程中本应校验传入认证断言的签名，以确认响应确实来自受信任的身份提供方；CVE-2026-120017 正是这一校验缺失，使未认证攻击者能够伪造 SAML 响应并以任意 ABAP 用户身份登录。NVD 的条目显示该 CVE 于 2026 年 11 月 10 日公开，Cloud Security Alliance 的研究笔记同样将其描述为 SAML 2.0 Service Provider 中 CVSS 10.0 的认证绕过缺陷。

**「影响与处置」** 对启用 SAML 2.0 登录且 ACS 可被访问的 SAP NetWeaver AS ABAP 实例，未认证攻击者只需知道一个现有用户名，就能伪造 SAML 响应并以包括 DDIC、SAP\* 在内的任意 ABAP 用户登录，因此管理员应优先安装 SAP 于 2026 年 11 月发布的修复，并审计 ACS 的异常 SAMLResponse POST 请求及特权账号的成功登录记录。外部处置建议也强调应先处理对互联网开放 SAML 端点的系统。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nvd.nist.gov/vuln/detail/cve-2026-120017">NVD-CVE-2026-120017</a></li>
<li><a href="https://labs.cloudsecurityalliance.org/research/csa-research-note-sap-netweaver-cve-2026-120017-saml-bypass/">SAP NetWeaver SAML2 Bypass (CVE-2026-120017): Forged Logons ...</a></li>
<li>SAP NetWeaver CVE-2026-120017: SAML Bypass, Patch, Rotate - Skycloak</li>

</ul>
</details>

**标签**: `#security`, `#vulnerabilities`, `#SAP`, `#authentication-bypass`, `#enterprise-software`

---