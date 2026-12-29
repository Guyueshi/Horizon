---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 35 条内容中筛选出 18 条重要资讯。

---

**科技新闻**
1. [OpenSSH 10.7 发布，引入后量子密码学初步支持并修复大量漏洞](#item-tech-news-1) ⭐️ 9.0/10
2. [Linux 手册页项目因缺乏资金停止维护](#item-tech-news-2) ⭐️ 9.0/10
3. [Cacti 存在严重漏洞，特定 nginx 配置下可免登录创建管理员账户](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenAI 推出通过 iPhone 直接构建并预览 iOS 应用功能](#item-tech-news-4) ⭐️ 8.0/10
5. [摩尔线程发布夸娥 3.0 十万卡智算集群](#item-tech-news-5) ⭐️ 8.0/10
6. [Anthropic 遭遇用户信任危机：隐私担忧与争议引发转向本地 AI 浪潮](#item-tech-news-6) ⭐️ 7.0/10
7. [DeepSeek 工程师的心境与年终随笔](#item-tech-news-7) ⭐️ 7.0/10
8. [检查 Claude Desktop 的隐藏设备检查是否在你的电脑上运行过](#item-tech-news-8) ⭐️ 7.0/10
9. [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作技能](#item-tech-news-9) ⭐️ 7.0/10
10. [使用 Three.js 实现的黏土动画网页项目](#item-tech-news-10) ⭐️ 6.0/10
11. [NASA 将 Artemis III SLS 短栈运抵 39B 发射台以测试改进后的快速断开硬件](#item-tech-news-11) ⭐️ 6.0/10
12. [中国发现针对 AI 开发环境的木马病毒](#item-tech-news-12) ⭐️ 6.0/10
13. [DeepSeek 工程师谈 2026：华为卡算子 MFU 优化至 95% 以上](#item-tech-news-13) ⭐️ 6.0/10
14. [DeepSeek Harness 发布官方 Linux AppImage 安装包](#item-tech-news-14) ⭐️ 6.0/10

**财经新闻**
1. [2026 年金融市场回顾](#item-finance-news-1) ⭐️ 9.0/10
2. [特朗普批评美联储为美国最大敌人并要求降低利率](#item-finance-news-2) ⭐️ 8.0/10
3. [美国国防部将长鑫存储移出中国军事企业名单](#item-finance-news-3) ⭐️ 8.0/10
4. [工行农行建行计划增加网络安全预算](#item-finance-news-4) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 发布，引入后量子密码学初步支持并修复大量漏洞](https://www.openssh.org/releasenotes.html) ⭐️ 9.0/10

OpenSSH 10.7 已正式发布。该版本包含大量漏洞修复及安全更新，其在 2.5 个月内提交的更改量甚至超过了 2025 全年。同时，该版本标志着 OpenSSH 项目针对经典密码学（特别是有限域密码学和 256 位素数字段上的椭圆曲线密码学）不确定性的初步应对。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 是广泛用于安全远程登录和其他安全网络服务的开源连接工具。随着量子计算对经典公钥密码学构成的潜在威胁日益增长，行业正逐步向后量子密码学过渡。

**「社区讨论」** 社区讨论主要集中在对架构精简以及逐步淘汰传统压缩和密码学机制的期待上。部分用户也对升级过程中的具体密码学安全实践和轻量化替代方案展开了探讨。

**标签**: `#openssh`, `#security`, `#cryptography`, `#software release`, `#systems engineering`

---

<a id="item-tech-news-2"></a>
### [Linux 手册页项目因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 9.0/10

Linux man-pages 项目由于缺乏资金支持已宣布停止维护。作为 Unix 和 Linux 系统中不可或缺的基础文档资源，这一变动引发了技术社区的广泛关注与对开源文档可持续性的担忧。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 项目长期以来为操作系统内核及系统调用提供权威的参考文档，是开发者和系统管理员排查技术细节的核心工具。

**「社区讨论」** 社区成员对核心文档项目的停更深感惋惜，并对其长远影响表示担忧。部分评论者指出技术文档岗位近期受行业裁员冲击严重，同时围绕是否能利用大语言模型自动生成或维护这类技术文档展开了讨论。

**标签**: `#linux`, `#open source`, `#documentation`, `#operating systems`

---

<a id="item-tech-news-3"></a>
### [Cacti 存在严重漏洞，特定 nginx 配置下可免登录创建管理员账户](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

网络监控工具 Cacti 被曝出一个评分为 9.8 的严重漏洞（跟踪编号为 GHSA-qpc4-4j9q-wc9g），影响 1.2.0 至 1.2.31 版本。在 nginx 未先检查文件是否存在即直接将请求交由 PHP-FPM 处理的特定配置下，攻击者可利用此漏洞免登录创建永久管理员账户。目前该漏洞尚无官方修复版本，但概念验证代码已公开。

telegram · zaihuapd · 12月28日 13:57

**「背景」** Cacti 是一款广泛使用的开源网络监控和图表绘制工具，通常与 Web 服务器和 PHP-FPM 配合部署。当 Web 服务器的路由配置未能严格验证请求的静态文件是否存在便转发给 PHP 解释器时，常会引发路径解析或未授权访问的安全隐患。

**「影响与建议」** 受影响的管理员应尽快采取临时缓解措施，包括限制访问路径、为 nginx 的 PHP 处理区块添加文件存在性检查，或者将 \`cgi.fix\_pathinfo\` 设置为 0。同时，建议对现有的系统账户及 SNMP 字符串进行安全审查以防范潜在入侵。

**标签**: `#Security`, `#Vulnerability`, `#Cacti`, `#Nginx`, `#PHP-FPM`

---

<a id="item-tech-news-4"></a>
### [OpenAI 推出通过 iPhone 直接构建并预览 iOS 应用功能](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 8.0/10

OpenAI Developers 于 12 月 28 日宣布，用户现可通过 Codex Cloud 在 iPhone 上直接构建并预览 iOS 应用，全程无需配置 Xcode。用户在桌面端或移动端描述应用需求后，即可在对话旁查看实时预览并进行迭代。在演示中，输入修改指令后模型可直接更新相关代码并添加互动功能。

telegram · zaihuapd · 12月29日 02:35

**「背景」** 传统的 iOS 应用开发通常依赖 Apple 的 Xcode 开发工具进行本地编译、配置和预览，这对于非专业开发者或移动端即时构建构成了较高的门槛。Codex Cloud 提供了云端代码执行与构建能力，使得在移动端通过自然语言进行应用开发和实时预览成为可能。

**「影响」** 该功能大幅降低了 iOS 应用开发的门槛，使开发者和用户能够在没有本地 Xcode 环境的移动设备上直接进行原型设计和功能迭代。

**标签**: `#Artificial Intelligence`, `#Mobile Development`, `#OpenAI`, `#iOS`, `#Cloud Computing`

---

<a id="item-tech-news-5"></a>
### [摩尔线程发布夸娥 3.0 十万卡智算集群](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 8.0/10

摩尔线程在 12 月 29 日的 MUSA 开发者大会·2026 上发布了夸娥 3.0 十万卡超级智算集群。官方称该集群采用单体液冷超节点设计，支持 10 万亿参数以上 AI 训练，拥有 240 EFLOPS 的 AI 算力、25PB 系统内存以及 350PB 存储。同时，该公司还发布了包含 KUAE Insight 训练诊断工具和 SimuMax 性能仿真工具在内的 AI 训练套件。

telegram · zaihuapd · 12月29日 04:22

**「背景」** “夸娥”是摩尔线程推出的智算集群系列产品，此前该系列主要面向大规模异构计算和 AI 模型训练需求进行迭代演进。

**「影响」** 该十万卡集群的发布为超大规模国产 AI 模型训练提供了硬件基础设施支持，使开发者能够依托配套的训练套件和仿真工具进行超万亿参数模型的强化学习与训练。

**标签**: `#Hardware`, `#Artificial Intelligence`, `#Supercomputing`, `#AI Infrastructure`, `#Machine Learning`

---

<a id="item-tech-news-6"></a>
### [Anthropic 遭遇用户信任危机：隐私担忧与争议引发转向本地 AI 浪潮](https://de-claude.net/) ⭐️ 7.0/10

近期，围绕 Anthropic 旗下 Claude 的隐私隐患与相关争议引发了社区用户的强烈反弹，促使开发者和用户开始积极寻找本地运行的 AI 替代方案。HN 社区讨论指出，Anthropic 近期被爆出向部分 Claude Desktop 安装推送问题代码，加之对云端大模型隐私与输入数据泄露的担忧，正加速推动用户流向开源及本地化大模型。

hackernews · hdjY28 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093837)

**「背景」** 长期以来，以 Claude 为代表的云端闭源大模型凭借强大的代码编写和分析能力占据市场主导地位。然而，随着云端服务在数据隐私、提示词泄露以及平台管控等方面的局限性日益凸显，用户对数据自主权和本地化运行的诉求正在快速上升。

**「社区讨论」** 评论区普遍认为，Anthropic 近期在桌面端推送安全隐患及员工的不当言论彻底激化了矛盾，导致用户信任度骤降。多位评论者指出，大模型本身缺乏技术护城河且用户转换成本极低，这使得行业正迅速转向寻求类似 Claude Code 的本地化替代工具。

**标签**: `#artificial intelligence`, `#local llm`, `#privacy`, `#software engineering`, `#industry trends`

---

<a id="item-tech-news-7"></a>
### [DeepSeek 工程师的心境与年终随笔](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

一篇由 Fred Gao 翻译并发布的年终随笔展现了一名 DeepSeek 工程师 Liu Shengyu 的心路历程与视角。文中探讨了中美人工智能竞赛、人类的未来以及算法工程师在面对 AI 自动化时面临的角色转变与生存思索。

hackernews · airhangerf15 · 12月28日 19:51 · [社区讨论](https://news.ycombinator.com/item?id=51093131)

**「背景」** DeepSeek 近年来在开源大模型和高效架构领域备受瞩目，其工程团队的内部文化与在地视角也引发了外界的广泛好奇。该篇由开发者撰写的随笔通过个人叙事切入宏大的技术与地缘政治背景。

**「社区讨论」** Hacker News 的评论者们重点关注了译文细节与作者的精神状态。有读者指出原文中关于“人类黄金时代”的中文表述带有更强烈的幻觉色彩，也有人将其视角与西方实验室工程师的言论进行了对比，引发了关于 AI 发展文化差异的讨论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer">Inside the Mind of a DeepSeek Engineer - by Fred Gao</a></li>
<li><a href="https://intelligentartifact.com/posts/inside-the-mind-of-a-deepseek-engineer/">Inside the Mind of a DeepSeek Engineer — Fred Gao</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#deepseek`, `#machine learning`, `#industry trends`, `#engineering culture`

---

<a id="item-tech-news-8"></a>
### [检查 Claude Desktop 的隐藏设备检查是否在你的电脑上运行过](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

一款名为 Umber-Finch-check 的开源工具可用于检测 Anthropic 的 Claude Desktop 应用程序此前是否在用户计算机上执行过隐藏的设备检查。该检查的核心是一个名为 umber-finch.bin 的加密文件，其解密密钥仅在检查启动时从 Anthropic 服务器下发，导致用户无法仅凭应用本身读取内部程序。在引发批评并被关闭后，Anthropic 最终通过更新移除了这一隐藏检查。

hackernews · prototo3 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093851)

**「背景」** Claude Desktop 是 Anthropic 推出的桌面客户端应用程序。此前，该公司在应用中包含了一项未在隐私政策中明确披露的隐藏设备检查功能，引发了用户对隐私和数据收集行为的广泛关注与讨论。

**「社区讨论」** 一些评论者认为这种未披露的隐藏检查涉嫌违法，并且加剧了他们对该公司对待用户态度的不满；另有一些观点则认为，这种数据收集行为与其他应用程序的常规调用或遥测并无本质不同。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML / Umber - Finch - check : Check whether Claude ...</a></li>
<li><a href="https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic">Anthropic removes hidden Claude Desktop device check after criticism</a></li>
<li><a href="https://shiftdelete.net/en/claude-desktop-umber-finch-device-check-removed">Claude Desktop update removes hidden &#x27; umber - finch &#x27; device check</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#privacy`, `#security`, `#desktop applications`, `#software engineering`

---

<a id="item-tech-news-9"></a>
### [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作技能](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

宇树于 12 月 28 日宣布完全开源 Dex5-S 灵巧手的转笔和视觉遥操作两项技能，相关代码已托管至 GitHub。其中，视觉遥操作功能通过摄像头捕捉手部骨架，可将动作实时映射至 22 自由度的机器手，官方称设备反馈延迟为 2 至 3 毫秒，并支持校准、暂停、录制以及切换摄像头等操作。

telegram · zaihuapd · 12月28日 13:37

**「背景」** 灵巧手和遥操作是机器人具身智能研究中的核心软硬件环节，传统方案常因延迟高或缺乏成熟的开源控制算法而限制了开发效率。此前，多模态与高自由度机器手的精细化操控一直是学术界与工业界攻关的技术方向之一。

**「影响」** 相关代码和技能的开源为机器人开发者提供了低延迟、实时手部追踪的现成参考实现，有助于降低具身智能和灵巧手精细化操控算法的开发与测试门槛。

**标签**: `#robotics`, `#open source`, `#hardware`, `#computer vision`

---

<a id="item-tech-news-10"></a>
### [使用 Three.js 实现的黏土动画网页项目](https://github.com/fournarin/claymation) ⭐️ 6.0/10

Claymation with Three.js 是一个开源的网页图形项目，实现了一个模拟黏土动画风格的交互界面。该项目基于 Three.js 构建，为用户提供了一种充满趣味的网页端黏土动画创作与预览体验。

hackernews · \_doctor\_love · 12月28日 16:52 · [社区讨论](https://news.ycombinator.com/item?id=51090336)

**「背景」** Three.js 是一个基于 WebGL 的 JavaScript 3D 图形库，广泛用于在网页浏览器中创建和显示复杂的三维图形动画。

**「社区讨论」** 社区用户对该项目的用户体验和趣味性给予了高度评价，有用户提到它能激发孩子的创造力。不过也有评论指出，由于缺乏人类手工制作时产生的材质差异，其呈现出的动画效果更接近带有黏土风格的定格动画，而非传统的纯手工黏土动画。

**标签**: `#Three.js`, `#Graphics`, `#Open Source`, `#Web Development`, `#Animation`

---

<a id="item-tech-news-11"></a>
### [NASA 将 Artemis III SLS 短栈运抵 39B 发射台以测试改进后的快速断开硬件](https://www.nasaspaceflight.com/2026/12/sls-short-stack-39b-testing-artemis-iii/) ⭐️ 6.0/10

美国宇航局（NASA）已于周一将 Artemis III 任务的太空发射系统（SLS）火箭“短栈”配置运抵肯尼迪航天中心 39B 发射台。该短栈由核心级和双固体火箭助推器组成，未搭载上层级或猎户座飞船。此次运送旨在开展关键的加注测试，重点验证为解决此前任务中氢气泄漏问题而重新设计并制造的快速断开硬件。

rss · NASASpaceflight · 12月28日 04:44

**「背景」** 在之前的 Artemis I 和 Artemis II 飞行任务中，SLS 火箭尾部服务桅杆脐带接口处的快速断开硬件曾出现氢气泄漏问题。为此，NASA 内部团队自 4 月起便针对这些接口展开了重新设计和制造工作，并在圣尼斯航天中心进行了相关测试。

**「影响」** 如果此次 39B 发射台的加注测试成功，将验证内部重新设计的快速断开硬件的可靠性，并为 Artemis III 任务的后续推进铺平道路。

**标签**: `#NASA`, `#Space Launch System`, `#Artemis III`, `#Aerospace Hardware`, `#Testing`

---

<a id="item-tech-news-12"></a>
### [中国发现针对 AI 开发环境的木马病毒](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 6.0/10

中国国家计算机病毒应急处理中心等机构近日发现一款针对 Windows 平台人工智能开发环境的木马病毒。该病毒伪装成系统服务并具备反调试与延时休眠能力，可在后台运行 7 款程序挖掘 30 余个币种，同时窃取 Claude Code、Cursor IDE、Telegram、Discord 及 18 款浏览器中保存的登录凭据。

telegram · zaihuapd · 12月28日 06:00

**「背景」** 随着人工智能辅助编程工具的普及，开发者在本地环境中频繁配置和存储各类大模型与开发助手的登录凭据，使其成为针对性网络攻击的新目标。

**「影响」** 使用 Windows 平台进行 AI 开发的用户面临敏感凭据泄露、开发账号被盗以及本地 CPU 与 GPU 算力被恶意用于挖矿的风险。

**标签**: `#Artificial Intelligence`, `#Cybersecurity`, `#Developer Tools`, `#Malware`

---

<a id="item-tech-news-13"></a>
### [DeepSeek 工程师谈 2026：华为卡算子 MFU 优化至 95% 以上](https://finance.sina.com.cn/roll/2026-12-28/doc-inkfsnqf5235388.shtml) ⭐️ 6.0/10

DeepSeek 算子研发工程师刘胜与在 2026 年终总结中透露，公司今年引入了大量华为 AI 加速卡，其团队已将相关算子的模型浮点运算利用率（MFU）优化至 95% 以上。他同时预测，AI 将在 2027 年继续对各行业产生巨大冲击，并在具身智能和递归自我改进（RSI）的推动下逐步深入物理世界、减少人类参与。

telegram · zaihuapd · 12月28日 09:15

**「背景」** 模型浮点运算利用率（MFU）是衡量硬件算力在深度学习模型训练中实际利用效率的核心指标。随着国产 AI 硬件生态的发展，异构算力适配与极致性能优化成为国内大模型厂商研发的重要方向。

**「影响」** 该进展表明国内大模型团队在国产算力适配和底层算子优化上取得实质性突破，为缓解先进制程限制下的算力瓶颈提供了可行的工程验证。

**标签**: `#DeepSeek`, `#Hardware Acceleration`, `#AI Infrastructure`, `#Performance Optimization`, `#Industry Trends`

---

<a id="item-tech-news-14"></a>
### [DeepSeek Harness 发布官方 Linux AppImage 安装包](http://download.deepseek.com/desktop/dsh-latest-linux-x64.AppImage) ⭐️ 6.0/10

2026 年 12 月 28 日，Tianyi Cui 在 X 上宣布 DeepSeek Harness 已推出官方 Linux AppImage 安装包并向用户征集反馈。该软件包采用通用的 AppImage 格式，可通过提供的直链直接下载使用。

telegram · zaihuapd · 12月28日 14:28

**「背景」** DeepSeek Harness 是一个面向 DeepSeek 相关模型与工具的配套客户端或管理套件。AppImage 是一种针对 Linux 系统的便携式软件分发格式，允许用户无需复杂的安装或包管理器配置即可直接运行应用程序。

**「影响」** 使用 Linux 系统的开发者和 AI 从业者现在可以直接下载并运行 DeepSeek Harness 的 AppImage 客户端，简化了在 Linux 环境下的部署流程。

**标签**: `#Artificial Intelligence`, `#Open Source`, `#Linux`, `#Software Development`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年金融市场回顾](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 9.0/10

2026 年华尔街经历了由人工智能支出激增、伊朗战争引发的石油供应冲击以及美联储政策转向所主导的动荡一年，其中标普 500 指数在 10 月 6 日触及 7,818.93 点的纪录收盘高位。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 这一年的市场表现伴随着地缘政治紧张局势、通货膨胀压力以及对人工智能基础设施建设巨额债务和资本支出的激烈辩论。

**标签**: `#Federal Reserve`, `#Artificial Intelligence`, `#Oil Market`, `#Stock Market`, `#Economy`

---

<a id="item-finance-news-2"></a>
### [特朗普批评美联储为美国最大敌人并要求降低利率](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 8.0/10

美国总统唐纳德·特朗普将美联储称为国家最危险的敌人，并再次呼吁降低利率。此前，美联储在 2026 年 12 月 9 日的会议上将基准联邦基金利率上调 25 个基点至 4%至 4.25%区间。

rss · CNBC Finance · 12月28日 14:33

**「背景」** 美联储主席凯文·沃什在此前决定加息时表示，当时 11 月份的美国通货膨胀率仍处于 3.7%的高位，高于美联储设定的 2%的目标。

**标签**: `#Federal Reserve`, `#Interest Rates`, `#Monetary Policy`, `#U.S. Economy`, `#Inflation`

---

<a id="item-finance-news-3"></a>
### [美国国防部将长鑫存储移出中国军事企业名单](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 8.0/10

美国国防部宣布将芯片制造商长鑫存储从“中国军事企业”名单中移除，相关通知于 12 月 29 日正式刊登在《联邦公报》上。

telegram · zaihuapd · 12月29日 01:50

**「背景」** 这一调整是为遵循美国哥伦比亚特区联邦巡回上诉法院 8 月 18 日在类似案件中的判决，该名单此前于 6 月 10 日公布。

**标签**: `#U.S. Department of Defense`, `#ChangXin Memory Technologies`, `#Semiconductors`, `#Trade Policy`, `#Regulatory Compliance`

---

<a id="item-finance-news-4"></a>
### [工行农行建行计划增加网络安全预算](https://www.reuters.com/world/chinese-banks-raise-cybersecurity-spending-2027-ai-hacking-fears-mount-sources-2026-12-28/) ⭐️ 6.0/10

据知情人士透露，工商银行、农业银行和建设银行计划将 2027 年的网络安全预算提高约 10% 至 15%，以应对人工智能辅助的黑客攻击并升级加密系统。

telegram · zaihuapd · 12月28日 12:09

**「背景」** 随着网络威胁日益复杂，金融机构正加紧防范新型攻击并开展抗量子密码（一种能抵御未来量子计算机破解的高强度加密技术）的试点改造。

**「影响」** 预算的增加预计将带动相关网络安全设备供应商和系统升级服务商的业务需求。

**标签**: `#Cybersecurity`, `#Banking`, `#Artificial Intelligence`, `#Encryption`, `#China Economy`

---
{% endraw %}
