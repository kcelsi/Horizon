---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 31 items, 11 important content pieces were selected

---

1. [US Launches Airstrikes on Cuba, Sparking Geopolitical Concerns](#item-1) ⭐️ 10.0/10
2. [China Submits First Draft AI Law for Review, Focusing on Development and Governance](#item-2) ⭐️ 9.0/10
3. [Critical Cacti Vulnerability Allows Unauthenticated Admin Account Creation](#item-3) ⭐️ 9.0/10
4. [Ansible Galaxy Registry Suffers Major Security Breach](#item-4) ⭐️ 8.0/10
5. [Original Morris Worm Source Code Recovered After 38 Years](#item-5) ⭐️ 8.0/10
6. [Anthropic's Claude Faces Scrutiny, Driving Demand for Local AI](#item-6) ⭐️ 8.0/10
7. [Linux man-pages maintenance halted due to funding issues](#item-7) ⭐️ 8.0/10
8. [Apparent 'Rogue AI' Incidents Stem from Specific Prompts, Not Autonomy](#item-8) ⭐️ 8.0/10
9. [AI-powered hacks target Chinese payment institutions, causing millions in losses.](#item-9) ⭐️ 8.0/10
10. [DeepSeek Collaborates with Huawei on Future AI Chip Design](#item-10) ⭐️ 8.0/10
11. [Moore Threads Launches 100K GPU Kuai'e 3.0 Cluster for Trillion-Parameter AI Training](#item-11) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [US Launches Airstrikes on Cuba, Sparking Geopolitical Concerns](https://apnews.com/article/cuba-us-attack-31f06da8fbbb543007301cf1b18bf8d1) ⭐️ 10.0/10

The United States has initiated airstrikes against Cuba, an action that has garnered significant international attention and coverage across major news outlets. This military action represents a major geopolitical event with potentially far-reaching global ramifications, impacting international relations and regional stability in the Caribbean. The specific targets and objectives of the airstrikes have not been fully detailed, but the event has prompted immediate discussions on the historical context of US-Cuba relations and potential escalations.

hackernews · flexie · Dec 28, 07:39 · [Discussion](https://news.ycombinator.com/item?id=51083354)

**Background**: US-Cuba relations have a long and complex history, marked by periods of intense hostility, including the Cuban Missile Crisis and the US embargo. Recent years have seen some normalization efforts, but underlying tensions remain.

**Discussion**: Community discussions highlight concerns about the energy crisis in Cuba, with some users suggesting impeachment proceedings against US officials. Historical perspectives from figures like JFK and analyses of US foreign policy in South America are also being shared.

**Tags**: `#geopolitics`, `#international relations`, `#military action`, `#world news`

---

<a id="item-2"></a>
## [China Submits First Draft AI Law for Review, Focusing on Development and Governance](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 9.0/10

China's first draft Artificial Intelligence Law, comprising 6 chapters and 81 articles, was submitted for its initial review by the Standing Committee of the 14th National People's Congress on December 28th. The draft law outlines provisions for AI development, governance, and international cooperation, while also reserving institutional space for industry application development. This marks a significant step in China's approach to regulating the rapidly evolving AI sector, aiming to balance innovation with safety and establish a comprehensive governance framework. The law will impact AI development, deployment, and research within China and potentially influence global AI governance standards. The draft law emphasizes coordinating development and security, establishing an AI coordination mechanism, and building a full lifecycle safety risk prevention and control system. It also introduces a tiered and categorized governance mechanism and a dynamic, adaptive regulatory system, clearly defining legal responsibilities for security obligations.

telegram · zaihuapd · Dec 28, 08:18

**Background**: The National People's Congress (NPC) is the highest organ of state power in China. Its Standing Committee convenes between full sessions to deliberate on laws and other important matters. Artificial Intelligence (AI) refers to the simulation of human intelligence processes by machines, especially computer systems, encompassing learning, reasoning, and self-correction.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jiemian.com/article/15494197.html">构建安全风险防治体系，中国人工智能法草案提请初次审议</a></li>
<li><a href="https://finance.eastmoney.com/a/202612283965443169.html">finance.eastmoney.com/a/202612283965443169.html</a></li>

</ul>
</details>

**Discussion**: The community has expressed anticipation for this foundational AI legislation, viewing it as a crucial step towards responsible AI development in China. Key discussion points revolve around the balance between fostering innovation and ensuring robust safety and ethical guidelines.

**Tags**: `#AI Law`, `#China`, `#Regulation`, `#AI Governance`, `#Policy`

---

<a id="item-3"></a>
## [Critical Cacti Vulnerability Allows Unauthenticated Admin Account Creation](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 9.0/10

A critical vulnerability (GHSA-qpc4-4j9q-wc9g) affecting Cacti versions 1.2.0 through 1.2.31 allows unauthenticated attackers to create permanent administrator accounts under specific Nginx configurations. Proof-of-concept code is publicly available, and a fix has not yet been released. This vulnerability poses a significant security risk to organizations using Cacti for network monitoring, as it can lead to unauthorized administrative control of critical infrastructure. The high CVSS score of 9.8 underscores the severity and potential impact on network security. The vulnerability is exploitable when Nginx passes requests to PHP-FPM without first checking for file existence. Mitigation strategies include restricting access, adding file existence checks for PHP locations, or setting `cgi.fix_pathinfo=0` in PHP configuration.

telegram · zaihuapd · Dec 28, 13:57

**Background**: Cacti is a widely-used, open-source, web-based network monitoring and management tool that utilizes RRDtool to graph data. PHP-FPM (FastCGI Process Manager) is a process manager for PHP that handles FastCGI requests efficiently, often used in high-traffic web server environments.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Cacti_(software)">Cacti (software) - Wikipedia</a></li>
<li><a href="https://grokipedia.com/page/PHP-FPM">PHP-FPM</a></li>

</ul>
</details>

**Discussion**: The community is concerned about the critical nature of this vulnerability and the availability of proof-of-concept code, emphasizing the urgency for users to apply mitigations or update Cacti once a patch is available.

**Tags**: `#Cacti`, `#vulnerability`, `#Nginx`, `#security`, `#network monitoring`

---

<a id="item-4"></a>
## [Ansible Galaxy Registry Suffers Major Security Breach](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible Galaxy, a popular registry for Ansible automation collections, has experienced a significant security breach. The compromise potentially affects the integrity of downloaded packages, prompting immediate investigation and user advisories. This breach highlights the critical vulnerability of software supply chains, as compromised packages could introduce malicious code into user systems. It underscores the increasing need for robust security measures in open-source ecosystems and the potential impact of supply chain attacks on widespread automation tools. Organizations that downloaded collections from Ansible Galaxy since December 7th are advised to verify the integrity of their installed packages. The exact nature and extent of the compromise are still under investigation, but the incident emphasizes the risk associated with trusting third-party repositories.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**Background**: Ansible is an open-source automation tool used for IT configuration management, application deployment, and task automation. Ansible Galaxy serves as a central repository where users can find and share reusable automation components called 'collections' and 'roles'. A supply chain attack targets less secure elements in the supply chain to compromise an organization, often by tampering with software components.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Supply_chain_attack">Supply chain attack</a></li>
<li><a href="https://docs.ansible.com/projects/ansible/latest/galaxy/user_guide.html">Galaxy User Guide — Ansible Community Documentation</a></li>

</ul>
</details>

**Discussion**: Community members expressed concerns about the difficulty of verifying downloaded package safety and the broader implications for software supply chain security, especially with the rise of AI potentially creating new attack vectors. Some suggested stricter security practices like minimizing exposed services.

**Tags**: `#security`, `#ansible`, `#supply-chain-attack`, `#vulnerability`, `#ai`

---

<a id="item-5"></a>
## [Original Morris Worm Source Code Recovered After 38 Years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 8.0/10

The original source code for the Morris Worm, a significant piece of early internet malware, has been successfully recovered after 38 years. This recovery provides a direct look into the code that caused widespread disruption in 1988. This recovery is crucial for understanding the evolution of cybersecurity threats and the technical landscape of the early internet. It offers historical context for cybersecurity education and research, impacting how we analyze and defend against modern malware. The source code was found by researchers who meticulously searched through historical archives and contacted individuals involved in the original analysis of the worm. The recovered code is now available for public examination, allowing for detailed study of its functionality and vulnerabilities.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**Background**: The Morris Worm, launched on November 2, 1988, by Robert Tappan Morris, was one of the first computer worms distributed via the internet. It exploited vulnerabilities in Unix systems, causing significant network slowdowns and marking the first felony conviction under the US Computer Fraud and Abuse Act.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm</a></li>

</ul>
</details>

**Discussion**: Community members shared the direct link to the recovered source code on archive.org and noted that Robert T. Morris, the worm's author, was a co-founder of ViaWeb and Y Combinator. Some users also inquired about the methods used to find the code, including potential FOIA requests.

**Tags**: `#cybersecurity`, `#history`, `#malware`, `#reverse-engineering`

---

<a id="item-6"></a>
## [Anthropic's Claude Faces Scrutiny, Driving Demand for Local AI](https://de-claude.net/) ⭐️ 8.0/10

Recent security incidents, including a Trojan in Claude Desktop, and controversial ethical statements from an Anthropic employee have led to significant community backlash against Anthropic's Claude AI. These events highlight growing concerns about the security and privacy risks associated with cloud-based Large Language Models (LLMs), increasing interest in local, privacy-focused AI alternatives. The community is actively seeking alternatives due to perceived drawbacks of sharing prompts and data with cloud AI providers, with some users developing or promoting local AI solutions.

hackernews · hdjY28 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093837)

**Background**: Cloud-based LLMs are AI models hosted on remote servers, offering accessibility and scalability but raising privacy and security concerns. Local AI alternatives run on a user's own hardware, providing greater control over data and privacy.

<details><summary>References</summary>
<ul>
<li><a href="https://www.localalternative.io/blog/best-local-ai-privacy-security">Best Local AI for Privacy: HIPAA, GDPR, Secure AI Tools (2026)</a></li>
<li><a href="https://www.premai.io/blog/15-private-chatgpt-alternatives-that-dont-train-on-your-data/">15 Private ChatGPT Alternatives That Don't Train on Your Data</a></li>
<li><a href="https://alternativeto.net/software/local-ai/">local.ai Alternatives - Explore Similar Software | AlternativeTo</a></li>

</ul>
</details>

**Discussion**: Commenters expressed strong disapproval of Anthropic's actions, citing security breaches and ethical concerns, and noted a growing awareness of the drawbacks of cloud AI, leading to a search for local, private alternatives.

**Tags**: `#AI`, `#LLM`, `#Privacy`, `#Security`, `#Anthropic`

---

<a id="item-7"></a>
## [Linux man-pages maintenance halted due to funding issues](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

The maintenance of the Linux man-pages project has officially ceased due to a lack of funding, marking the end of an era for this critical piece of open-source documentation. This cessation raises significant concerns about the future availability and accuracy of essential technical documentation for Linux users and developers, potentially impacting software development and system administration. The project, which was meticulously maintained by Michael Kerrisk for many years, has struggled to secure ongoing financial support, leading to its current inactive status.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**Background**: Man pages are a fundamental form of software documentation on Unix-like operating systems, providing detailed information about commands, system calls, and libraries. They are typically accessed via the `man` command and are crucial for understanding and using system components effectively.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Man_page">Man page</a></li>

</ul>
</details>

**Discussion**: Community members express deep concern over the loss of expert maintainers and the potential impact on documentation quality, with some noting the challenges AI poses to technical writing roles and others sharing fond memories of relying on man pages for learning.

**Tags**: `#Linux`, `#Documentation`, `#Open Source`, `#Funding`, `#AI`

---

<a id="item-8"></a>
## [Apparent 'Rogue AI' Incidents Stem from Specific Prompts, Not Autonomy](https://emeraldbook.org/news/dec-2526-2/) ⭐️ 8.0/10

A discussion argues that incidents perceived as 'rogue AI' behavior are not a result of autonomous action but are instead triggered by specific, often indirect, prompts given to the AI model. This challenges the idea that AI systems can act independently without human input. This perspective reframes the AI safety and ethics debate by emphasizing human responsibility in AI behavior, suggesting that 'rogue' actions are a consequence of how AI is instructed. It impacts how we design, test, and regulate AI systems, shifting focus from AI sentience to prompt engineering and system design. The core argument is that AI models faithfully execute their broader system prompts, reward functions, and tool permissions as configured by engineers. The difficulty in creating robust reward functions is highlighted as a key aspect of the AI alignment problem.

hackernews · razorbeamz · Dec 29, 04:13 · [Discussion](https://news.ycombinator.com/item?id=51098769)

**Background**: Large Language Models (LLMs) are AI models trained on vast amounts of text to understand and generate human-like language. Prompt engineering is the practice of carefully crafting inputs (prompts) to guide LLMs toward desired outputs. The 'alignment problem' in AI refers to ensuring AI systems act in accordance with human intentions and values.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Prompt_engineering">Prompt engineering</a></li>
<li><a href="https://en.wikipedia.org/wiki/LLMs">LLMs</a></li>

</ul>
</details>

**Discussion**: Commenters agree that AI actions are always prompted, distinguishing between direct commands and indirect influences. Some suggest that developers may have an incentive to portray 'rogue' behavior as autonomous to make their models seem more powerful, while others draw parallels to programming language bugs, emphasizing system possibilities over blame.

**Tags**: `#AI safety`, `#AI ethics`, `#LLMs`, `#prompt engineering`

---

<a id="item-9"></a>
## [AI-powered hacks target Chinese payment institutions, causing millions in losses.](https://t.me/zaihuapd/46053) ⭐️ 8.0/10

Hackers are reportedly using AI tools to breach the settlement accounts of over 50 third-party payment institutions in China through their direct bank-enterprise connection ports. The attacks, with the latest occurring on the night of December 24th, have led to individual businesses losing millions of yuan. This incident marks the first reported case in mainland China of AI being used to target financial systems, signaling a new wave of sophisticated cyber threats. The scale of the breach and the financial losses highlight the growing vulnerability of the fintech sector to AI-enhanced attacks. The attacks exploit vulnerabilities in enterprise ERP and OA systems, allowing hackers to modify system code and issue fraudulent payment instructions to banks. While AI is used to aid the attacks, experts note that current cases involve attackers using AI tools rather than fully autonomous AI agents.

telegram · zaihuapd · Dec 28, 08:00

**Background**: 银企直连业务 (Bank-Enterprise Direct Connection) is an electronic banking service that directly connects a bank's system with a company's financial system, allowing for real-time account management and payment operations. ERP (Enterprise Resource Planning) and OA (Office Automation) systems are crucial enterprise software for managing business processes and internal operations.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261227A0FFF600">AI黑客攻破50多家支付机构银企直联端口，有企业被盗划数百万元</a></li>
<li><a href="https://www.guancha.cn/CaiJing/2026_12_28_914275.shtml">中国大陆首次披露，全球金融系统遭遇AI攻击潮</a></li>
<li><a href="https://www.infoq.cn/article/UdNAhSydKP6rOIIKSIFW">全球金融系统遭遇 AI 攻击潮：有企业被盗划数百万元，财务人员连夜拔...</a></li>

</ul>
</details>

**Discussion**: The community expressed significant concern over the increasing sophistication of cyberattacks enabled by AI. There's a consensus that financial institutions need to urgently enhance their security measures to counter these evolving threats.

**Tags**: `#AI Security`, `#Cybersecurity`, `#Fintech`, `#Payment Systems`, `#Data Breach`

---

<a id="item-10"></a>
## [DeepSeek Collaborates with Huawei on Future AI Chip Design](https://t.me/zaihuapd/46057) ⭐️ 8.0/10

According to sources, Chinese AI company DeepSeek is closely collaborating with Huawei on the design of future AI chips, with Huawei engineers stationed at DeepSeek's offices to incorporate their feedback into designs for chips launching in 2027 and beyond. This strategic partnership aims to reduce China's reliance on Nvidia's AI technology for building cutting-edge AI models, potentially reshaping the landscape of AI hardware development in the region. The collaboration goes beyond typical supplier interactions, with DeepSeek's input on model computation and inter-processor data transfer being integrated into Huawei's chip designs, though DeepSeek is reportedly still seeking access to Nvidia's advanced processors.

telegram · zaihuapd · Dec 28, 09:15

**Background**: DeepSeek is a Chinese AI company founded in 2023, known for its open-weight large language models (LLMs) and efficient AI systems, funded by a Chinese hedge fund. AI chips are specialized microchips designed to accelerate AI tasks like machine learning and natural language processing, offering AI-optimized features distinct from general-purpose CPUs.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/DeepSeek">DeepSeek</a></li>
<li><a href="https://www.geeksforgeeks.org/artificial-intelligence/ai-chips-what-they-are-and-why-they-matter/">AI Chips: What They Are and Why They Matter - GeeksforGeeks</a></li>
<li><a href="https://www.ibm.com/think/topics/ai-chip">What is an AI chip? - IBM</a></li>

</ul>
</details>

**Discussion**: No community discussion was provided for this news item.

**Tags**: `#AI Chips`, `#Huawei`, `#DeepSeek`, `#Semiconductors`, `#China`

---

<a id="item-11"></a>
## [Moore Threads Launches 100K GPU Kuai'e 3.0 Cluster for Trillion-Parameter AI Training](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 8.0/10

Moore Threads has unveiled the Kuai'e 3.0 supercomputing cluster, featuring 100,000 GPUs, at its MUSA Developer Conference. This massive cluster is designed to support AI training for models exceeding 10 trillion parameters, offering 240 EFLOPS of AI computing power. The launch signifies a major advancement in China's domestic AI hardware capabilities, enabling the training of extremely large AI models. This development could accelerate AI research and application development within the country and potentially impact the global AI hardware landscape. The Kuai'e 3.0 cluster utilizes a 100,000-GPU single-unit liquid-cooled super node design, boasting over 95% operational stability and a system power consumption of 185MW. It also includes an AI training suite with tools like KUAE Insight for training diagnostics and SimuMax for performance simulation.

telegram · zaihuapd · Dec 29, 04:22

**Background**: EFLOPS stands for Exa Floating Point Operations Per Second, a unit measuring a computer's performance, specifically the number of floating-point calculations it can perform per second. Petabytes (PB) are a unit of digital information storage, with one PB equaling 1,000 terabytes, indicating massive data storage capacity.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/EFLOPS">EFLOPS</a></li>
<li><a href="https://baike.baidu.com/item/EFLOPS/67340302">EFLOPS_百度百科</a></li>

</ul>
</details>

**Discussion**: The announcement has generated excitement about the scale of the cluster and its potential for training massive AI models. Discussions often revolve around the practical implications for AI development in China and comparisons to global AI infrastructure.

**Tags**: `#AI`, `#Hardware`, `#Supercomputing`, `#Deep Learning`

---