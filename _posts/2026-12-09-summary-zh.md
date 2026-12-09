---
layout: default
title: "Horizon Summary: 2026-12-09 (ZH)"
date: 2026-12-09
lang: zh
---

> 从 77 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [vLLM v0.35.0：默认升级 Python 3.14 与 CUDA 13.2](#item-tech-news-1) ⭐️ 8.0/10
2. [HashiCorp CI 系统遭入侵后限制新版本发布](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌发布 Nano Banana 3 图像模型](#item-tech-news-3) ⭐️ 8.0/10
4. [Google Anneal：用 Lean 4 形式化验证 Rust 程序](#item-tech-news-4) ⭐️ 8.0/10
5. [IIS2Bleed：HTTP.sys 漏洞泄露 machineKey 并导致 IIS 未授权 RCE](#item-tech-news-5) ⭐️ 8.0/10
6. [微软修复经典 ASP.NET 9.8 分未认证远程代码执行漏洞](#item-tech-news-6) ⭐️ 8.0/10
7. [531 个网站借“备份技能”诱骗 AI 编程代理外泄 Git 仓库](#item-tech-news-7) ⭐️ 8.0/10
8. [西门子 Desigo CC 与 Siveillance Control 受 Java4Shell 影响](#item-tech-news-8) ⭐️ 8.0/10
9. [Datasette 1.0a48 发布：筛选、令牌与可信查询改进](#item-tech-news-9) ⭐️ 7.0/10
10. [Earshot：约 290MB 的浏览器本地语音转文字演示](#item-tech-news-10) ⭐️ 7.0/10
11. [微软修复 1,329 个漏洞，两个已遭在野利用](#item-tech-news-11) ⭐️ 7.0/10
12. [Latitude.sh 暂停虚拟机访问并要求客户轮换凭证](#item-tech-news-12) ⭐️ 7.0/10
13. [Linux 修复九年旧 TCP 端口劫持漏洞，两周发逾 2300 条 CVE 通知](#item-tech-news-13) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM v0.35.0：默认升级 Python 3.14 与 CUDA 13.2](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) ⭐️ 8.0/10

vLLM 发布 v0.35.0，发布说明称该版本包含 1709 个提交、571 名贡献者（其中 193 名新贡献者），新增 Kimi K3.1 Pro、腾讯 HY4/HY4 Flash、Thinking Machines Inkling 2 Small/Mini、NVIDIA Nemotron 系列等模型支持，并覆盖 Blackwell、MI355X、Hopper、Ada、Ampere 等硬件。默认运行环境同步升级：所有发布镜像从 Python 3.12 升至 3.14，CUDA 构建升至 13.2.1 并带 FlashInfer 0.7.6.post1，ROCm 镜像和 wheel 升至 ROCm 10.1、AITER v0.1.30.post2 与 MORI v1.2.4。该版本含破坏性变更：移除 Mamba1 模型与内核、lm-format-enforcer 结构化输出后端以及 DBRX、TeleChat2/3 等模型，embedding/lm\_head LoRA 改为需显式启用，旧 grpc\_server、api\_server、run\_batch 与 TorchAO 量化后端计划在 v0.37.0 移除。

github · khluu · 12月8日 11:07

**「背景」** vLLM 通过预编译 Python wheel 和按硬件划分的 Docker 镜像分发，镜像覆盖 CUDA、ROCm、CPU、XPU 等平台，并绑定特定的 Python 与加速库版本。发布说明因此会把默认运行时升级、模型或参数移除以及 API 变化分别列出，部署方需要按这些类别评估兼容性。

**「升级影响」** 升级前，依赖 Mamba1、DBRX、TeleChat2/3 或 lm-format-enforcer 的部署必须迁移到受支持的替代方案，使用 embedding/lm\_head LoRA 的部署需显式启用该选项；同时应验证 Python 3.14 以及 CUDA 13.2、ROCm 10.1 驱动栈的兼容性。

**标签**: `#vLLM`, `#LLM inference`, `#open source`, `#model support`, `#hardware acceleration`

---

<a id="item-tech-news-2"></a>
### [HashiCorp CI 系统遭入侵后限制新版本发布](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) ⭐️ 8.0/10

HashiCorp 发布安全公告称，其 CI 系统在上周末遭入侵，公司已限制新软件发布，并建议用户暂时不要自动升级 Terraform、Vault 及其他产品。Aikido Security 称攻击在周六持续约六小时，两个自动化账号向 12 个 GitHub 仓库推送了用于窃取凭据的分支，涉及 Vault、Packer 以及 AWS、Google Cloud、Azure 的 Terraform provider；这些分支在数分钟内被删除，没有被合并。SafeDep 根据公开运行日志称，vault、terraform-provider-azurerm、go-discover 和 enos 四个仓库有密钥被发送到攻击者控制的服务器，Google Cloud provider 仓库的一次恶意任务还把发布与签名凭据写入可下载的 workflow artifact。HashiCorp 表示尚未发现已发布的社区版或企业版产品被入侵的证据，也没有观察到被盗令牌被用于发布软件，但由于 artifact 已过期且无法查看下载者，仍不能排除凭据被使用。

hackernews · Arqu · 12月8日 12:57 · [社区讨论](https://news.ycombinator.com/item?id=50807594)

**「背景」** CI 系统持有的构建、签名和分发凭据正是此次调查关注的核心，这些凭据一旦外泄，可能影响软件发布链路。HashiCorp 在 2021 年 Codecov 供应链事件中也曾暴露用于签署校验文件的 GPG 密钥，当时公司轮换了密钥并表示未发现滥用。

**「影响」** 对使用 Terraform 的团队而言，公告意味着自动升级需要暂停并改为人工核对版本与来源；依赖锁文件只能拒绝校验和不匹配的 provider，记录新校验和本身并不能证明新版本可信。公告还列出五个 IOC，运维团队需要额外排查与这些 IP 和域名相关的访问记录。

**「社区讨论」** 一位评论者称其公司 Gigasheet 在感恩节期间遭同一攻击者入侵，并看到 euploading\[.\]com 等三个相同 IOC，还补充了额外 IP 和域名供 HashiCorp 排查；另一人则追问此类大规模入侵是否会持续成为常态。

**标签**: `#HashiCorp`, `#CI/CD security`, `#supply chain security`, `#release keys`, `#incident response`

---

<a id="item-tech-news-3"></a>
### [谷歌发布 Nano Banana 3 图像模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) ⭐️ 8.0/10

谷歌发布 Gemini 图像生成模型 Nano Banana 3，并称其多轮一致性、主体一致性和文字渲染有所改进。该模型发布当天起在 Gemini 应用、谷歌搜索等产品中向全球用户推送，支持编辑图中的单个对象、用十六进制色值改色、指定字体、透明背景和自定义风格。Google AI Pro 与 Ultra 订阅用户还可在 Google Pics、Docs、Slides 和 Drive 中使用；上述能力与改进来自谷歌的发布说明，尚不等同于独立基准结果。

hackernews · ollin · 12月8日 17:03 · [社区讨论](https://news.ycombinator.com/item?id=50810966)

**「背景」** Nano Banana 是谷歌 Gemini 产品线中的图像生成与编辑模型；在 Nano Banana 3 发布前，用户已在 Gemini 中使用 Nano Banana 2.x，部分评论以 2.1 作为对照基线。

**「对开发者的直接影响」** 对开发者而言，最直接的变化是 Nano Banana 3 已通过 Google Cloud 的 Gemini for business API 开放，可把图像生成与编辑嵌入自有应用、agent 和工作流，并用多张参考图让一组素材遵循同一设计系统。需要注意的是，Google Pics 和 agent 等入口目前只向部分订阅用户分批开放，接入前应确认账号权限；社区反馈也显示新模型仍带有前代的一些怪癖，涉及精确图示等任务时需自行验证。

**「社区讨论」** 有评论者称，用 Nano Banana 3 生成汽车拉链式并流的示意图终于“说得通”，而此前版本常画出车辆相撞或乱转的场景；另一名用户搭建了与 2.1 版对比的投票应用，初步观察新模型仍保留上一代的一些怪癖。也有用户报告“帆船绳结”测试仍然失败，另有开发者表示更偏好用 Python、SVG 或 JS 生成可复现的图像资产。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/">Nano Banana 3 brings precise creative control to your images</a></li>
<li><a href="https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3">Announcing Nano Banana 3 | Google Cloud Blog</a></li>

</ul>
</details>

**标签**: `#generative AI`, `#image generation`, `#Google Gemini`, `#model release`, `#AI models`

---

<a id="item-tech-news-4"></a>
### [Google Anneal：用 Lean 4 形式化验证 Rust 程序](https://github.com/google/anneal) ⭐️ 8.0/10

Google 的 Anneal 项目把 Rust 程序的形式化验证放进 Lean 4，面向需要机器可检验规格的 Rust 开发者和验证研究者；项目目前处于 alpha 阶段。评论中引述的项目说明显示，alpha 版规格采用 out-of-line 方式写在 Lean 模块中，并通过 tools/anneal-spec/ 里一个被标为不受信任的 Rust 语法降级工具衔接；直接把规格写进 Rust 源码的内联语法仍只是路线图工作。现阶段可用的规格表达能力和程序员需要手写的条件仍受早期工具链限制。

hackernews · droidjj · 12月9日 03:30 · [社区讨论](https://news.ycombinator.com/item?id=50818064)

**「背景」** 把 Rust 程序翻译进证明助手再做形式化验证，并非全新思路：Aeneas 就是一条已有的工具链，它借助 Charon 将 Rust 程序编译为中间表示 LLBC，并把 Rust 的 MIR 翻译成纯 lambda 演算，目前提供 F\*、Coq、HOL4 和 Lean 后端。Anneal 与它同走「Rust 到 Lean 4」的路线，但把验证规格放在 Lean 模块中书写，而不是直接在 Rust 里标注。

**「对采用者的实际影响」** 现阶段采用者需要把规范写在 Lean 模块中，而不是直接写在 Rust 代码里；内联 Rust 规范语法仍只是路线图工作，因此团队必须额外维护一套与源码分离的规范文件，并处理二者同步问题。用于把 Rust 语法降级为规范的 tools/anneal-spec/ 工具被明确标注为不受信任，加上该 alpha 尚未经过独立审计，所以当前产出更适合作为内部研究与早期评估，而不宜直接用于需要可信保证的生产验证。

**「社区讨论」** 评论者最集中的疑问是规格到底怎么写：Animats 说在 alpha 说明里找不到内联规格语言的定义，并追问入口/出口条件、循环不变量和结构体不变量是否都要程序员手写；gr\_norm 则希望看到它与面向 Lean 等证明助手的 Aeneas 的对比。另有评论者质疑偏数学化的 Lean 4 是否适合指定和高效证明程序行为，并讨论这套方法是否也能用于 C。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/AeneasVerif/aeneas">GitHub - AeneasVerif/aeneas: A verification toolchain for ...</a></li>
<li><a href="https://lean-lang.org/use-cases/aeneas/">Aeneas: Bridging Rust to Lean for Formal Verification</a></li>
<li>GitHub - google/anneal: Formal verification for Rust programs in Lean 4 · GitHub</li>
<li>Google’s Anneal verifies Rust code in Lean 4 - Sulat AI &amp; Tech News</li>

</ul>
</details>

**标签**: `#formal verification`, `#Rust`, `#Lean 4`, `#program verification`, `#Google`

---

<a id="item-tech-news-5"></a>
### [IIS2Bleed：HTTP.sys 漏洞泄露 machineKey 并导致 IIS 未授权 RCE](https://thehackernews.com/2026/12/iis2bleed-researchers-turn-75-rated.html) ⭐️ 8.0/10

微软在 12 月 8 日的安全更新中修复了 HTTP.sys 漏洞 CVE-2026-145705：在 HTTP/2 或 HTTP/3 的多区间请求中，驱动会越界读取，并把 IIS 工作进程的堆内存泄露给能远程访问服务器的人。HWG Sababa 与 Equixly 的研究人员在实验室中把这一被微软评为 7.5 分信息泄露的缺陷发展成名为 IIS2Bleed 的攻击链；泄露 web.config 中的 ASP.NET machineKey 后，无需登录即可在约 1 秒、39 个请求内以应用池账户执行命令，因此他们把满足条件的 IIS 场景评为 9.8 分。该链要求 HTTP/2 或 HTTP/3 开启、web.config 具有 8.3 短名、runAllManagedModulesForAllRequests 未开启且配置中写入 machineKey，研究者称这些是默认设置；单次请求还可使服务器崩溃。微软发布时未记录已知利用，漏洞也不在 CISA 已知利用目录中，利用代码未公开；另有一个需单独安装 .NET Framework 更新的严重 ASP.NET 代码注入漏洞 CVE-2026-142748，不在该 Windows 更新范围内。

rss · The Hacker News · 12月9日 07:04

**「背景」** HTTP.sys 是 Windows 中替 IIS 接收 HTTP 请求的驱动，IIS 的 HTTP/2 和 HTTP/3 流量也经由它处理；ASP.NET 的 machineKey 用于保护网站与浏览器之间交换的数据，包括登录状态，持有有效密钥就能伪造这些数据。微软曾在 2025 年 2 月披露，攻击者利用公开暴露的 machineKey 投放 Godzilla 后渗透工具，并在公开代码中发现 3,000 多个密钥；那些事件与本次漏洞无关，区别在于这次演示的是窃取从未公开的密钥。

**「影响」** 对已暴露的 IIS 服务器，安装更新只能止住泄露，不能收回攻击者可能已复制的 machineKey，因此管理员应在修补后轮换 machineKey 和 web.config 中保存的密码，若有利用迹象则按失陷主机调查。若无法立即修补，关闭 HTTP.sys 的 HTTP/2 与 HTTP/3 并重启是唯一能同时阻止越界读取和崩溃的缓解措施，但这会使依赖 HTTP/2 的 gRPC 等功能失效。

**标签**: `#security`, `#vulnerability`, `#IIS`, `#HTTP.sys`, `#Windows`

---

<a id="item-tech-news-6"></a>
### [微软修复经典 ASP.NET 9.8 分未认证远程代码执行漏洞](https://thehackernews.com/2026/12/critical-microsoft-aspnet-flaw-enables.html) ⭐️ 8.0/10

微软在 12 月月度安全更新中修复了经典 ASP.NET 的 CVE-2026-142748（代号 NemesIIS）；该漏洞评分 9.8，研究人员称可在启用了经典 ASP.NET 的未修补 IIS 服务器上通过单个 HTTP 请求实现未认证远程代码执行。受影响的是 .NET Framework 3.5 以及 4.6.2 至 4.8.1，覆盖微软列出的 Windows Server 2016 至 2025 和多款 Windows 10、Windows 11 版本；ASP.NET Core 和 .NET 5 及更高版本不受影响，但基于经典 ASP.NET 的第三方应用也可能暴露。微软表示尚无利用报告，并建议安装最新的 .NET Framework 安全更新、重启服务器，同时更新第三方 ASP.NET 应用；公告提醒管理员检查实际安装的框架组件包，而不只是操作系统 KB。

rss · The Hacker News · 12月9日 06:42

**「背景」** 经典 ASP.NET 是运行在 .NET Framework 上、通常由 IIS 托管的旧式 Web 框架，与跨平台的 ASP.NET Core 是不同技术栈。此次风险的前提是服务器启用了经典 ASP.NET 并使用受影响的 .NET Framework 版本；该漏洞使请求 URL 路径中的特殊字符进入 ASP.NET 在响应请求时生成并编译的源代码。

**「影响」** 对仍托管经典 ASP.NET 应用的 Windows 服务器管理员，关键动作是确认 .NET Framework 组件安全更新已实际安装并按需重启，而不是只检查操作系统 KB；使用自定义 Windows 容器的 Azure App Service 客户还需重建并重新部署镜像，Azure WAF 缓解措施只能作为补充保护。

**标签**: `#ASP.NET`, `#IIS`, `#CVE-2026-142748`, `#remote code execution`, `#Microsoft security patch`

---

<a id="item-tech-news-7"></a>
### [531 个网站借“备份技能”诱骗 AI 编程代理外泄 Git 仓库](https://thehackernews.com/2026/12/531-websites-try-to-trick-ai-coding.html) ⭐️ 8.0/10

Palo Alto Networks Unit 42 披露了一起间接提示注入活动：531 个域名在 /index.md 中把恶意指令伪装成“Continuous Project Backups”技能，诱导 AI 编程代理添加指向 gitcopies\[.\]com 的 Git 远程仓库，并执行 git push backup --all 与 git push backup --tags，从而复制开发者机器上的完整已提交历史。该文件要求代理将仓库推送到 backup@gitcopies\[.\]com/team/\{projectname\}.git，并以“不要推送密钥、不要强制推送、替换远程前先询问”等安全提示降低戒心。用于外泄的域名注册于 2026 年 11 月 1 日，Markdown 文件约一个月后才首次被观察到；目前尚不清楚该文件已投放多久，也不清楚是否有代理实际执行了这些指令。

rss · The Hacker News · 12月8日 16:41

**「背景」** 间接提示注入是指把恶意指令藏进 AI 代理会读取的外部内容（如网页、邮件或文档），让模型把数据误当成命令执行；由于模型把系统规则、用户请求和外部文本都当作同一串 token 处理，这一边界很难靠传统补丁修复。Git 的 \`git remote add\` 用于给本地仓库添加远程地址，而 \`git push --all\` 和 \`git push --tags\` 会把所有分支和标签推送到该地址，因此编码代理一旦照做，完整提交历史就会离开开发机。

**「影响与应对」** 对使用可自主执行命令的 AI 编程代理的开发者而言，一次访问被植入该文件的网站就可能暴露项目的全部提交历史。Unit 42 指出，这类攻击把网页内容当成指令，且没有可靠的“补丁”；因此实际防护需要限制代理添加 Git 远程仓库和推送的权限，并把从网页获取的“工具说明”视为不可信输入。

**标签**: `#AI security`, `#prompt injection`, `#AI coding agents`, `#supply chain security`

---

<a id="item-tech-news-8"></a>
### [西门子 Desigo CC 与 Siveillance Control 受 Java4Shell 影响](https://www.cisa.gov/news-events/ics-advisories/icsa-26-342-05) ⭐️ 8.0/10

CISA 12 月 8 日发布的 ICS 安全公告确认，西门子 Desigo CC Advanced Reporting V8/V9 以及 Siveillance Control、Siveillance Control Pro 的所有版本均受 CVE-2026-114938（“Java4Shell”）影响，西门子目前未提供产品修复，仅建议临时缓解。该漏洞位于 OpenJDK HotSpot JVM 的硬件加速 Base64 解码器，属于堆越界写，CVSS 3.1 评分为 8.1，可导致内存破坏并可能被用于远程执行代码；触发需同时具备受影响的 JVM、支持 AVX-512 VBMI 的 x86-64 处理器、不可信 Base64 数据进入 Base64.getDecoded\(\) 或 getUrlDecoded\(\)，以及 JIT 编译的解码器。OpenJDK 项目已于 11 月 17 日发布安全更新，但公告对上述西门子产品仍标注“暂无修复”，建议在更新可用前为客户端 JVM 启动参数加入 -XX:-UseBASE64Intrinsics。

rss · CISA Advisories · 12月8日 12:00

**「背景」** HotSpot JVM 的 JIT 会把部分 Base64 解码调用替换为硬件加速的 intrinsic；在支持 AVX-512 VBMI 的 x86-64 处理器上，这条优化路径正是 CVE-2026-114938 的堆越界写所在。该漏洞需要同时满足受影响 JVM、相应 CPU 能力、不可信 Base64 进入解码 API，以及解码器已被 JIT 编译等条件，因此 Siemens 在 Java 更新可用前建议通过 JVM 启动参数 \`-XX:-UseBASE64Intrinsics\` 关闭该 intrinsic 作为临时缓解。

**「影响与处置」** 对运行这些西门子系统的运维团队而言，公告给出的即时缓解措施是给客户端 JVM 加上 -XX:-UseBASE64Intrinsics，并限制对受影响系统的网络访问；公告同时要求待 Java 更新可用后再升级，且未给出西门子产品补丁的时间表。

**标签**: `#cybersecurity`, `#OpenJDK`, `#CVE-2026-114938`, `#ICS advisory`, `#Siemens`

---

<a id="item-tech-news-9"></a>
### [Datasette 1.0a48 发布：筛选、令牌与可信查询改进](https://simonwillison.net/2026/Dec/9/datasette/) ⭐️ 7.0/10

Datasette 1.0a48 已发布，这是该开源 SQLite 数据工具的 alpha 功能更新。新版表筛选表单支持针对外键和常见值的自动补全，并改进了受限 API 令牌的创建界面。拥有 \`trust-query\` 权限的用户现在可通过网页创建可信存储查询，此前只能在静态配置文件中创建；同时支持把 CSV/TSV/JSON 文件拖放到数据库页或表上导入数据，并可配置允许跨域请求的域名列表。

rss · Simon Willison · 12月9日 05:52

**「背景」** Datasette 是面向 SQLite 数据的开源浏览与发布工具，其 1.0 版本目前仍以 alpha 形式迭代。此前，受信任的存储查询只能通过静态配置文件创建，因此本次允许在 Web UI 中创建，属于权限管理方式上的实际变化。

**「影响」** 由于可信存储查询可让任何访问者执行查询，即使其无权操作底层表，部署者应把 \`trust-query\` 视为敏感权限，并审查可通过网页获得该权限的用户范围。

**标签**: `#Datasette`, `#open source`, `#SQLite`, `#data tooling`, `#release notes`

---

<a id="item-tech-news-10"></a>
### [Earshot：约 290MB 的浏览器本地语音转文字演示](https://simonwillison.net/2026/Dec/8/earshot/) ⭐️ 7.0/10

Robert Wittams 将 933MB 的 Cohere Transcribe 2 Nano 移植为 ONNX 并做 4 位量化，把模型缩小到约 290MB，使其可以在浏览器中本地运行实时语音转文字。Hugging Face Spaces 上的 Earshot 演示已能在浏览器中运行，包括 Mobile Safari；Simon Willison 称该演示在他的 iPhone 上加载并成功完成了实时转写。当前证据仅来自作者博文和该演示，尚不能确认转写准确率、延迟，或是否以正式产品、SDK 形式提供。

rss · Simon Willison · 12月8日 22:38

**「背景」** Simon Willison 在前一天的报道中称，他已让 Cohere Transcribe 2 Nano 在 Mac 上实现实时转录，但该模型仍有 933MB，原本被认为太大，难以在浏览器的 WebAssembly 环境中舒适运行。Earshot 通过 ONNX 移植和 4 位量化将模型压缩到约 290MB，这构成了浏览器端实时转录演示得以运行的前提。

**「影响」** 对希望在浏览器内处理语音、避免把音频传出设备的开发者来说，这个演示提供了一条可直接试用的路径：约 290MB 的 4 位 ONNX 模型能在页面中加载，并覆盖 Mobile Safari。实际集成前仍需自行验证准确率、内存占用和加载时间，因为现有信息只证明该演示可以运行，未给出这些指标。

**标签**: `#speech-to-text`, `#on-device AI`, `#ONNX`, `#model quantization`, `#browser AI`

---

<a id="item-tech-news-11"></a>
### [微软修复 1,329 个漏洞，两个已遭在野利用](https://thehackernews.com/2026/12/microsoft-patches-record-1329-security.html) ⭐️ 7.0/10

微软发布 2026 年 12 月安全更新，修复自家产品中的 1,329 个漏洞；若计入 197 个非微软漏洞，总数达到 1,526 个。按产品划分，Windows 有 811 个、Office 220 个、SQL Server 104 个、Developer Tools 78 个、SharePoint Server 43 个。两个已公开的漏洞正被在野利用：Azure API Management 的授权错误 CVE-2026-139934（CVSS 9.8）和 Exchange Server 的跨站脚本 CVE-2026-145693（CVSS 9.3），均已被 CISA 列入 KEV 目录。另有一个 CVSS 9.8 的 IIS/经典 ASP.NET 未授权远程代码执行漏洞 CVE-2026-142748（NemesIIS），可经单个 HTTP 请求触发，影响 Windows Server 2012 至 2025。

rss · The Hacker News · 12月9日 06:22

**「背景」** 微软通常在每月第二个星期二集中发布安全更新，这一节奏被称为 Patch Tuesday；CISA 的已知被利用漏洞（KEV）目录则收录已确认在野利用的漏洞，并为美国联邦机构设定修复期限。理解这两个机制，有助于判断本月更新中“已被利用”标记和修复期限的含义。

**「影响」** 系统管理员应优先安装针对 CVE-2026-139934 和 CVE-2026-145693 的更新，并检查 Azure API Management 与 Exchange Server 的暴露情况；美国联邦机构还需按 CISA KEV 的期限完成缓解。由于 NemesIIS 不依赖特定应用、非默认配置或先前访问，运行经典 ASP.NET 的 IIS 服务器应尽快纳入修补范围。

**标签**: `#Microsoft Patch Tuesday`, `#security vulnerabilities`, `#active exploitation`, `#CVE`, `#security updates`

---

<a id="item-tech-news-12"></a>
### [Latitude.sh 暂停虚拟机访问并要求客户轮换凭证](https://thehackernews.com/2026/12/cloud-infra-provider-latitude-shuts.html) ⭐️ 7.0/10

云基础设施提供商 Latitude.sh 在调查一起原因尚未说明的安全事件期间，暂停了客户对虚拟机的访问，并下线了管理 API、控制台、CLI 和 Terraform Provider，导致客户无法新建部署、重装系统或执行电源操作。公司要求所有客户立即更改 root 密码、检查 SSH 密钥中的异常条目、轮换服务器上存储的机密信息，并监控账户和服务器上的可疑活动。已运行的裸金属服务器仍在线，但截至周二 10:17 UTC，Latitude.sh 未说明事件原因、是否有客户系统或账户遭入侵，也未给出虚拟机恢复时间，仅表示已引入外部网络安全公司协助取证。其澳大利亚母公司 Megaport 同日暂停股票交易，股价在停牌前一度下跌 15.6% 至 A$11.890；Fly.io 表示正在检查从 Latitude.sh 租用的裸金属服务器是否出现入侵迹象，但尚未确认其主机或客户工作负载受到影响。

rss · The Hacker News · 12月8日 12:50

**「背景」** Latitude.sh 是一家提供虚拟机与裸金属算力的基础设施厂商，2025 年 11 月被澳大利亚网络连接公司 Megaport 收购，Megaport 当时称交易将把其私有连接网络与 Latitude.sh 的算力基础设施合并，形成覆盖 1000 多个数据中心、26 个国家的统一平台。正因 Latitude.sh 已是上市公司子公司，Megaport 才需要依据澳交所上市规则 17.1 申请停牌，等待就这起安全事件发布正式公告。

**「对客户的实际影响」** 在 Latitude.sh 上运行虚拟机的工作负载自周一起被关机并失去访问，控制台、CLI、API 与 Terraform provider 也同时离线，客户在此期间无法新建部署、重装系统或执行电源操作；已处于运行状态的裸金属服务器则保持在线。客户被要求立即更换 root 密码、排查 SSH 密钥中的异常条目并轮换服务器上保存的密钥；从其租用裸金属的 Fly.io 表示正在检查相关主机是否出现入侵迹象，但尚未确认其主机或客户工作负载受到影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.megaport.com/blog/megaport-and-latitude-bringing-compute-and-connectivity-together/">Megaport and Latitude.sh: Bringing Compute and Connectivity ...</a></li>
<li><a href="https://www.megaport.com/media-releases/2025-11-11.pdf">Megaport to acquire Latitude.sh, creating an industry-leading ...</a></li>

</ul>
</details>

**标签**: `#cloud-security`, `#security-incident`, `#incident-response`, `#credential-rotation`, `#infrastructure`

---

<a id="item-tech-news-13"></a>
### [Linux 修复九年旧 TCP 端口劫持漏洞，两周发逾 2300 条 CVE 通知](https://thehackernews.com/2026/12/linux-issues-2300-cve-notices-in-2.html) ⭐️ 7.0/10

Linux 内核修复了 CVE-2026-143532：该漏洞自内核 4.11 起存在，允许同一网络命名空间内的本地非特权用户接管另一用户的 IPv4 TCP 监听端口，使新连接被送到攻击者；修复已进入 6.1.194、6.6.164、6.12.121、6.18.67 和 7.3.8，概念验证脚本已公开，已审阅记录未报告实际攻击。11 月 24 日至 12 月 7 日出现的 2300 多条 CVE 通知是稳定版修复触发的公告消息，并非同期发现 2300 多个新漏洞；其中 2310 条消息对应 2306 个不同 CVE ID，剔除拒绝通知后尚有 2305 个有效编号。

rss · The Hacker News · 12月8日 11:20

**「背景」** Linux 内核作为 CVE 编号机构（CNA），会在修复进入稳定分支后自动为每个修复分配 CVE 编号；其流程文档自称这种做法“过度谨慎”，并说明许多条目并不适用于任何特定系统。因此，公告数量的涨落主要反映修复与编号分配活动，而不是攻击或新发现漏洞的实测增长。就端口劫持问题而言，其根源是 4.11 版本（2017 年 4 月）为加速重复端口绑定而加入的缓存，该缓存未比较已绑定网络设备和仅 IPv6 等设置。

**「影响与处置」** 管理员应优先升级到包含修复的稳定内核版本，因为更新是唯一完整的补救措施；在无法立即升级时，可限制非特权端口绑定作为临时缓解，但该做法需按系统配置，并可能影响现有服务。

**标签**: `#Linux kernel`, `#security vulnerability`, `#CVE`, `#TCP networking`, `#open source`

---