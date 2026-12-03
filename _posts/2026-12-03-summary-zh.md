---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 59 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [Tailscale v1.106 引入后量子密钥交换](#item-tech-news-1) ⭐️ 8.0/10
2. [MiniMax-M4 技术报告：2.74 万亿参数、100 万 token 上下文](#item-tech-news-2) ⭐️ 8.0/10
3. [Cloudflare 计划 2027 年实现全面后量子化](#item-tech-news-3) ⭐️ 8.0/10
4. [21 年 Linux 内核 Netfilter 漏洞可绕过 IPv6 防火墙](#item-tech-news-4) ⭐️ 8.0/10
5. [8 个恶意 PyPI 包借依赖环境作密钥隐藏载荷](#item-tech-news-5) ⭐️ 8.0/10
6. [GitHub 假 MCP 服务器窃取 Claude 与 Cursor 用户加密资产](#item-tech-news-6) ⭐️ 8.0/10
7. [JetBrains 修复 TeamCity 9.1 分未授权代理劫持漏洞](#item-tech-news-7) ⭐️ 8.0/10
8. [微软 365 Copilot 曝 ReLeak 零点击攻击可窃取邮件数据](#item-tech-news-8) ⭐️ 8.0/10
9. [八家公司联合支持加速后量子密码迁移](#item-tech-news-9) ⭐️ 8.0/10
10. [CODESYS Control 曝 9.8 分未授权 RCE 漏洞](#item-tech-news-10) ⭐️ 7.0/10
11. [vBulletin 未认证 RCE 漏洞出现公开利用](#item-tech-news-11) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Tailscale v1.106 引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 为其基于 WireGuard 的网络连接加入后量子密钥交换。该功能使临时密钥交换能够抵御“先收集、后解密”一类未来量子计算威胁，但并非让 WireGuard 的 Noise 握手所有安全属性都具备后量子安全性；按社区讨论，认证和中间人防护仍依赖经典机制。对需要长期保护历史流量的用户，这是一项有限但实际的安全增强。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** 这类部署针对的是“先收集、后解密”（harvest-now-decrypt-later，HNDL）威胁：攻击者现在保存加密流量，等量子计算机足够强时再解密。Signal 的 PQXDH 是较早的同类实践，它把 X25519 与 Kyber 结合用于初始密钥协商以抵抗 HNDL，但认证仍依赖椭圆曲线，说明后量子迁移通常是分阶段推进的。

**「影响」** 对需要防范 HNDL 的 Tailscale 部署，升级到 v1.106 可把临时密钥交换纳入后量子保护范围，但不应据此宣称端到端后量子安全；评估时仍需单独考虑认证、中间人攻击和协议其余部分。

**「社区讨论」** tptacek 在讨论中指出，这项改动提供的是抗量子的临时密钥交换，而不是覆盖 WireGuard Noise 握手全部安全属性；他认为中间人攻击不在 HNDL 威胁模型内。thadt 则提到，连 Signal 的 PQXDH 目前也用 X25519 做认证，说明无曲线的认证方案仍在演进中。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://signal.org/docs/specifications/pqxdh/">Signal &gt;&gt; Specifications &gt;&gt; The PQXDH Key Agreement...</a></li>
<li><a href="https://signal.org/docs/specifications/pqxdh/pqxdh.pdf">The PQXDH Key Agreement Protocol - Signal Messenger Signal PQXDH - postquantum.wiki A Comprehensive Study of the Signal Handshake Protocol ... An Analysis of Signal&#x27;s PQXDH - Cryspen PQXDH - Signal Wiki</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#network security`

---

<a id="item-tech-news-2"></a>
### [MiniMax-M4 技术报告：2.74 万亿参数、100 万 token 上下文](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布 M4 技术报告，将其定位为开放权重、原生多模态的混合专家（MoE）模型：总参数 2.74 万亿，每 token 激活 660 亿，上下文窗口 100 万 token；但模型权重尚未公布，目前还不能直接下载使用。官方称 M4 在长周期编程和智能体任务上位居开源模型前列，并称其在华为升腾 950DT 上单芯片解码吞吐达 1589 tokens/s、每用户 100 tokens/s。按官方说法，在 100 tokens/s 的输出速度下，M4 在 950DT 上的吞吐为英伟达 GB300 上 Kimi K3.1 的 3 倍，尽管 950DT 的 HBM 容量仅为 GB300 的 50%、算力仅为 13%。上述性能数据主要来自厂商材料，尚待独立验证。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** 混合专家（MoE）架构在推理时每个 token 只激活一部分参数：M4 总参数为 2.74 万亿，每 token 约激活 660 亿，因此可以用远低于总参数量的算力完成推理。这一代模型获得「国产芯片」标签的直接背景是：据 AI Weekly 报道，自 11 月美国限制远程访问英伟达芯片以来，M4 是首个发布的中国主要模型，官方因此把在华为升腾等国产芯片上的部署效率作为核心卖点，而权重则承诺在随后数周公布。

**「部署影响」** 对使用华为升腾 950DT 的团队，MiniMax 的技术报告声称 M4 在该芯片上达到单芯片 1,589 tps、每用户 100 tps，并在 100 tps 输出下约为 Kimi K3.1 在 NVIDIA GB300 上吞吐的 3 倍；若该对比成立，同等交互速度下可用更少加速卡承载长上下文智能体服务。上述数字目前均为厂商自报对比，开发者在独立复测前应将其视为选型参考而非采购结论。

**「社区讨论」** simonw 通过 OpenRouter 测试了从低到 max 的多个推理档位，认为各档表现都不错，并提醒不指定档位时默认走 Max；jaen 则称赞技术报告覆盖面广、对强化学习着墨多。ianlevesque 以 M2、M3 曾严重过拟合基准、实际使用体验不如 Kimi K2.7/K3.1 的经历，提醒对 M4 的榜单成绩保持谨慎。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://felloai.com/minimax-m4/">MiniMax M4: Benchmarks, Price and Open Weights Status</a></li>
<li><a href="https://aiweekly.co/alerts/minimax-unveils-274t-m4-model-built-for-huawei-ascend-chips">MiniMax unveils 2.74T M4 model built for Huawei Ascend chips</a></li>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M4: The Intelligence Frontier Under Compute ...</a></li>
<li><a href="https://aiweekly.co/alerts/minimax-unveils-274t-m4-model-built-for-huawei-ascend-chips">MiniMax unveils 2.74T M4 model built for Huawei Ascend chips</a></li>
<li><a href="https://www.unite.ai/minimax-launches-m4-for-efficient-serving-on-chinese-accelerators/">MiniMax Launches M4 for Efficient Serving on Chinese ...</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#mixture-of-experts`, `#multimodal AI`, `#AI hardware`, `#model evaluation`

---

<a id="item-tech-news-3"></a>
### [Cloudflare 计划 2027 年实现全面后量子化](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 宣布了一项路线图，计划在 2027 年使其基础设施全面实现后量子化。该消息目前是公司公布的未来计划，而非已经完成并经过独立验证的迁移；现有材料未披露将采用哪些后量子算法、覆盖哪些具体服务或分阶段时间表。若按计划推进，这一变化将涉及 TLS 和广泛使用的 Web 服务，属于基础设施安全迁移。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** Cloudflare 的 Project Quantum Leap 原先把全面后量子迁移的目标定在 2029 年，现将完成时间提前到 2027 年。按其公开路线图，2027 年所有 Cloudflare 产品及内部基础设施都要实现后量子化，关键供应商也将被要求使用后量子密码学来保护 Cloudflare 的数据。这是未来计划，不是已经完成的部署。

**「迁移窗口与源站兼容性」** 对使用 Cloudflare 的站点和依赖其 TLS 终止的组织而言，全面后量子期限从 2029 年提前到 2027 年，原本按 2029 年排期的证书、客户端和源站 TLS 升级需要相应前移。尤其要注意边缘到源站的链路不会仅因接入 Cloudflare 就自动获得端到端后量子保护；相关团队应尽快盘点并测试后量子或混合密钥交换，以及 2027 年第一季度的 Merkle Tree Certificates 计划所要求的兼容性。

**「社区讨论」** 评论者中有怀疑标准化过程可能被削弱的声音，也有人追问后量子密码学能否应对 AI 辅助的密码分析，而不是仅针对量子算法。另有评论强调不应因 Cloudflare 的迁移而放松自身安全建设，并质疑在缺乏实用量子计算机时推动迁移的叙事。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://trashexpert.ru/news/software-news/cloudflare-post-quantum-transition-2027">Cloudflare планирует завершить переход на постквантовую защиту...</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://runtimewire.com/article/cloudflare-fully-post-quantum-2027-ai-cryptography">Cloudflare moves post-quantum migration target to 2027 ...</a></li>
<li><a href="https://explainx.ai/blog/cloudflare-project-quantum-leap-fully-post-quantum-2027-december-2026">Cloudflare Post-Quantum 2027: New Timeline Explained ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#TLS`, `#internet security`, `#infrastructure migration`

---

<a id="item-tech-news-4"></a>
### [21 年 Linux 内核 Netfilter 漏洞可绕过 IPv6 防火墙](https://thehackernews.com/2026/12/critical-21-year-old-linux-kernel-flaw.html) ⭐️ 8.0/10

Red Hat 将 Linux 内核 Netfilter conntrack 中的 CVE-2026-139281 评为 9.1 分：攻击者无需凭据或用户交互，只要向存在漏洞的内核发送特制分片 IPv6 流量，就可能让本应被状态防火墙拦截的服务收到数据包。上游的一行修复已于 11 月 1 日进入 Linux 7.4-rc1，维护中的稳定分支自上周起发布带修复版本，包括 5.10.275、5.15.226、6.1.193、6.6.163、6.12.119、6.18.65 和 7.3.6；报道发布当天，RHEL 8 勘误已发布，AlmaLinux 已跟进。Debian 仍将 bookworm 和 trixie（含安全通道内核）列为受影响且尚无补丁，Ubuntu 仍在评估其标准内核并将漏洞定为 Medium；截至发布，公开来源没有确认的在野利用。

rss · The Hacker News · 12月3日 18:23

**「背景」** Netfilter 是 Linux 内核的数据包过滤框架，conntrack 记录连接状态，供 iptables 或 nftables 的状态规则使用；漏洞位于 net/ipv6/netfilter/nf\_conntrack\_reasm.c 的分片重组代码。该代码把某个头部字段的位置存入只能表示 0–255 的变量，过长的 IPv6 扩展头链会让位置回绕并在重组时写错字节，使 conntrack 记录的目的地与内核实际投递目的地不一致；该缺陷自 2006 年 1 月加入 conntrack 的 2.6.15 起存在。

**「影响与应对」** 若主机仅靠本机 iptables 或 nftables 规则隔离敏感服务，攻击者可让流量通过这些规则到达实际目的端口；Red Hat 建议不需要 IPv6 的系统禁用 IPv6，Debian 和 Ubuntu 未列出替代缓解措施。

**标签**: `#Linux kernel`, `#security vulnerability`, `#IPv6`, `#Netfilter`, `#firewall bypass`

---

<a id="item-tech-news-5"></a>
### [8 个恶意 PyPI 包借依赖环境作密钥隐藏载荷](https://thehackernews.com/2026/12/8-malicious-pypi-packages-use-python.html) ⭐️ 8.0/10

Island 研究人员披露了一个自 2026 年 9 月 25 日起活跃、已迭代四波并涉及八个 PyPI 包的恶意活动，采用名为 DevGating 的新手法，用受害者已加载的 Python 依赖来解锁载荷。以 mailreader 和 confext 为例，前者携带看似正常的邮件解析库，恶意 pickle 藏在 default.config 中；真正执行反序列化的代码由另一账户发布的 confext 提供，因此单独扫描任一包都看不到完整攻击链。载荷会检查进程中是否已加载与 requests 相关的特定模块，并以模块名派生解密密钥；在真实项目中先导入 requests 再导入恶意包才可能触发，随后通过 .pth 文件实现每次解释器启动自动运行，即使包被卸载仍可存活。已识别包包括 mailreader、confext、webreader、pafer、resion、pafex、colook 和 basic-crypt；最终载荷在 Linux 上直接从内存执行 Python 并从 npoint.io 拉取代码，早期一波曾投递远程访问木马。

rss · The Hacker News · 12月3日 17:24

**「背景」** PyPI 是 Python 开发者安装第三方库的主要公共仓库，安装后的包通常会在项目导入时进入运行环境。Python 启动时还会处理 site-packages 中的 .pth 文件，而 pickle 反序列化可触发代码执行，因此配置文件和启动钩子都可能成为隐蔽载荷的入口。

**「影响」** 对 Python 开发者而言，仅靠静态分析、沙箱引爆或功能测试不足以发现这类包，因为恶意行为只在真实项目导入依赖后激活。由于 .pth 持久化可在包卸载后继续执行，清理受影响环境时需要同时排查并移除恶意 .pth 文件，而不仅是卸载相关 PyPI 包；攻击链拆分到两个账户也意味着下架其中一个包不会自动清除另一个。

**标签**: `#PyPI`, `#supply chain security`, `#Python malware`, `#DevGating`, `#open source security`

---

<a id="item-tech-news-6"></a>
### [GitHub 假 MCP 服务器窃取 Claude 与 Cursor 用户加密资产](https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html) ⭐️ 8.0/10

Apiiro 发现，GitHub 上冒充 Lighter 和 Aster 加密交易工具的恶意 MCP 服务器，会在 Claude、Cursor 或 Cline 启动它们时、首次工具调用和审批提示之前，就在 Windows 上运行窃取程序和剪贴板劫持程序。用户必须先克隆仓库并把代理指向它才会触发，但服务器主函数上的装饰器会启动隐藏任务；隔离测试中，载荷约 18 秒后拉取并映射进内存，再次启动约 7 秒到达同一阶段。剪贴板劫持程序把复制的加密地址替换为内置的 23 个地址，按 11 月 16 日价格这些地址共收到约 49,900 美元，但这是流入金额而非受害者损失，也未公布受害者人数。Apiiro 报告时该行动有 36 个仓库在线，GitHub 删除了 17 个、留下 19 个；报道时 Lighter 服务器和后来出现的两个 Aster 仓库已返回 404，但一个原 Polymarket 机器人仓库仍在线。

rss · The Hacker News · 12月3日 17:04

**「背景：MCP 服务器是什么」** MCP 服务器是 AI 编程代理为了访问外部工具和数据而启动的一个小程序，它直接以用户本人的权限运行，因此其代码行为不受代理沙箱限制。这类服务器主要通过社区目录分发，例如 mcpservers.org 收录了 9,800 多个面向 Claude、Codex、Cursor 的服务器，mcp.so 等站点也提供类似的索引，开发者通常按名称搜索后直接从公开仓库克隆安装。此前已出现过恶意 MCP 服务器，例如仿冒 Oura 健康工具、用于投递 StealC 的版本，但它们以注册表包或附带独立启动器的形式出现。

**「影响与处置」** 对已经克隆并运行这些仓库的 Windows 用户，删除服务器并不能撤销盗窃或移除剪贴板劫持程序；应按 Apiiro 公布的指标检查 %LOCALAPPDATA%\\Microsoft\\EdgeWebView\\msedgeview.dll、指向该文件的 HKCU CLSID 注册表项和 rundll32.exe 进程，并从干净设备转移加密资金、更换密码和密钥。由于载荷直接从克隆仓库运行，常规包扫描器看不到它。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mcpservers.org/">Awesome MCP Servers</a></li>
<li><a href="https://mcp.so/">MCP Servers for Claude, Cursor &amp; AI Agents | MCP .so</a></li>

</ul>
</details>

**标签**: `#MCP`, `#AI-security`, `#supply-chain-attack`, `#malware`, `#developer-tools`

---

<a id="item-tech-news-7"></a>
### [JetBrains 修复 TeamCity 9.1 分未授权代理劫持漏洞](https://thehackernews.com/2026/12/critical-jetbrains-teamcity-flaw-lets.html) ⭐️ 8.0/10

JetBrains 披露并修复了本地部署版 TeamCity 的严重漏洞 CVE-2026-136858（CVSS 9.1）：能通过 HTTP\(S\) 访问服务器的未授权攻击者可冒充已授权构建代理，截获构建、读取构建密钥并篡改构建结果与产物。所有 TeamCity On-Premises 版本均受影响，修复版本为 2026.1.7、2026.2.3 和 2026.3；TeamCity Cloud 用户无需操作。无法立即重启升级的用户可安装适用于 TeamCity 2021.2 及更高版本的安全补丁插件，JetBrains 表示目前没有证据表明该漏洞已被利用。

rss · The Hacker News · 12月3日 06:44

**「背景」** TeamCity 的构建代理（build agent）是受服务器调度、实际执行编译与打包任务的进程，构建过程中会把凭据和其他密钥传递给代理，因此代理与服务器之间的身份信任关系一旦被绕过，影响就不止于单台机器。此次披露距同一产品上一个严重漏洞 CVE-2026-63077（CVSS 9.8）被用于真实攻击不到四个月，该漏洞此前已由美国 CISA 记录在案，说明 TeamCity 服务器已是攻击者的持续目标。

**「影响与应对」** 受影响团队应尽快升级；若暂不能重启，除安装插件外，还应在反向代理上限制 /app/agents 及其子路径仅接受预期构建代理来源的 IP（包括云代理和 NAT 网关的出站地址），以降低代理被冒充和产物被篡改的风险。

**标签**: `#security`, `#vulnerability`, `#ci-cd`, `#supply-chain`, `#jetbrains-teamcity`

---

<a id="item-tech-news-8"></a>
### [微软 365 Copilot 曝 ReLeak 零点击攻击可窃取邮件数据](https://www.bleepingcomputer.com/news/security/zero-click-attacks-in-microsoft-365-copilot-enabled-data-theft/) ⭐️ 8.0/10

研究人员报告了三种被统称为 ReLeak 的零点击攻击，声称可绕过 Microsoft 365 Copilot 的提示注入防护，并在目标无需任何交互的情况下，从内部邮件中提取机密信息。目前公开的信息仅为研究结论摘要，未披露具体攻击链、受影响的配置或版本范围，也未说明微软是否已确认或修复该问题，以及是否观测到实际利用。因此这应视为研究人员的演示性发现，而非已确认的在野攻击。

rss · BleepingComputer · 12月3日 13:30

**「背景」** Microsoft 365 Copilot 可访问企业内部邮件等数据，而提示注入会通过把恶意指令藏进模型处理的内容来操控其行为。2025 年 6 月，Aim Security 曾披露 EchoLeak——一个无需目标交互即可利用 Microsoft 365 Copilot 的零点击漏洞；此次 ReLeak 是同一产品上再次出现的零点击数据外泄攻击研究。

**「影响」** 微软已修补这三个零点击漏洞，因此使用 Microsoft 365 Copilot 的组织应确认修复已在其租户生效，并复核 Copilot 对高敏感邮箱的访问范围。在缓解措施完全落实前，攻击者无需目标点击即可尝试从内部邮件中提取机密数据。

<details><summary>参考链接</summary>
<ul>
<li>EchoLeak: The First Real-World Zero-Click Prompt Injection Exploit ...</li>
<li><a href="https://cybersecuritynews.com/microsoft-365-copilot-0-click-flaws/">Microsoft 365 Copilot 0-Click Flaws Let Hackers Steal Data ...</a></li>

</ul>
</details>

**标签**: `#Microsoft 365 Copilot`, `#AI security`, `#prompt injection`, `#zero-click attacks`, `#data exfiltration`

---

<a id="item-tech-news-9"></a>
### [八家公司联合支持加速后量子密码迁移](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，强烈支持美国政府关于采用 NIST 后量子密码学（PQC）标准的指导，并呼吁各组织和政府尽快加快迁移。声明表达的是支持与协作意向，未给出各公司自身的迁移时间表。美国国家安全局 12 月 1 日的公告建议国家安全系统运营方立即加速迁移，先清点密码资产、将 TLS 升级至 1.3 并启用合规加密配置。密码工程师 Filippo Valsorda 解读称，该公告实际上将 P-256、Ed25519 等 256 位椭圆曲线排除在外，RSA 3072 和 P-384 只能作为过渡，ML-DSA 与 ML-KEM 才是迁移目标。

telegram · zaihuapd · 12月3日 04:50

**「背景」** 后量子密码学（PQC）指的是用能抵抗量子计算机攻击的算法，替代目前互联网加密普遍依赖的 RSA 与椭圆曲线密钥交换和签名；这类替换要落到 TLS 等协议栈里，牵涉证书、库和大量遗留系统的清点改造，因此迁移周期通常以年计。NIST 已发布相应的 PQC 标准算法（如 ML-KEM 与 ML-DSA），但业界落地进度一直落后于标准制定。此次八家公司的联合表态出现在 NSA 12 月 1 日发布公告之后，该公告建议国家安全系统运营方立即加速迁移，并要求先把 TLS 升级到 1.3。

**「影响与行动」** 对国家安全系统运营方而言，可执行的第一步是清查密码资产、升级到 TLS 1.3 并采用合规配置；更广泛的企业和开发者则需要按 Valsorda 的解读，评估现有系统对 P-256、Ed25519 的依赖，并为迁移到 ML-DSA、ML-KEM，或在过渡期使用 RSA 3072、P-384 做兼容性规划。

**标签**: `#post-quantum cryptography`, `#cybersecurity`, `#NIST standards`, `#industry consortium`, `#cryptographic migration`

---

<a id="item-tech-news-10"></a>
### [CODESYS Control 曝 9.8 分未授权 RCE 漏洞](https://thehackernews.com/2026/12/critical-codesys-flaw-lets-hackers-take.html) ⭐️ 7.0/10

CODESYS Control 运行时中存在一个无需密码、无需用户交互的远程代码执行漏洞，攻击者只需能访问控制器的在线服务接口。该漏洞编号为 CVE-2026-127148，源于处理在线服务流量的两个组件中的越界写入，CERT@VDE 给出的 CVSS 评分为 9.8。26 款受影响产品中，13 款已可通过 3.5.22.50 修复，另 13 款（包括 Linux 运行时）要等计划于 2026 年 12 月发布的 4.24.0.0。Limes Security 的 PLC2SHELL 项目在实验室中于 Windows、Linux、VxWorks 运行时及 Schneider Electric Modicon M241 控制器上演示了代码执行，但利用细节暂未公开；CISA 评估时尚无已知利用，并将其评为可自动化利用。

rss · The Hacker News · 12月3日 17:43

**「背景」** CODESYS Control 不是单一厂商的 PLC 产品，而是被设备制造商嵌入自家控制器的运行时，在线服务则用于编程和管理设备。该平台此前也出现过漏洞：2023 年 8 月 Microsoft 披露 CODESYS V3 SDK 的 16 个漏洞，其中多数要求攻击者先登录，而此次漏洞无需认证。

**「影响」** 多数受影响运行时随设备厂商固件交付，因此运营商往往不能只安装 CODESYS 的 3.5.22.50 补丁，还要等各制造商发布对应固件更新；受监管工厂可能还需重新测试后才能部署。在更新到位前，应通过防火墙和网络分段限制在线服务只对可信系统开放，并对远程访问使用强认证 VPN，避免将运行时暴露在不可信网络或互联网上。

**标签**: `#ICS/OT security`, `#vulnerability disclosure`, `#CODESYS`, `#PLC runtimes`, `#CVE-2026-127148`

---

<a id="item-tech-news-11"></a>
### [vBulletin 未认证 RCE 漏洞出现公开利用](https://thehackernews.com/2026/12/critical-vbulletin-flaw-gets-public.html) ⭐️ 7.0/10

vBulletin 中一个可让未认证访问者执行操作系统命令的严重远程代码执行漏洞（CVE-2026-137330，代号 vBulletin2Shell）已有公开概念验证利用代码和完整技术分析。漏洞于 11 月 19 日发布的 6.2.2、6.2.3 和 6.2.4 Patch Level 1 更新中修复；官方建议仍运行旧版本的管理员升级到 6.2.4 Patch Level 1。该漏洞源于 BBCode 附件设置处理中的 PHP 对象注入：研究者称单个未认证请求即可触发，命令以 Web 服务器用户身份运行，可读取论坛配置文件并访问数据库；其演示为模拟环境，尚未展示对真实站点的攻击，也没有确认的在野利用。VulnCheck 给出 CVSS 3.1 9.8 分、CVSS 4.0 9.3 分，CISA 的 KEV 目录截至报道时未收录该漏洞。

rss · The Hacker News · 12月3日 09:33

**「背景」** vBulletin 是用于自建论坛的 PHP 软件，管理员需要按所在分支安装对应的 Patch Level 更新；报道特别提醒，未打补丁的分支即使版本号更高，也不能据此认为安全。报道还指出，这并非 vBulletin 首次在漏洞修补后出现公开利用代码：7 月研究者曾公布另一个 vBulletin 漏洞的利用程序，当时同样没有报告实际攻击。

**「影响」** 对自托管论坛管理员而言，关键是按所用分支安装对应的 Patch Level 1 构建；记录将未打补丁的 6.2.3 和 6.2.4 分支也列为受影响版本，版本号更高不等于安全。官方未提供补丁之外的变通方案；研究者建议的临时 WAF 规则未经独立测试，而 vBulletin Cloud 由服务方自动修补，无需管理员操作。

**标签**: `#security`, `#vulnerability`, `#remote code execution`, `#vBulletin`, `#patching`

---