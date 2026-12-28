---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 35 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [OpenAI 称其 AI 系统已证明 BSD 猜想更强形式](#item-tech-news-1) ⭐️ 9.0/10
2. [Anthropic 承认在 Claude 桌面版中植入并关闭设备检查模块](#item-tech-news-2) ⭐️ 8.0/10
3. [Nvidia 占全球 EUV 光刻机产能份额从 2023 年的 1% 跃升至 6-9%](#item-tech-news-3) ⭐️ 7.0/10
4. [SHA-512 新碰撞攻击研究](#item-tech-news-4) ⭐️ 7.0/10
5. [人工智能集中化与企业门槛的社会隐忧](#item-tech-news-5) ⭐️ 6.0/10
6. [使用静态网站生成器发布 Git 仓库](#item-tech-news-6) ⭐️ 6.0/10
7. [编码助手如何改变软件工程中的技术债处理方式](#item-tech-news-7) ⭐️ 6.0/10
8. [首尔大学教授疑研究设想外泄并宣布停用 Claude](#item-tech-news-8) ⭐️ 6.0/10
9. [川崎重工社长称人形机器人难以胜任工厂量产工作](#item-tech-news-9) ⭐️ 6.0/10
10. [NASA 准备将 Artemis III 的 SLS 短堆叠运至 39B 发射台](#item-tech-news-10) ⭐️ 5.0/10
11. [Anthropic 为 Claude 推出可添加到主屏的自定义小组件](#item-tech-news-11) ⭐️ 5.0/10
12. [韩国“全民 AI”上线 12 天频出常识错误，三大企业追加训练整改](#item-tech-news-12) ⭐️ 5.0/10

**财经新闻**
1. [特朗普拒绝签署芯片出口管制法案，将于 2027 年 1 月 1 日自动生效](#item-finance-news-1) ⭐️ 9.0/10
2. [特朗普抨击美联储为最大敌人并要求降息](#item-finance-news-2) ⭐️ 8.0/10
3. [国家卫健委主任回应“国家喊你减肥”走红](#item-finance-news-3) ⭐️ 5.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 称其 AI 系统已证明 BSD 猜想更强形式](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 9.0/10

OpenAI 宣布其内部 AI 系统已成功证明伯奇和斯温纳顿-戴尔猜想（BSD 猜想）的更强形式，相关结果已发布在 GitHub 上。该证明距离其于 12 月 19 日提出较弱形式的证明仅隔 6 天，模型在过程中还提出了两个新数学理论，其中一个理论包含 4 篇配套长文。目前这两份证明仍处于需要独立审查和验证的阶段。

telegram · zaihuapd · 12月27日 13:53

**「背景」** 伯奇和斯温纳顿-戴尔猜想（BSD 猜想）是数学界著名的七大千禧年大奖难题之一，长期以来备受数学界关注。此前人工智能在高级数学推理和复杂猜想证明方面的应用仍处于探索阶段。

**「影响」** 伦敦数学教授 Abhishek Saha 指出，该模型在证明过程中展现出类似递归自我改进的迹象，这标志着 AI 在解决长期未解的复杂数学问题上取得了潜在的重大进展。

**标签**: `#Artificial Intelligence`, `#Mathematics`, `#OpenAI`, `#Research`

---

<a id="item-tech-news-2"></a>
### [Anthropic 承认在 Claude 桌面版中植入并关闭设备检查模块](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 8.0/10

Anthropic 承认在其 Claude 桌面版中针对部分账号测试了一款名为 Umber Finch 的设备检查模块，该模块在离线测试中会收集硬件身份识别、系统语言、安全启动状态以及监听端口等大量设备信息。相关人员表示，该测试旨在识别违反政策的账号农场与权限转售行为，且未读取用户的聊天内容，目前该测试已被关闭。此前，该模块因包含无法本地解密的加密二进制文件而引发了关于隐私与透明度的争议。

hackernews · stefan\_ · 12月28日 02:32 · [社区讨论](https://news.ycombinator.com/item?id=51080837)

**「背景」** 随着人工智能助手及其命令行工具的普及，厂商常需采取防滥用和安全措施来防范未授权的 API 访问及账号转售。然而，在客户端软件中集成隐蔽且高度加密的二进制检查模块，往往会引发用户对数据隐私及软件透明度的担忧。

**「影响与兼容性」** 虽然 Anthropic 已经关闭了该测试，但由于其此前通过加密二进制文件在后台收集设备指纹，技术社区对 AI 服务提供商的信任度以及客户端软件的审计透明度产生了强烈质疑。

**「社区讨论」** 社区讨论主要集中在对隐蔽加密二进制文件的不满上。评论指出，由于该模块使用无法本地解姆的加密代码并向服务器回传数据，即使官方声明未收集聊天内容，这种缺乏透明度的做法也引发了用户对 AI 客户端安全边界的担忧。

**标签**: `#artificial intelligence`, `#security`, `#software engineering`, `#privacy`, `#anthropic`

---

<a id="item-tech-news-3"></a>
### [Nvidia 占全球 EUV 光刻机产能份额从 2023 年的 1% 跃升至 6-9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

根据 Epoch AI 的数据分析，Nvidia 对全球极端紫外光刻（EUV）产能的占用比例从 2023 年的 1% 激增至 6-9%。这一显著增长凸显了人工智能硬件需求爆发背后的实体制造业规模与供应链集中度。目前全球先进制程芯片的生产高度依赖少数关键光刻设备。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** 极端紫外光刻（EUV）是制造尖端半导体芯片不可或缺的高精度光刻技术，目前全球主要先进制程高度依赖荷兰阿斯麦（ASML）等极少数企业的供应能力。

**「社区讨论」** 评论者对全球芯片制造集中于单一荷兰供应商的产业链脆弱性表示担忧，并讨论了未来硅片制造边际成本趋零后，计算瓶颈可能转向能源与散热的远期设想。

**标签**: `#Hardware`, `#Artificial Intelligence`, `#Semiconductors`, `#Supply Chain`

---

<a id="item-tech-news-4"></a>
### [SHA-512 新碰撞攻击研究](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

一项最新的学术研究展示了针对精简轮数变体 SHA-512 碰撞攻击的显著进展，将 38 轮版本的攻击复杂度大幅降低，而完整的 80 轮算法仍然保持安全。研究指出新方法同样适用于 38 到 39 轮的 SHA-256。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** SHA-512 是一种密码学散列函数，包含完整的 80 轮运算。在密码分析中，研究人员常通过攻击较少轮数的精简版算法来评估密码结构的安全性。

**「社区讨论」** 评论指出，虽然完整的 80 轮 SHA-512 远未被破解，且 38 轮攻击与实际完整版本仍有很大差距，但攻击复杂度的快速下降和 38 轮之后的断崖式难度增长仍引起了广泛关注。

**标签**: `#cryptography`, `#security`, `#sha-512`, `#research`

---

<a id="item-tech-news-5"></a>
### [人工智能集中化与企业门槛的社会隐忧](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 6.0/10

一篇观点文章及相关社区讨论探讨了人工智能技术集中化、企业把关以及独立性面临的社会影响。评论者指出，未来高水平研究可能仅局限于少数美国企业内部，普通民众获取有用 AI 工具的权限或将受限。同时，社区成员对追求技术独立与应对大厂规则的方式展开了辩论。

hackernews · joshstrange · 12月27日 15:02 · [社区讨论](https://news.ycombinator.com/item?id=51074546)

**「背景」** 随着前沿人工智能模型对算力与资金的要求不断提高，技术逐渐向少数科技巨头集中，引发了外界对技术门槛抬高和公众获取权限受限的担忧。

**「社区讨论」** 评论者对未来普通人能否继续利用先进 AI 工具表示担忧，并讨论了追求独立性而非单纯平等的可行性。作者本人也现身评论区，表示文章删减了关于前沿模型应纳入公共领域的深入探讨。

**标签**: `#artificial intelligence`, `#technology industry`, `#ethics`, `#society`

---

<a id="item-tech-news-6"></a>
### [使用静态网站生成器发布 Git 仓库](https://simonwillison.net/2026/Dec/27/git-repos-static/) ⭐️ 6.0/10

Alex Chan 将其公开项目从 GitHub 迁移到了自建的静态托管服务。该方案利用了 Git 的“哑协议（dumb protocol）”，通过普通的 HTTP 静态文件服务来支持只读 Git 仓库的访问。这是一种摆脱商业平台依赖、实现去中心化发布的实用技术方案。

rss · Simon Willison · 12月27日 12:25

**「背景」** Git 的“哑协议”允许客户端仅通过标准的 HTTP 文件获取操作来克隆或拉取仓库，而不需要在服务器上运行专门的 Git 守护进程或动态后端。

**标签**: `#git`, `#open-source`, `#static-site-generator`, `#self-hosting`

---

<a id="item-tech-news-7"></a>
### [编码助手如何改变软件工程中的技术债处理方式](https://simonwillison.net/2026/Dec/27/hn-51072289/) ⭐️ 6.0/10

Simon Willison 分享了使用编码助手的心得，指出这类工具显著降低了重构和处理技术债务的摩擦。过去开发者往往为了短期优势而积累技术 debt 并推迟清理，现在只需几分钟就能向 AI 发出重构方法、更新测试与文档的提示并审核结果。

rss · Simon Willison · 12月27日 10:05

**「背景」** 传统软件开发中，重构通常需要手动修改大量相关的代码、测试和文档，这使得开发者对技术债务的容忍度往往较高。编码助手的普及通过自动化这类繁琐的修改流程，改变了日常开发中权衡技术债的成本计算方式。

**「影响」** 开发者可以更频繁地清理技术债务，而不必承担过去手动重构所需的大量时间和精力成本。

**标签**: `#coding-agents`, `#technical-debt`, `#software-engineering`, `#ai-assisted-development`

---

<a id="item-tech-news-8"></a>
### [首尔大学教授疑研究设想外泄并宣布停用 Claude](https://www.yna.co.kr/view/AKR20261224165100017) ⭐️ 6.0/10

计算生物学家、首尔大学教授马丁·施泰内格近日宣布停止使用 Anthropic 的 AI 模型 Claude。此前，他将未公开的研究设想输入给 Claude，随后却收到了 Anthropic 员工发来的包含相关内容的电子邮件。施泰内格表示两者内容存在明显重叠，但他也承认无法证明其中存在直接的因果关系，并同时批评 Anthropic 的安全防护频繁干扰其正当的计算生物学研究。

telegram · zaihuapd · 12月27日 08:45

**「背景」** 大语言模型服务商通常会收集用户的输入数据用于模型改进和训练，这引发了学术界和企业对于未公开研究成果、商业机密以及知识产权泄露的担忧。

**「影响」** 这一事件促使科研人员和机构更加谨慎地评估在商业 AI 平台上输入敏感或未发表研究设想的风险，并推动对 AI 数据隐私保护政策的审视。

**标签**: `#artificial intelligence`, `#privacy`, `#anthropic`, `#claude`, `#research ethics`

---

<a id="item-tech-news-9"></a>
### [川崎重工社长称人形机器人难以胜任工厂量产工作](https://www.ft.com/content/b60effa4-4885-4f2b-856d-54e16a80b160) ⭐️ 6.0/10

川崎重工社长桥本康彦表示，人形机器人改变制造业的能力被高估，其实际前景远未确定。他认为美中企业推动人形机器人承担工厂量产任务的竞赛“几乎毫无意义”，并指出迄今没有一个在量产中实际工作的例子。川崎计划将其 58 年的机器人制造经验应用于生产飞机、直升机和船舶的自家工厂，测试智能机器以提升效率，随后再向其他企业出售这项技术。

telegram · zaihuapd · 12月27日 09:06

**「背景」** 长期以来，工业自动化主要依赖针对特定焊接、搬运或装配任务优化的专用机械臂和自动化设备。近期，多家中美科技与机器人企业开始尝试将具备通用操作能力的人形机器人引入工厂环境，引发了市场对通用人形机器人可能取代传统工业机器人的讨论。

**「影响」** 制造企业在评估自动化投资时，可能会重新审视通用人形机器人与专用硬件的性价比及成熟度，短期内或将减少对尚处于概念阶段的人形机器人的盲目跟风，转而注重已验证的专用生产设备。

**标签**: `#robotics`, `#manufacturing`, `#automation`, `#artificial intelligence`, `#industry news`

---

<a id="item-tech-news-10"></a>
### [NASA 准备将 Artemis III 的 SLS 短堆叠运至 39B 发射台](https://www.nasaspaceflight.com/2026/12/sls-short-stack-39b-testing-artemis-iii/) ⭐️ 5.0/10

NASA 计划于 12 月 28 日将 Artemis III 太空发射系统（SLS）火箭的“短堆叠”构型运送至 39B 发射台，以进行核心级加注测试。此次测试旨在验证经过重新设计和制造的快速断开硬件，该硬件此前在前两次任务中曾发生氢气泄漏。短堆叠构型仅包含芯级和双固体火箭助推器，暂未安装上层级或猎户座飞船。

rss · NASASpaceflight · 12月28日 04:44

**「背景」** Artemis I 和 Artemis II 任务中的尾部服务桅杆脐带接口曾遭遇氢气泄漏问题，NASA 随后自 4 月起对相关快速断开硬件展开了重新设计。Artemis III 任务将停留在近地轨道，因此无需常规的上层级，而是计划以间隔段（spacer）替代中间低温推进级（ICPS）。

**标签**: `#aerospace`, `#hardware`, `#nasa`, `#artemis`

---

<a id="item-tech-news-11"></a>
### [Anthropic 为 Claude 推出可添加到主屏的自定义小组件](https://www.wired.com/story/its-official-im-a-widget-guy-now-anthropic-claude/) ⭐️ 5.0/10

Anthropic 为 Claude 推出了基于 Artifacts 的自定义小组件功能，允许用户请求生成可直接添加到手机主屏幕的组件。该功能目前在 iOS 和 Android 平台上处于测试阶段，仅面向月费 20 美元及以上的付费用户开放。实际试用表明，移动端生成单个组件约需 30 分钟，且存在每个组件仅能连接一款应用、消耗使用额度以及部分敏感应用被屏蔽等限制。

telegram · zaihuapd · 12月27日 11:42

**「背景」** 在此之前，Claude 的 Artifacts 功能主要用于在网页端和应用内实时生成并渲染代码、文档或可视化内容。本次更新将这一交互形式延伸到了移动端的主屏幕小组件场景中。

**「影响」** 付费用户现在可以通过自然语言定制专属的手机主屏小组件，但较长的生成时间和额度消耗意味着用户在频繁使用时需要权衡成本。

**标签**: `#Artificial Intelligence`, `#Mobile Applications`, `#User Interface`, `#Product Update`

---

<a id="item-tech-news-12"></a>
### [韩国“全民 AI”上线 12 天频出常识错误，三大企业追加训练整改](https://www.yna.co.kr/view/AKR20261227046500017?section=search) ⭐️ 5.0/10

韩国科学技术信息通信部称，“全民 AI”自 12 月 15 日上线 12 天以来频频出现常识推理错误，SK 电讯、KT 和 Kakao 已启动追加模型训练等整改措施。针对诸如将 50 米距离建议步行以及误判“9.11 比 9.9 大”等典型错误，开发团队已追加训练 102 组同类问答数据，并补充了 1000 条针对韩国历史文化类的常识数据。

telegram · zaihuapd · 12月27日 12:55

**「背景」** 大语言模型在缺乏针对特定本地文化、历史或基础数学逻辑的充分对齐与训练时，常会在基础常识推理上出现偏差。随着各国推进主权 AI 或国家级公共 AI 服务，如何确保模型输出符合本地实际常识和逻辑已成为技术落地的重要挑战。

**「影响」** 此次事件促使韩国三大涉事企业通过补充本地历史文化及同类问答数据来修正模型行为，相关开发者在部署面向公众的大规模 AI 服务时需更加重视本地化常识和基础逻辑的对齐测试。

**标签**: `#artificial intelligence`, `#machine learning`, `#ai safety`, `#industry news`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普拒绝签署芯片出口管制法案，将于 2027 年 1 月 1 日自动生效](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 9.0/10

美国总统特朗普表示拒绝签署《2026 年出口管制现代化法案》，但决定不予否决，该法案将于 2027 年 1 月 1 日自动成为联邦法律，全面收紧对华人工智能芯片、云计算租赁及半导体设备的出口限制。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华芯片限制主要依靠商务部的行政规则，总统及行政部门拥有较大的自由裁量权，新法案则直接将相关性能门槛和管制措施写入了联邦法律。

**「影响」** 该法案将对英伟达、ASML 等半导体及人工智能企业产生重大合规约束，限制其顶级 AI 芯片对华出口并封堵远程算力租赁等规避路径。

**标签**: `#Semiconductors`, `#Export Controls`, `#US-China Relations`, `#Artificial Intelligence`, `#Regulatory Policy`

---

<a id="item-finance-news-2"></a>
### [特朗普抨击美联储为最大敌人并要求降息](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 8.0/10

美国总统唐纳德·特朗普将美联储称为国家最危险的敌人，并再次公开施压要求降低利率。

rss · CNBC Finance · 12月28日 02:29

**「背景」** 在特朗普发出此番言论之前，美联储于 2026 年 12 月 9 日的会议上将联邦基金利率上调 25 个基点至 4.00%至 4.25%的区间，当时 11 月的通胀率为 3.7%，高于美联储 2%的目标。

**标签**: `#Federal Reserve`, `#Interest Rates`, `#Monetary Policy`, `#Economy`

---

<a id="item-finance-news-3"></a>
### [国家卫健委主任回应“国家喊你减肥”走红](https://news.china.com/socialgd/10000169/20261227/50090649.html) ⭐️ 5.0/10

国家卫健委主任雷海潮在 12 月 26 日播出的央视节目中表示，他没想到此前源自两会记者会的“国家喊你减肥”会成为社交媒体热搜。该倡议旨在通过为期约三年的“体重管理年”活动提高公众体重管理意识，以预防心脑血管病和糖尿病等慢性病。

telegram · zaihuapd · 12月28日 04:30

**「背景」** 中国国家卫健委等 16 个部门于 2024 年联合启动了“体重管理年”活动，旨在通过改善体重控制来降低慢性病发病率并减少相关医疗支出。

**标签**: `#public health`, `#healthcare policy`, `#demographics`, `#chronic disease`

---
{% endraw %}
