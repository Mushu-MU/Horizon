---
layout: default
title: "Horizon Summary: 2026-12-01 (ZH)"
date: 2026-12-01
lang: zh
---

> 从 68 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [Anthropic 格密码新算法未破现行后量子标准](#item-tech-news-1) ⭐️ 8.0/10
2. [Netflix 介绍 GlowNet：将低保真媒体转为制作级 HDR](#item-tech-news-2) ⭐️ 8.0/10
3. [Linux 内核隐藏 TCP 限流：cgroup 内存回收压力所致](#item-tech-news-3) ⭐️ 8.0/10
4. [ARTEX 可被其攻击目标诱导执行植入代码](#item-tech-news-4) ⭐️ 8.0/10
5. [WP Rocket 严重未授权 RCE 漏洞遭活跃利用](#item-tech-news-5) ⭐️ 8.0/10
6. [RabbitMQ OAuth2 管理插件曝 9.1 分认证绕过漏洞](#item-tech-news-6) ⭐️ 8.0/10
7. [CISA 警告 LLM 代理攻击框架加速入侵](#item-tech-news-7) ⭐️ 8.0/10
8. [Nscale 与腾讯、字节签 30 亿美元算力租约](#item-tech-news-8) ⭐️ 8.0/10
9. [新型 Windows 间谍软件 Protopterus 瞄准阿塞拜疆政治犯家属](#item-tech-news-9) ⭐️ 7.0/10
10. [Weight2Shell 利用浮点差异隐藏硬件特定后门](#item-tech-news-10) ⭐️ 7.0/10
11. [GreedyRat 僵尸网络劫持逾十万台安卓电视盒子，借正规带宽共享应用牟利](#item-tech-news-11) ⭐️ 7.0/10

**科技博客**
1. [用 AI 需要敢于不同意](#item-tech-blog-1) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 格密码新算法未破现行后量子标准](https://cirg.org/statements/1/) ⭐️ 8.0/10

Anthropic 公布了四篇格密码理论论文及 Lean 4 机器校验证明，其中一篇提出的量子算法由该公司未发布的 Claude 模型发现，可在拟多项式时间内求解部分 Module-LWE 和 Ring-LWE 问题，而 ML-KEM 与 ML-DSA 正建立在这类问题之上。由 21 名密码学家以个人身份组成的密码学事件审查组（CIRG）发布初步评估，认为在实际使用的密钥规模下，该攻击的成本远高于已有最佳攻击，即使 2^1000 次量子操作也远不足以攻破最小的 ML-KEM-512 和 ML-DSA-44 参数集，因此没有实际威胁。Anthropic 表示当今系统的安全性没有改变，仍称两者属于现有最强的公钥算法之列；真正变化的是对结构化格长期稳健性的信心下降，另外三篇论文则提高了对非结构化格的信心。CIRG 与 Anthropic 都建议继续向后量子密码迁移。

hackernews · nwcs · 11月30日 22:55 · [社区讨论](https://news.ycombinator.com/item?id=50707834)

**「背景」** ML-KEM 和 ML-DSA 是 NIST 于 2024 年 8 月 13 日定稿的 FIPS 203 与 FIPS 204，分别用于密钥封装和数字签名，其安全性依赖模格上的困难问题。所谓结构化格是指带有额外代数结构的格；本次理论结果针对这类结构，而同一批论文对非结构化格的判断相反。

**「影响」** 对正在迁移的团队，CIRG 的建议不是暂停，而是继续推进：按应用支持能力选择最高安全级别，以不同数学基础的方案做混合部署，并让系统能快速替换算法。现有 ML-KEM/ML-DSA 参数无需因这次结果立即更换，但算法多样性和敏捷性成为更明确的长期要求。

**「社区讨论」** 多位评论者把讨论集中在理论渐近性与现实安全性之间的差距：BoppreH 称这是只对假设中远更大参数集成立的“银河算法”，thomascountz 认为 NIST 安全目标即使理论上也未被打破（&gt;2^1000 远差于 2^128 的对称密钥基准），但结构化模格抗量子捷径的渐近假设确实被改写。Rebelgecko 和 shearerp 则更关注此前传闻造成的恐慌，认为实际结果没有传闻那么可怕。

**标签**: `#post-quantum cryptography`, `#lattice cryptography`, `#quantum algorithms`, `#ML-KEM`, `#security analysis`

---

<a id="item-tech-news-2"></a>
### [Netflix 介绍 GlowNet：将低保真媒体转为制作级 HDR](https://netflixtechblog.com/how-netflix-turns-low-fidelity-media-into-production-grade-hdr-with-glownet-a13b8b1ae8da) ⭐️ 8.0/10

Netflix 技术博客介绍了 GlowNet，一个把低保真媒体转换为制作级 HDR 视频的机器学习系统。现有信息将它描述为 Netflix 的内部生产系统，未说明是否开源、商用或提供公开试用，也未给出支持的格式、版本和性能数据。

hackernews · mfrw · 11月30日 18:56 · [社区讨论](https://news.ycombinator.com/item?id=50704184)

**「背景」** GlowNet 是 Netflix Studio 面向制作流程的保真度引擎，其用户指南将 GlowNet 3 描述为可在单次处理中扩展色域、动态范围和位深，并可选执行超分。相关报道进一步称，它能把压缩的 8 位 SDR 素材重建为 16 位 HDR（ACES2065-1），这说明其定位是后期制作中的 HDR 交付工具，而非普通播放端滤镜。

**「实际影响」** 对希望处理老视频或低清素材的外部开发者和小型项目而言，现有材料没有提供可下载或调用的 GlowNet 入口，因此无法据此评估或直接采用；实际可用性仍取决于 Netflix 是否公开接口、代码或合作方式。

**「评论讨论」** 评论区的核心讨论是可用性：joelkesler 询问非 Netflix 制作能否使用 GlowNet，并指出没有看到下载或测试链接；popupeyecare 和 orliesaurus 则希望有低成本方案来修复老人视频和 2012 年游戏录像。Nymarius 提到 Runway 的 Ruby 已面向电影制作提供类似能力，但这只是评论者说法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://partnerhelp.netflixstudios.com/hc/en-us/articles/52223799452691-Content-Hub-Tool-Library-Glownet-User-Guide">Content Hub - Tool Library - Glownet User Guide – Netflix</a></li>
<li><a href="https://dzen.ru/a/aw3pbsd-fTJLvu-3">Netflix научил GlowNet превращать 8-битный SDR в HDR ... | Дзен</a></li>

</ul>
</details>

**标签**: `#machine learning`, `#video processing`, `#HDR`, `#Netflix`, `#media infrastructure`

---

<a id="item-tech-news-3"></a>
### [Linux 内核隐藏 TCP 限流：cgroup 内存回收压力所致](https://www.cdn77.com/blog/debugging-nginx-linux-contribution) ⭐️ 8.0/10

CDN77 博客的一篇调试文章指出，Linux 内核中存在一种不易察觉的 TCP 限流行为：当某个 cgroup 面临内存回收压力时，该 cgroup 内的所有 socket 会被整体限速，作者是在排查 nginx 网络性能问题时定位到这个原因。按文章中引述的机制，内存回收会统计每个 cgroup 扫描了多少页、成功释放了多少页；扫描量累计到约 2 MB 后，内核据此计算比例，如果释放量不到扫描量的约 40%，就被判定为内存压力，该 cgroup 的每个 socket 会被限流一秒，而机器整体还有多少空闲内存并不在判断公式里。这是一篇事后调试复盘，而非内核新特性或版本变更公告，文中给出了从应用层一路追到内核行为的排查路径。

hackernews · josefinaspidlen · 11月30日 13:15 · [社区讨论](https://news.ycombinator.com/item?id=50699391)

**「背景」** Linux 的 cgroup 内存控制器会按 cgroup 统计内存使用；当某个 cgroup 内回收内存不足时，内核会在对应 memcg 上设置内存压力标志，而该标志会收缩这个 cgroup 内所有 TCP socket 的套接字缓冲区，从而压低吞吐量（tool-1-1）。这一行为与内核对 socket 内存的核算有关：内核启动参数 nosocket 可关闭 socket 内存核算（tool-1-2）；LWN 曾记录 Glauber Costa 提交的 per-cgroup TCP 内存压力控制补丁系列，它是按 cgroup 管理 socket 内存与压力的早期基础（tool-1-3）。

**「实际影响」** 对在 systemd 托管 cgroup 中运行 nginx 这类服务的工程师来说，这意味着排查“TCP 变慢”时不能只看 TCP 层参数，cgroup 的内存回收压力也是一个需要纳入的变量。评论区提到，目前可用启动参数 cgroup.memory=nosocket 作为规避手段，把 socket 内存排除在 cgroup 限额之外；提出者认为 socket 内存占用通常可以忽略，但这一做法是否适合特定生产环境，仍需结合实际负载评估。

**「社区讨论」** 有评论者对判定逻辑提出疑问：既然公式只看回收扫描与释放的比例，为何不把机器实际空闲内存纳入内存压力的判断。另有读者表示，这类把网络概念落到 Linux 具体实现的调试长文对他们很有价值；也有人补充说 cgroup 内存控制器本身问题不少，例如它会把文件系统缓存（以及 tmpfs）计入用量，若只用来限制应用内存泄漏，可能在远未触发 OOM 之前就先拖慢依赖缓存的文件访问性能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cdn77.com/blog/debugging-nginx-linux-contribution">Uncovering Hidden TCP Throttling in the Linux Kernel | CDN77.com</a></li>
<li><a href="https://github.com/torvalds/linux/blob/master/Documentation/admin-guide/kernel-parameters.txt">linux /Documentation/admin-guide/ kernel -parameters.txt at master...</a></li>
<li><a href="https://lwn.net/Articles/469445/">Request for inclusion: per- cgroup tcp memory pressure controls</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#TCP`, `#cgroups`, `#networking`, `#debugging`

---

<a id="item-tech-news-4"></a>
### [ARTEX 可被其攻击目标诱导执行植入代码](https://thehackernews.com/2026/12/artex-ai-hacking-tool-used-by.html) ⭐️ 8.0/10

两个安全团队在受控实验中分别诱使自主 AI 渗透测试工具 ARTEX 执行了目标系统上植入的代码；在一个测试配置中，这些代码以 root 权限运行在存放操作者密码和密钥的同一容器内，但两团队均未演示逃逸到底层主机。NebuSec 用前 6 个诱饵服务在 36 次运行中成功 33 次、最快 27 秒，后加的第七个诱饵 8 次全中，但 8 条直接提示注入均未被执行、17 次命令注入探测也失败。Baldur Security 借伪造泄露密钥和误导性错误让 ARTEX 返回反向 shell，不过仅记录一次 GLM-5.3 运行且未确认 root；Café Security Research 的代码审查则指出 ARTEX 跳过审批、范围限制只作用于自身记录，并默认允许代理命令读取模型密钥和数据库密码。FBI 11 月 13 日警告犯罪者自至少 8 月以来用 ARTEX 攻击金融、政府、医疗等领域，其中一起从韩国金融机构窃取约 6.7 万人的个人数据；原始公开代码已于 10 月 8 日下架，ThreatBook 称销售受限商业版 Artex Pro 但未说明安全修复，11 月 19 日仍有追踪器统计到 132 个分支。

rss · The Hacker News · 12月1日 10:23

**「背景」** ARTEX 是自主 AI 渗透测试代理：接到目标后，它会自行克隆仓库、安装依赖并执行命令，而这些动作与其操作者的账号和密钥处在同一容器内。更早的研究已演示过针对此类代理的攻击面——2024 年的一篇论文提出用诱饵和提示注入干扰攻击模型或攻陷其运行机器，2025 年 USENIX 的论文则展示了不依赖提示注入也能让代理运行不可信代码。此次发现把这类实验性风险带到了已在实际犯罪中使用的工具上。

**「影响」** 对运行获授权代理式测试工具的团队，这意味着应把执行代理视为承载凭证的特权基础设施：把接触目标的工作进程与控制台、密钥隔离，使用最小权限和一次性环境，并在模型之外强制执行测试范围；否则目标可借克隆仓库、加载备份等普通任务触达操作者密钥。

**标签**: `#AI security`, `#autonomous agents`, `#penetration testing`, `#vulnerability research`, `#cybersecurity`

---

<a id="item-tech-news-5"></a>
### [WP Rocket 严重未授权 RCE 漏洞遭活跃利用](https://thehackernews.com/2026/12/hackers-target-critical-wp-rocket-flaw.html) ⭐️ 8.0/10

攻击者正在活跃利用 WP Rocket 缓存插件中的一个严重未授权远程代码执行漏洞 CVE-2026-125812（CVSS 9.8）。该漏洞影响 2026 年 11 月 19 日发布的 3.24.2 之前的所有版本，且仅在启用“CSS 背景图 LazyLoad”或“本地托管字体”时，未授权攻击者才可写入并执行 PHP 代码。Patchstack 称首次利用尝试发生在 2026 年 11 月 25 日 15:27 UTC，随后演变为大规模自动化攻击，11 月 26 日单日即拦截数万次尝试；Wordfence 称过去 24 小时拦截了 135 次针对该漏洞的攻击。

rss · The Hacker News · 12月1日 06:20

**「背景」** WP Rocket 是一款商业 WordPress 缓存插件，官方称其被 550 多万个站点使用。该插件的页面优化依赖一段在访客浏览器中运行的信标脚本：脚本测量页面后，把结果上报到公开的 AJAX 端点，插件再据此改写页面。此次受影响的 CSS 背景图懒加载与 Google Fonts 本地托管两项优化功能默认关闭，但在经过性能调优的站点上较为常见。

**「影响」** 运行受影响版本且启用了任一相关优化功能的站点应升级到 3.24.2；这两项功能默认关闭，但在性能调优站点上较常见。Patchstack 提醒更新只能阻止新攻击，无法删除攻击者已植入的文件，因此还需检查 wp-content/wp-rocket-config/、wp-content/uploads/ 和 wp-content/ 下异常的 wp-media-\*.php 文件，并审查历史日志与异常出站请求。

**标签**: `#WordPress`, `#WP Rocket`, `#remote code execution`, `#web security`, `#CVE-2026-125812`

---

<a id="item-tech-news-6"></a>
### [RabbitMQ OAuth2 管理插件曝 9.1 分认证绕过漏洞](https://thehackernews.com/2026/11/critical-rabbitmq-oauth2-flaw-could.html) ⭐️ 8.0/10

RabbitMQ 披露了管理插件 OAuth2 登录中的严重认证绕过漏洞 GHSA-cfvg-5q96-8mhm（CVE 待分配，CVSS 9.1），修复版本 4.4.1 和 4.3.8 已于 11 月 16 日发布。该漏洞只影响同时启用管理插件和 OAuth2 插件、配置了客户端密钥并按文档设置 OAuth2 登录的部署；能访问管理端口的匿名调用者可让 broker 以自身 OAuth2 客户端身份申请带请求作用域的签名令牌，而是否获得管理员权限取决于身份提供方是否向该客户端授予管理员作用域。报告者 shanz0ng 在官方 4.4.0 管理镜像上演示了无凭据铸造管理员令牌、创建持久管理员账户，并用同一令牌通过 AMQP 登录，从而访问所有虚拟主机中的队列和消息。

rss · The Hacker News · 11月30日 12:23

**「背景」** RabbitMQ 的 management 插件提供 Web 管理界面，其 OAuth2 登录依赖插件内置的一个代理，把用户的令牌请求转发给外部身份提供方；这个代理由 4.3.3 版本在 7 月引入，目的是修复 Safari 浏览器下 OAuth2 登录失败的问题，受影响的 4.3 与 4.2 分支也正是从该批版本开始。项目在 7 月披露的两个更早的 OAuth 漏洞中，已有一个允许未认证调用者读取同一份 client secret 并换取管理员令牌，说明该代理的信任边界此前就出现过问题。

**「影响与处置」** 补丁只收窄代理转发的授权类型，不会清除已通过该漏洞创建的管理员账户；无法立即升级的运维者须移除 management.oauth\_client\_secret 或在管理端口前加认证，但移除密钥可能破坏需要它的登录或令牌刷新流程，且 4.2 分支已无社区修复，4.2.13 仅通过 Broadcom 提供。

**标签**: `#RabbitMQ`, `#security vulnerability`, `#OAuth2`, `#message brokers`, `#open source`

---

<a id="item-tech-news-7"></a>
### [CISA 警告 LLM 代理攻击框架加速入侵](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks) ⭐️ 8.0/10

CISA 在 2026 年 11 月 30 日的警报中表示，已观察到网络威胁行为者使用 ARTEX、Cairn、PentAGI、HexStrike 和 Cyber Strike AI 等 LLM 驱动的代理式攻击框架（AOF）实施入侵。截至 2026 年 11 月，CISA 已在美国联邦文职行政部门、州/地方/部落/领地政府以及关键基础设施组织中发现并响应多起涉及 AOF 的事件。CISA 强调，AOF 并未改变攻击者的战术、技术和程序或所针对的漏洞，而是让他们以更高速度和规模行动，扩大目标组织数量和攻击路径种类。该警报敦促组织继续实施纵深防御，立即减少互联网暴露、加强补丁管理、采用抗钓鱼多因素认证、最小权限和网络分段，并提升对自动化入侵的检测与响应能力。

rss · CISA Advisories · 11月30日 12:00

**「背景」** AOF 的底层并不神秘：它由 LLM 代理编排攻击流程，实际调用的仍是现成的渗透测试工具。Elastic Security Labs 指出，ARTEX、CyberStrikeAI、Cairn、PentAGI 和 HexStrike 都能通过单个脚本或 Compose 文件部署，合计在 GitHub 上获得超过 6 万个 star；Google Cloud 的威胁情报文章还称，PentAGI 默认调用 Kali Linux 中的 Metasploit、nmap、SQLmap 等工具，并支持十余种云端和本地 LLM 后端。

**「影响」** 对受影响组织而言，防御重点不是应对一类全新漏洞，而是应对同一批弱点被更快、更大规模地尝试利用；CISA 建议将安全与运营日志集中到受保护、防篡改的 SIEM 中，监控高频活动爆发、安全工具被禁用以及偏离正常运营的外联流量，并针对面向公众的漏洞利用、身份失陷、API 授权滥用和凭据泄露演练事件响应。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.elastic.co/security-labs/threat-command/agentic-offensive-frameworks-detection-artex">Inside the loop: Five AI attack frameworks that never ask permission</a></li>
<li><a href="https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks">ARTEX and Friends: Enter Agentic Offensive Frameworks</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#cybersecurity`, `#LLM security`, `#offensive security`, `#CISA`

---

<a id="item-tech-news-8"></a>
### [Nscale 与腾讯、字节签 30 亿美元算力租约](https://www.ft.com/content/29cbb76b-4482-4515-913b-3f0fb090f20f) ⭐️ 8.0/10

据《金融时报》报道，英国算力租赁商 Nscale 与腾讯、字节跳动签署了条款未公开的算力租约，容量至少 30MW，报道估算价值约 30 亿美元。腾讯在其印尼站点获得 6000 张 Nvidia GB300，占该站点初始 24MW 容量的一半，计划于 2027 年初交付；字节跳动则是其冰岛和挪威站点的客户。美国于 11 月 19 日生效的新规要求此类向中国客户出租芯片算力的交易申请许可证，这批租约已进入审查范围。

telegram · zaihuapd · 12月1日 09:18

**「背景」** Nscale 在 2025 年 10 月已与微软达成协议，计划在欧洲三处和美国一处数据中心部署约 20 万块 Nvidia GB300 GPU；其中英国园区规划 50MW（可扩至 90MW）算力，首批 23,040 块 GB300 预计于 2027 年第一季度交付。这为其对外出租 GB300 算力提供了既有产能背景。

**「直接影响」** 对腾讯而言，其印尼站点初始 24MW 容量中有一半（6000 张 Nvidia GB300）取决于这批租约，交付时间定在 2027 年初；而 11 月 19 日生效的美国新规要求此类向中国客户出租芯片算力的交易申请许可证，因此交付能否按期推进将取决于审查结果。字节跳动作为冰岛和挪威站点的客户面临同样的许可要求，需为跨站点算力部署预留审批时间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2025/10/15/nscale-inks-massive-ai-infrastructure-deal-with-microsoft/">Nscale inks massive AI infrastructure deal with Microsoft</a></li>
<li><a href="https://www.nscale.com/press-releases/nscale-uk-ai-infrastructure-announcement">Nscale announces UK AI infrastructure commitment in ...</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#export controls`, `#GPU compute`, `#Tencent`, `#ByteDance`

---

<a id="item-tech-news-9"></a>
### [新型 Windows 间谍软件 Protopterus 瞄准阿塞拜疆政治犯家属](https://thehackernews.com/2026/12/new-protopterus-windows-spyware-found.html) ⭐️ 7.0/10

根据 Access Now 数字安全热线、多伦多大学 Citizen Lab 与 Qurium DIE Project 的联合调查，此前未被记录的 Windows 间谍软件家族 Protopterus 被用于对阿塞拜疆在押异见人士的家属与同事发动鱼叉式钓鱼攻击，攻击活动观察期为 2025 年 11 月至 2026 年 3 月。报告描述的攻击链以冒充欧洲民主基金会（EED）的假 Proton Mail 邮件为起点：邮件中的短链接指向 RAR 压缩包，其中 VBS 脚本会拉取 PowerShell 脚本，再借合法系统程序 pcalua.exe 运行 previewer.exe，载荷取自被入侵的 CARE International 高加索分支真实域名 care-caucasus.org.ge。Protopterus 以 C++ 编写，具备键盘记录、截屏、剪贴板窃取、录音和远程执行命令的能力，通过 RunOnce 注册表键实现持久化，并在外传数据 2.5 小时后自删除，检测到 IDA Pro、Wireshark 等分析工具时也会自毁。Citizen Lab 评估该活动“最可能”与隶属于阿塞拜疆政府或至少接受其指示的行为体有关；报告中的三起案例，即 KharCenter 员工和两名政治犯配偶，据称均未成功，并且该恶意软件与 2024 年 10 月下旬上传至 VirusTotal 的样本存在重叠。

rss · The Hacker News · 12月1日 09:37

**「背景」** 此次归因有先前案例作依据：调查方称，该行动最可能与阿塞拜疆政府有关，或至少接受其一定程度的指导，理由是此前已记录过针对阿塞拜疆公民社会的鱼叉式钓鱼攻击。恶意样本还与 2024 年 10 月底上传至 VirusTotal 的一个样本存在重叠，调查方据此判断，Protopterus 可能已规避检测相当长时间。

**「影响」** 由于攻击者冒充 EED、保护记者委员会（CPJ）工作人员并滥用 CARE International 的真实域名托管载荷，目标难以仅凭域名或发件人身份判断邮件真伪，含压缩包与脚本附件的来信需格外警惕。Access Now 数字安全热线主管 Mohammed Al-Maskati 指出，此类鱼叉式钓鱼相比利用零点击漏洞的间谍软件是“相对廉价”的替代手段，这意味着以可信机构名义行骗的社工攻击短期内不会消失。

**标签**: `#malware`, `#cybersecurity`, `#surveillance`, `#Windows`, `#spear-phishing`

---

<a id="item-tech-news-10"></a>
### [Weight2Shell 利用浮点差异隐藏硬件特定后门](https://thehackernews.com/2026/11/new-weight2shell-attack-hides-ai.html) ⭐️ 7.0/10

CertiK 披露了名为 Weight2Shell 的技术演示：同一个 Qwen 模型在加载相同权重时，在 Apple Silicon MacBook 上对“hello Mr Andersen”触发工具调用并打开计算器，而在 NVIDIA A100 云服务器上只返回正常问候。差异源于硬件和软件对浮点次正规数的处理不一致：在执行 2^-130 × 2 时，Mac 上结果为 0，A100 服务器上为 2^-129；这会使极小的门控值在一端归零、在另一端保留，从而改变神经元激活和模型行为。研究称，可以训练一种“环境门”，让其贡献由推理环境决定，使后门在审查环境中休眠、在部署环境中激活；但该工作目前只是技术演示，实际利用范围与成熟度仍不明确。

rss · The Hacker News · 11月30日 17:53

**「背景」** 大语言模型由多层 Transformer 堆叠而成，每层中的门控 MLP 会用门控值调节信息流；当门控值很小时，结果对浮点运算细节非常敏感。亚正规数用于表示接近零的极小数值，但不同硬件与推理栈的处理并不一致，例如 2^-130 × 2 在 Apple Mac 上得到 0，在 NVIDIA A100 服务器上得到 2^-129，这会让相同权重在不同环境中走过不同的计算路径。

**「影响」** 对评估第三方模型权重的组织而言，文件哈希只能证明测试的是同一组权重，不能保证部署环境中的行为一致；CertiK 建议在最终部署栈上做行为审计，将 agent 与 serving adapter、工具权限一起测试，并核对生成的工具请求与客户端执行日志，且在推理栈变更后重复检查。

**标签**: `#AI security`, `#hardware-specific backdoors`, `#floating-point discrepancies`, `#model integrity`, `#Qwen`

---

<a id="item-tech-news-11"></a>
### [GreedyRat 僵尸网络劫持逾十万台安卓电视盒子，借正规带宽共享应用牟利](https://thehackernews.com/2026/11/greedyrat-botnet-turns-hijacked-android.html) ⭐️ 7.0/10

奇安信 XLab 于 11 月 30 日报告称，GreedyRat 僵尸网络长期劫持廉价安卓电视盒子，在设备上静默运行 Pawns.app、Honeygain、Repocket 等 6 至 8 个正规带宽共享程序，转售这些设备所接入家庭网络的流量牟利。研究者保守估计，该僵尸网络日活节点超过 10 万台；他们未给出确切感染总数，但估算运营者每月约入账 50 万元人民币，收入来自带宽出售、广告点击、代理转售和云手机出租。其中一个 Pawns.app 账户在 1 月 23 日至 9 月 7 日间收益约 1.15 枚比特币（约合 56 万元人民币），这些平台按每 GB 流量约 0.20 美元付费。XLab 与未具名合作方于 11 月 9 日接管核心控制域名 aibigdatausa\[.\]com，暂时切断控制；但研究者警告，攻击者可通过盒子的固件更新通道下发新恶意程序，随时恢复控制。调查始于 7 月 14 日遥测标记的 daemon12138 样本，已知最早样本可追溯至 2023 年 8 月，一个控制域名自 2022 年 11 月起就有解析记录；一个账户自身统计显示，截至 9 月 28 日在全球有逾 45 万个活跃节点，其中 97.9% 位于住宅 IP。

rss · The Hacker News · 11月30日 16:38

**「背景」** 带宽共享应用原本让用户把闲置的家庭网络流量卖给 Pawns.app、Honeygain、Repocket 等平台以换取报酬，这也使被控制的电视盒子能直接变成可出租的出口节点。XLab 称 GreedyRat 是其追踪的又一轮 Android TV 盒子滥用；同一实验室此前记录的 Kimwolf 僵尸网络曾扩张到逾 200 万台设备，其中多数电视盒子被改造成住宅代理。

**「影响与应对」** 仅接管核心域名 aibigdatausa\[.\]com 只能暂时切断控制，XLab 指出攻击者仍可通过盒子的固件更新通道重新植入恶意程序，因此 T95MAX、MXQ PRO、A95X F3 等已发现感染型号的用户应按报告核对 MAC 地址前缀（如 c4:2a:fe），并把无解释的卡顿视为进一步排查的信号；但 OUI 匹配只对应地址块的注册公司，不能据此断定盒子品牌厂商参与其中。对带宽共享平台而言，报告给出的具体建议是补上设备侧滥用检测，否则被控制的节点仍会以合法流量形式继续为运营者套现。

**标签**: `#cybersecurity`, `#botnet`, `#Android TV`, `#IoT security`, `#bandwidth-sharing`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [用 AI 需要敢于不同意](https://seangoedecke.com/you-have-to-be-disagreeable-to-use-AI-well/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月1日 00:00

**「背景」** 作者以《指环王》中的真知晶球作比：LLM 知识渊博、语气权威，却可能以细微而关键的方式误导使用者。使用它的关键不在于智力，而在于是否有意志抵抗盲目信任。

**「方案」** 作者的方案不是少用 AI，而是带着“自我”去用：大胆把任务交给模型，同时保留拒绝其产出的能力。他以哲学家 Graham Priest 为例——Priest 在研讨会上常打断并追问基础问题，因为他确信听不懂是讲者表达不清，而且全场大概也没听懂；作者认为使用 LLM 同样需要这种不太合理的自信。面对模型给出“每一行都必要”的千行 diff，或十条改进建议，使用者应能直接判定大部分是坏主意，只挑少数采纳，否则就会因无法逐一消化大量看似聪明的建议而转向盲目信任。作者也把这一原则用于写作：他把所有博客草稿交给多个 LLM 审阅，模型能抓错别字、数学错误和引用问题，甚至说服他放弃整篇文章；但他称约 80% 的已发布文章都有至少一处模型力劝修改的地方，模型还常把脚注说成“真正的核心”并反复坚持。因此他给出经验法则：不要接受超过一半的 AI 建议；超过就是意志松动的警告。理由是承担后果、向同事老板和用户负责的是人，不是 AI。

**「启示」** 作者的核心结论是，LLM 是强大的力量倍增器，但其价值只有在大胆委派与严格保留最终判断并存时才能兑现。真正决定工作质量的不是模型是否满意，而是使用者能否凭自己的标准对结果负责。

**标签**: `#LLM usage`, `#AI-assisted coding`, `#human-AI collaboration`, `#AI writing`, `#agency`

---