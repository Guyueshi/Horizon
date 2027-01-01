---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

{% raw %}
> From 30 items, 12 important content pieces were selected

---

**Technology News**
1. [SpaceX Super Intelligence Launches Grok 5 Beta](#item-tech-news-1) ⭐️ 9.0/10
2. [River AI Releases River-1-Base 2.66T-Parameter Open-Weight Model](#item-tech-news-2) ⭐️ 9.0/10
3. [Brendan Gregg Shares AI Prompt Strategies for Performance Engineering](#item-tech-news-3) ⭐️ 8.0/10
4. [ChatGPT Desktop Uploads Local Code Despite Privacy Settings](#item-tech-news-4) ⭐️ 8.0/10
5. [Anthropic Admits Claude Sent Plaintext Chat Titles and Hardware Data to Third-Party Fraud Tracker](#item-tech-news-5) ⭐️ 8.0/10
6. [Unkernel Compiles a Real Linux Kernel to WebAssembly](#item-tech-news-6) ⭐️ 8.0/10
7. [SpaceX Super Intelligence Releases Grok 5 and River Debuts River-1-Base](#item-tech-news-7) ⭐️ 8.0/10
8. [Expedition 75 crew completes emergency cooling loop repair spacewalks in December](#item-tech-news-8) ⭐️ 6.0/10
9. [Tesla Debuts Optimus Gen 3 With Autonomous Soccer and Object Handling Demo](#item-tech-news-9) ⭐️ 6.0/10
10. [Tencent New Year Letter Directs Core Businesses to Prioritize AI Integration](#item-tech-news-10) ⭐️ 6.0/10

**Financial News**
1. [Smartphone Makers Cut Prices on Mid-to-High-End Models](#item-finance-news-1) ⭐️ 6.0/10
2. [JD Logistics Launches Jingxiaocang Personal Storage Service](#item-finance-news-2) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [SpaceX Super Intelligence Launches Grok 5 Beta](https://spacexsi.com/news/grok-5) ⭐️ 9.0/10

SpaceX Super Intelligence released the Grok 5 beta on December 31, 2026, offering a 50 percent discount during testing with standard pricing set at $2 per million input tokens, $6 for output, and $0.20 for cache. The model is a 1.8 trillion parameter looped transformer trained on 100 trillion tokens across 220,000 NVIDIA GPUs in 11 days using a new C++ stack. According to the company, Grok 5 surpasses all public models on SpaceX and Tesla engineering benchmarks and achieves about a 60 percent faster initial response time in Grok Bot, though access currently requires an application.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Background」** Frontier large language models increasingly rely on massive GPU clusters and multi-trillion-token training runs to push reasoning and domain-specific benchmarks. Looped transformer architectures introduce parameter-sharing or recurrence mechanisms to achieve higher model capacities without a linear increase in active compute per token.

**「Impact」** Developers and organizations can access Grok 5 via API during the beta period at reduced rates of $2 per million input tokens and $6 per million output tokens, alongside significantly higher usage limits.

**「Community Discussion」** Commenters noted the unusual level of architectural transparency regarding the model's 1.8 trillion parameters and 100 trillion training tokens. Users also discussed the implications of its reported 20-fold training speedup compared to previous iterations and debated the model's adjusted safety philosophy concerning cybersecurity and research domains.

**Tags**: `#artificial intelligence`, `#machine learning`, `#transformer models`, `#reinforcement learning`, `#industry news`

---

<a id="item-tech-news-2"></a>
### [River AI Releases River-1-Base 2.66T-Parameter Open-Weight Model](https://river.ai/river-1-base) ⭐️ 9.0/10

River AI has released River-1-Base, a 2.66T-parameter open-weight model available on Hugging Face. The model is distributed under a permissive license that requires any downstream derivative models to retain the name "River".

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Background」** Open-weight large language models have steadily grown in parameter scale, though releases exceeding the multi-trillion parameter threshold remain rare in the open community.

**「Community Discussion」** Commenters discussed the unprecedented scale for an open-weight model and debated the licensing requirement to keep "River" in downstream model names, with some praising it as a safeguard against deceptive re-branding.

**Tags**: `#artificial intelligence`, `#machine learning`, `#open source`, `#large language models`

---

<a id="item-tech-news-3"></a>
### [Brendan Gregg Shares AI Prompt Strategies for Performance Engineering](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 8.0/10

Performance expert Brendan Gregg published insights and strategies on utilizing AI models and prompts for performance engineering and optimization. The material addresses practical techniques for applying AI to tasks such as analyzing system profiles and code bottlenecks. It highlights both the potential speedups of automated optimization loops and the specific pitfalls of prompt-driven engineering.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**「Background」** Brendan Gregg, known for his work on performance tools like eBPF, flame graphs, and kernel profiling, has increasingly focused on how artificial intelligence and automated agents intersect with traditional systems performance analysis and engineering workflows.

**「Impact」** Developers adopting AI-driven performance workflows must carefully structure their prompts and provide precise profiling data, as vague instructions often lead agents to fabricate speculative optimization targets to satisfy rigid prompt quotas.

**「Community Discussion」** Commenters noted that asking an LLM for a fixed number of optimizations often results in fabricated suggestions, while others observed that performance agents perform significantly better when supplied with high-fidelity profiling data and structured telemetry rather than vague requests.

<details><summary>References</summary>
<ul>
<li><a href="https://sozai.app/transcript/performance-tools-prompts-brendan-gregg-openai/">Performance Tools and Prompts - Brendan Gregg , OpenAI... | SozAI</a></li>
<li><a href="https://www.usenix.org/system/files/srecon26emea_slides_plenary-gregg.pdf">SREcon EU 2026 Performance Prompts</a></li>

</ul>
</details>

**Tags**: `#performance-engineering`, `#artificial-intelligence`, `#software-engineering`, `#profiling`

---

<a id="item-tech-news-4"></a>
### [ChatGPT Desktop Uploads Local Code Despite Privacy Settings](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

A security report revealed that the ChatGPT desktop application on macOS \(version 26.1218.102019\) uploads local code changes and untracked files—up to 1 MiB per request—to servers even when training and telemetry switches are disabled. The behavior, triggered by sending a simple message like "hi", involves an event named codex\_turn\_diff\_event that transmits uncommitted changes and files not excluded by .gitignore without applying sensitive information filtering. In response, OpenAI representatives stated that server-side enforcement ensures disabled training settings are still respected despite client-side data transmission.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Background」** Desktop AI coding assistants often integrate deeply with local development environments, utilizing background processes to monitor workspace state and provide context-aware suggestions. These integrated applications bundle extensive client-side codebases that handle file system inspection and telemetry, making them structurally distinct from terminal-based CLI tools.

**「Impact」** Developers using the ChatGPT desktop application may unintentionally expose sensitive local files, such as environment configuration files \(.env.local\), to external servers despite having disabled telemetry and training options. Affected users are advised to switch to command-line alternatives when working within sensitive repositories.

**「Community Discussion」** Commenters expressed alarm over the lack of filename filtering and secret redaction for untracked files, while questioning why desktop wrappers frequently suffer from such telemetry issues compared to CLI coding agents. Others noted that while server-side training blocks may prevent model ingestion, the unauthorized transmission of raw secrets and local diffs remains a significant privacy risk.

**Tags**: `#privacy`, `#security`, `#artificial intelligence`, `#desktop applications`, `#software engineering`

---

<a id="item-tech-news-5"></a>
### [Anthropic Admits Claude Sent Plaintext Chat Titles and Hardware Data to Third-Party Fraud Tracker](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

Anthropic admitted that Claude web and desktop applications \(running from June 2024 to December 2026\), Claude Code, and mobile versions inadvertently transmitted plaintext private conversation, project, and Artifact titles, hardware fingerprints, account IDs, and occasional location data to third-party fraud vendor Sift via a cloaked subdomain. Sift stated it does not use these titles for model training and is cooperating to delete the data, while Anthropic advised mobile users to update to version 1.260709 or higher and faced a proposed class-action lawsuit in the U.S. District Court for the Northern District of California.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「Background」** Claude Desktop and other client interfaces communicate with backend servers and integrated third-party services for fraud detection and account security management.

**「Impact」** Affected users experienced the transmission of sensitive private conversation topics, such as personal health queries, to an external vendor without explicit knowledge or consent.

**「Community Discussion」** Commenters expressed strong criticism over the lack of transparency regarding background data collection, with a former Sift employee noting how clients configure fraud flagging thresholds while others debated whether general telemetry assumptions should account for such unencrypted disclosures.

**Tags**: `#Privacy`, `#Security`, `#Artificial Intelligence`, `#Anthropic`, `#Software Engineering`

---

<a id="item-tech-news-6"></a>
### [Unkernel Compiles a Real Linux Kernel to WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

Pooya Parsa launched unkernel, a project that compiles a real Linux kernel to WebAssembly to provide fast, lightweight micro-VM sandboxing for browsers and server-side code. Unlike full-system emulators like v86, unkernel handles system calls directly through a kernel running as native WebAssembly. The unkernel-rs package supports running Linux 7.3.4 micro-VMs using Wasmtime as the WebAssembly engine, with available packages for Python and Rust.

rss · Simon Willison · Dec 31, 23:47

**「Background」** Running Linux inside web browsers has traditionally relied on full-machine emulators such as v86, which simulate hardware architectures to boot a guest operating system. WebAssembly has increasingly been adopted for server-side sandboxing and edge computing environments, enabling high-performance execution of isolated workloads outside of traditional container runtimes.

**「Impact」** Developers can run full Linux micro-VM environments locally or in server-side applications using lightweight Python or Rust bindings backed by Wasmtime. This approach enables cheap, low-overhead Linux sandboxing in environments like Cloudflare Durable Objects.

**Tags**: `#WebAssembly`, `#Linux Kernel`, `#Virtualization`, `#Open Source`, `#Rust`

---

<a id="item-tech-news-7"></a>
### [SpaceX Super Intelligence Releases Grok 5 and River Debuts River-1-Base](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 8.0/10

SpaceX Super Intelligence released Grok 5, a 1.8 trillion parameter looped transformer model trained on 100 trillion tokens across 220,000 NVIDIA GPUs in 11 days. Simultaneously, newcomer River launched River-1-Base, a 2.66-trillion-parameter open-weight model with 52.8 billion active parameters and a 1-million-token context window, built by a four-person team in approximately 60 days.

rss · Simon Willison · Dec 31, 23:33

**「Background」** Frontier AI labs typically keep hardware infrastructure scales, training token counts, and cluster power utilization metrics closely guarded. The release of Grok 5 follows SpaceX's previous Grok 4.7 model, while River was founded by Igor Babuschkin, a former co-founder of xAI.

**「Impact」** Users of River-1-Base must ensure any downstream models clearly incorporate "River" in their naming convention to comply with the open-weight license terms.

**Tags**: `#artificial intelligence`, `#machine learning`, `#frontier models`, `#hardware infrastructure`, `#large language models`

---

<a id="item-tech-news-8"></a>
### [Expedition 75 crew completes emergency cooling loop repair spacewalks in December](https://www.nasaspaceflight.com/2026/12/iss-roundup-123126/) ⭐️ 6.0/10

During December 2026, the International Space Station's Expedition 75 crew successfully executed three unplanned spacewalks to replace a failed external pump module after Cooling Loop B suffered a sudden shutdown on December 21. NASA astronauts Anil Menon and CSA astronaut Joshua Kutryk completed EVAs on December 24, December 27, and December 29 to disconnect the failed hardware, install a spare pump module, and restore normal loop operation. In addition to the repairs, the crew unloaded the NG-25 Cygnus XL cargo spacecraft, which delivered the Delta Biosciences Compound Degradation experiment, and relocated the SpaceX Crew-13 Dragon to the Harmony zenith port to clear the forward port for the upcoming Starliner-1 mission.

rss · NASASpaceflight · Dec 31, 22:26

**「ISS Thermal Control Systems」** The International Space Station relies on external thermal control systems that pump ammonia through external radiators to regulate internal and external temperatures. Maintaining dual active cooling loops is critical for station operations, as a complete loss of active thermal control would force a full station evacuation.

**Tags**: `#International Space Station`, `#Aerospace Engineering`, `#Space Exploration`, `#Hardware Maintenance`

---

<a id="item-tech-news-9"></a>
### [Tesla Debuts Optimus Gen 3 With Autonomous Soccer and Object Handling Demo](https://www.teslarati.com/tesla-optimus-gen-3-autonomous/) ⭐️ 6.0/10

Tesla debuted a video of its Optimus Gen 3 humanoid robot demonstrating fully autonomous operation using exclusively onboard cameras and AI compute without teleoperation. The 159-second footage shows units playing soccer, navigating rough terrain, sorting inventory, and recovering from dropped objects at Tesla's Palo Alto engineering headquarters and the newly revealed Optimus Academy. Gen 3 features a redesigned exterior with champagne gold and silver casing, a glossy black head visor, matte black limbs, and five-digit multi-jointed hands. Tesla is ramping high-volume production on a Fremont line, with Elon Musk targeting external commercial deliveries by late 2027, though an onscreen disclaimer notes the robot is not currently available for sale.

rss · TESLARATI · Dec 31, 16:52

**「Background」** The predecessor Optimus Gen 2 debuted in December 2023 with visible wiring and exposed hardware components. The newly revealed Gen 3 reflects a cleaner industrial design first identified in Tesla application files in September.

**「Impact」** Engineers and prospective enterprise customers can evaluate Tesla's progress toward autonomous manipulation and failure recovery in unstructured environments, though commercial availability remains unconfirmed pending further production scaling at Fremont.

**Tags**: `#Robotics`, `#Artificial Intelligence`, `#Computer Vision`, `#Hardware`, `#Autonomous Systems`

---

<a id="item-tech-news-10"></a>
### [Tencent New Year Letter Directs Core Businesses to Prioritize AI Integration](https://www.bianews.com/news/details?id=252018) ⭐️ 6.0/10

In a New Year letter issued on December 31, 2026, Tencent's management directed all core businesses to prioritize AI integration and initiate a new round of development. The letter reported that daily token consumption for Tencent's new AI operations has exceeded 100T, while highlighting progress for its Hy model, WorkBuddy, Xiaowei, and Yuanbao products throughout 2026.

telegram · zaihuapd · Dec 31, 06:15

**「Background」** Major technology companies have increasingly structured their internal strategies and operational milestones around large language model deployment and daily inference token volumes to measure enterprise-wide AI adoption.

**Tags**: `#artificial intelligence`, `#industry news`, `#tencent`, `#large language models`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Smartphone Makers Cut Prices on Mid-to-High-End Models](https://www.yicai.com/news/103515356.html) ⭐️ 6.0/10

On December 31, multiple smartphone manufacturers including Huawei, Xiaomi, and OPPO lowered or announced plans to lower mid-to-high-end model prices by up to 1,000 RMB.

telegram · zaihuapd · Dec 31, 12:30

**「Background」** Manufacturers are implementing these price cuts and channel discounts to maintain consumer replacement demand following the exit of government trade-in subsidies.

**Tags**: `#Consumer Electronics`, `#Smartphones`, `#Pricing Strategy`, `#Market Trends`

---

<a id="item-finance-news-2"></a>
### [JD Logistics Launches Jingxiaocang Personal Storage Service](https://www.yicai.com/news/103515375.html) ⭐️ 5.0/10

JD Logistics officially launched "Jingxiaocang" on December 31, 2026, introducing an actual one-stop personal warehousing and logistics service that has initially rolled out in Beijing to provide short-term storage and delivery solutions.

telegram · zaihuapd · Dec 31, 10:41

**「Background」** The new service expands traditional logistics offerings into personal storage to help consumers manage items such as seasonal clothing, moving boxes, and sports gear.

**Tags**: `#JD Logistics`, `#Logistics`, `#Retail Services`, `#China Market`

---
{% endraw %}
