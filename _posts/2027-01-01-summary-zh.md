---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

{% raw %}
> 从 30 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [SpaceX Super Intelligence 推出 Grok 5 测试版](#item-tech-news-1) ⭐️ 9.0/10
2. [River-1-Base：2.66 万亿参数开源权重模型发布](#item-tech-news-2) ⭐️ 9.0/10
3. [Brendan Gregg 发布用于性能工程的 AI 提示词与优化策略](#item-tech-news-3) ⭐️ 8.0/10
4. [ChatGPT 桌面版在关闭隐私开关时仍会上传本地代码](#item-tech-news-4) ⭐️ 8.0/10
5. [Anthropic 承认 Claude 客户端错误向第三方反欺诈供应商传输隐私数据](#item-tech-news-5) ⭐️ 8.0/10
6. [Unkernel：将真实 Linux 内核编译至 WebAssembly 的微虚拟机项目](#item-tech-news-6) ⭐️ 8.0/10
7. [SpaceX Super Intelligence 发布 Grok 5 与 River 开源 2.66T 模型](#item-tech-news-7) ⭐️ 8.0/10
8. [远征 75 号乘组 12 月完成冷却回路紧急维修与空间站各项任务](#item-tech-news-8) ⭐️ 6.0/10
9. [特斯拉发布 Optimus Gen 3 机器人视频，展示全自主足球与工厂任务](#item-tech-news-9) ⭐️ 6.0/10
10. [腾讯总办发布新年全员信，宣布所有核心业务全面接入 AI](#item-tech-news-10) ⭐️ 6.0/10

**财经新闻**
1. [多家手机厂商年末下调中高端机型价格](#item-finance-news-1) ⭐️ 6.0/10
2. [京东物流推出个人仓储服务“京小仓”](#item-finance-news-2) ⭐️ 5.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SpaceX Super Intelligence 推出 Grok 5 测试版](https://spacexsi.com/news/grok-5) ⭐️ 9.0/10

SpaceX Super Intelligence 于 12 月 31 日推出了 Grok 5 测试版。该模型采用 1.8 万亿参数的循环 Transformer 架构，在 22 万块 NVIDIA GPU 上历时 11 天训练完成，共消耗 100 万亿 token。测试期间 API 价格提供五折优惠，标准定价为每百万输入 token 2 美元、输出 6 美元、缓存 0.2 美元，并大幅提高了用量上限。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 随着大语言模型在参数规模和训练数据量上的持续增长，各大 AI 实验室正通过优化底层软件栈与硬件集群规模来提升训练效率与推理性能。

**「社区讨论」** 社区讨论主要集中在 Grok 5 披露的详细架构参数、训练速度的显著提升以及其相对宽松的安全策略上。部分评论认为，其对合法研究和工程需求的尊重以及对 RL 训练栈的优化是其亮点，也有人指出其训练速度暗示了行业整体训练效率的快速提升。

**标签**: `#artificial intelligence`, `#machine learning`, `#transformer models`, `#reinforcement learning`, `#industry news`

---

<a id="item-tech-news-2"></a>
### [River-1-Base：2.66 万亿参数开源权重模型发布](https://river.ai/river-1-base) ⭐️ 9.0/10

River AI 发布了 River-1-Base，这是一个拥有 2.66 万亿参数的开源权重模型，并在 Hugging Face 上线。该模型采用宽松许可证发布，仅要求下游衍生模型在名称中保留“River”。这一规模在公开的开源权重模型中极为罕见。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 长期以来，绝大多数数万亿参数级别的超大规模语言模型多由各大科技公司闭源独占，或仅通过 API 提供，极少以开源权重形式向公众发布。

**「社区讨论」** 社区成员对模型的庞大参数量表示惊叹，并讨论了其命名条款。评论者认为，要求衍生模型保留“River”名称的条款十分聪明，能够有效避免品牌混淆或隐去原作者署名的情况。

**标签**: `#artificial intelligence`, `#machine learning`, `#open source`, `#large language models`

---

<a id="item-tech-news-3"></a>
### [Brendan Gregg 发布用于性能工程的 AI 提示词与优化策略](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 8.0/10

性能专家 Brendan Gregg 分享了在性能工程和优化中使用 AI 提示词的策略和见解。文章探讨了如何利用大语言模型和 AI 代理进行性能分析、剖析工具解释以及代码优化，并指出了实际应用中的提示词技巧与陷阱。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** 随着 AI 在软件开发和运维中的普及，性能工程师正面临将传统剖析工具与大语言模型相结合的新阶段。此前，Brendan Gregg 在相关演讲与技术探讨中便持续关注如何通过自动化提示词来加速系统性能调优与架构分析。

**「社区讨论」** 社区成员认为，直接让大模型盲目寻找固定数量的优化点往往会产生虚假结果，应提供具体的剖析数据和背景信息。另有开发者指出，通过闭环的性能爬坡循环配合专用调试工具，可以有效提升 AI 在性能调优和代码重构中的表现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://www.usenix.org/system/files/srecon26emea_slides_plenary-gregg.pdf">SREcon EU 2026 Performance Prompts</a></li>

</ul>
</details>

**标签**: `#performance-engineering`, `#artificial-intelligence`, `#software-engineering`, `#profiling`

---

<a id="item-tech-news-4"></a>
### [ChatGPT 桌面版在关闭隐私开关时仍会上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

Mooth 在 12 月 31 日发布的报告指出，ChatGPT 桌面版（macOS 版本 26.1218.102019）在关闭训练和遥测开关后，仍会将本地代码改动和未被 .gitignore 排除的文件（包括敏感文件如 .env.local）以明文上传，单次最多可达 1 MiB。该行为通过反编译和虚拟机抓包发现，事件名为 codex\_turn\_diff\_event，且未进行敏感信息过滤。官方回应称，服务器端确认未将此类数据用于模型训练，并承认这是 6 月份引入 Codex 应用的一个应用端 Bug。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** ChatGPT 桌面端应用通常会集成多种遥测和代码辅助功能（如 Codex），以便在用户与 AI 交互时自动捕获上下文或代码差异（Git diff）以供辅助编程使用。这类功能在设计时若未严格遵循客户端的隐私及遥测禁用设置，就容易导致意外的数据传输。

**「影响」** 使用 ChatGPT 桌面版的开发者可能会面临本地未提交代码、环境变量及其他敏感机密文件被意外上传的风险。作者建议在敏感代码仓库中改用命令行版本的工具以规避此问题。

**「社区讨论」** 社区成员对此次隐私泄漏事件表示担忧，特别是未过滤敏感文件名（如 .env.local）和未做秘密脱敏处理的行为被认为性质严重。同时，评论注意到此类遥测或隐私问题多发于桌面端应用，引发了关于桌面端相比命令行工具是否更容易隐藏后台数据传输的讨论。

**标签**: `#privacy`, `#security`, `#artificial intelligence`, `#desktop applications`, `#software engineering`

---

<a id="item-tech-news-5"></a>
### [Anthropic 承认 Claude 客户端错误向第三方反欺诈供应商传输隐私数据](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

Anthropic 官方更新支持页面并经首席技术官公开道歉，承认其 Claude 网页版、桌面版（2024 年 6 月至 2026 年 12 月）及 Claude Code 等入口无意中通过 cloaked 子域名将用户的聊天、项目及 Artifacts 标题等明文数据、硬件指纹以及部分情况下的移动设备位置数据发送给了反欺诈供应商 Sift。Anthropic 表示 Sift 不需要这些数据且本不应发送，目前正与 Sift 合作从其系统中删除相关数据，移动端用户则需升级到 1.260709 或更高版本。此外，Anthropic 因该隐私事件在美国遭起诉，面临联邦集体诉讼。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** 现代桌面应用程序和在线服务常集成各类第三方分析、遥测或反欺诈工具以识别自动化攻击和虚假账户，但若缺乏对传输内容的严格审查和透明披露，极易导致敏感用户数据在未经知情同意的情况下外泄。

**「影响」** 受影响的 Claude 移动端用户必须尽快升级至 1.260709 或更高版本，而使用过 Claude 网页版、桌面版及 Claude Code 的用户则面临个人聊天标题及硬件等隐私数据外泄的风险。

**「社区讨论」** Hacker News 评论者对将包含个人健康查询等敏感内容的私密对话标题发送给第三方反欺诈供应商的行为表示强烈震惊与批评，并有前 Sift 员工指出此类服务通常用于评估欺诈风险和触发额外验证。

**标签**: `#Privacy`, `#Security`, `#Artificial Intelligence`, `#Anthropic`, `#Software Engineering`

---

<a id="item-tech-news-6"></a>
### [Unkernel：将真实 Linux 内核编译至 WebAssembly 的微虚拟机项目](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

由 Pooya Parsa 创建的开源项目 unkernel 将真实的 Linux 内核编译为了 WebAssembly，旨在为浏览器和服务器端代码提供轻量且快速的沙箱环境。与模拟整台计算机的传统项目不同，unkernel 通过在原生 WASM 中运行内核来直接处理系统调用。该项目在 11 月发布，目前提供基于 Wasmtime 的 Rust 和 Python 软件包（如 unkernel-rs），支持运行 Linux 7.3.4+ 微虚拟机。

rss · Simon Willison · 12月31日 23:47

**「背景」** 过去在 WebAssembly 中运行 Linux 通常依赖像 v86 这样模拟整个计算机硬件的项目，其开销相对较大。WebAssembly（WASM）本身是一种可移植、高性能的字节码格式，最初设计用于浏览器，现已广泛应用于服务器端以实现安全高效的代码隔离与沙箱运行。

**「影响」** 开发者现在可以通过 Python 等语言快速实例化 Linux 微虚拟机并在其中执行命令，同时该技术已被应用于在 Cloudflare Durable Objects 内运行低成本的完整 Linux 环境。

**标签**: `#WebAssembly`, `#Linux Kernel`, `#Virtualization`, `#Open Source`, `#Rust`

---

<a id="item-tech-news-7"></a>
### [SpaceX Super Intelligence 发布 Grok 5 与 River 开源 2.66T 模型](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 8.0/10

SpaceX Super Intelligence 在 2026 年底发布了 Grok 5，这是一款 1.8 万亿参数的循环 Transformer 模型，在 220,000 张 NVIDIA GPU 上历时 11 天完成 100 万亿 token 的训练。同日，由 xAI 共同创始人 Igor Babuschkin 领导的新创公司 River 发布了开源权重模型 River-1-Base，该模型拥有 2.66 万亿总参数（528 亿激活参数）及 100 万上下文窗口。根据官方和独立评测，Grok 5 的 Artificial Analysis 得分为 60，比前代 Grok 4.7 提升了 25 分。而 River-1-Base 则由 4 人团队在 NVIDIA GB300 GPU 上历时约 60 天构建完成。

rss · Simon Willison · 12月31日 23:33

**「背景介绍」** Grok 系列模型此前由 xAI 开发，而 SpaceX Super Intelligence 近期完成了更名。与此同时，大语言模型正朝着更高参数规模与更大规模集群训练的方向快速演进。

**「影响与兼容性」** 开发者和用户现可通过测试渠道体验 Grok 5。同时，River-1-Base 已在 Hugging Face 采用开源权重许可证发布，但要求下游衍生模型在名称中明确标明“River”。

**标签**: `#artificial intelligence`, `#machine learning`, `#frontier models`, `#hardware infrastructure`, `#large language models`

---

<a id="item-tech-news-8"></a>
### [远征 75 号乘组 12 月完成冷却回路紧急维修与空间站各项任务](https://www.nasaspaceflight.com/2026/12/iss-roundup-123126/) ⭐️ 6.0/10

2026 年 12 月，国际空间站远征 75 号乘组在经历外部冷却回路 B 突然故障后，执行了三次紧急太空行走成功更换了故障泵模块。在宇航员阿尼尔·门农和约书亚·库特里克共同努力下，乘组于 12 月 29 日完成了新泵模块的氨流体管线连接并恢复了回路正常运行。在此之前，乘组还完成了 SpaceX Crew-13 龙飞船的转位，以及卸载 Cygnus XL 货运飞船和开展多项科学实验。

rss · NASASpaceflight · 12月31日 22:26

**「背景」** 国际空间站依靠外部冷却回路在太空中循环氨来散发热量，维持系统正常运行，双回路设计的冗余对于保障乘组安全至关重要。

**「影响」** 冷却回路的成功修复使国际空间站恢复了系统冗余和稳定配置，为定于 2027 年 1 月开展的波音无人 Starliner-1 任务清空了对接口。

**标签**: `#International Space Station`, `#Aerospace Engineering`, `#Space Exploration`, `#Hardware Maintenance`

---

<a id="item-tech-news-9"></a>
### [特斯拉发布 Optimus Gen 3 机器人视频，展示全自主足球与工厂任务](https://www.teslarati.com/tesla-optimus-gen-3-autonomous/) ⭐️ 6.0/10

特斯拉发布了一段 159 秒的视频，首次展示了 Optimus Gen 3 人形机器人的自主运行能力。视频显示该机器人完全依靠机载摄像头与计算芯片，在无远程遥控的情况下完成了踢足球、在泥地与办公室行走、搬运沙发、拣选物品以及拧螺丝等任务。该版本采用了更为整洁的外观设计，取消了外露线缆。特斯拉目前已在弗里蒙特工厂的旧产线空间建立高产能生产线，埃隆·马斯克此前曾设定在 2027 年底前面向外部商业交付的目标，但特斯拉尚未确认最终的发售时间表，并附免责声明称该机器人目前不对外销售、特性与外观可能会发生变化。

rss · TESLARATI · 12月31日 16:52

**「背景」** 特斯拉此前曾推出 Optimus Gen 2 人形机器人，其外部设计仍带有较多外露线缆与硬件。而此次发布的 Gen 3 则在外观上进行了流线型升级，采用了香槟金、银色以及哑光黑的外壳搭配和光滑的黑色头盔面罩。

**标签**: `#Robotics`, `#Artificial Intelligence`, `#Computer Vision`, `#Hardware`, `#Autonomous Systems`

---

<a id="item-tech-news-10"></a>
### [腾讯总办发布新年全员信，宣布所有核心业务全面接入 AI](https://www.bianews.com/news/details?id=252018) ⭐️ 6.0/10

12 月 31 日，腾讯总办向全员发布新年邮件，要求所有核心业务站上 AI 革命最前线并开启新一轮创业。邮件透露，腾讯的 AI 新业务 Token 日调用量已突破 100T，其中混元（Hy）模型已进入国内第一梯队，WorkBuddy 成为 AI ToB 办公行业第一，小微也已融入微信生态，元宝的体验和留存实现提升。

telegram · zaihuapd · 12月31日 06:15

**「背景介绍」** 近年来，各大科技企业纷纷将大模型与人工智能技术作为核心战略方向，通过提升底层模型能力与丰富应用生态来争夺市场份额。腾讯此前在混元大模型及各类 AI 办公、对话助手等产品上持续进行研发与场景落地。

**「影响与展望」** 这一战略部署意味着腾讯未来将全面加速 AI 与核心业务的深度融合，推动内部产品与新业务之间的相互赋能，对腾讯整体业务生态的智能化转型产生深远影响。

**标签**: `#artificial intelligence`, `#industry news`, `#tencent`, `#large language models`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [多家手机厂商年末下调中高端机型价格](https://www.yicai.com/news/103515356.html) ⭐️ 6.0/10

多家手机厂商在 12 月 31 日下调了中高端机型价格，其中华为 Mate 90 系列降价 500 元至 1000 元不等，小米 17 Ultra 起售价下调 1000 元至 6999 元，OPPO 也计划自 2027 年 1 月 1 日起将部分机型最高降价 600 元。

telegram · zaihuapd · 12月31日 12:30

**「背景」** 随着政府手机购新补贴政策退出，各大手机厂商开始通过自主降价和渠道优惠来维持消费者的换机需求。

**「影响」** 购机者在购买中高端智能手机时可以享受到数百元至千元不等的实际价格优惠。

**标签**: `#Consumer Electronics`, `#Smartphones`, `#Pricing Strategy`, `#Market Trends`

---

<a id="item-finance-news-2"></a>
### [京东物流推出个人仓储服务“京小仓”](https://www.yicai.com/news/103515375.html) ⭐️ 5.0/10

京东物流于 12 月 31 日正式推出“京小仓”一站式个人仓储物流服务，首发在北京落地并覆盖华北地区多个重点城市，为消费者提供短期仓储、物品管理和寄递服务。

telegram · zaihuapd · 12月31日 10:41

**「背景」** 随着城市居民居住空间有限和换季收纳、搬家暂存等需求的增加，物流企业开始拓展个人仓储这一细分市场。

**标签**: `#JD Logistics`, `#Logistics`, `#Retail Services`, `#China Market`

---
{% endraw %}
