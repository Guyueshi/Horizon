---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

{% raw %}
> From 35 items, 18 important content pieces were selected

---

**Technology News**
1. [OpenSSH 10.7 Released with Post-Quantum Cryptography Prep](#item-tech-news-1) ⭐️ 9.0/10
2. [Linux man-pages project halts maintenance due to funding shortages](#item-tech-news-2) ⭐️ 9.0/10
3. [Critical Cacti Flaw Allows Unauthenticated Admin Creation on Specific Nginx Setups](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenAI Introduces Direct iOS App Building and Previewing on iPhone via Codex Cloud](#item-tech-news-4) ⭐️ 8.0/10
5. [Moore Threads Announces KUAE 3.0 100,000-GPU AI Supercomputing Cluster](#item-tech-news-5) ⭐️ 8.0/10
6. [Community Backlash Against Claude Sparks Demand for Local AI Alternatives](#item-tech-news-6) ⭐️ 7.0/10
7. [Inside the Mind of a DeepSeek Engineer Essay](#item-tech-news-7) ⭐️ 7.0/10
8. [Checking for Claude Desktop's Hidden Device Scan](#item-tech-news-8) ⭐️ 7.0/10
9. [Unitree Open-Sources Dex5-S Dexterous Hand Pen-Spinning and Teleoperation](#item-tech-news-9) ⭐️ 7.0/10
10. [Claymation with Three.js Brings Stop-Motion Style to the Web](#item-tech-news-10) ⭐️ 6.0/10
11. [NASA Rolls SLS Short Stack to Pad 39B for Artemis III Tanking Tests](#item-tech-news-11) ⭐️ 6.0/10
12. [Windows Malware Targets AI Developer Environments to Steal Credentials and Hijack Compute](#item-tech-news-12) ⭐️ 6.0/10
13. [DeepSeek Engineer Reports Large-Scale Integration of Huawei Accelerators](#item-tech-news-13) ⭐️ 6.0/10
14. [DeepSeek Harness Releases Official Linux AppImage Installer](#item-tech-news-14) ⭐️ 6.0/10

**Financial News**
1. [A Turbulent Year Across Financial Markets in 2026](#item-finance-news-1) ⭐️ 9.0/10
2. [Trump Urges Lower Rates and Criticizes Federal Reserve](#item-finance-news-2) ⭐️ 8.0/10
3. [US Department of Defense Removes ChangXin Memory from Military Enterprise List](#item-finance-news-3) ⭐️ 8.0/10
4. [Major Chinese Banks Plan Cybersecurity Budget Increases](#item-finance-news-4) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 Released with Post-Quantum Cryptography Prep](https://www.openssh.org/releasenotes.html) ⭐️ 9.0/10

OpenSSH 10.7 has been released, incorporating an unprecedented volume of bug fixes and security updates accumulated over a 2.5-month development cycle. The release also delivers the project's initial architectural response to growing uncertainties surrounding classical finite field and 256-bit prime field elliptic curve cryptography.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** OpenSSH is a widely used suite of secure networking utilities that implements the SSH protocol for secure remote login and file transfer. The project relies heavily on traditional public-key cryptography standards, which face long-term theoretical risks from advances in quantum computing.

**「Community Discussion」** Commenters expressed enthusiasm for phasing out legacy compression features at the SSH layer due to historical cryptographic vulnerabilities. Participants also discussed related early Ubuntu PPA previews for post-quantum packages and debated the ongoing security operational guidance for elliptic curve cryptography.

**Tags**: `#openssh`, `#security`, `#cryptography`, `#software release`, `#systems engineering`

---

<a id="item-tech-news-2"></a>
### [Linux man-pages project halts maintenance due to funding shortages](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 9.0/10

The Linux man-pages project has ceased active maintenance due to a lack of funding. This foundational documentation resource for Unix and Linux systems currently lacks ongoing oversight and curation.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** The Linux man-pages project provides essential manual pages documenting the Linux kernel and C library interfaces, serving as a primary reference for system administrators and developers.

**「Impact」** Developers and system administrators relying on core Linux interface documentation face the risk of outdated or unmaintained reference material for system calls and library functions.

**「Community Discussion」** Commenters expressed alarm over the loss of this critical documentation resource, with some debating whether automated tools can adequately replace human technical writing while others recounted the historical importance of the project's long-term contributors.

**Tags**: `#linux`, `#open source`, `#documentation`, `#operating systems`

---

<a id="item-tech-news-3"></a>
### [Critical Cacti Flaw Allows Unauthenticated Admin Creation on Specific Nginx Setups](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

A critical, unpatched vulnerability affecting Cacti network monitoring tool versions 1.2.0 through 1.2.31 allows unauthenticated attackers to create permanent administrator accounts. The flaw, tracked under GHSA-qpc4-4j9q-wc9g with a CVSS score of 9.8, manifests when nginx passes requests to PHP-FPM without first checking if the requested file exists. Public proof-of-concept code is available, though no active exploitation or CVE identifier has been confirmed yet.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** Cacti is a widely used open-source network monitoring and graph plotting tool built on PHP, often deployed behind web servers like nginx paired with PHP-FPM processors. Misconfigurations in how web servers handle path routing and script execution can sometimes expose internal application entry points directly to external requests.

**「Impact」** Administrators running vulnerable Cacti installations with affected nginx configurations should immediately implement mitigation steps, such as restricting access, adding file-existence checks to PHP location blocks, setting cgi.fix\_pathinfo=0, and auditing existing user accounts and SNMP strings.

**Tags**: `#Security`, `#Vulnerability`, `#Cacti`, `#Nginx`, `#PHP-FPM`

---

<a id="item-tech-news-4"></a>
### [OpenAI Introduces Direct iOS App Building and Previewing on iPhone via Codex Cloud](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 8.0/10

OpenAI announced that users can now build and preview iOS applications directly on an iPhone using Codex Cloud without configuring Xcode. By describing the desired app on desktop or mobile, users can view real-time previews next to their conversation and iterate instantly, as demonstrated by the model modifying Swift code and adding interactive UI elements upon prompt requests.

telegram · zaihuapd · Dec 29, 02:35

**「Background」** Traditionally, iOS application development requires installing Apple's Xcode integrated development environment on a macOS machine, configuring provisioning profiles, and managing local builds. Cloud-based execution environments shift this compilation and preview workload to remote servers.

**「Impact」** Developers and non-developers can prototype and test iOS applications on mobile devices without needing local macOS hardware or traditional Xcode setups.

**Tags**: `#Artificial Intelligence`, `#Mobile Development`, `#OpenAI`, `#iOS`, `#Cloud Computing`

---

<a id="item-tech-news-5"></a>
### [Moore Threads Announces KUAE 3.0 100,000-GPU AI Supercomputing Cluster](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 8.0/10

On December 29, 2026, at the MUSA Developer Conference, Moore Threads announced the KUAE 3.0 supercomputing cluster built with 100,000 liquid-cooled GPUs. The company stated that the system delivers 240 EFLOPS of AI computing power, 25PB of system memory, 350PB of storage, and supports training models with over 10 trillion parameters. Operating with a system power of 185MW and a claimed running stability exceeding 95%, the cluster features a single-entity liquid-cooled super node design and is accompanied by a new AI training suite including KUAE Insight and SimuMax.

telegram · zaihuapd · Dec 29, 04:22

**「Background」** Moore Threads is a Chinese GPU developer known for its MUSA architecture and previous iterations of the KUAE supercomputing platform, which were designed to scale domestic hardware for large-scale machine learning workloads.

**「Impact」** Organizations and developers working with domestic Chinese AI infrastructure gain a 100,000-card cluster option capable of handling ultra-large language models exceeding 10 trillion parameters, supported by newly bundled diagnostic and simulation tools.

**Tags**: `#Hardware`, `#Artificial Intelligence`, `#Supercomputing`, `#AI Infrastructure`, `#Machine Learning`

---

<a id="item-tech-news-6"></a>
### [Community Backlash Against Claude Sparks Demand for Local AI Alternatives](https://de-claude.net/) ⭐️ 7.0/10

A new project and a popular Hacker News discussion highlight a growing user backlash against Anthropic's Claude due to privacy concerns, recent security controversies, and contentious statements from employees. This sentiment shift is driving increased interest in local AI alternatives and offline development tools.

hackernews · hdjY28 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093837)

**「Background」** Cloud-based AI assistants require users to transmit code, prompts, and sensitive data to external servers, exposing projects to potential privacy leaks and policy restrictions.

**「Impact」** Developers and organizations handling sensitive or proprietary data are actively seeking viable local LLM alternatives and desktop applications to replace cloud-dependent workflows like Claude Code.

**「Community Discussion」** Commenters pointed to recent controversies surrounding Claude Desktop installations and provocative employee statements as catalysts for the exodus. Participants also argued that the low switching costs in the LLM market make it difficult for AI labs to maintain long-term user loyalty once trust is lost.

**Tags**: `#artificial intelligence`, `#local llm`, `#privacy`, `#software engineering`, `#industry trends`

---

<a id="item-tech-news-7"></a>
### [Inside the Mind of a DeepSeek Engineer Essay](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

A newly published year-end essay by DeepSeek engineer Liu Shengyu explores the US-China artificial intelligence race, the psychological weight of rapid technological change, and the shifting role of human engineers as coding agents take on design and implementation tasks. Translated and shared by Fred Gao, the essay offers a rare personal perspective from within a leading AI lab as it navigates intense geopolitical and industry competition. The piece drew significant engagement on Hacker News regarding its tone and cultural context.

hackernews · airhangerf15 · Dec 28, 19:51 · [Discussion](https://news.ycombinator.com/item?id=51093131)

**「Background」** DeepSeek is an artificial intelligence research organization and lab that has drawn intense global attention for developing competitive large language models under resource constraints. Its engineers, such as Liu Shengyu, work on core infrastructure like GPU kernels while operating against the backdrop of escalating international competition in AI development.

**「Community Discussion」** Hacker News readers debated the essay's tone, with several commenters discussing nuances in translation regarding a passage describing a "golden age of humanity" as an illusion rather than a literal era. Others contrasted the engineer's introspective and geopolitical perspective with statements made by engineers at Western AI labs.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer">Inside the Mind of a DeepSeek Engineer - by Fred Gao</a></li>
<li><a href="https://intelligentartifact.com/posts/inside-the-mind-of-a-deepseek-engineer/">Inside the Mind of a DeepSeek Engineer — Fred Gao</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#deepseek`, `#machine learning`, `#industry trends`, `#engineering culture`

---

<a id="item-tech-news-8"></a>
### [Checking for Claude Desktop's Hidden Device Scan](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

A developer has published a checking tool called Umber-Finch-check to determine if Anthropic's Claude Desktop application executed a hidden device check on a user's computer. The hidden routine involved an encrypted file whose decryption key was delivered dynamically from Anthropic's servers when the check initiated. Following user criticism, Anthropic initially disabled the routine and subsequently removed it entirely via a software update.

hackernews · prototo3 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093851)

**「Background」** Claude Desktop is a client application provided by Anthropic for interacting with its AI models. Users discovered a hidden mechanism referred to as umber-finch, which performed detailed device inspections using an encrypted executable that could not be fully analyzed without keys fetched remotely.

**「Impact」** Users concerned about privacy and unauthorized telemetry can run the Umber-Finch-check script to inspect whether their systems were targeted by the removed device check.

**「Community Discussion」** Commenters debated the severity of the hidden check compared to standard application telemetry, with some expressing strong frustration over the lack of transparency while others questioned why this particular routine drew unique outrage. Some users also suggested that checking tools should provide clear manual instructions rather than requiring users to run arbitrary downloaded scripts.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML / Umber - Finch - check : Check whether Claude ...</a></li>
<li><a href="https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic">Anthropic removes hidden Claude Desktop device check after criticism</a></li>
<li><a href="https://shiftdelete.net/en/claude-desktop-umber-finch-device-check-removed">Claude Desktop update removes hidden &#x27; umber - finch &#x27; device check</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#privacy`, `#security`, `#desktop applications`, `#software engineering`

---

<a id="item-tech-news-9"></a>
### [Unitree Open-Sources Dex5-S Dexterous Hand Pen-Spinning and Teleoperation](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

On December 28, Unitree announced the complete open-sourcing of pen-spinning and visual teleoperation skills for its Dex5-S dexterous hand, with corresponding code hosted across two GitHub repositories. The visual teleoperation setup uses a camera to capture hand skeletons and map them in real-time to the 22-degree-of-freedom robotic hand, achieving a reported 2 to 3 millisecond feedback latency while supporting calibration, pausing, recording, and camera switching.

telegram · zaihuapd · Dec 28, 13:37

**「Background」** Visual teleoperation and high-degree-of-freedom dexterous manipulation are critical components for enabling robots to replicate human hand movements and perform complex, dexterous physical tasks.

**「Impact」** Developers and robotics researchers working with the Dex5-S hardware can now access these open-source repositories to implement low-latency hand tracking and advanced manipulation skills directly in their own applications.

**Tags**: `#robotics`, `#open source`, `#hardware`, `#computer vision`

---

<a id="item-tech-news-10"></a>
### [Claymation with Three.js Brings Stop-Motion Style to the Web](https://github.com/fournarin/claymation) ⭐️ 6.0/10

Claymation with Three.js is an open-source web graphics project that implements a claymation-style animation interface using Three.js. The project provides a creative drawing and animation tool aimed at web users and hobbyists looking to experiment with stop-motion aesthetics in the browser.

hackernews · \_doctor\_love · Dec 28, 16:52 · [Discussion](https://news.ycombinator.com/item?id=51090336)

**「Background」** Three.js is a popular JavaScript library used to create and display animated 3D computer graphics in web browsers using WebGL.

**「Impact」** Developers and creators can use and study the open-source repository to explore browser-based 3D animation rendering techniques and stylized visual effects.

**「Community Discussion」** Commenters praised the project's delightful user experience and noted its appeal for children, while some observed that the animations lean closer to digital stop-motion than organic handmade claymation due to the precision of the output.

**Tags**: `#Three.js`, `#Graphics`, `#Open Source`, `#Web Development`, `#Animation`

---

<a id="item-tech-news-11"></a>
### [NASA Rolls SLS Short Stack to Pad 39B for Artemis III Tanking Tests](https://www.nasaspaceflight.com/2026/12/sls-short-stack-39b-testing-artemis-iii/) ⭐️ 6.0/10

NASA has rolled the Artemis III Space Launch System short stack configuration out to Launch Pad 39B in preparation for a cryogenic tanking test. The stack consists of a 212-foot core stage and twin solid rocket boosters without an upper stage or the Orion spacecraft. The test will evaluate newly redesigned quick-disconnect hardware at the Tail Service Mast Umbilical interfaces to resolve hydrogen leak issues that occurred during the Artemis I and Artemis II missions.

rss · NASASpaceflight · Dec 28, 04:44

**「Background」** Earlier Artemis missions encountered hydrogen leaks at the Tail Service Mast Umbilical interfaces during fueling operations. NASA subsequently undertook an internal redesign of the quick-disconnect hardware after contractors proposed high costs and long timelines under previous outsourcing approaches.

**「Impact」** The upcoming tanking test and terminal count practice will validate the modified quick-disconnect components under cryogenic loads, directly influencing readiness timelines for the Artemis III mission currently targeted for 2027.

**Tags**: `#NASA`, `#Space Launch System`, `#Artemis III`, `#Aerospace Hardware`, `#Testing`

---

<a id="item-tech-news-12"></a>
### [Windows Malware Targets AI Developer Environments to Steal Credentials and Hijack Compute](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 6.0/10

Chinese security authorities have discovered a Windows malware strain that targets artificial intelligence development environments to steal user credentials and hijack computing resources. The trojan masquerades as a Windows system service and uses techniques like delayed sleep and anti-debugging to evade detection. It runs seven mining programs to mine over 30 cryptocurrencies while harvesting login credentials for AI assistants such as Claude Code and Cursor IDE, instant messaging apps, and 18 web browsers.

telegram · zaihuapd · Dec 28, 06:00

**「Background」** As artificial intelligence coding assistants and integrated developer environments become widely adopted by software engineers, they store sensitive authentication tokens and API credentials locally, making them attractive targets for credential-harvesting malware.

**「Impact」** Developers using Windows-based AI environments face potential data leaks and severe hardware resource degradation if infected, requiring careful auditing of system services and credential stores.

**Tags**: `#Artificial Intelligence`, `#Cybersecurity`, `#Developer Tools`, `#Malware`

---

<a id="item-tech-news-13"></a>
### [DeepSeek Engineer Reports Large-Scale Integration of Huawei Accelerators](https://finance.sina.com.cn/roll/2026-12-28/doc-inkfsnqf5235388.shtml) ⭐️ 6.0/10

DeepSeek operator R&amp;D engineer Liu Shengyu published a 2026 year-in-review stating that the company integrated a significant number of Huawei AI accelerators this year. The team successfully optimized the model floating-point operation utilization \(MFU\) for these Huawei cards to over 95%. Liu noted that the rapid pace of artificial intelligence leaves no room for complacency, and he predicts that AI will continue to disrupt industries in 2027 while advancing into the physical world through embodied intelligence.

telegram · zaihuapd · Dec 28, 09:15

**「Background」** Model floating-point operation utilization \(MFU\) measures how efficiently a hardware accelerator's peak compute capacity is used during actual deep learning model training. Achieving high MFU rates on domestic accelerators like Huawei hardware requires intensive kernel-level engineering and operator optimization.

**「Impact」** Achieving over 95% MFU on Huawei hardware demonstrates that domestic accelerators can reach high operational efficiencies for large-scale workloads through targeted engineering optimization, easing hardware dependency concerns for domestic AI development.

**Tags**: `#DeepSeek`, `#Hardware Acceleration`, `#AI Infrastructure`, `#Performance Optimization`, `#Industry Trends`

---

<a id="item-tech-news-14"></a>
### [DeepSeek Harness Releases Official Linux AppImage Installer](http://download.deepseek.com/desktop/dsh-latest-linux-x64.AppImage) ⭐️ 6.0/10

DeepSeek Harness has released an official Linux installation package in the AppImage format for x64 systems. Tianyi Cui announced the release on X on December 28, 2026, and invited user feedback.

telegram · zaihuapd · Dec 28, 14:28

**「Background」** AppImage is a format for packaging portable software on Linux, allowing applications to run across various distributions without requiring traditional installation or package managers.

**「Impact」** Linux developers and AI practitioners can now deploy and test DeepSeek Harness directly on compatible x64 Linux distributions using the standalone AppImage executable.

**Tags**: `#Artificial Intelligence`, `#Open Source`, `#Linux`, `#Software Development`

---

## Financial News

<a id="item-finance-news-1"></a>
### [A Turbulent Year Across Financial Markets in 2026](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 9.0/10

The S&amp;P 500 reached a record closing high of 7,818.93 on Oct. 6, 2026, after rallying more than 20% from its March lows despite facing geopolitical conflicts, monetary tightening, and shifting sentiment in the artificial intelligence sector.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** Financial markets navigated heavy disruptions in 2026, including an Iran war that severely impacted global energy shipping routes, alongside a Federal Reserve shift back to tighter monetary policy as inflation persisted above its 2% target.

**Tags**: `#Federal Reserve`, `#Artificial Intelligence`, `#Oil Market`, `#Stock Market`, `#Economy`

---

<a id="item-finance-news-2"></a>
### [Trump Urges Lower Rates and Criticizes Federal Reserve](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 8.0/10

U.S. President Donald Trump publicly criticized the Federal Reserve as the country's most dangerous enemy, renewing demands for lower interest rates following the central bank's decision to raise the federal funds rate to a range of 4% to 4.25% on December 9, 2026.

rss · CNBC Finance · Dec 28, 14:33

**「Background」** The Federal Reserve raised borrowing costs to address inflation that stood at 3.7% in November 2026, which remains above the central bank's 2% target.

**「Impact」** The ongoing public dispute between the executive branch and the central bank heightens uncertainty for investors regarding the future path of U.S. monetary policy and borrowing costs.

**Tags**: `#Federal Reserve`, `#Interest Rates`, `#Monetary Policy`, `#U.S. Economy`, `#Inflation`

---

<a id="item-finance-news-3"></a>
### [US Department of Defense Removes ChangXin Memory from Military Enterprise List](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 8.0/10

The U.S. Department of Defense removed semiconductor manufacturer ChangXin Memory Technologies from its "Chinese military enterprise" list following a federal court ruling.

telegram · zaihuapd · Dec 29, 01:50

**「Background」** The removal follows an August 18 federal appeals court ruling in a lawsuit involving another Chinese firm, and the Pentagon stated it may consider re-listing the company in the future.

**「Impact」** This regulatory shift eases compliance restrictions for ChangXin Memory Technologies and affects business operations within the global semiconductor industry.

**Tags**: `#U.S. Department of Defense`, `#ChangXin Memory Technologies`, `#Semiconductors`, `#Trade Policy`, `#Regulatory Compliance`

---

<a id="item-finance-news-4"></a>
### [Major Chinese Banks Plan Cybersecurity Budget Increases](https://www.reuters.com/world/chinese-banks-raise-cybersecurity-spending-2027-ai-hacking-fears-mount-sources-2026-12-28/) ⭐️ 6.0/10

According to sources cited by Reuters on December 28, the Industrial and Commercial Bank of China, Agricultural Bank of China, and China Construction Bank plan to increase their cybersecurity budgets for 2027 by approximately 10% to 15%.

telegram · zaihuapd · Dec 28, 12:09

**「Background」** The planned spending increases aim to defend against artificial intelligence-assisted hacking and upgrade systems to use post-quantum cryptography, which is an encryption method designed to secure data against future powerful quantum computers.

**「Impact」** This spending growth directs more financial resources toward technology vendors and security service providers specializing in banking system upgrades and advanced encryption pilots.

**Tags**: `#Cybersecurity`, `#Banking`, `#Artificial Intelligence`, `#Encryption`, `#China Economy`

---
{% endraw %}
