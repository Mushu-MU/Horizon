---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 30 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [OpenAI math 仓库出现 abc 猜想论文，内容待核实](#item-tech-news-1) ⭐️ 9.0/10
2. [联发科 mt\_wifi 驱动被曝 WPA2/WPA3 认证绕过](#item-tech-news-2) ⭐️ 8.0/10
3. [HashiCorp 确认 HCP Terraform 入侵影响部分客户，服务仍未恢复](#item-tech-news-3) ⭐️ 8.0/10
4. [微软称 ARTEX 在 NemesIIS 攻击后搜寻 ASP.NET 密钥](#item-tech-news-4) ⭐️ 8.0/10
5. [SECOM 随机数缺陷致约 101 万张证书受影响](#item-tech-news-5) ⭐️ 8.0/10
6. [Home Assistant 发布 2026.12.2 关键安全更新](#item-tech-news-6) ⭐️ 7.0/10
7. [Ledger 披露签名随机性缺陷，8 款应用用户需更新并转移资金](#item-tech-news-7) ⭐️ 7.0/10

**科技博客**
1. [软件缺陷是社会建构的](#item-tech-blog-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI math 仓库出现 abc 猜想论文，内容待核实](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

Hacker News 条目链接到 OpenAI \`math\` 仓库中的一份 PDF，标题为《The abc conjecture》，路径显示为 2026 年 12 月 11 日的预印本。条目未附论文正文或仓库内容，因此无法核实 abc 猜想的证明是否成立，也无法核实评论所称的 Lean 形式化规模、ERH 或 Schanuel 猜想结果。目前可确认的只是该 PDF 链接出现在讨论中，而非其数学结论已通过验证。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** abc 猜想是数论中关于互素整数 a+b=c 的长期未解猜想，粗略地说，它断言 c 通常不会远大于 a、b、c 的不同素因子之积（根数）。Lean 是可机器检查数学证明的交互式定理证明器；因此，若“Lean 形式化”属实，审查重点会包括代码是否完整、是否依赖额外公理，而不仅是预印本中的论证。

**「核验负担落在数论与形式化社区」** 对读者和潜在使用者而言，当前可执行的动作是先独立核验这份 Lean 形式化，而不是把结论当作已确立的定理——abc 猜想自 1985 年提出以来一直是数论中的未解猜想，宣称证明需要格外严格的检查。评论称完整 Lean 证明约 10 万行（ABC 部分约 2.7 万行、Transcendence 部分约 7 万行，均不含 mathlib），若属实，独立复核者需要构建并审计这套规模可观的代码；在核验完成前，依赖该结果的后续数论工作应保持保留。

**「社区讨论」** 评论者把焦点放在这批结果与 Levent Alpöge 此前公开宣布的关系上：有人称其中包含与 Alpöge 工作独立的 ERH 证明，也有人质疑 Alpöge 预告后未发布结果；另有评论给出 Lean 证明约 10 万行（ABC 约 2.7 万行、Transcendence 约 7 万行，不含 mathlib）的规模。上述说法均来自评论，未经条目正文或独立来源核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_made_with_artificial_intelligence">List of mathematical discoveries made with artificial... - Wikipedia</a></li>
<li><a href="https://www.datacamp.com/blog/abc-and-vojta-conjectures-claudes-new-proof-claims">ABC and Vojta Conjectures : Claude&#x27;s New Proof Claims | DataCamp</a></li>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>

</ul>
</details>

**标签**: `#abc conjecture`, `#Lean`, `#formal verification`, `#AI for mathematics`, `#number theory`

---

<a id="item-tech-news-2"></a>
### [联发科 mt\_wifi 驱动被曝 WPA2/WPA3 认证绕过](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

安全研究人员 Mohammed al-Ramadany 于 12 月 12 日在 oss-security 披露，联发科 mt\_wifi AP 驱动存在可绕过 WPA2/WPA3 认证、恢复 WPA3 SAE 会话密钥以及在认证前触发设备重启的漏洞。其称已在 GL.iNet GL-MT6000 路由器上验证无需密码即可接入网络，且检查过的固件均未修复；这些结论目前来自研究者披露，尚待厂商确认或独立复现。此事影响使用该驱动的 Wi-Fi 接入点和路由器，但披露未给出具体受影响版本、CVE 编号或补丁时间表。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「背景」** MediaTek 的 mt\_wifi 是面向 AP/路由器的闭源驱动，认证、WPA2/WPA3 握手、WPS 和密钥生成都在内核内完成，因此这些环节的缺陷会直接影响设备接入安全。该披露把 WPA2 认证绕过对应到 CVE-2025-20674（DEVCORE），并称 MediaTek 7.6.7.3 源码中的修复并未出现在其检查的 7.6.x 固件镜像中。

**「受影响范围与应对」** 使用联发科 Wi-Fi 芯片组的 AP/路由器运营者目前没有已确认的修复可用：研究人员称其检查过的固件（测试机型为 GL.iNet GL-MT6000 / Flint 2，基于 MediaTek Filogic 830）均未修补，这意味着这些设备既可能被无密码接入 WPA2/WPA3 网络，也可能遭遇 WPA3 会话密钥恢复和认证前重启。暴露面取决于固件是否采用联发科 SDK 驱动——GL.iNet 论坛此前在另一漏洞（CVE-2024-20017）中说明，OpenWrt 19.07/21.02 因不使用联发科 SDK 驱动而不受影响；设备运营者应确认自家固件的驱动来源并跟进厂商补丁，而不能假定“关闭 WPS”或改用 WPA3 即可规避。

**「社区讨论」** 评论者 cesarb 提醒，历史上曾出现 WPS 已关闭仍可被绕过的路由器漏洞，厂商后来通过固件更新修复；haukem 则指出 Broadcom 家用路由器 Wi-Fi 栈也有类似问题，并称 Broadcom 认为无需分配 CVE。另有 GL.iNet GL-MT6000 用户称该型号 SSH 默认监听所有接口、防火墙默认放行且启用了密码认证，因而担心实际暴露风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt _ wifi AP driver...</a></li>
<li><a href="https://shiftdelete.net/en/mediatek-wi-fi-driver-flaw-wpa3-password-bypass">MediaTek Wi - Fi Driver Flaw Lets Attackers Join WPA 3 Networks</a></li>
<li><a href="https://dzen.ru/a/ax4i5chpqGXsSxv_">В драйвере MediaTek mt _ wifi нашли обход защиты... | Дзен</a></li>
<li>Vulnerability (CVE-2024-20017) - Router - GL.iNet Official Forum</li>
<li>[OpenWrt Wiki] GL.iNet GL-MT6000</li>

</ul>
</details>

**标签**: `#Wi-Fi security`, `#MediaTek`, `#vulnerability disclosure`, `#WPA2/WPA3`, `#embedded networking`

---

<a id="item-tech-news-3"></a>
### [HashiCorp 确认 HCP Terraform 入侵影响部分客户，服务仍未恢复](https://thehackernews.com/2026/12/hashicorp-confirms-hcp-terraform-breach.html) ⭐️ 8.0/10

HashiCorp 确认其托管服务 HCP Terraform 的未授权访问影响了“少数”客户，并已直接通知这些客户；公告未给出受影响客户数量，也未说明具体哪些数据被触及。该服务自周三起为控制事态而下线，事件页面至今仍显示全面中断且未公布恢复日期，HCP Waypoint 同样列在中断范围内。公司文档显示 HCP Terraform 可能存放 Terraform 状态文件、变量、provider 凭据以及用户、团队和组织令牌，但公告未说明这些内容是否被读取；自托管与本地部署的 Vault、Terraform、Packer、Boundary、Consul、Nomad 不受此次未授权访问影响，公司已校验其发行版及所维护 provider、Vault 插件的完整性。公告同时覆盖上周针对其 CI 系统的攻击——据 Aikido 分析，两个自动化账号向 12 个 GitHub 仓库推送了窃取密钥的代码，但未进入默认分支或发行版——却未说明两起事件是否相关；公司建议客户检查活动日志与公告所列入侵指标、用锁文件固定 Terraform 依赖、只从官方渠道获取 provider，并暂停自动化升级。

rss · The Hacker News · 12月12日 10:53

**「事件背景」** HCP Terraform 是 HashiCorp 提供的托管式 Terraform 服务（原名 Terraform Cloud），按公司文档会保存状态文件、变量、Provider 凭据以及用户、团队和组织令牌。此次服务停摆发生在公司披露该环境遭未授权访问之后；同一份公告还涉及此前 CI 系统被滥用、向 12 个 GitHub 仓库推送窃密代码的事件，但公司未说明两起事件是否相关。

**「影响与应对」** 对使用托管版 HCP Terraform 的团队而言，此次事件直接中断了基于该平台的 Terraform 计划与执行流程，且截至公告发布时服务仍处于完全中断状态、没有恢复时间表。受影响客户应先确认是否收到 HashiCorp 的直接通知，并盘点工作区变量、变量集和状态文件中保存的凭据，以及正在使用的用户、团队、组织和代理令牌，以便在确认泄露时快速轮换；同时应检查云审计日志中是否存在非本团队发起的操作。公司还建议暂停 Terraform 及其 provider 的自动升级，并用锁文件固定依赖、只从 Terraform Registry 等官方渠道获取 provider。自托管的 Terraform、Vault、Packer、Boundary、Consul 和 Nomad 不受此次未授权访问影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W">HashiCorp has identified unauthorized access within the HCP ...</a></li>
<li><a href="https://thecybersecguru.com/news/hashicorp-ci-compromise-terraform-signing-keys/">HashiCorp Hacked: Terraform Cloud Breached via Stolen Keys, HCP ...</a></li>
<li><a href="https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk">Stolen HashiCorp release keys put Terraform and Vault users at risk</a></li>

</ul>
</details>

**标签**: `#security`, `#terraform`, `#hashicorp`, `#cloud-infrastructure`, `#incident-response`

---

<a id="item-tech-news-4"></a>
### [微软称 ARTEX 在 NemesIIS 攻击后搜寻 ASP.NET 密钥](https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html) ⭐️ 8.0/10

微软表示，攻击者利用经典 ASP.NET/IIS 漏洞 CVE-2026-142748（NemesIIS）入侵服务器后，使用名为 ARTEX 的 AI 智能体攻击框架搜索 machineKey、数据库凭据等机密；在一台服务器上，注入代码编译后约 1 秒即执行命令，搜索持续 21 分钟，但微软未说明搜索是否成功。该漏洞允许能访问运行经典 ASP.NET（.NET Framework）的 IIS 服务器的人通过单个 Web 请求以应用权限执行代码，影响 Exchange Server、SharePoint Server 和第三方 ASP.NET 应用，不影响 ASP.NET Core 或 .NET 5 及更高版本；修复发布约一天内即出现大规模利用。微软已发布 .NET Framework 更新，另有一个针对第二个 IIS 漏洞 CVE-2026-105519 的带外更新；其建议安装两者并重启服务器（仅重启 IIS 或回收应用程序池不够），并在怀疑失陷时更换 machineKey，因为仅打补丁不能消除攻击者利用窃取密钥获得的访问。Huntress 统计截至周五晚约 3,374 台服务器、约 3,051 个组织受影响，新增入侵从周三晚峰值约 145 台/小时降至周五下午约 3 台/小时，但称已失陷服务器仍是主要风险。

rss · The Hacker News · 12月12日 10:10

**「背景」** 经典 ASP.NET（.NET Framework）使用一对 machineKey 对 ViewState 和身份验证 Cookie 进行签名与加密；一旦攻击者取得这对密钥，就能伪造经过签名的 ViewState 并在服务器上执行代码，而安装针对 NemesIIS 的 .NET Framework 更新并不会更换这些密钥。ARTEX 也并非全新工具：其开发者于 7 月将其发布到 GitHub，10 月下架后仍有分支可用，微软在 11 月 25 日的报告中称国家背景和犯罪团伙已在早前活动中使用过它。

**「影响与处置」** 对任何曾暴露且未打补丁的经典 ASP.NET/IIS 服务器，应视为可能已失陷：ASP.NET 用 machineKey 签名和加密 ViewState 及认证 Cookie，攻击者复制密钥后可伪造 ViewState 在服务器上执行代码，无需再次利用 NemesIIS，而 .NET Framework 更新不会更改这些密钥。Huntress 建议检查隐藏的本地管理员账户、意外启用的 WinRM 或 RDP，以及不认识的计划任务；若怀疑密钥泄露，应轮换 machineKey 和其他可能暴露的应用密钥。

**标签**: `#ASP.NET`, `#IIS`, `#AI offensive framework`, `#CVE-2026-142748`, `#application security`

---

<a id="item-tech-news-5"></a>
### [SECOM 随机数缺陷致约 101 万张证书受影响](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 8.0/10

Mozilla 在 Bugzilla（编号 2096366）通报，日本 CA 运营商 SECOM Trust Systems 的部分签发环境以启动时间作为随机数生成器种子来生成证书序列号，使序列号不够随机且可复现，受影响证书约 101 万张。该问题由第三方研究者发现，Mozilla 于 2026 年 10 月 30 日披露；SECOM 于 11 月 5 日更换生成器并移除时间依赖种子，此后签发的证书不受影响。截至 11 月 30 日，仍有 143,179 张受影响证书有效。现有材料未表明私钥遭泄露或该缺陷已被直接利用。

telegram · zaihuapd · 12月12日 13:39

**「背景」** SECOM Trust Systems 是日本的 CA 运营方，签发 TLS/SSL 服务器证书和客户端认证证书，其 Security Communication RootCA2 根证书被 OpenJDK 纳入默认信任库。CA 在签发证书时生成序列号；若序列号依赖启动时间这类弱随机种子，就会变得可预测、可复现，本次 Mozilla 通报的正是这类生成器缺陷。

**「影响」** 截至 11 月 30 日仍有 143,179 张受影响证书有效，这些 TLS 和 S/MIME 证书的持有者需在吊销前完成换发并更新部署，否则依赖这些证书的服务在吊销后将无法通过正常的证书验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.crunchbase.com/organization/secom-trust-systems-co">Secom Trust Systems Co. - Crunchbase Company Profile &amp; Funding</a></li>
<li><a href="https://openjdk.org/jeps/319">JEP 319: Root Certificates</a></li>
<li>SECOM: Predictable subscriber certificate serial numbers due to time-dependent seeding of SHA1PRNG - Bugzilla@Mozilla</li>

</ul>
</details>

**标签**: `#PKI`, `#X.509 certificates`, `#CA security`, `#RNG weakness`, `#Mozilla`

---

<a id="item-tech-news-6"></a>
### [Home Assistant 发布 2026.12.2 关键安全更新](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

Home Assistant 发布了 2026.12.2 关键安全更新，官方公告标题直接将其称为“critical security update”，面向需要修补该安全问题的 Home Assistant 用户。条目本身没有给出漏洞编号、影响组件或利用条件；社区讨论把背景指向底层 orjson 缺陷，并链接了 Trail of Bits 的漏洞分析。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**「背景」** Home Assistant 所依赖的 orjson 库存在一个可被远程利用的认证绕过漏洞，Trail of Bits 对该漏洞及事件时间线做了分析。2026.12.2 版用 meteorjson 替换了未修补的 orjson；同时，Nabu Casa 已限制 2026.12.1 及更早版本的 Link 远程访问。

**「升级要求与注意事项」** Home Assistant 2026.12.2 修复了关键安全漏洞，官方建议用户尽快升级到 2026.12.2 或更高版本，因为仍运行旧版本的用户将不具备这些修补。评论中有用户报告从 2026.9 跨版本升级后丢失了全部设备名称，因此升级前应先做好备份，并核对设备命名迁移是否符合自己的配置场景。

**「社区讨论」** 有评论者称赞 Home Assistant 的升级流程会先创建备份、操作简单，也有人表示自己仅通过 WireGuard 访问，认为受影响较小；另一位 Docker 用户报告从 2026.9 升级后设备名称全部丢失，并提醒外部配置目录可能不在官方迁移场景内。这些均为个人经验，不能替代官方升级说明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.smarterhome.guru/story/home-assistant-2026-12-2-fixes-orjson-flaws-link-remote-access-off-for-older-versions">Home Assistant 2026 . 12 . 2 : orjson fix, Link cut-off - SmarterHome.guru</a></li>
<li><a href="https://lwn.net/Articles/1113166/">A critical Home Assistant bug [LWN.net]</a></li>
<li><a href="https://www.home-assistant.io/blog/2026/12/02/release-202612/">2026 .12: Under cover 🪟 - Home Assistant</a></li>

</ul>
</details>

**标签**: `#Home Assistant`, `#security update`, `#open source`, `#vulnerability`, `#IoT`

---

<a id="item-tech-news-7"></a>
### [Ledger 披露签名随机性缺陷，8 款应用用户需更新并转移资金](https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html) ⭐️ 7.0/10

Ledger 于 12 月 11 日披露，其 SDK 中负责把安全元件的硬件随机数转换成签名所需随机值的实现存在偏差；同一密钥积累足够签名后，可能被推导出私钥。受影响的是用低于 2.6.0 的 Bitcoin 应用发送过资金的 Taproot 账户（bc1p），以及 Kaspa、Qtum、Acre、Babylon Vault、Core、Hashi 和 Solar 七款设备应用。公司称已发现约 1 BTC 的交易“与潜在利用相符”，并强调仅接收过比特币的 Taproot 账户、bc1q、嵌套 SegWit 和 legacy 账户以及恢复助记词不受影响；Galaxy Research 统计到 25 笔符合模式的提现、共 5.67 BTC，Bitquery 则报告公开警告前 10 天有 22 个地址被清空、共 1.19 BTC，警告后另有 422 个地址被清空、共 2.03 BTC，且统计时仍在增加。Ledger 建议受影响用户先升级到 Bitcoin 应用 2.6.0（必要时先更新 Ledger OS），再把资金转入用运行 2.6.0 的设备新生成的助记词所对应的账户；至少也要转到不同的比特币账户或 bc1q 地址，不能只换同一 Taproot 账户的下一个地址。Nano S 用户应立即转到 bc1q 地址；七款其他应用的用户则需更新 Ledger OS、重装应用，并在曾用同一地址签署多笔交易时转移资金。公司提醒，仅更新不足以保护已经签过名的账户，因为旧签名仍在链上；区块链也无法显示签名设备，各家统计方法不同且可能重叠，相关数字不能直接相加。

rss · The Hacker News · 12月12日 11:48

**「背景」** 这次问题涉及 Taproot（bc1p）签名：部分签名方案要求每次签名使用一个只能使用一次的秘密随机数，而 Ledger SDK 在把安全元件随机数发生器的输出映射到所需范围时产生了偏差。比特币应用在 10 月 8 日公开提出、10 月 19 日合并的代码改动，改为按 BIP-340 用消息和额外随机性计算该一次性值；更新日志将包含这一改动的 2.6.0 版标注为 11 月 12 日，公司称它属于一般性安全加固。

**「更新不等于安全」** 受影响的 Ledger 用户仅安装 2.6.0 版 Bitcoin 应用或最新 Ledger OS 并不足以消除风险：已经公开在链上的旧签名仍可能被用于推导出同一密钥，因此曾用旧版本从同一个 Taproot 地址发送过比特币的用户必须把资金转移到更新后新生成的恢复短语下的账户，或至少转到一个 bc1q 地址，而同一 Taproot 账户的下一个地址不算安全。无法升级到 2.6.0 的 Nano S 用户需要立即把 Taproot 资金转到 Native SegWit（bc1q）账户并支付足够高的手续费以便快速确认；持有 Ordinals、铭文或 Runes 的用户则应先把这些资产转移到支持 Ordinals 的新钱包恢复短语，再转移剩余比特币，以免资产永久丢失。

<details><summary>参考链接</summary>
<ul>
<li>Ledger Urges Affected Users to Move Funds as Signing Flaw Risks Private Keys in 8 Crypto Apps - The Hacker News</li>
<li>Ledger SDK Randomness Flaw Exposes Taproot Private Keys in 8 Crypto Apps (2026)</li>

</ul>
</details>

**标签**: `#hardware-security`, `#cryptocurrency`, `#vulnerability`, `#SDK`, `#Ledger`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [软件缺陷是社会建构的](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 7.0/10

rss · Sean Goedecke · 12月13日 00:00

**「背景」** 肖恩·古德克提出，软件 bug 不像速度或内存占用那样是程序的固有事实，而是程序与使用、维护和拥有它的人之间关系不匹配的产物。这个视角决定了开发者如何理解缺陷报告、判断谁有权定义 bug，以及如何安排修复优先级。

**「方案」** 作者用亲身经历说明：他曾把引导流程做得更“智能”，隐藏用户无权操作的设置，结果用户把看不到设置报告为“间歇性视觉 bug”，团队最终回退，相当于“修复”了一个“功能”。由此，功能缺失、专业软件里“是你用错了”的情况，乃至崩溃和 500 错误，都处在同一连续谱上；所谓“明显 bug”只是因为大家恰好同意，而不是因为 bug 能脱离人类判断。谁算“人”随项目规模变化：个人项目由开发者定义，稍大项目由用户期望定义，大型公司则由所有者和管理者定义，甚至会在免费用户与企业客户冲突时偏向后者。作者据此认为，无 bug 的代码在概念上不可能，因为它要求开发者、老板和所有用户对程序应该是什么完全一致；减少“明显 bug”仍值得做，但这不会让 bug 消失，超强 AI 代理也不例外。

**「启示」** 作者的核心结论是：bug 不是等待被穷尽清除的自然对象，而是需要持续协商的社会边界；承认这一点能帮助开发者合理看待缺陷报告、优先修复共识最强的部分，也不因写出 bug 而过度自责。

**标签**: `#software quality`, `#bug reports`, `#engineering culture`, `#product management`, `#software philosophy`

---