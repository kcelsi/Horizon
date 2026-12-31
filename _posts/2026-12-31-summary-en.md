---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 30 items, 8 important content pieces were selected

---

1. [Tech Giants Endorse US Guidance for Post-Quantum Cryptography Adoption](#item-1) ⭐️ 9.0/10
2. [NIST Deprecates RSA and ECC, Urges Transition to Post-Quantum Cryptography by 2028](#item-2) ⭐️ 8.0/10
3. [Visual Guide Explains How Large Language Models Work](#item-3) ⭐️ 8.0/10
4. [Fingerprinting Terminal Emulators via Escape Sequences](#item-4) ⭐️ 8.0/10
5. [Open-source WeChat Client Rebuilt in Rust on GitHub](#item-5) ⭐️ 8.0/10
6. [Xiaomi Releases Xiaomi-Robotics-U1 Embodied AI Model](#item-6) ⭐️ 8.0/10
7. [Google Gemini to gain screen automation for Android tasks](#item-7) ⭐️ 8.0/10
8. [Google's Gemini AI Model Code Stolen in Cloud Testing Environment Breach](#item-8) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Tech Giants Endorse US Guidance for Post-Quantum Cryptography Adoption](https://t.me/zaihuapd/46117) ⭐️ 9.0/10

Eight major technology companies, including Amazon, Google, Microsoft, and OpenAI, have jointly issued a statement strongly supporting US government guidance to accelerate the adoption of post-quantum cryptography (PQC) standards developed by NIST. This collective endorsement follows a recent advisory from the National Security Agency urging faster migration to PQC. This unified stance from leading tech firms signals a significant industry-wide commitment to preparing for the quantum computing threat, potentially accelerating the global transition to quantum-resistant encryption and enhancing overall cybersecurity. The statement specifically urges organizations to adopt NIST's PQC algorithms and expedite the migration process, with initial steps including inventorying cryptographic assets and upgrading to TLS 1.3. The companies are actively working to support this transition for organizations and governments.

telegram · zaihuapd · Dec 31, 01:54

**Background**: Post-quantum cryptography (PQC) refers to cryptographic algorithms designed to be secure against attacks from both classical and future quantum computers. Current widely used public-key algorithms are vulnerable to quantum computers running Shor's algorithm. NIST has been standardizing new PQC algorithms, with the first standards finalized in 2024, to address this future threat.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>
<li><a href="https://www.nist.gov/pqc">Post-quantum cryptography | NIST</a></li>
<li><a href="https://en.wikipedia.org/wiki/TLS_1.3">TLS 1.3</a></li>

</ul>
</details>

**Discussion**: The community generally views this as a positive and necessary step, acknowledging the urgency of the quantum threat. Some discussions highlight the complexity and cost of migration, while others emphasize the importance of industry-government collaboration.

**Tags**: `#cryptography`, `#cybersecurity`, `#NIST`, `#quantum computing`, `#industry standards`

---

<a id="item-2"></a>
## [NIST Deprecates RSA and ECC, Urges Transition to Post-Quantum Cryptography by 2028](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

NIST has announced a transition plan for cryptographic algorithms, deprecating RSA and elliptic-curve cryptography on curves P-384 and larger after December 31, 2028. This move accelerates the shift towards post-quantum cryptography standards like ML-KEM, ML-DSA, and SLH-DSA. This transition is critical for maintaining long-term data security against future quantum computer threats, affecting all systems relying on current public-key cryptography. Organizations must update their cryptographic practices to ensure continued protection of sensitive information. While RSA and larger ECC curves are deprecated after 2028, smaller ECC curves like P-256 and Ed25519 are already deprecated. The transition plan references post-quantum algorithm standards published by NIST in 2024.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**Background**: RSA and elliptic-curve cryptography (ECC) are widely used public-key cryptosystems that secure data transmission and digital signatures. However, they are vulnerable to attacks from powerful quantum computers. NIST, the U.S. National Institute of Standards and Technology, is leading the effort to standardize and transition to new cryptographic algorithms resistant to quantum threats.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography">NIST Report Provides Guidelines for Transition to Post ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/RSA_algorithm">RSA algorithm</a></li>

</ul>
</details>

**Discussion**: Community members expressed concerns about the 2028 timeline, with some finding it too long given the rapid pace of technological change, while others are seeking practical guidance on which algorithms to use for specific applications like SSH keys and JWTs.

**Tags**: `#cryptography`, `#cybersecurity`, `#NIST`, `#post-quantum`, `#algorithms`

---

<a id="item-3"></a>
## [Visual Guide Explains How Large Language Models Work](https://www.jonathanlhuang.com/llms/) ⭐️ 8.0/10

A new article provides an intuitive and highly visual guide to understanding the inner workings of Large Language Models (LLMs), explaining complex concepts through interactive elements and clear analogies. This resource demystifies AI, making advanced machine learning concepts accessible to a broader audience and potentially accelerating understanding and innovation in the field. The guide uses visual metaphors and interactive demonstrations to illustrate concepts like tokenization, embeddings, attention mechanisms, and the transformer architecture, which are fundamental to how LLMs process information.

hackernews · jonathanhuang · Dec 30, 16:38 · [Discussion](https://news.ycombinator.com/item?id=51120884)

**Background**: Large Language Models (LLMs) are a type of AI model trained on vast amounts of text data, enabling them to understand and generate human-like language. They are built upon deep learning architectures, notably the Transformer, which relies heavily on the attention mechanism to weigh the importance of different parts of the input data.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.google.com/machine-learning/crash-course/llm/transformers">LLMs : What's a large language model ? | Machine Learning</a></li>
<li><a href="https://en.wikipedia.org/wiki/Transformer_architecture">Transformer architecture</a></li>

</ul>
</details>

**Discussion**: The community found the guide to be beautifully put together and a valuable resource, with some users wishing for similar educational formats in traditional schooling and others suggesting follow-up topics like tool calls and reasoning.

**Tags**: `#AI`, `#LLM`, `#Machine Learning`, `#Deep Learning`, `#Explainability`

---

<a id="item-4"></a>
## [Fingerprinting Terminal Emulators via Escape Sequences](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 8.0/10

A talk presented at 40C3 demonstrated a novel method for fingerprinting terminal emulators by analyzing their unique responses to specific ANSI escape sequences, going beyond standard identification methods. This technique could have significant implications for security and user tracking, as it allows for the identification of specific terminal software and potentially its configuration, even when the terminal doesn't explicitly identify itself. The method involves sending carefully crafted escape sequences and observing subtle differences in how various terminal emulators interpret and respond, including timing and specific output characteristics, with a notable mention of a 'kitty filesystem leak'.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**Background**: A terminal emulator is a program that emulates a video terminal within a graphical user interface, allowing users to interact with a command-line interface. ANSI escape sequences are special codes embedded in text that control cursor movement, color, and other display attributes on terminals.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Terminal_emulator">Terminal emulator - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/ANSI_escape_code">ANSI escape code - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Community members discussed related research on terminal identification using Unicode width measurements and response latencies, shared alternative approaches like using plain text areas instead of emulators, and inquired about the availability of the fingerprinting code.

**Tags**: `#security`, `#terminal emulation`, `#fingerprinting`, `#systems research`

---

<a id="item-5"></a>
## [Open-source WeChat Client Rebuilt in Rust on GitHub](https://t.me/zaihuapd/46105) ⭐️ 8.0/10

A new open-source WeChat client, named agent-wechat, has been released on GitHub, completely rewritten in Rust from scratch. It successfully reimplements WeChat's native protocol and database, eschewing official clients, DLL hooks, and RPA. This project represents a significant technical feat in reverse-engineering and reimplementing a proprietary protocol, offering a fully independent and cross-platform WeChat experience. It demonstrates the power of Rust for complex system development and provides a valuable alternative for users. The client supports features like 1:1/group audio/video calls, SILK voice, Moments, and more, with capabilities for cross-platform desktop, CLI, and web interfaces (HTTP/SSE/WebSocket) using pure Rust, even compilable to WASM.

telegram · zaihuapd · Dec 30, 10:42

**Background**: DLL Hooking is a technique used to intercept function calls in a dynamic-link library (DLL), often employed for modifying or extending program behavior. RPA, or Robotic Process Automation, involves using software robots to automate repetitive tasks. WebAssembly (Wasm) is a binary instruction format for a stack-based virtual machine, enabling high-performance applications on the web and other platforms.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/GS-ZeroHook/ZeroHook">GitHub - GS-ZeroHook/ZeroHook: Keep your games hook -free: blocks...</a></li>
<li><a href="https://learn.microsoft.com/en-us/windows/win32/winmsg/using-hooks">Using Hooks - Win32 apps | Microsoft Learn</a></li>
<li><a href="https://www.microsoft.com/en-us/power-platform/products/power-automate/topics/robotic-process-automation/what-is-rpa">What Is RPA (Robotic Process Automation)? | Power Automate</a></li>
<li><a href="https://en.wikipedia.org/wiki/WebAssembly">WebAssembly - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The community is impressed by the technical achievement of reimplementing WeChat's protocol in Rust, especially the decision to avoid DLL hooks and RPA. There's excitement about the potential for a truly independent client and the use of Rust for such a complex task.

**Tags**: `#Rust`, `#WeChat`, `#Reverse Engineering`, `#Open Source`, `#Protocol Implementation`

---

<a id="item-6"></a>
## [Xiaomi Releases Xiaomi-Robotics-U1 Embodied AI Model](https://t.me/zaihuapd/46106) ⭐️ 8.0/10

Xiaomi has launched Xiaomi-Robotics-U1, an embodied AI model that unifies multi-view generation and editing capabilities into a single system. This model supports five types of operations: transfer, replacement, addition, removal, and movement. This release signifies a step forward in embodied AI, enabling more sophisticated control and manipulation of physical environments or robotic systems through AI. The model's reported performance improvements could lead to more capable robots and interactive AI applications. Xiaomi claims Xiaomi-Robotics-U1 achieves top scores in overall performance, instruction following, and multi-view consistency on their custom benchmark. Training with just 1-8 hours of real demonstrations significantly boosted the average success rate for five tasks from 11.1% to 82.2%.

telegram · zaihuapd · Dec 30, 11:40

**Background**: Embodied AI refers to artificial intelligence systems that are integrated into physical bodies or forms, allowing them to perceive, act, and learn within a physical environment, unlike purely informational AI. Multi-view generation and editing involves creating or modifying visual content from multiple perspectives, crucial for tasks like 3D reconstruction and robotic manipulation.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2612.01730">Xiaomi-Robotics-U1: Controllable Multi-View Generation and ...</a></li>
<li><a href="https://www.nvidia.com/en-us/glossary/embodied-ai/">What is Embodied AI ? | NVIDIA Glossary</a></li>

</ul>
</details>

**Discussion**: The announcement highlights the potential of embodied AI for practical applications, with particular interest in the model's ability to learn from limited real-world demonstrations and achieve high task success rates.

**Tags**: `#AI`, `#Robotics`, `#Computer Vision`, `#Embodied AI`

---

<a id="item-7"></a>
## [Google Gemini to gain screen automation for Android tasks](https://t.me/zaihuapd/46107) ⭐️ 8.0/10

Google is developing a 'screen automation' feature for its Gemini AI assistant, codenamed 'bonobo', which will enable it to directly control Android phones. This feature, discovered in the beta code of Google App version 17.4, will allow Gemini to perform tasks like placing orders and booking rides within specific applications. This new capability represents a significant advancement in AI's ability to interact with mobile operating systems, potentially transforming how users engage with their devices and third-party services. It could lead to more seamless and efficient task completion through voice or text commands. The underlying framework for this screen automation feature is reportedly being laid by Android 16 QPR3. Google also notes that screen captures during Gemini interactions may be reviewed by humans to improve services, indicating a potential privacy consideration.

telegram · zaihuapd · Dec 30, 12:10

**Background**: Gemini is Google's family of large language models and multimodal AI models, designed to understand and generate human-like text and process various types of information. Screen automation refers to the ability of software to automatically perform actions on a user interface, mimicking human interaction with a screen.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.android.com/about/versions/16/qpr3/get">Get Android 16 QPR beta builds</a></li>

</ul>
</details>

**Discussion**: Early reactions suggest excitement about the potential for increased AI assistance on mobile devices, though some users may express concerns about privacy and the extent of AI control over personal devices.

**Tags**: `#AI`, `#Google Gemini`, `#Mobile Automation`, `#Android`

---

<a id="item-8"></a>
## [Google's Gemini AI Model Code Stolen in Cloud Testing Environment Breach](https://t.me/zaihuapd/46123) ⭐️ 8.0/10

Google confirmed that its independent cloud testing environment, hosting Gemini models, was breached between December 24th and 25th. Attackers exploited a vulnerability related to employee credentials to steal code copies of the Gemini 4 Hydrogen and Gemini 4 Carbon models. This incident highlights significant security risks facing major AI development, as proprietary model code is a valuable target for competitors and malicious actors. The breach could impact Google's competitive edge and underscores the ongoing threats to AI intellectual property. Google's security team has blocked access and stated there's no evidence of model tampering, internal involvement, or unauthorized access to customer/training data or unreleased next-gen models. The investigation is ongoing with law enforcement.

telegram · zaihuapd · Dec 31, 05:00

**Background**: Gemini is Google's flagship family of large language models, designed for a wide range of tasks including coding, reasoning, and multimodal understanding. Gemini 4 Hydrogen is noted for its speed and efficiency in everyday coding and agentic workflows, while Gemini 4 Carbon is positioned for deep reasoning on complex code and research problems, both supporting a 1 million token context window.

<details><summary>References</summary>
<ul>
<li><a href="https://aistudio.google.com/models/hydrogen">Gemini 4 Hydrogen | Google AI Studio</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-4-hydrogen/">Gemini 4 Hydrogen - Model Card — Google DeepMind</a></li>
<li><a href="https://reapi.ai/models/gemini-4-carbon">Gemini 4 Carbon — Deep Reasoning for Hard Code & Research</a></li>

</ul>
</details>

**Discussion**: The news has generated concern within the AI community regarding the security of AI models and intellectual property. Discussions focus on the increasing sophistication of attacks targeting AI companies and the potential implications for future AI development.

**Tags**: `#AI security`, `#Gemini`, `#data breach`, `#Google`

---