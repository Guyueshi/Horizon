---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 34 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [OpenAI 称其 AI 已证明 BSD 猜想更强形式](#item-tech-news-1) ⭐️ 9.0/10
2. [Asahi Linux 发布进展报告：Apple Silicon 硬件驱动持续推进](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic 承认 Claude 桌面版内置设备检查模块并已关闭](#item-tech-news-3) ⭐️ 8.0/10
4. [JSON Huang：在 GPU 上解析 JSON 的算法探索](#item-tech-news-4) ⭐️ 8.0/10
5. [Google DeepMind 开始为 Gemini 模型部署密码分析防护](#item-tech-news-5) ⭐️ 7.0/10
6. [Tinyapps.org：精选 Windows 与 Mac 平台的 1.44MB 以下极简软件目录](#item-tech-news-6) ⭐️ 6.0/10
7. [Anthropic 工程师言论引发关于 AI 致命决策的辩论](#item-tech-news-7) ⭐️ 6.0/10
8. [首尔大学教授疑研究设想外泄并宣布停用 Claude](#item-tech-news-8) ⭐️ 6.0/10
9. [川崎重工社长称人形机器人难胜任工厂量产工作](#item-tech-news-9) ⭐️ 6.0/10
10. [日本放宽无驾驶座自动驾驶车标准：12 月 27 日起免装方向盘与踏板](#item-tech-news-10) ⭐️ 6.0/10
11. [中国发现针对 AI 开发环境的木马病毒，窃取凭据并盗用算力](#item-tech-news-11) ⭐️ 6.0/10
12. [Anthropic 为 Claude 推出可添加到主屏的自定义小组件](#item-tech-news-12) ⭐️ 5.0/10
13. [韩国“全民 AI”上线 12 天频出常识错误，三大企业追加训练整改](#item-tech-news-13) ⭐️ 5.0/10

**财经新闻**
1. [特朗普称美联储为美国最大敌人并施压降息](#item-finance-news-1) ⭐️ 7.0/10
2. [字节跳动海外微短剧应用 PineDrama 下载量突破一亿](#item-finance-news-2) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 称其 AI 已证明 BSD 猜想更强形式](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 9.0/10

OpenAI 宣布其内部 AI 成功证明了七大千禧年大奖难题之一的伯奇和斯温纳顿-戴尔（BSD）猜想的更强形式，相关结果已发布在 GitHub 上。距离该模型在 12 月 19 日提出较弱形式的证明仅隔 6 天，其在过程中还提出了两个新数学理论，其中一个独自横跨 4 篇配套长文。目前这两份证明仍需数学界的独立审查和验证，伦敦数学教授 Abhishek Saha 认为这显示出类似递归自我改进的迹象。

telegram · zaihuapd · 12月27日 13:53

**「背景」** 伯奇和斯温纳顿-戴尔猜想（BSD 猜想）是数学界著名的千禧年大奖难题之一，主要涉及椭圆曲线上有理点的问题。此前人工智能在高级数学证明领域的应用多局限于较小规模或特定子问题的验证。

**「影响」** 如果该证明经独立同行评审确认无误，将宣告数学史上重大难题的破解，并可能彻底改变人工智能在尖端科学研究与全自动数学理论创新中的应用前景。

**标签**: `#artificial intelligence`, `#mathematics`, `#openai`, `#research breakthrough`, `#machine learning`

---

<a id="item-tech-news-2"></a>
### [Asahi Linux 发布进展报告：Apple Silicon 硬件驱动持续推进](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 项目发布了最新进展报告，详细介绍了在 Apple Silicon 设备上运行 Linux 的技术里程碑和硬件驱动开发。报告涵盖了对各种底层硬件组件的逆向工程与驱动适配工作。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** 由于 Apple Silicon 芯片采用高度定制的苹果自研架构，缺乏公开的硬件规范文档，Asahi Linux 团队通过长期的逆向工程来为这些设备开发开源 Linux 驱动程序。

**「社区讨论」** 评论者对该项目的技术深度和详细的硬件剖析（如触觉引擎和触控板机制）给予了高度评价，将其视为宝贵的技术资料。同时，也有用户表示在 Touch ID 等功能完全支持之前，仍会持观望态度。

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Operating Systems`, `#Hardware Reverse Engineering`, `#Open Source`

---

<a id="item-tech-news-3"></a>
### [Anthropic 承认 Claude 桌面版内置设备检查模块并已关闭](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 8.0/10

Anthropic 工程师承认 Claude Desktop 曾内置名为 Umber Finch 的设备检查模块，用于在一项针对部分账号的测试中识别违反政策的账号农场与转售行为。离线测试显示该模块曾执行 153 次系统查询并生成含 136 个字段的硬件与环境信息报告。Anthropic 表示该模块未读取聊天内容，目前已关闭测试，并承诺未来若将其纳入防滥用机制将进一步说明工作方式。

hackernews · stefan\_ · 12月28日 02:32 · [社区讨论](https://news.ycombinator.com/item?id=51080837)

**「背景」** 桌面端与命令行 AI 应用程序通常需要平衡防滥用、反作弊需求与用户隐私之间的关系。客户端软件中包含未公开的检查逻辑或加密二进制文件时，往往会引发关于遥测透明度和数据收集范围的争议。

**「社区讨论」** 社区用户对通过加密二进制文件下发未公开检查逻辑的做法表示强烈担忧，认为这损害了软件的透明度与用户信任。也有评论指出，随着 AI 客户端工具深度集成系统环境，其潜在的安全风险与越权执行能力值得警惕。

**标签**: `#artificial intelligence`, `#software engineering`, `#security`, `#open source`

---

<a id="item-tech-news-4"></a>
### [JSON Huang：在 GPU 上解析 JSON 的算法探索](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

开发者 matthewmatthew 推出了名为 JSON Huang 的 GPU JSON 解析算法，并在 GitHub 上开源了相关实现库 pleasant。该系列文章详细阐述了 GPU 上的 JSON 解析策略、并行前缀和（parallel prefix sums）及性能优化方法，作者正致力于让该解析器在吞吐量和能效上超越 simdjson。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** 在图形处理器上解析结构化数据通常需要应对不规则的内存访问和复杂的控制流挑战，而并行前缀和则是实现并行计算中状态机扫描的重要基础算法。

**「影响」** 对于处理大规模数据批次的开发者而言，该算法展示了一条绕过 CPU 瓶颈、将自由格式 JSON 文档直接在 GPU 内存中进行分析的新途径，但其实际效益仍需权衡数据传输开销。

**「社区讨论」** 社区成员认为该算法对并行前缀和与状态机的结合做出了很好的解释，但同时指出，对于小文件而言，GPU 传输的开销可能会抵消并行带来的性能收益。

**标签**: `#GPU`, `#JSON`, `#Algorithms`, `#Performance`, `#Hardware`

---

<a id="item-tech-news-5"></a>
### [Google DeepMind 开始为 Gemini 模型部署密码分析防护](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) ⭐️ 7.0/10

Google DeepMind 宣布已开始为最新的 Gemini Carbon 和 Neon 模型部署专门的密码分析防护，并更新了生成式 AI 禁止使用政策，明确禁止利用模型削弱广泛使用的加密方案。DeepMind 预计这些防护措施只会影响极少数特定请求，开发者仍然可以使用 Gemini 进行代码迁移至后量子加密、安全审查、教学以及数学证明生成。公司承认该防护机制可能会产生误报并拒绝合法请求，目前正着手进行改进以减少此类误报。

telegram · zaihuapd · 12月27日 16:20

**「背景」** 随着人工智能在代码生成和安全分析领域的应用日益广泛，大语言模型在密码学相关任务中的安全边界和滥用风险逐渐受到重视。此前美国相关机构于 12 月 2 日呼吁加快向后量子加密迁移，促使业界在推进加密技术升级的同时加强对模型安全使用的规范。

**「影响」** 使用 Gemini 进行安全研究和代码迁移的开发者需要注意新政策对特定密码分析请求的限制，并在模型偶发误报时配合官方的后续改进进行调整。

**标签**: `#Artificial Intelligence`, `#Security`, `#Google DeepMind`, `#Cryptography`, `#AI Policy`

---

<a id="item-tech-news-6"></a>
### [Tinyapps.org：精选 Windows 与 Mac 平台的 1.44MB 以下极简软件目录](https://tinyapps.org/) ⭐️ 6.0/10

Tinyapps.org 是一个长期维护的软件目录，专门收录体积在 1.44MB 以下、可完整放进单张软盘的 Windows 与 Mac 应用程序。该网站近期引发了社区关注与怀旧讨论，并催生了一个将目录中约 200 款复古应用与网页端 Windows 模拟器相结合的项目。

hackernews · \_mpn\_ · 12月27日 13:45 · [社区讨论](https://news.ycombinator.com/item?id=51073734)

**「背景」** 1.44MB 的大小限制源于标准双面高密度 3.5 英寸软盘的容量，这在早期个人计算时代意味着可以将整个程序或安装程序独立携带在一张磁盘上。

**「影响」** 用户现在可以通过第三方网页模拟器直接在浏览器中运行目录中的经典应用，无需本地安装或配置复古硬件环境。

**「社区讨论」** 评论区充满了对早期调制解调器时代和 3.5 英寸软盘回忆的怀旧讨论，同时有社区成员分享了将数百款微型应用集成至浏览器模拟器的实践项目。

**标签**: `#software archiving`, `#legacy systems`, `#windows`, `#mac`, `#open source`

---

<a id="item-tech-news-7"></a>
### [Anthropic 工程师言论引发关于 AI 致命决策的辩论](https://twitter.com/nicodalporto/status/2137242152950452287) ⭐️ 6.0/10

Anthropic 工程师 Nico Dal Porto 在社交媒体上发表言论称，在某些情况下应当允许 AI 模型 Claude 做出致命决策，引发了 Hacker News 社区的激烈讨论。评论者对将生死决定权交予无法承担责任的软件提出了强烈质疑，并探讨了国防应用中的 AI 对齐与控制问题。

hackernews · rot33 · 12月27日 23:05 · [社区讨论](https://news.ycombinator.com/item?id=51079241)

**「背景」** 随着大语言模型在各领域的深入应用，其在军事和自动化决策中的边界与伦理约束成为了业界持续争论的焦点。

**「影响」** 这一公开讨论加剧了公众对 AI 军事化应用以及开发者在自主武器系统中划分伦理底线的担忧。

**「社区讨论」** Hacker News 评论者普遍认为软件本身不具备独立责任，并指出允许通用应用程序决定杀戮是越过底线的危险行为。另有观点提及，美国国防部此前曾因 Anthropic 坚持保留对模型的完全控制权而拒绝使用其模型。

**标签**: `#artificial intelligence`, `#AI alignment`, `#ethics`, `#defense tech`

---

<a id="item-tech-news-8"></a>
### [首尔大学教授疑研究设想外泄并宣布停用 Claude](https://www.yna.co.kr/view/AKR20261224165100017) ⭐️ 6.0/10

计算生物学家、首尔大学教授马丁·施泰内格近日宣布停用 Anthropic 的 AI 模型 Claude。他表示，自己此前输入模型中未公开的研究设想与近期收到的 Anthropic 员工邮件内容存在明显重叠，因而怀疑设想遭到外泄，不过他也承认无法证明两者存在因果关系。此外，他还批评该模型的安全防护机制频繁对正当的计算生物学研究造成干扰。

telegram · zaihuapd · 12月27日 08:45

**「背景」** AI 模型的隐私政策及用户输入数据的训练和存储方式一直备受学术界和企业界关注，研究人员在将未发表的学术创意或敏感数据输入第三方商业大模型时面临潜在的隐私风险。

**标签**: `#artificial intelligence`, `#data privacy`, `#anthropic`, `#computational biology`, `#ethics`

---

<a id="item-tech-news-9"></a>
### [川崎重工社长称人形机器人难胜任工厂量产工作](https://www.ft.com/content/b60effa4-4885-4f2b-856d-54e16a80b160) ⭐️ 6.0/10

川崎重工社长桥本康彦表示，人形机器人改变制造业的能力被高估，美中企业推动其承担工厂量产任务的竞赛“几乎毫无意义”，且迄今没有一个在量产中实际工作的例子。他认为开发者误以为通用机器人能在量产线上胜过专用硬件，川崎计划利用自身 58 年的机器人制造经验，在生产飞机、直升机和船舶的工厂中测试智能机器以提升效率，成熟后再向其他企业出售该技术。

telegram · zaihuapd · 12月27日 09:06

**「背景」** 近年来，随着人工智能与硬件技术的结合，多家美中科技及机器人企业纷纷加码通用人形机器人研发，并将其宣传为未来工厂自动化的重要方向。传统工业机器人则长期采用针对特定焊接、组装等任务优化的专用硬件形态。

**「影响」** 制造业企业在评估自动化投资时，可能需要重新审视人形机器人的实际效能与商业化周期，避免盲目跟风市场炒作而选择不适配的生产方案。

**标签**: `#robotics`, `#manufacturing`, `#hardware`, `#artificial intelligence`, `#industry analysis`

---

<a id="item-tech-news-10"></a>
### [日本放宽无驾驶座自动驾驶车标准：12 月 27 日起免装方向盘与踏板](https://claypier.com/mlit-driverless-vehicle-safety-standards) ⭐️ 6.0/10

日本国土交通省宣布自 12 月 27 日起修订车辆安全标准，对不设驾驶座的自动驾驶车辆免除方向盘、踏板和后视镜等装备要求。该豁免仅限手动驾驶速度不超过每小时 6 公里的车辆，且碰撞乘员保护标准的豁免仅适用于无驾驶座货车。此外，新规正式引入联合国 3 级和 4 级自动驾驶国际标准，要求其安全性不低于合格人类驾驶员，新型车与继续生产车型将分别于 2027 年 1 月 30 日和 2028 年 9 月起正式适用。

telegram · zaihuapd · 12月28日 02:34

**「背景」** 此前，日本的汽车安全法规一直严格要求车辆必须配备供人类驾驶员操作的方向盘、踏板及后视镜等传统物理控制部件。随着自动驾驶技术的发展，完全取消驾驶座的无人驾驶车辆在合规上面临法律障碍，迫使监管部门必须调整现行标准以适应无方向盘车型的商业化落地。

**「影响」** 相关自动驾驶技术企业和物流公司可以在日本合法部署不设驾驶座的无方向盘、无踏板货车及特定低速自动驾驶车辆，简化车辆硬件设计并加速无人化商业运营进程。

**标签**: `#autonomous vehicles`, `#regulation`, `#transportation`, `#artificial intelligence`

---

<a id="item-tech-news-11"></a>
### [中国发现针对 AI 开发环境的木马病毒，窃取凭据并盗用算力](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 6.0/10

中国国家计算机病毒应急处理中心等机构发现了一款针对 Windows 平台人工智能开发环境的木马病毒。该病毒伪装成系统服务，通过反调试等手段规避检测，可在后台长期驻留并运行 7 款挖矿程序挖掘 30 余个币种。同时，它还会窃取 Claude Code、Cursor IDE 等 AI 编程助手、多款即时通信软件以及 18 款浏览器中保存的登录凭据，对用户造成敏感信息泄露和算力被盗用的风险。

telegram · zaihuapd · 12月28日 06:00

**「背景」** 随着人工智能辅助编程工具的普及，开发者在本地环境中频繁配置和存储各类大模型与开发工具的登录凭据。这些高权限、高算力的开发终端往往成为恶意攻击者垂涎的目标，用于盗取凭据或利用闲置的 GPU/CPU 算力进行非法挖矿。

**「影响」** 使用 Windows 平台进行 AI 开发的工程师和组织面临敏感凭据泄露以及硬件算力被恶意挖矿占用的风险，建议相关用户排查开发环境中的异常系统服务与未知进程。

**标签**: `#Cybersecurity`, `#Artificial Intelligence`, `#Development Tools`, `#Malware`

---

<a id="item-tech-news-12"></a>
### [Anthropic 为 Claude 推出可添加到主屏的自定义小组件](https://www.wired.com/story/its-official-im-a-widget-guy-now-anthropic-claude/) ⭐️ 5.0/10

Anthropic 为 Claude 推出了基于 Artifacts 的自定义小组件功能，允许月费 20 美元起的付费用户在 iOS 和 Android 平台上生成并添加至手机主屏。实测表明该功能目前存在明显局限：在移动端生成单个组件需要长达 30 分钟，每个组件仅限连接一款应用，会消耗使用额度，且部分敏感应用遭到屏蔽。

telegram · zaihuapd · 12月27日 11:42

**「背景」** Claude 的 Artifacts 是一项用于生成和展示独立内容（如代码、文档或交互式界面）的功能。此前该功能主要用于网页端的内容呈现，此次更新将其扩展到了移动端的主屏小组件场景。

**「影响」** 对于付费用户而言，这一功能提供了一种将 AI 生成的内容直接置于手机桌面的新途径，但较长的生成时间和严格的应用限制可能会降低其实际可用性。

**标签**: `#Artificial Intelligence`, `#Mobile Apps`, `#Claude`, `#Anthropic`, `#User Interface`

---

<a id="item-tech-news-13"></a>
### [韩国“全民 AI”上线 12 天频出常识错误，三大企业追加训练整改](https://www.yna.co.kr/view/AKR20261227046500017?section=search) ⭐️ 5.0/10

韩国“全民 AI”自 12 月 15 日上线 12 天以来频繁出现常识推理错误，例如将 9.11 判为比 9.9 更大。开发该服务的 SK 电讯、KT 和 Kakao 已针对此类问题追加训练了 102 组同类问答数据，并补充了 1000 条韩国历史文化常识数据进行整改。

telegram · zaihuapd · 12月27日 12:55

**「背景」** 近年来，多国政府和本土科技巨头纷纷推进具有本土文化与语言特色的国家级或全民级人工智能服务。这类大模型在快速部署后面向广大公众开放，常因特定领域或基础常识数据的覆盖不足而在初期暴露实用性缺陷。

**「影响」** 此次整改促使相关开发企业补充了针对韩国本土历史文化及基础逻辑的训练数据，有助于提升该国家级 AI 服务在本地化应用中的准确性与可靠性。

**标签**: `#Artificial Intelligence`, `#Large Language Models`, `#AI Safety & Reliability`, `#South Korea`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普称美联储为美国最大敌人并施压降息](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 7.0/10

美国总统唐纳德·特朗普于 2026 年 12 月 28 日将美联储称为国家“最危险的敌人”，并重新要求大幅降低利率以匹配国际同行水平。

rss · CNBC Finance · 12月28日 02:29

**「背景」** 在特朗普此番言论发表之前，美联储于 2026 年 12 月 9 日将联邦基金利率目标区间上调至 4.00%至 4.25%，当时 11 月份美国通胀率仍维持在 3.7%的水平，高于美联储设定的 2%目标。

**标签**: `#Federal Reserve`, `#Interest Rates`, `#Monetary Policy`, `#U.S. Economy`, `#Government Spending`

---

<a id="item-finance-news-2"></a>
### [字节跳动海外微短剧应用 PineDrama 下载量突破一亿](https://www.theinformation.com/articles/bytedance-bets-microdramas-next-global-hit) ⭐️ 6.0/10

字节跳动旗下的海外微短剧应用 PineDrama 在 12 月下旬排在美国苹果免费 iPhone 应用榜第五位，且据应用情报公司 Sensor Tower 数据，截至今年 9 月其累计下载量已突破 1 亿次。

telegram · zaihuapd · 12月28日 01:49

**「背景」** PineDrama 于今年 1 月推出，采用每集 1 至 3 分钟、全剧免费并靠广告变现的模式，允许用户通过 TikTok 账号一键登录。

**标签**: `#ByteDance`, `#PineDrama`, `#Micro-dramas`, `#Streaming`, `#Global Market`

---
{% endraw %}
