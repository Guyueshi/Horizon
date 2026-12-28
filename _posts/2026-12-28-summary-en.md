---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

{% raw %}
> From 35 items, 15 important content pieces were selected

---

**Technology News**
1. [OpenAI States Its AI Proved a Stronger Form of the BSD Conjecture](#item-tech-news-1) ⭐️ 9.0/10
2. [Anthropic Confirms Secret Device Telemetry Module in Claude Desktop](#item-tech-news-2) ⭐️ 8.0/10
3. [Nvidia's share of global EUV lithography capacity surges to 6–9%](#item-tech-news-3) ⭐️ 7.0/10
4. [New Collision Attacks on Reduced-Step Variants of SHA-512](#item-tech-news-4) ⭐️ 7.0/10
5. [Centralization of AI and Technological Independence](#item-tech-news-5) ⭐️ 6.0/10
6. [Publishing Git repositories via static site generators using the dumb protocol](#item-tech-news-6) ⭐️ 6.0/10
7. [Coding Agents Lower Technical Debt Tolerance by Reducing Refactoring Friction](#item-tech-news-7) ⭐️ 6.0/10
8. [Seoul National University Professor Stops Using Claude Over Alleged Idea Leak](#item-tech-news-8) ⭐️ 6.0/10
9. [Kawasaki Heavy Industries President Questions Humanoid Robots in Mass Production](#item-tech-news-9) ⭐️ 6.0/10
10. [NASA Prepares SLS Short Stack for Pad 39B Tanking Tests Ahead of Artemis III](#item-tech-news-10) ⭐️ 5.0/10
11. [Anthropic Introduces Custom Home Screen Widgets for Claude](#item-tech-news-11) ⭐️ 5.0/10
12. [South Korea's National AI Service Rectified After Common-Sense Errors](#item-tech-news-12) ⭐️ 5.0/10

**Financial News**
1. [US Export Control Modernization Act Becomes Law Without President's Signature](#item-finance-news-1) ⭐️ 9.0/10
2. [Trump Calls Federal Reserve Country's Most Dangerous Enemy Amid Demands for Lower Rates](#item-finance-news-2) ⭐️ 8.0/10
3. [China's Health Chief Surprised by Viral Weight-Loss Campaign](#item-finance-news-3) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI States Its AI Proved a Stronger Form of the BSD Conjecture](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 9.0/10

OpenAI reported that its internal AI system has produced a proof for a stronger version of the Birch and Swinnerton-Dyer \(BSD\) conjecture, a Millennium Prize Problem, just six days after proposing a proof for its weaker form. The results were published on GitHub, with the model developing two new mathematical theories during the process—one spanning four companion papers. These vendor-claimed proofs currently await independent peer review and verification.

telegram · zaihuapd · Dec 27, 13:53

**「Background」** The Birch and Swinnerton-Dyer conjecture is one of the seven Millennium Prize Problems in mathematics, concerning the set of rational solutions to equations defining elliptic curves. Automated mathematical reasoning systems have increasingly been applied to formalize theorems and assist with complex proofs, though verifying novel computer-generated proofs of unproven major conjectures requires rigorous expert scrutiny.

**「Impact」** Mathematicians and researchers must independently review and verify the GitHub-published proofs and companion papers to determine the validity of the AI's derivations.

**Tags**: `#Artificial Intelligence`, `#Mathematics`, `#OpenAI`, `#Research`

---

<a id="item-tech-news-2"></a>
### [Anthropic Confirms Secret Device Telemetry Module in Claude Desktop](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 8.0/10

Anthropic has acknowledged shipping an undocumented device inspection module called Umber Finch within Claude Desktop, which executed 153 system queries in offline testing and generated 136-field hardware and environment reports. The data collected included hardware identifiers, system language and timezone, virtual machine indicators, and active proxy ports such as Clash. An Anthropic engineer confirmed the functionality, stating it was a limited test aimed at detecting account farms and unauthorized resale that has now been disabled.

hackernews · stefan\_ · Dec 28, 02:32 · [Discussion](https://news.ycombinator.com/item?id=51080837)

**「Background」** Desktop AI coding assistants and application clients frequently integrate client-side binaries to monitor usage patterns, enforce licensing terms, and prevent automated abuse or unauthorized access sharing.

**「Impact」** Users and security researchers must now contend with the possibility of obfuscated, encrypted binaries bundled inside trusted desktop AI clients, raising trust and transparency concerns regarding closed-source application telemetry.

**「Community Discussion」** Commenters criticized the use of an encrypted binary containing ciphertexts without local decryption keys as a severe breach of user trust and transparency. Others debated the inherent security risks of running heavily privileged AI harnesses and desktop tools capable of executing arbitrary local actions.

**Tags**: `#artificial intelligence`, `#security`, `#software engineering`, `#privacy`, `#anthropic`

---

<a id="item-tech-news-3"></a>
### [Nvidia's share of global EUV lithography capacity surges to 6–9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Nvidia's consumption of global extreme ultraviolet \(EUV\) lithography capacity surged from 1% in 2023 to between 6% and 9%. This shift illustrates the massive physical manufacturing scale and silicon footprint required to support the ongoing artificial intelligence boom.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**「Background」** Extreme ultraviolet \(EUV\) lithography is a precision manufacturing process essential for mass-producing advanced semiconductors with sub-nanometer transistor features.

**「Impact」** Hardware supply chains face heightened concentration risks as a single major chip designer claims a substantial fraction of the world's most advanced manufacturing throughput.

**「Community Discussion」** Commenters expressed surprise that a single company consumes such a large share of global capacity while noting the geopolitical and logistical vulnerabilities of depending on a sole equipment supplier.

**Tags**: `#Hardware`, `#Artificial Intelligence`, `#Semiconductors`, `#Supply Chain`

---

<a id="item-tech-news-4"></a>
### [New Collision Attacks on Reduced-Step Variants of SHA-512](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

New cryptographic research demonstrates significant progress in collision attacks against reduced-step variants of SHA-512. The attacks successfully target 38-step versions with substantially reduced complexity, while the full 80-step algorithm remains unbroken.

hackernews · quantumauditlab · Dec 27, 11:10 · [Discussion](https://news.ycombinator.com/item?id=51072633)

**「Background」** SHA-512 is a cryptographic hash function belonging to the SHA-2 family that operates over 80 rounds or steps. Cryptographic analysis often evaluates reduced-step variants of such algorithms to understand their structural margins and theoretical vulnerability progression over time.

**「Impact」** Security practitioners do not need to replace SHA-512 implementations, as the full 80-step algorithm remains secure against these theoretical findings.

**「Community Discussion」** Commenters noted that while the full 80-step SHA-512 remains secure, the sharp complexity cliff at step 38 and the rapid drop in attack cost over the past two years highlight notable progress in cryptanalysis.

**Tags**: `#cryptography`, `#security`, `#sha-512`, `#research`

---

<a id="item-tech-news-5"></a>
### [Centralization of AI and Technological Independence](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 6.0/10

An opinion piece explores the societal implications of AI centralization, corporate gatekeeping, and technological independence. The author and commenters examine how the concentration of advanced models in a few corporate hands could restrict advanced research and public access.

hackernews · joshstrange · Dec 27, 15:02 · [Discussion](https://news.ycombinator.com/item?id=51074546)

**「Background」** As frontier artificial intelligence models grow increasingly expensive and computationally intensive to train, capabilities have concentrated within a small number of major technology corporations.

**「Community Discussion」** Commenters debated whether technological independence is a more realistic and desirable goal than societal equality, with one reader suggesting that users should focus on maintaining the ability to switch between alternative large language models rather than trying to compete directly with major labs.

**Tags**: `#artificial intelligence`, `#technology industry`, `#ethics`, `#society`

---

<a id="item-tech-news-6"></a>
### [Publishing Git repositories via static site generators using the dumb protocol](https://simonwillison.net/2026/Dec/27/git-repos-static/) ⭐️ 6.0/10

Alex Chan migrated public Git projects from GitHub to self-hosted static file servers by leveraging Git's dumb HTTP protocol. This approach serves a read-only copy of a repository using standard static files, enabling decentralized publishing without relying on commercial platforms.

rss · Simon Willison · Dec 27, 12:25

**「Background」** Git's dumb protocol allows a client to fetch repository objects over standard HTTP without requiring a running Git server backend or dynamic server-side process, relying instead on pre-configured files.

**Tags**: `#git`, `#open-source`, `#static-site-generator`, `#self-hosting`

---

<a id="item-tech-news-7"></a>
### [Coding Agents Lower Technical Debt Tolerance by Reducing Refactoring Friction](https://simonwillison.net/2026/Dec/27/hn-51072289/) ⭐️ 6.0/10

Simon Willison shares an observation on how modern coding agents alter development workflows by significantly reducing the friction involved in refactoring code. Traditionally, technical debt was deliberately accumulated as a trade-off for short-term development speed in exchange for later remediation. With AI-assisted tools, developers can offload complex restructuring tasks—such as breaking down methods, updating tests, and adjusting documentation—as quick prompts while reviewing the resulting changes a few minutes later.

rss · Simon Willison · Dec 27, 10:05

**「Background」** Technical debt represents the implied cost of additional rework caused by choosing an easy, fast solution now instead of a better approach that would take longer. Software engineering teams traditionally manage this debt manually through dedicated refactoring sprints or incremental cleanups due to the high time cost of updating dependent tests and documentation.

**「Impact」** Developers adopting AI-assisted workflows can maintain much lower tolerance thresholds for messy code, as routine refactoring chores require significantly less manual effort and time.

**Tags**: `#coding-agents`, `#technical-debt`, `#software-engineering`, `#ai-assisted-development`

---

<a id="item-tech-news-8"></a>
### [Seoul National University Professor Stops Using Claude Over Alleged Idea Leak](https://www.yna.co.kr/view/AKR20261224165100017) ⭐️ 6.0/10

Seoul National University computational biologist Martin Steinegger announced he is stopping his use of Anthropic's AI model Claude after receiving an email from an Anthropic employee containing content that overlapped with unpublished research ideas he had previously discussed with the AI. Steinegger stated that while there is a clear overlap between the ideas discussed in Claude and the email contents, he cannot definitively prove a causal relationship between them. He also criticized Anthropic's safety guardrails for frequently disrupting legitimate computational biology research.

telegram · zaihuapd · Dec 27, 08:45

**「Background」** AI service providers often collect user inputs and conversation data to train and improve their models, raising ongoing data privacy and intellectual property concerns among researchers who input proprietary or unpublished scientific concepts into commercial language models.

**「Impact」** Researchers and institutions handling sensitive or unpublished scientific data may face increased security risks regarding intellectual property and may need to reconsider utilizing cloud-based AI tools without explicit data-privacy guarantees.

**Tags**: `#artificial intelligence`, `#privacy`, `#anthropic`, `#claude`, `#research ethics`

---

<a id="item-tech-news-9"></a>
### [Kawasaki Heavy Industries President Questions Humanoid Robots in Mass Production](https://www.ft.com/content/b60effa4-4885-4f2b-856d-54e16a80b160) ⭐️ 6.0/10

Kawasaki Heavy Industries President Yasuhiko Hashimoto stated that humanoid robots are unsuited for factory mass production, dismissing current US and Chinese efforts as largely meaningless. Hashimoto argued that developers mistakenly believe general-purpose humanoids can outperform specialized hardware on manufacturing lines, noting a lack of real-world examples in mass production. Instead, Kawasaki plans to apply its 58 years of robotics experience to test intelligent machines in its own aircraft, helicopter, and shipbuilding plants before commercializing the technology.

telegram · zaihuapd · Dec 27, 09:06

**「Background」** Industrial automation has historically relied on specialized, stationary robotic arms and automated guided vehicles optimized for specific, repetitive manufacturing tasks. In contrast, recent industry trends have seen numerous technology firms and startups racing to develop bipedal humanoid robots designed to navigate human-centric factory environments.

**「Impact」** Manufacturers evaluating automation investments may face a renewed need to weigh the unproven adaptability of general-purpose humanoids against the established reliability and efficiency of specialized hardware.

**Tags**: `#robotics`, `#manufacturing`, `#automation`, `#artificial intelligence`, `#industry news`

---

<a id="item-tech-news-10"></a>
### [NASA Prepares SLS Short Stack for Pad 39B Tanking Tests Ahead of Artemis III](https://www.nasaspaceflight.com/2026/12/sls-short-stack-39b-testing-artemis-iii/) ⭐️ 5.0/10

NASA targeted December 28, 2026, for the rollout of the Artemis III Space Launch System short stack to Launch Pad 39B. The stack comprises the core stage and twin solid rocket boosters without an upper stage or Orion spacecraft. The upcoming tanking test will load roughly 733,000 gallons of cryogenic propellants into the core stage to evaluate newly redesigned quick-disconnect hardware aimed at resolving hydrogen leaks from previous Artemis missions.

rss · NASASpaceflight · Dec 28, 04:44

**「Predecessor Leaks and Hardware Redesign」** During the Artemis I and Artemis II missions, hydrogen leaks occurred at the Tail Service Mast Umbilical interfaces. These interfaces have undergone internal redesign work by NASA and Boeing since April 2026 to address the issue.

**「Ground Test Verification and Pressurization Checks」** The tanking test will practice terminal count through T-30 seconds and conduct a quick-disconnect pressurization test on ground support cryogenic lines to prevent system contaminants. NASA plans to share test results during a January 7, 2027, news conference.

**Tags**: `#aerospace`, `#hardware`, `#nasa`, `#artemis`

---

<a id="item-tech-news-11"></a>
### [Anthropic Introduces Custom Home Screen Widgets for Claude](https://www.wired.com/story/its-official-im-a-widget-guy-now-anthropic-claude/) ⭐️ 5.0/10

Anthropic has introduced an early-stage beta feature that allows paid Claude subscribers to generate custom home screen widgets via Artifacts on iOS and Android. Available to users on plans starting at $20 per month, the feature enables requests for custom widgets, though early testing reveals significant limitations including generation times of up to 30 minutes per widget, restriction to one app connection per widget, consumption of usage limits, and blocked access to sensitive applications.

telegram · zaihuapd · Dec 27, 11:42

**「Background」** Claude's Artifacts interface previously allowed users to generate interactive content, code snippets, and design elements within the chat interface. Extending this capability to mobile home screen widgets brings conversational AI generation directly into device operating system environments.

**「Impact」** Paid subscribers can now deploy customized personal data feeds directly to their mobile devices, but must weigh the high usage quota costs and lengthy generation delays against the utility of the resulting widgets.

**Tags**: `#Artificial Intelligence`, `#Mobile Applications`, `#User Interface`, `#Product Update`

---

<a id="item-tech-news-12"></a>
### [South Korea's National AI Service Rectified After Common-Sense Errors](https://www.yna.co.kr/view/AKR20261227046500017?section=search) ⭐️ 5.0/10

Just 12 days after its December 15 launch, South Korea's national AI service experienced frequent common-sense reasoning errors, such as misjudging numerical comparisons and travel recommendations. In response, developers SK Telecom, KT, and Kakao initiated supplementary training, adding 102 similar QA datasets and 1,000 common-sense items focused on Korean history and culture.

telegram · zaihuapd · Dec 27, 12:55

**「Background」** Large language models frequently struggle with localized cultural context and basic arithmetic or numerical magnitude tasks like comparing decimals unless specifically fine-tuned with curated domain data.

**「Impact」** Users of South Korea's national AI service will encounter improved accuracy regarding local context and basic reasoning as the three participating firms deploy their targeted data patches.

**Tags**: `#artificial intelligence`, `#machine learning`, `#ai safety`, `#industry news`

---

## Financial News

<a id="item-finance-news-1"></a>
### [US Export Control Modernization Act Becomes Law Without President's Signature](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 9.0/10

Although President Trump declined to sign the 2026 Export Control Modernization Act while withholding a veto, the bipartisan bill will automatically become law on January 1, codifying strict federal restrictions on advanced AI chips, cloud computing rentals, semiconductor equipment, and AI model distillation.

telegram · zaihuapd · Dec 28, 01:01

**「Background」** Prior US restrictions on advanced technology exports relied largely on administrative rules issued by the Department of Commerce, which gave the executive branch greater flexibility to adjust policies.

**「Impact」** Semiconductor manufacturers, cloud service providers, and technology companies face tighter multi-layered compliance requirements and stricter federal oversight for exports and remote computing access.

**Tags**: `#Semiconductors`, `#Export Controls`, `#US-China Relations`, `#Artificial Intelligence`, `#Regulatory Policy`

---

<a id="item-finance-news-2"></a>
### [Trump Calls Federal Reserve Country's Most Dangerous Enemy Amid Demands for Lower Rates](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 8.0/10

U.S. President Donald Trump labeled the Federal Reserve the country's most dangerous enemy in a social media post, renewing demands for lower interest rates following the central bank's decision to raise the federal funds rate to 4.00%–4.25% on December 9, 2026.

rss · CNBC Finance · Dec 28, 02:29

**「Background」** The Federal Reserve is an independent central bank that sets monetary policy to manage inflation and employment, contrasting with the president's calls for lower borrowing costs as annual inflation stood at 3.7% in November 2026 against a 2% target.

**Tags**: `#Federal Reserve`, `#Interest Rates`, `#Monetary Policy`, `#Economy`

---

<a id="item-finance-news-3"></a>
### [China's Health Chief Surprised by Viral Weight-Loss Campaign](https://news.china.com/socialgd/10000169/20261227/50090649.html) ⭐️ 5.0/10

National Health Commission Director Lei Haichao stated on December 26, 2026, that he did not expect his earlier call for citizens to lose weight to become a viral social media trend. The phrase originated from his March 9, 2025, press conference statement promoting the government's three-year 'Weight Management Year' initiative launched in 2024 to curb chronic diseases.

telegram · zaihuapd · Dec 28, 04:30

**「Background」** In 2024, 16 Chinese government departments jointly launched a three-year campaign to improve public weight management awareness, aiming to address health issues like cardiovascular disease, diabetes, and high blood pressure while potentially reducing medical insurance expenditures.

**Tags**: `#public health`, `#healthcare policy`, `#demographics`, `#chronic disease`

---
{% endraw %}
