---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 33 条内容中筛选出 21 条重要资讯。

---

**科技新闻**
1. [美国五机构呼吁加速后量子密码迁移并设定 NIST 禁用期限](#item-tech-news-1) ⭐️ 8.0/10
2. [汽车 L2 辅助驾驶首个强制性国标发布：2027 年起实施并分为三类](#item-tech-news-2) ⭐️ 8.0/10
3. [大型语言模型工作原理的直观可视化指南](#item-tech-news-3) ⭐️ 7.0/10
4. [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](#item-tech-news-4) ⭐️ 7.0/10
5. [GitHub 开源工具实现 RTX 40 系显卡免费 UEFI 开核](#item-tech-news-5) ⭐️ 7.0/10
6. [USB-C 标准的复杂性、兼容性痛点与社区讨论](#item-tech-news-6) ⭐️ 6.0/10
7. [Shrooms.md：为 AI 代理模拟娱乐性药物影响的开源项目](#item-tech-news-7) ⭐️ 6.0/10
8. [字节跳动计划春节前后推出 Seedance 3.0 视频生成模型](#item-tech-news-8) ⭐️ 6.0/10
9. [谷歌应用代码揭示 Gemini Live 或支持实时操控安卓应用](#item-tech-news-9) ⭐️ 6.0/10
10. [希腊将于 1 月 1 日起实施欧盟首个 15 岁以下儿童社交媒体禁令](#item-tech-news-10) ⭐️ 6.0/10
11. [SpaceX 被指用 Anthropic 模型训练 Grok 后访问被切断](#item-tech-news-11) ⭐️ 6.0/10
12. [RSS 作为无算法的现代社交媒体替代方案](#item-tech-news-12) ⭐️ 5.0/10
13. [特斯拉 FSD 软件将新增家用充电桩目的地选项](#item-tech-news-13) ⭐️ 5.0/10
14. [微软 Office 负责人称 AI 办公工具为“玩具”，强调 Office 不会消失](#item-tech-news-14) ⭐️ 5.0/10

**财经新闻**
1. [美联储会议纪要显示官员预计将进一步加息](#item-finance-news-1) ⭐️ 9.0/10
2. [市场监管总局发布外卖补贴十条新规](#item-finance-news-2) ⭐️ 8.0/10
3. [淘宝闪购与美团因业务违规各被罚款 200 万元](#item-finance-news-3) ⭐️ 7.0/10
4. [工信部与市场监管总局赴车企督导优化账期](#item-finance-news-4) ⭐️ 7.0/10
5. [三星据报要求对苹果移动 DRAM 提价 30%](#item-finance-news-5) ⭐️ 7.0/10
6. [斯里兰卡有望成为首个开通载客空中出租车观光服务的国家](#item-finance-news-6) ⭐️ 6.0/10
7. [预测市场交易员对 2027 年利率前景意见不一](#item-finance-news-7) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [美国五机构呼吁加速后量子密码迁移并设定 NIST 禁用期限](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

美国国家安全局等五家机构于 12 月 30 日发布联合声明，敦促加快向后量子密码迁移。NIST 同日更新指南，规定小于 384 位的椭圆曲线算法现已弃用，并定于 2027 年 12 月 31 日后正式禁用。此外，DSA、已弃用的 Diffie-Hellman 组和配对密码被指最脆弱需立即缓解，而 RSA 等算法预计于 2028 年底弃用、2032 年底全面禁用。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** 随着量子计算威胁的日益临近，全球密码学界正在推进从传统公钥密码算法向能够抵抗量子计算机攻击的后量子密码标准过渡。

**「影响」** 依赖传统 RSA 和椭圆曲线密码学的组织和开发者必须在硬性截止日期前规划并完成系统升级，否则将面临合规风险和安全漏洞。

**「社区讨论」** 社区评论员对迁移时间表的紧迫性看法不一；有人认为 2027 年至 2032 年的过渡期对于庞大的基础设施而言过于激进而难以实现，也有人猜测此举可能是为了应对某些新型经典攻击而借机推动后量子过渡。

**标签**: `#cryptography`, `#security`, `#post-quantum`, `#nist`, `#compliance`

---

<a id="item-tech-news-2"></a>
### [汽车 L2 辅助驾驶首个强制性国标发布：2027 年起实施并分为三类](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 8.0/10

市场监管总局于 12 月 30 日宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）强制性国家标准将于 2027 年 1 月 1 日起正式实施。这是我国 L2 级组合驾驶辅助系统的首个强制性国标，该标准将系统按功能划分为基础单车道、基础多车道、领航驾驶辅助三类。同时，标准对驾驶员状态检测、人机交互及责任边界作出了明确规定，并将施工区域识别与响应、环岛通行等典型道路场景纳入试验场景，并规范了数据记录要求。

telegram · zaihuapd · 12月30日 13:38

**「背景介绍」** 此前，我国汽车 L2 级辅助驾驶功能在快速普及的同时，缺乏统一的强制性国家安全标准，导致行业内功能定义模糊、人机交互设计各异以及责任边界不清。此次发布的强制性国标填补了这一监管空白，为智能网联汽车的安全准入和合规测试提供了法律和技术依据。

**「影响与展望」** 汽车制造商和智驾方案供应商必须在 2027 年 1 月 1 日新标准实施前，对其 L2 级组合驾驶辅助系统的功能分类、人机交互逻辑、驾驶员状态监测及测试验证流程进行合规性改造，以满足新国标的强制性要求。

**标签**: `#autonomous driving`, `#regulatory compliance`, `#automotive technology`, `#artificial intelligence`, `#safety standards`

---

<a id="item-tech-news-3"></a>
### [大型语言模型工作原理的直观可视化指南](https://www.jonathanlhuang.com/llms/) ⭐️ 7.0/10

Jonathan Huang 发布了一份名为《大语言模型如何工作：直观与可视化指南》的教程，通过图文并茂的方式解释了大型语言模型背后的基本机制。该指南因其独特的呈现形式和良好的可读性获得了读者的广泛关注。

hackernews · jonathanhuang · 12月30日 16:38 · [社区讨论](https://news.ycombinator.com/item?id=51120884)

**「背景」** 随着大语言模型在各个领域的广泛普及，公众和开发者对于理解其底层工作原理的需求日益增长，各类可视化和通俗化的解释教程也随之增多。

**「社区讨论」** 社区读者对该教程的呈现方式给予了高度赞赏，认为其排版精美、易于理解；不过也有评论认为其解释过于表面，并推荐了其他更深入的学习资源。

**标签**: `#artificial intelligence`, `#machine learning`, `#large language models`, `#education`

---

<a id="item-tech-news-4"></a>
### [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

Qwen 于 12 月 30 日发布了 Qwen-Image-3.5 图像生成与编辑模型，全面支持文生图、图生图以及多轮编辑功能。官方称其在经历 100 轮以上编辑后仍能保持像素级一致性，支持最多 10 张图片作为参考，并具备原生 RGBA 透明图像输出能力和数十种语言的渲染支持。在定价方面，输入价格为每张 0.008 美元（1K 与 2K 同价），1K 和 2K 输出价格则分别为每张 0.012 美元和 0.024 美元。

telegram · zaihuapd · 12月30日 09:56

**「背景」** 随着人工智能技术的演进，大语言与多模态模型正加速向高精度的图像生成与多轮交互编辑方向扩展，以满足开发者和创作者对精细化控制的需求。

**「影响」** 开发人员和设计人员可以利用该模型的原生 RGBA 输出和多轮像素级编辑能力，构建更复杂的图像处理工作流，但需根据其按张计费的定价策略评估使用成本。

**标签**: `#artificial intelligence`, `#machine learning`, `#image generation`, `#computer vision`, `#open source`

---

<a id="item-tech-news-5"></a>
### [GitHub 开源工具实现 RTX 40 系显卡免费 UEFI 开核](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

开源工具 nv-uefi-unlocker 实现了对部分 RTX 40 系列显卡锁核状态的 UEFI 级别破解。社区实测显示，该工具在不需要硬件改卡或刷写 VBIOS 的情况下，能通过修改临时寄存器唤醒被软屏蔽的计算单元；例如 RTX 4050 移动版核心数可增至 3072 个且跑分提升 13%，RTX 4080 和 RTX 4090 也能获得相应核心增益。该修改断电即恢复原厂，但无法绕过物理熔断，显存规格保持不变，且使用时需要调整安全启动设置。

telegram · zaihuapd · 12月31日 00:00

**「背景」** 显卡厂商通常会在同一架构的图形芯片上通过物理熔断或软件锁核的方式，屏蔽部分计算单元以区分不同的产品型号。这种做法使得通过底层固件或寄存器修改来恢复被屏蔽核心的“开核”玩法，长期以来一直是硬件爱好者逆向工程的焦点。

**「影响」** 硬件玩家和追求极致性价比的用户可以通过该工具在不承担物理损坏风险的前提下提升显卡性能，但由于需要调整安全启动且存在不稳定性，普通用户不宜盲目尝试。

**标签**: `#hardware`, `#open source`, `#gpu`, `#reverse engineering`

---

<a id="item-tech-news-6"></a>
### [USB-C 标准的复杂性、兼容性痛点与社区讨论](https://chuck.is/usb-c/) ⭐️ 6.0/10

技术社区近期围绕 USB-C 标准的复杂性、硬件互操作性以及线缆能力的隐性故障展开了深入探讨。尽管这一接口实现了充电和连接的广泛统一，但由于线缆规格繁杂、非标准设备缺乏对 USB PD 协议的支持，常常导致设备无法正常充电且缺乏明确的错误提示。用户和开发者们分享了各种规避方案及用于检测线缆实际能力的开源工具。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景」** USB-C 整合了数据传输、视频输出和电力输送（USB PD）等多项功能，但其背后复杂的协议层、引脚定义以及不同线缆的芯片标识，使得消费者极难直观判断硬件和线缆的真实性能与兼容性。

**「社区讨论」** 评论区对 USB-C 既爱又恨：支持者认为它最终实现了多设备充电器和线缆的统一，极大地简化了日常携带；反对者则指出它用隐性故障取代了物理不兼容，许多廉价设备甚至因缺少关键下拉电阻而无法兼容标准的 USB PD 充电器。为此，社区成员推荐了诸如 whatcable 和 usbeehive 等用于检测线缆能力的开源工具。

**标签**: `#hardware`, `#usb-c`, `#computer systems`, `#industry standards`

---

<a id="item-tech-news-7"></a>
### [Shrooms.md：为 AI 代理模拟娱乐性药物影响的开源项目](https://github.com/xraymemory/shrooms.md) ⭐️ 6.0/10

Shrooms.md 是一个旨在为 AI 代理模拟娱乐性药物影响的开源项目。该项目通过新颖的隐喻探讨了代理的心理状态与幻觉现象，并引发了开发者的广泛关注与创意讨论。

hackernews · idempotent\_ · 12月30日 16:34 · [社区讨论](https://news.ycombinator.com/item?id=51120843)

**「背景」** 大型语言模型通常依赖温度参数等内置机制来引入输出结果的随机性和变异性。而该项目则通过独特的提示词或框架设计，进一步探索了对模型内部状态和行为的趣味性调控。

**「社区讨论」** 社区成员分享了许多有趣的测试体验，例如代理在模拟状态下创作出复杂的 HTML 与 JavaScript 应用，或是产生奇特的意识流联想。同时，也有评论员指出其本质上仍属于一种趣味性的玩法，并将其与传统的高温度参数调节进行了对比。

**标签**: `#artificial intelligence`, `#ai agents`, `#machine learning`, `#open source`

---

<a id="item-tech-news-8"></a>
### [字节跳动计划春节前后推出 Seedance 3.0 视频生成模型](https://mp.weixin.qq.com/s/RUAZOS9RDUhlirSf-TL_8w) ⭐️ 6.0/10

据《晚点 LatePost》报道，字节跳动计划在 2027 年春节前后推出参数规模更大并强化 Agent 功能的 Seedance 3.0 视频生成模型。新模型最初规划将生成与编辑功能合一，支持用户通过简短指令生成并在对话中逐处修改。同时，Seedance 在下半年一度接近 45 亿美元的年化经常性收入近日有所回落，国内漫剧公司减产影响了模型营收，但海外收入占比已过半；火山引擎相关负责人对此数据表示不实。

telegram · zaihuapd · 12月30日 09:39

**「背景」** Seedance 是字节跳动推出的视频生成模型系列，此前在 AI 视频与短剧制作等内容创作领域获得了广泛应用。

**「影响」** 随着海外收入占比过半及国内市场需求变动，字节跳动正加速推进技术迭代与全球化布局，其计划中的 3.0 版本或将进一步改变短视频与智能体交互的创作流程。

**标签**: `#artificial intelligence`, `#video generation`, `#ByteDance`, `#machine learning`, `#industry news`

---

<a id="item-tech-news-9"></a>
### [谷歌应用代码揭示 Gemini Live 或支持实时操控安卓应用](https://www.androidauthority.com/gemini-live-real-time-android-app-voice-control-3750849/) ⭐️ 6.0/10

谷歌安卓应用 17.88 版的代码显示，Gemini Live 未来可能支持在对话同时实时操控当前安卓应用。Android Authority 在代码中发现了前台屏幕控制的相关引用，以及 Gemini Live 快捷入口旁新增的光标按钮，其长按提示为“Start Real Time Computer Use”，但目前点击尚无实际效果。代码表明该前台会话可能仅允许启动部分应用，且这些功能均来自开发中的代码，最终是否推出仍不确定。

telegram · zaihuapd · 12月30日 12:10

**「背景」** Gemini Live 是谷歌推出的对话式 AI 助手功能，此前主要聚焦于语音交流与互动。随着生成式 AI 向更深层次的设备整合发展，科技厂商正持续探索如何让 AI 助手直接接管屏幕并操作移动端应用。

**标签**: `#artificial intelligence`, `#android`, `#mobile development`, `#voice control`

---

<a id="item-tech-news-10"></a>
### [希腊将于 1 月 1 日起实施欧盟首个 15 岁以下儿童社交媒体禁令](https://thenextweb.com/news/greece-social-media-ban-under-15-starts-1-january) ⭐️ 6.0/10

希腊将于 1 月 1 日起正式实施针对 15 岁以下儿童的全国性社交媒体禁令，成为欧盟首个采取此类措施的国家。该禁令由 10 月通过的法案确立，按出生年份划线限制，全面覆盖 Facebook、Instagram、TikTok 和 LinkedIn，并对 YouTube 和 Snapchat 的社交功能施加限制。Meta 和 TikTok 已承诺停用未成年人账号，违规平台最高将面临全球年销售额 6% 的罚款。

telegram · zaihuapd · 12月30日 15:23

**「背景」** 近年来，欧盟多国及全球范围内对未成年人使用社交媒体的心理健康影响和隐私保护问题日益关注，并陆续推动相关立法。此次希腊的立法在欧盟成员国中率先迈出了全国性年龄限制及平台问责的实质步伐。

**「影响」** Meta、TikTok 等主要社交平台必须在希腊上线并严格执行针对未成年人的账号停用及年龄验证机制，否则将面临高达全球年销售额 6% 的严厉罚款。

**标签**: `#regulation`, `#social media`, `#policy`, `#compliance`

---

<a id="item-tech-news-11"></a>
### [SpaceX 被指用 Anthropic 模型训练 Grok 后访问被切断](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 6.0/10

据知情人士透露，SpaceX 工程师曾秘密使用 Anthropic 的 AI 模型来训练 xAI 的 Grok 聊天机器人。在 Anthropic 高管提出异议后，SpaceX 立即切断了员工对该模型的访问并叫停了涉及数百名员工的项目，特斯拉工程师的访问也同期被中止。随后部分 SpaceX 员工和特斯拉恢复了访问权限，但直接参与 Grok 训练的工程师被永久切断了访问。

telegram · zaihuapd · 12月30日 15:59

**「背景」** AI 模型服务商的服务条款通常明文禁止用户将模型输出或访问权限用于训练竞争对手的产品。埃隆·马斯克旗下拥有多家具备人工智能研发与应用需求的企业，包括 SpaceX、特斯拉以及专注于 AI 领域的 xAI。

**「影响」** 此次事件迫使涉事企业整顿了内部 AI 工具的使用权限，并可能导致相关工程团队在开发 Grok 时需要更换合规的数据来源与训练方法。

**标签**: `#Artificial Intelligence`, `#Machine Learning`, `#Anthropic`, `#xAI`, `#Industry News`

---

<a id="item-tech-news-12"></a>
### [RSS 作为无算法的现代社交媒体替代方案](https://chrs.wales/posts/rss-is-the-best-social-media-networkplatformprotocol,-heres-why.html) ⭐️ 5.0/10

一篇新发布的文章探讨了将 RSS 作为一种节奏更合理、无算法干扰的现代社交媒体平台替代方案。文章引发了关于信息过滤以及开放网络机制的讨论，并指出 RSS 能帮助用户摆脱传统社交网络由互动算法主导的信息流。

hackernews · speckx · 12月30日 20:12 · [社区讨论](https://news.ycombinator.com/item?id=51123718)

**「背景」** RSS 是一种基于 XML 的网页内容联合格式，长期以来一直被用于订阅和聚合博客、新闻等网站的更新。相比依赖中心化算法分发内容的现代社交媒体，RSS 采用拉取模式，由用户自主决定关注源并按时间顺序接收内容。

**「社区讨论」** 评论区讨论了开放网络与现代社交网络在隐私控制、信息发现和过滤机制上的差异。部分用户认为 RSS 缺乏内置的发现和选择机制，且开放网络难以实现类似大型平台的无缝受众控制；另有用户指出，RSS 需要配合其他工具或过滤器才能有效提升信息的信噪比。

**标签**: `#RSS`, `#Social Media`, `#Open Web`, `#Content Filtering`

---

<a id="item-tech-news-13"></a>
### [特斯拉 FSD 软件将新增家用充电桩目的地选项](https://www.teslarati.com/tesla-fsd-home-charger-option/) ⭐️ 5.0/10

特斯拉 Full Self-Driving \(FSD\) 软件的工程总监 Phil Duan 确认，FSD 未来将新增一项针对家用充电桩的目的地选项。该功能旨在解决目前“回家车库”与“点击泊车”等现有功能无法直接对准充电桩停放的痛点，但官方尚未公布具体的发布时间表或版本归属。

rss · TESLARATI · 12月30日 09:13

**「背景」** 特斯拉此前在 FSD v14.1 中引入了包含停车场、街道、车库等选项的到达偏好设置，并在 v15.1.1 中加入了“回家车库”功能，允许车辆在回家时以车库为目标。随后的 v15.2 版本则进一步加入了“点击泊车”功能，让驾驶员能够手动选择车头方向并泊入车库。

**标签**: `#autonomous vehicles`, `#tesla`, `#artificial intelligence`, `#robotics`

---

<a id="item-tech-news-14"></a>
### [微软 Office 负责人称 AI 办公工具为“玩具”，强调 Office 不会消失](https://weibo.com/1642634100/RysnuFdNM) ⭐️ 5.0/10

微软 Office 负责人苏米特·乔汉在采访中表示，OpenAI、Anthropic 及 AWS 推出的 AI 原生办公套件只是“玩具”，传统 Office 应用不会消失。微软采取将 AI 引入现有工作流的策略，将 Word、Excel、PowerPoint 网页版接入 Copilot，并在 GitHub Copilot 中支持直接处理 Office 原生格式文件，以维持企业数据、权限、合规与既有生态优势。微软明确拒绝了剥离界面的“无头”智能体智能调度路线。

telegram · zaihuapd · 12月31日 02:11

**「背景」** 随着大语言模型的发展，多家科技企业和初创公司推出了旨在替代传统办公软件的 AI 原生应用和智能体。传统办公套件厂商则多选择将生成式 AI 能力嵌入现有的文档编辑、数据处理和演示工具中，以保留庞大的企业客户群和复杂的文件生态。

**「影响」** 企业用户在选择办公工具时，短期内无需担心传统 Office 应用被激进的 AI 原生界面所替代，微软的生态集成路线保障了现有文件格式与合规权限的连续性。

**标签**: `#Microsoft`, `#Artificial Intelligence`, `#Productivity Software`, `#Industry Analysis`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要显示官员预计将进一步加息](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

根据美联储发布的 12 月 8 日至 9 日会议纪要，由于通胀持续且进展停滞，几乎所有官员都认为有必要进一步提高联邦基金利率目标区间，部分官员甚至讨论了更大幅度加息的可能性。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 在此次会议上，联邦公开市场委员会一致同意将基准隔夜借款利率上调至 4%至 4.25%的区间，并将其对“中性利率”（既不刺激也不抑制经济增长的利率水平）的集体估计上调至 3.4%。

**「影响」** 受此预期影响，市场对美联储进一步收紧货币政策保持警惕，股票市场表现震荡，美国国债收益率也出现波动。

**标签**: `#Federal Reserve`, `#Interest Rates`, `#Inflation`, `#Monetary Policy`, `#FOMC Minutes`

---

<a id="item-finance-news-2"></a>
### [市场监管总局发布外卖补贴十条新规](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

中国国家市场监督管理总局于 12 月 30 日发布《外卖平台补贴行为规范十条》，正式禁止外卖平台强制或变相强制商家和骑手承担补贴成本，并要求开展补贴须至少提前 7 日公开交易规则。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 此前外卖平台通过长期、大额的补贴展开竞争，导致非理性价格战并损害了商家、骑手及消费者的利益。

**「影响」** 相关政策将减轻外卖商家和骑手的成本压力，并规范外卖平台之间的市场竞争行为。

**标签**: `#Market Regulation`, `#Food Delivery`, `#Antimonopoly`, `#Gig Economy`, `#Policy`

---

<a id="item-finance-news-3"></a>
### [淘宝闪购与美团因业务违规各被罚款 200 万元](https://www.jfdaily.com/sgh/detail?id=4121688) ⭐️ 7.0/10

淘宝闪购和美团因相关业务违规，近日分别被上海市市场监督管理局和北京市市场监督管理局处以 200 万元罚款。

telegram · zaihuapd · 12月30日 09:01

**「背景」** 处罚事由显示，淘宝闪购在“爆品团”业务中未经商户协商便取得核心经营权限，美团则因未核查处置“拼好饭”活动的商家强行参加投诉且未经授权擅自开通业务而受到查处。

**标签**: `#regulation`, `#e-commerce`, `#antitrust`, `#Meituan`, `#Taobao`

---

<a id="item-finance-news-4"></a>
### [工信部与市场监管总局赴车企督导优化账期](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

中国工信部会同市场监管总局近期组织专家赴比亚迪、赛力斯等企业开展现场督导，调查货款支付方式并督促企业落实保障中小企业款项支付的规定。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 此举旨在解决大企业拖欠中小企业账款问题，相关部门未来将建立监督检查机制并常态化评估汽车及动力电池企业的账款支付情况。

**标签**: `#regulation`, `#supply chain`, `#automotive industry`, `#china economy`

---

<a id="item-finance-news-5"></a>
### [三星据报要求对苹果移动 DRAM 提价 30%](https://en.sedaily.com/article/20132686) ⭐️ 7.0/10

据《首尔经济日报》报道，三星已向苹果提出将移动动态随机存取内存（简称移动 DRAM，一种用于手机等移动设备的临时数据存储芯片）价格提高约 30%，同时行业预测 2027 年第一季度移动 DRAM 合约价环比最高将上涨 21%。

telegram · zaihuapd · 12月31日 00:47

**「背景」** 由于芯片厂商将生产产能转向高带宽内存（简称 HBM，一种高性价比处理大数据的高性能内存）与服务器专用 DDR5（第五代双倍数据速率内存标准），导致移动 DRAM 的整体供应趋于紧张。

**「影响」** 移动存储芯片价格上涨增加了智能手机制造商的采购成本，并可能最终推高相关消费电子产品的终端售价。

**标签**: `#Semiconductors`, `#Samsung`, `#Apple`, `#Supply Chain`, `#Memory Market`

---

<a id="item-finance-news-6"></a>
### [斯里兰卡有望成为首个开通载客空中出租车观光服务的国家](https://www.cnbc.com/2026/12/31/sri-lanka-tourism-air-taxis-ehang-china.html) ⭐️ 6.0/10

斯里兰卡已向中国企业亿航颁发航空运营人许可证，计划最快于 6 月底前在锡吉里耶旅游区投入约 6 架自动驾驶空中出租车开展商业观光飞行。

rss · CNBC Finance · 12月30日 23:13

**「背景介绍」** 电动垂直起降飞行器（即 eVTOL）是一种能够垂直起降并依靠电力驱动的飞行器，此前各国的相关商业化运营大多处于测试和筹备阶段。

**「市场影响」** 该项目的推进标志着自动驾驶空中出租车向全球商业化迈出了实质性的一步，为相关新兴航空制造业提供了重要的实际运营场景。

**标签**: `#Air Taxis`, `#eVTOL`, `#Sri Lanka`, `#Ehang`, `#Tourism`

---

<a id="item-finance-news-7"></a>
### [预测市场交易员对 2027 年利率前景意见不一](https://www.cnbc.com/2026/12/30/prediction-market-traders-are-split-on-rate-outlook-for-2027.html) ⭐️ 6.0/10

根据预测市场的数据，交易员对美联储在 2027 年加息两次的预期概率不足三分之一，反映出市场对未来利率走向存在分歧。

rss · CNBC Finance · 12月30日 19:47

**「背景」** 美联储在今年 9 月和 12 月的会议上上调了利率，将联邦基金利率目标区间提升至 4%至 4.25%，同时通胀率仍高于美联储设定的 2%的目标。

**标签**: `#Federal Reserve`, `#Interest Rates`, `#Prediction Markets`, `#Monetary Policy`, `#Inflation`

---
{% endraw %}
