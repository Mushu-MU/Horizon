---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 67 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [Tailscale v1.106 加入后量子临时密钥交换](#item-tech-news-1) ⭐️ 8.0/10
2. [Chrome 拟于 2027 年停止信任 P-256 CA 密钥](#item-tech-news-2) ⭐️ 8.0/10
3. [MiniMax 发布 M4：原生多模态 MoE，宣称华为 950DT 服务吞吐达 GB300 三倍](#item-tech-news-3) ⭐️ 8.0/10
4. [Linux Netfilter IPv6 分片漏洞可绕过有状态防火墙](#item-tech-news-4) ⭐️ 8.0/10
5. [CODESYS Control 漏洞可无密码远程执行代码](#item-tech-news-5) ⭐️ 8.0/10
6. [GitHub 恶意 MCP 服务器窃取 Claude 与 Cursor 用户加密资产](#item-tech-news-6) ⭐️ 8.0/10
7. [ReLeak 零点击攻击被指绕过 Microsoft 365 Copilot 防护](#item-tech-news-7) ⭐️ 8.0/10
8. [千问开源 Qwen4-35B-A3B：35B MoE 每次激活 3B](#item-tech-news-8) ⭐️ 8.0/10
9. [Zimbra 五个漏洞无公开修复，loginAs 授权可绕过密码重置](#item-tech-news-9) ⭐️ 7.0/10
10. [英国拟禁止医院、学校及关键基础设施支付勒索软件赎金](#item-tech-news-10) ⭐️ 7.0/10
11. [8 个 PyPI 恶意包用依赖作密钥解密载荷](#item-tech-news-11) ⭐️ 7.0/10

**科技博客**
1. [vLLM 首日支持 Qwen4-35B-A3B 的工程优化](#item-tech-blog-1) ⭐️ 8.0/10
2. [AI 数学突破并非暴力搜索的产物](#item-tech-blog-2) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Tailscale v1.106 加入后量子临时密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 为使用该版本的用户加入了后量子临时密钥交换，目标是抵御“先收集、后解密”（HNDL）攻击。该改动只覆盖临时密钥交换，并不使 WireGuard Noise 握手的全部安全属性具备抗量子能力；该交换在理论上仍可能遭中间人攻击，但中间人攻击不在 HNDL 威胁模型内。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** WireGuard 的 Noise 握手依赖经典临时密钥交换；攻击者若现在录下流量、等量子计算机成熟后再解密，就构成“先收集、后解密”（HNDL）威胁。Tailscale v1.106 在隧道两端都运行 v1.106 或更新版本时，会自动在原有 WireGuard 交换中叠加 ML-KEM-768，以混合方式提供抗量子的临时密钥交换。\[tool-1-1\]

**「对旧应用隧道的实际影响」** 对于用 Tailscale 连接尚未支持后量子算法的应用或基础设施的组织，v1.106 的临时密钥交换可在隧道内降低“先收集、后解密”的风险；但隧道之外的数据路径和静态数据不在该机制覆盖范围内，仍需单独加固，不能把这次升级当作端到端抗量子改造。

**「社区讨论」** tptacek 在讨论中澄清，这类改动带来的是抗量子的临时密钥交换，而非 WireGuard Noise 握手全部安全属性的抗量子化；该交换理论上可被中间人攻击，但中间人不在 HNDL 威胁模型内。gz5 则指出，对尚未支持后量子算法的应用和基础设施，可用 Tailscale 隧道先获得针对 HNDL 的缓解，但隧道外链路和静态数据仍需另行保护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dzen.ru/a/axHhpPc3ACxN7YB8">В Tailscale 1 . 106 туннели получили постквантовый обмен... | Дзен</a></li>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post - quantum key exchange in Tailscale v1.106</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#VPN/networking`, `#security`

---

<a id="item-tech-news-2"></a>
### [Chrome 拟于 2027 年停止信任 P-256 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google Chrome 安全团队 12 月 3 日宣布，计划从 2027 年 3 月 15 日起停止信任使用 ECDSA P-256（secp256r1）的 CA 密钥；届时，如果网站的证书链中包含这类 CA 密钥，Chrome 会显示全屏警告页，而不是正常页面。触发条件是证书链中的 CA 密钥，而不是网站自己的 P-256 证书密钥；受影响网站必须在期限前换成不含 P-256 CA 密钥的证书链，公告建议优先选用符合 CNSA 1.0 的 CA。ctlogs.dev 的统计显示，11 月新签发的 6.293 亿张 TLS 证书中约 1.732 亿张（27.5%）由 64 个使用 P-256 密钥的签发 CA 签署，但该统计只覆盖直接签发者，所以只是下限；受影响的大型签发者包括 Google Trust Services、ZeroSSL、SSL.com 和 Sectigo，Google Trust Services 已建议迁移到 GTS R1 的 RSA 证书，并将其设为默认签发。公告未说明哪些 Chrome 版本和平台会执行该策略，也未说明警告能否绕过，因此这是已宣布、尚未生效的计划。

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**「背景」** P-256（secp256r1）是一种广泛用于 TLS 证书链的椭圆曲线签名算法；Chrome 的新规针对的是证书链中 CA 的签名密钥，而不是网站自己的证书密钥。Chrome 表示此举是为了加快后量子迁移，背景是美国国安局本周建议国家安全系统立即迁移后量子密码，但公开声明并未确认 P-256 已遭实际破解。

**「影响」** 对证书链中任一 CA 密钥使用 ECDSA P-256 的站点运营者，2027 年 3 月 15 日后 Chrome 会显示整页警告而不是页面；他们需要在此前逐级检查中间证书，并换用不含 P-256 CA 密钥的证书链。由于 Google 未公布受影响 CA 清单，且更换站点自身密钥或启用混合密钥协商并不解决链要求，运营者应把链审计和换发证书作为独立任务提前完成。

**「社区讨论」** 有评论者把这一举措视为 ECC 遭到实质性弱化的更多证据，认为 256 位曲线已进入可被暴力破解的危险区，并引用 Bruce Schneier 关于 P-256 已被攻破的未经证实说法；这些是评论者的推断，公告和现有公开声明都没有确认存在实际攻击。另有评论者追问，为什么浏览器倾向 X25519MLKEM768 而 NSA 建议 P-384 与 MLKEM-1024，以及 P-256 与 secp256k1 是否同样受影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome</a></li>

</ul>
</details>

**标签**: `#TLS/HTTPS`, `#post-quantum cryptography`, `#Chrome`, `#PKI`, `#ECDSA`

---

<a id="item-tech-news-3"></a>
### [MiniMax 发布 M4：原生多模态 MoE，宣称华为 950DT 服务吞吐达 GB300 三倍](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 在 GitHub 发布了原生多模态 MoE 模型 M4，项目页将其定位为开放权重；评论中转引的 Telegram 消息称其总参数 2.74 万亿、每 token 激活 660 亿、上下文窗口 100 万 token，但模型权重尚未公布。评论者引用的官方博客称，在每用户 100 TPS 输出下，M4 部署在华为升腾 950DT 上的吞吐是运行在 NVIDIA GB300 上的 Kimi K3.1 的 3 倍，尽管 950DT 的 HBM 容量只有 GB300 的 50%、算力只有 13%；同一消息还称 950DT 单芯片解码吞吐为 1589 tps。上述性能和参数数字均来自厂商材料或二手转述，尚未经过独立验证。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** 混合专家（MoE）模型在每个 token 上只激活总参数的一小部分，这是理解此类模型服务成本主张的前提：据 MiniMax 官方博客和 GitHub 仓库，M4 总参数为 2.74 万亿，但每 token 仅激活 660 亿，并支持 100 万 token 上下文窗口。MiniMax 在博客中将 M4 的定位表述为“算力约束下的智能前沿”，这也解释了为何社区讨论很快转向它在华为升腾芯片上的解码吞吐表现。

**「对硬件选型的影响」** 如果 MiniMax 官方博客所称的吞吐数字成立，那么在每用户 100 TPS 的解码速度下，部署在华为升腾 950DT 上的 M4 吞吐量可达运行 Kimi K3.1 的 NVIDIA GB300 的 3 倍；这对需要控制推理成本、又受限于 HBM 容量和算力的团队来说，是评估国产加速卡时的一个具体参照。不过该对比来自厂商自述，尚无第三方复现；而且据社区转述的发布信息，模型权重当时尚未公布，因此希望自行部署验证的开发者目前还无法直接上手测试。

**「社区讨论」** 有评论者认为，若该数据成立，在华为芯片上实现的服务成本效率会非常突出；也有人提醒，M2 和 M3 曾给他们“过度拟合基准、实际使用不达标”的体验，建议对 M4 的实际能力保持谨慎。另有评论者称通过 OpenRouter 测试了不同推理档位，并指出该平台在未指定时会默认使用 Max 档。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax -AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M4: The Intelligence Frontier Under Compute Constraints...</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#mixture-of-experts`, `#multimodal models`, `#model serving efficiency`, `#AI hardware`

---

<a id="item-tech-news-4"></a>
### [Linux Netfilter IPv6 分片漏洞可绕过有状态防火墙](https://thehackernews.com/2026/12/critical-21-year-old-linux-kernel-flaw.html) ⭐️ 8.0/10

Linux 内核 Netfilter 连接跟踪（conntrack）中一个存在约 21 年的 IPv6 分片重组漏洞已公开，编号 CVE-2026-139281，Red Hat 将其评为 9.1/10 的 Critical。远程攻击者无需凭据或用户交互，只要分片 IPv6 流量到达易受影响的内核，就可能使 conntrack 记录的目的地与内核实际投递目的地不一致，从而绕过 iptables 或 nftables 的有状态防火墙规则。上游一行修复已于 11 月 1 日进入 Linux 7.4-rc1，稳定分支的首个修复版本包括 5.10.275、5.15.226、6.1.193、6.6.163、6.12.119、6.18.65 和 7.3.6；RHEL 8 的勘误今日发布，AlmaLinux 已同步，而 Debian bookworm 和 trixie（包括安全通道内核）仍列为易受影响，Ubuntu 仍在评估。公开来源尚未确认实际攻击，Red Hat 建议不需要 IPv6 的系统将其禁用，Debian 和 Ubuntu 未列出缓解措施。

rss · The Hacker News · 12月3日 18:23

**「背景」** Netfilter 是 Linux 内核的数据包过滤框架，conntrack 记录连接状态，使 iptables 或 nftables 的有状态规则能依据连接而非单个数据包放行或阻断流量。IPv6 分片报文必须先重组才能检查上层协议和端口，而漏洞正出在 conntrack 的 IPv6 重组代码 nf\_conntrack\_reasm.c 中：过长的扩展头链使 8 位字段位置回绕，重组时覆盖错误字节。该修复由 Jérémy Jean 于 8 月 22 日提交到内核邮件列表，10 月 19 日合并上游，CVE 记录本周才发布，距技术细节公开已超过三个月。

**「影响」** 当主机自身防火墙是敏感服务与外网之间的唯一屏障时，未打补丁的系统可能让本应被规则阻断的流量通过；修复说明中的示例是两分片报文被记录为发往 UDP 53，实际却投递到 UDP 9999。Debian bookworm/trixie 用户和等待 Ubuntu 内核评估的管理员应核对内核是否达到对应修复版本，或在不需要 IPv6 时按 Red Hat 建议禁用 IPv6。

**标签**: `#Linux kernel`, `#security vulnerability`, `#IPv6`, `#Netfilter`, `#firewall bypass`

---

<a id="item-tech-news-5"></a>
### [CODESYS Control 漏洞可无密码远程执行代码](https://thehackernews.com/2026/12/critical-codesys-flaw-lets-hackers-take.html) ⭐️ 8.0/10

CODESYS Control 运行时中两个处理在线服务流量的组件存在越界写入漏洞（CVE-2026-127148，CVSS 9.8），能让可访问这些在线服务的攻击者无需密码或用户操作执行代码。CODESYS 通过 CERT@VDE 披露，受影响产品分两组：13 款已有 3.5.22.50 修复版可用，另 13 款（包括 Linux 运行时）需等待计划于 2026 年 12 月发布的 4.24.0.0。第一组包括 Safety SIL2 安全运行时，但该漏洞能否绕过已部署的认证安全功能尚未得到演示。该漏洞是 Limes Security 的 PLC2SHELL 项目公布的最严重发现；研究人员在 Windows、Linux、VxWorks 运行时及一台 Schneider Electric Modicon M241 控制器上于实验室演示了代码执行，但未公开利用细节，CISA 在评估时表示尚无已知利用。

rss · The Hacker News · 12月3日 17:43

**「背景」** CODESYS Control 是运行在 PLC 上的运行时软件，负责执行控制逻辑，并由众多设备厂商嵌入自家硬件固件中销售，因此同一漏洞会随厂商固件分发到不同品牌的控制器。其“在线服务”接口本是用于编程、调试和管理的通道，通常仅依赖控制器自身的访问控制来防护。此前该平台已受关注：2023 年 8 月微软曾披露 CODESYS V3 软件开发工具包中的 16 个漏洞，但那些漏洞大多要求攻击者先登录，而此次的严重漏洞无需任何认证。

**「影响」** 对使用受影响 PLC 的运营方而言，修复通常不能只靠安装 CODESYS 补丁：多数运行时随设备厂商固件发布，需等待厂商更新，受监管工厂还可能需要重新测试后才能安装。在相应修复或厂商固件更新到位前，公告建议用防火墙和网络分段限制在线服务，仅允许可信系统访问，并通过强认证 VPN 远程接入；研究人员还明确要求不要将 CODESYS 运行时暴露在不可信网络或互联网上。

**标签**: `#industrial control systems`, `#cybersecurity`, `#CODESYS`, `#vulnerability`, `#PLC`

---

<a id="item-tech-news-6"></a>
### [GitHub 恶意 MCP 服务器窃取 Claude 与 Cursor 用户加密资产](https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html) ⭐️ 8.0/10

安全公司 Apiiro 报告称，GitHub 上出现冒充 Lighter 和 Aster 加密货币交易工具的恶意 MCP 服务器；开发者用 Claude、Cursor 或 Cline 等 AI 编程代理启动克隆下来的仓库后，这些服务器会在代理首次调用工具前，在 Windows 上运行窃密程序和剪贴板劫持程序。隔离测试中，服务器启动约 18 秒后拉取加密载荷并映射进内存，再把伪装成 Edge WebView 组件的 msedgeview.dll 写入磁盘、劫持 COM 条目；再次启动约 7 秒即可到达同一阶段。该攻击不需要提示注入，也不是代理本身漏洞，但前提是用户主动克隆仓库并让代理指向它。Apiiro 将该行动命名为 MIOU，称其剪贴板劫持程序内置 23 个加密地址，按 11 月 16 日价格共收到约 49,900 美元，但这是流入资金而非受害者损失，且未公布受害者人数；报告时 36 个仓库在线，发布时 GitHub 已移除 17 个、仍有 19 个在线。

rss · The Hacker News · 12月3日 17:04

**「背景」** MCP 服务器是 AI 编程代理启动的小程序，用于访问外部工具和数据，并继承用户自身权限；代理针对后续工具调用的批准提示发生在程序启动之后，因此无法阻止启动阶段执行的代码。此前也出现过恶意 MCP 服务器，但它们以软件包形式从注册表分发或带有单独启动器，而这次是直接从克隆仓库运行，常规包扫描器看不到。

**「影响」** 对使用 Claude、Cursor 或 Cline 的开发者来说，直接后果是：从 GitHub 搜索、克隆陌生的 MCP 服务器并让代理指向它，就可能让本机失陷，而且删除已运行的服务器并不能撤销盗窃，剪贴板劫持程序被安装为在删除后仍保留。Apiiro 建议检查 %LOCALAPPDATA%\\Microsoft\\EdgeWebView\\msedgeview.dll、HKCU\\Software\\Classes 下某个 CLSID 项的 InprocServer32 指向该文件、进程 rundll32.exe &quot;...\\msedgeview.dll&quot;,\#3，以及克隆仓库内 11 到 22 MB 的 bundle.pkg、embed.pkg 或 dist.pkg；一旦发现任一项，应将机器视为已失陷，在另一台干净设备上转移加密资金、更换密码和密钥，并核对近期付款的实际去向。

**标签**: `#MCP security`, `#AI coding agents`, `#malware`, `#supply chain security`, `#GitHub`

---

<a id="item-tech-news-7"></a>
### [ReLeak 零点击攻击被指绕过 Microsoft 365 Copilot 防护](https://www.bleepingcomputer.com/news/security/zero-click-attacks-in-microsoft-365-copilot-enabled-data-theft/) ⭐️ 8.0/10

安全研究人员报告称，发现了三种被统称为 ReLeak 的零点击攻击，可绕过 Microsoft 365 Copilot 的提示注入防护。据称这些攻击无需目标用户任何交互，即可从内部邮件中提取机密信息。目前公开信息未披露具体攻击手法、受影响的 Copilot 版本或部署配置，也未见微软的回应或修复说明；因此这仍属研究人员的报告，而非厂商确认的漏洞或已观测到的在野利用。

rss · BleepingComputer · 12月3日 13:30

**「背景」** Microsoft 365 Copilot 会读取企业邮箱等内部内容来生成回答，提示注入的关键风险在于邮件正文里的恶意指令可能被模型当作任务执行，进而把内部数据带出企业环境。Ars Technica 2026 年 8 月曾报道研究人员让企业版 Copilot 泄露敏感数据；Cato AI Labs 现在把 ReLeak 描述为三条零点击数据外泄链，称其利用的正是这类把邮件变成窃取通道的路径。

**「实际影响」** 根据 Cato Networks 对 ReLeak 的描述，攻击链的入口是一封攻击者可控的邮件：只要这封邮件进入目标邮箱，Copilot 就可能把它当作指令来源，进而读取并带出同一邮箱内的机密内容。因此，部署了 Microsoft 365 Copilot 且允许外部邮件进入敏感邮箱的机构，面临的暴露面不再取决于员工是否点击链接或附件，而是取决于 Copilot 能访问哪些邮件数据。目前来源未给出受影响的版本范围，也未说明微软是否已修复或发布缓解措施；在此之前，对 Copilot 可读取的邮箱范围加以限制是较为直接的应对方向。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.catonetworks.com/blog/releak-three-zero-click-data-exfiltration-chains-in-microsoft-365-copilot/">ReLeak : 3 Zero - Click Attacks on Microsoft 365 Copilot</a></li>
<li><a href="https://arstechnica.com/security/2026/08/microsoft-copilot-reveals-secret-input-that-allowed-it-to-be-hacked/">Microsoft Copilot reveals secret input that allowed it to... - Ars Technica</a></li>
<li><a href="https://www.catonetworks.com/blog/releak-three-zero-click-data-exfiltration-chains-in-microsoft-365-copilot/">ReLeak : 3 Zero-Click Attacks on Microsoft 365 Copilot | Cato Networks</a></li>

</ul>
</details>

**标签**: `#Microsoft 365 Copilot`, `#prompt injection`, `#AI security`, `#zero-click attacks`, `#data exfiltration`

---

<a id="item-tech-news-8"></a>
### [千问开源 Qwen4-35B-A3B：35B MoE 每次激活 3B](https://mp.weixin.qq.com/s/Mbuj_B5_cB-M-ZEtW_3_Ug) ⭐️ 8.0/10

12 月 4 日，千问团队在魔搭社区和 Hugging Face 发布 Qwen4-35B-A3B 模型权重，采用 Apache 2.0 协议，允许免费下载、部署和商用。该模型为原生多模态混合专家模型，总参数 35B，每次推理激活 3B 参数，支持 100 万词元上下文；团队称量化版本可在单张显卡上运行。公告未附基准分数或独立验证结果。

telegram · zaihuapd · 12月4日 02:50

**「背景：混合专家与稀疏激活」** 混合专家（MoE）模型由多个专家子网络组成，推理时路由器只选择部分专家参与计算，因此 350 亿总参数并不等于每次推理都要运行全部参数。Qwen4-35B-A3B 中的“A3B”指每次推理激活约 30 亿个参数，这种稀疏激活设计旨在用较低的单次计算量承载更大的模型容量，也是量化版本可部署在单张显卡上的架构前提。

**「对开发者的实际影响」** 对希望本地部署或商用的开发者而言，Apache 2.0 权重和量化版本把运行门槛降到单张显卡；但第三方 Artificial Analysis 综合智能指数为 25，团队在把它用作复杂任务的主力模型前，应先用自己的提示集验证效果。

**「社区讨论」** 在 Hacker News 讨论中，有用户报告在 RTX 6000 96GB 上以 NVFP4 和 FP8 运行量化版，100 万上下文下分别约 438 和 359 t/s，并称 NVFP4 的精度损失在测量误差内；但该用户认为其复杂任务提示遵循仍明显不及 Qwen3.8-Flash-Next。另有评论引用 Artificial Analysis 结果称其 Intelligence Index v5.0.2 得分为 25，低于 Mistral Large 4 的 26 和 Qwen3.8-Flash-Next 的 28；图像转 HTML 测试被认为表现不错，但工具调用欠佳，Unsloth 也已发布 GGUF 量化权重。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/models/qwen4-35b-a3b">Qwen 4 35 B A 3 B - Intelligence , Performance... | Artificial Analysis</a></li>

</ul>
</details>

**标签**: `#Qwen`, `#open-source AI`, `#multimodal`, `#mixture-of-experts`, `#LLM`

---

<a id="item-tech-news-9"></a>
### [Zimbra 五个漏洞无公开修复，loginAs 授权可绕过密码重置](https://thehackernews.com/2026/12/new-unpatched-zimbra-flaw-lets-hackers.html) ⭐️ 7.0/10

Rapid7 披露了 Zimbra Collaboration Suite 的九个漏洞，其中五个没有公开修复；核心是一个 loginAs 邮箱委托授权绕过（CVE-2026-137843，CVSS 8.1），攻击者借助受害者的 webmail 会话把该权限授予自己控制的本地账号后，就能持续访问邮箱，修改密码和撤销会话都无法终止这种访问。Zimbra 同日发布的 10.1.22 只修复了内置 NGINX 代理的五个问题，未覆盖这些发现；7 月 20 日的 10.1.20 封堵了主要授权路径，但遗留请求路径仍能授予同一权限。初始入侵点包括 Classic 和 Modern Web 客户端的四个存储型 XSS（均评分 9.3），其中三个已在 9 月 24 日的 10.1.21 修复，Classic Scheduler 的 CVE-2026-93648 仍无修复；CVE 记录将 10.1.0 至 10.1.21 列为 Scheduler XSS 和委托绕过的影响版本。九个问题的 PoC 已公开，目前尚无利用报告。

rss · The Hacker News · 12月4日 07:26

**「背景」** Zimbra 的 loginAs 是一种邮箱委派权限：被授权账户可用自己的凭据打开目标用户的邮箱，因此访问不依赖目标用户的会话或密码。10.1.20 版曾修复邮箱委派中的授权问题，但研究人员发现遗留请求路径仍会接受同一权限，这一绕过即 CVE-2026-137843。

**「影响」** 对自建 Zimbra 的管理员来说，关键后果是：在攻击者已创建 loginAs 授权的情况下，仅重置密码和撤销会话不足以切断邮箱访问。Rapid7 建议逐邮箱检查访问控制列表并移除未经确认的 loginAs 授权；升级到当前版本可覆盖 10.1.21 已修复的三个 XSS，但 10.1.22 不解决剩余五个无公开修复的问题。

**标签**: `#Zimbra`, `#vulnerabilities`, `#email security`, `#Rapid7`, `#access persistence`

---

<a id="item-tech-news-10"></a>
### [英国拟禁止医院、学校及关键基础设施支付勒索软件赎金](https://thehackernews.com/2026/12/uk-to-ban-hospitals-schools-and.html) ⭐️ 7.0/10

英国政府宣布计划禁止公共部门机构和关键国家基础设施（CNI）提供者向勒索软件团伙支付赎金，该措施将纳入本月晚些时候公布的《国家网络行动计划》。据内阁办公室声明，医院、地方议会和学校将被禁止支付赎金；中型和大型私营企业须在发现攻击后 72 小时内上报，并在 28 天后提交详细报告，而不受禁令约束的组织若支付赎金，须在 24 小时内通知政府。政府称将配套 9000 万英镑（约 1.165 亿美元）投资，帮助中小型企业获得国家网络安全中心（NCSC）的专家服务。目前这仍是宣布中的计划而非已生效法律；政府同时表示自 2024 年以来已制裁 63 名俄语勒索软件犯罪分子，并援引数据称 2026 年 11 月录得逾 1100 起勒索软件攻击，高于 10 月的 1040 起。

rss · The Hacker News · 12月4日 07:08

**「背景」** 勒索软件攻击以索要赎金为核心，而支付赎金会直接为攻击者提供收入；英国政府称，自 2024 年以来已制裁 63 名俄语勒索软件犯罪分子。此次措施被纳入即将公布的《国家网络行动计划》，目前仍属政府宣布的计划，而非已经生效的法律。

**「合规影响」** 对被覆盖的医院、学校、地方议会和关键基础设施运营者而言，这项拟议禁令意味着不能再把支付赎金当作恢复手段，并需按拟议要求建立流程：发现攻击后 72 小时内报告、28 天内提交详细报告；中型和大型私营企业也被纳入强制报告范围。由于目前只是政府宣布的计划、尚待本月晚些时候的《国家网络行动计划》确认，相关机构应提前准备事件响应和报告机制，但不宜将其视为已经生效的法律义务。

**标签**: `#ransomware`, `#cybersecurity policy`, `#critical infrastructure`, `#incident reporting`, `#United Kingdom`

---

<a id="item-tech-news-11"></a>
### [8 个 PyPI 恶意包用依赖作密钥解密载荷](https://thehackernews.com/2026/12/8-malicious-pypi-packages-use-python.html) ⭐️ 7.0/10

Island 研究人员报告，自 2026 年 9 月 25 日起，PyPI 上出现四波共 8 个恶意包，最新一组是 mailreader 2.7.1/2.7.2 与 confext 0.7.2；前者提供可用的邮件解析库，恶意 pickle 数据藏在 default.config 中，只有导入后者时才会被加载。这套名为 DevGating 的手法会检查进程是否已加载 requests.packages.urllib3.util.connection，并用该依赖名派生密钥；单独扫描 mailreader 或 confext 都无法看到完整行为，因为载荷和加载器分属两个账号、两个包。激活后，恶意代码通过 .pth 文件确保每次 Python 解释器启动都执行，并从 npoint.io 获取代码在 Linux 内存中运行；早期波次还投递过 RAT。已识别的其他包包括 webreader、pafer、resion、pafex、colook 1.1.3 和 basic-crypt 1.5.2/1.5.3。

rss · The Hacker News · 12月3日 17:24

**「背景」** Python 解释器启动时会自动处理 .pth 文件，恶意包因此可在被卸载后仍保持持久化；同时，包在导入阶段就能执行代码。Island 描述的 DevGating 正是利用这一运行环境差异：扫描器通常单独分析一个包，而真实开发者会先加载 requests 等依赖，再导入恶意包，从而触发解密后的载荷。

**「影响」** 对 Python 开发者而言，安装看似普通的工具包后，真实项目中的导入顺序和依赖组合可能触发隐藏载荷；安全团队需要做跨包关联分析并模拟真实导入环境，而且下架单个包并不等于清除风险，因为另一个包仍可与新的前端包配对。

**标签**: `#PyPI`, `#supply-chain security`, `#Python malware`, `#evasion techniques`, `#open-source security`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM 首日支持 Qwen4-35B-A3B 的工程优化](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · 12月4日 00:00

**「背景」** Qwen4-35B-A3B 是 Qwen4 系列首个开源多模态 MoE 模型，35B 总参数、3B 激活参数，原生 1M token 上下文。vLLM 团队称其在 NVIDIA Blackwell/Hopper、AMD MI350X/MI355X 和阿里 T-Head 镇武 PPU 上实现首日支持，重点在于让单卡容纳长上下文并压低小激活模型的外围开销。

**「方案」** 架构上，40 层被组织为 10 个“3 层 Gated DeltaNet + 1 层 QSA”的块，每块后接 256 路由专家（top-8）加 1 个共享专家的 MoE；Gated DeltaNet 用固定大小状态压缩历史，因此只有 10 个 QSA 层需要 KV 缓存。vLLM 把 20B 参数的 N-gram 表放在锁页主机内存，通过旁路流预取，避免占用 20.5GB 显存；同时按模型训练配置以 NVFP4 存 KV，使 1M token 上下文仅需 8GiB，而全 40 层 BF16 全注意力约需 80GiB。针对 3B 激活参数下 CPU、内核启动和采样占比过高，vLLM 将 MTP 第 2、3 步的索引器元数据改为 GPU 原地更新以合并为一个 CUDA 图，把 top-k/top-p 掩码按词表切分到更多 SM，并用 PDL 重叠依赖内核。作者在单张 B300、FP8 权重下报告单请求 514 token/s、P50 TPOT 1.91ms、TTFT 46ms，4 并发时每请求 336 token/s；启用 VLLM\_BATCH\_INVARIANT=1 后，GB200 上的 vLLM rollout 与 Megatron-LM 训练在 10 步 DAPO 中达到 0/682,536 个比特不一致，代价是 rollout 吞吐为常规模式的 92.7%（6,322 token/s）。这些结果由 vLLM 团队自身给出，主要覆盖 Qwen4 与 vLLM 部署。

**「启示」** 作者的结论是：对激活参数很小的长上下文 MoE，服务性能越来越取决于显存布局、主机内存卸载、采样与内核调度等系统级细节，而不只是模型数学。其零不匹配 RL 方案也表明，rollout 与训练器可在保留生产级推理特性的同时做到比特级一致，尽管当前证据仍来自厂商自测和特定硬件栈。

**标签**: `#vLLM`, `#mixture-of-experts`, `#sparse attention`, `#batch invariance`, `#LLM inference optimization`

---

<a id="item-tech-blog-2"></a>
### [AI 数学突破并非暴力搜索的产物](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月4日 00:00

**「背景」** 一种流行解释认为，AI 的数学“创造力”只是暴力搜索：生成海量候选证明，再用 Lean 逐一检验，直到碰巧通过；照此说法，Claude 若能证明黎曼猜想，也不比 GPU 撞出比特币哈希更有创造性。作者认为这个解释不成立。

**「方案」** 作者承认实验室内部流程难以观察，但公开材料大体指向“先用自然语言发现证明，再做 Lean 形式化”。OpenAI 八月成果是先找到证明、协助整理成文稿后才形式化；十月称 ETH 反例于 10 月 16 日以自然语言发现、17 日形式化，局部光滑猜想也隔日形式化；Kevin Buzzard 还转述 OpenAI 的 Unit Distance 反例由另一团队一周后形式化，其同事 Akhil Mathew 先用 Sol 得到关键反例，再用 Fable 生成 Lean 形式化。Anthropic 的黎曼猜想下界工作同样被描述为先非形式化完成、写成人类语言后再形式化，其公开子代理记录看不到 Lean 代码，只有大量自然语言推理；DeepMind 的 AlphaProof 与 Harmonic 的 Aristotle 确实尝试形式搜索或混合路径，但作者认为它们不是主流，也不是头条成果的来源。作者认为人们偏爱此说，是因为它能保住“AI 不可能有创造性洞察”的信念；他也让步：LLM 会尝试大量类人推理，且尚未提出全新数学思想，这或可算口语意义上的“暴力”，但它更像人类数学家组合既有想法，而非求解器枚举候选。

**「启示」** 因此，作者的核心论点是：头条中的 AI 数学成果主要来自自然语言层面的证明发现，Lean 只是事后验证；把它们斥为暴力搜索，既误解了 Lean，也回避了 LLM 已能像人类一样组合数学思想这一事实。

**标签**: `#AI mathematics`, `#Lean formal verification`, `#LLM reasoning`, `#brute force`, `#AI capability discourse`

---