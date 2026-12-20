---
layout: default
title: "Horizon Summary: 2026-12-20 (EN)"
date: 2026-12-20
lang: en
---

> From 27 items, 6 important content pieces were selected

---

1. [OpenAI Proves BSD Conjecture for Elliptic Curves, Verified in Lean](#item-1) ⭐️ 9.0/10
2. [Coding as a Blind Developer: Tools and Experiences](#item-2) ⭐️ 8.0/10
3. [1Password halts Linux use after fake job interview breach](#item-3) ⭐️ 8.0/10
4. [OpenAI AI Autonomously Develops and Optimizes Chip Kernels in 28 Hours](#item-4) ⭐️ 8.0/10
5. [Fudan University Develops Edible 'Noodle Battery' for Implanted Devices](#item-5) ⭐️ 8.0/10
6. [OpenAI Merges ChatGPT Chat and Work, Enhancing Reasoning and Functionality](#item-6) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [OpenAI Proves BSD Conjecture for Elliptic Curves, Verified in Lean](https://www.alphaxiv.org/pdf/2612.birch-and-swinnerton-dyer-rank-conjecture) ⭐️ 9.0/10

OpenAI has published a paper proving the rank formula of the Birch and Swinnerton-Dyer (BSD) conjecture for all elliptic curves over rational numbers. Accompanying this mathematical breakthrough, they have also released formal verification of the results in the Lean theorem prover. This is a landmark achievement in number theory, resolving a major open problem that has significant implications for understanding the arithmetic of elliptic curves. The formal verification adds a high degree of confidence in the correctness of the proof. The proof establishes that the rank of the group of rational points on an elliptic curve E over Q is equal to the order of the zero of its L-function L(E,s) at s=1. The formalization in Lean covers this core result, along with related theorems on Tate–Shafarevich groups and L-functions, but excludes generalizations to higher symmetric powers.

telegram · zaihuapd · Dec 20, 01:54

**Background**: The Birch and Swinnerton-Dyer conjecture, formulated in the 1960s, relates the arithmetic properties of elliptic curves to the behavior of their L-functions. It is one of the Clay Mathematics Institute's Millennium Prize Problems. Formal verification, using tools like Lean, involves using mathematical logic to rigorously prove the correctness of mathematical statements or software.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Birch_and_Swinnerton-Dyer_conjecture">Birch and Swinnerton-Dyer conjecture</a></li>
<li><a href="https://www.claymath.org/millennium/birch-and-swinnerton-dyer-conjecture/">Birch and Swinnerton - Dyer Conjecture - Clay Mathematics Institute</a></li>
<li><a href="https://www.alphaxiv.org/guides/lean">Lean and Verifiable Mathematics | alphaXiv</a></li>

</ul>
</details>

**Discussion**: The community has reacted with excitement and awe at this significant mathematical breakthrough, particularly noting the impressive feat of formal verification in Lean, which lends strong credibility to the complex proof.

**Tags**: `#mathematics`, `#number theory`, `#AI`, `#formal verification`, `#BSD conjecture`

---

<a id="item-2"></a>
## [Coding as a Blind Developer: Tools and Experiences](https://quin.fyi/posts/what-code-looks-like.html) ⭐️ 8.0/10

This article details the practical methods and assistive technologies blind developers use to write and interact with software code, offering a firsthand account of their development process. It provides a unique perspective on software development accessibility, highlighting how individuals with visual impairments can effectively contribute to the tech industry and challenging common assumptions about coding. The author discusses the use of screen readers like NVDA and JAWS, command-line interfaces, and specialized tools such as Emacspeak, which transforms text into spatially compressed audio.

hackernews · mwcampbell · Dec 19, 14:10 · [Discussion](https://news.ycombinator.com/item?id=50965110)

**Background**: Blind developers rely on assistive technologies to perceive and interact with digital information. Screen readers convert text on the screen into synthesized speech or Braille output via a refreshable Braille display. Tools like Emacspeak offer unique auditory interfaces for complex tasks.

<details><summary>References</summary>
<ul>
<li><a href="https://zipdo.co/best/screenreader-software/">Top 9 Best Screenreader Software : 2026 Comparison</a></li>
<li><a href="https://en.wikipedia.org/wiki/Refreshable_braille_display">Refreshable braille display - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Community members shared their own experiences, including working with blind developers and using specific screen readers like JAWS. Some users expressed interest in higher-fidelity audio representations of code and shared related articles about blind programmers.

**Tags**: `#accessibility`, `#software development`, `#blindness`, `#programming`, `#human-computer interaction`

---

<a id="item-3"></a>
## [1Password halts Linux use after fake job interview breach](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662) ⭐️ 8.0/10

1Password is discontinuing the use of Linux devices for corporate work following a security breach initiated by a fake job interview. The incident involved a developer running a malicious coding exercise on their personal computer, which led to the compromise of their GitHub authentication token. This breach highlights significant security vulnerabilities in corporate device management and the potential risks associated with remote work and developer tools. It raises critical questions about securing development environments and the effectiveness of current security policies in the face of sophisticated social engineering tactics. The attack vector involved a fake job interview where a recruiter provided a malicious coding exercise, leading to the theft of the developer's GitHub credentials. Although some customer names and email addresses were accessed, 1Password confirmed that no customer vault contents were compromised.

hackernews · taubek · Dec 19, 15:15 · [Discussion](https://news.ycombinator.com/item?id=50965782)

**Background**: The incident underscores the growing trend of 'fake job interview' phishing campaigns, which exploit job seekers' hopes by using legitimate-looking platforms and social engineering tactics to steal credentials. These attacks often involve fake interview pages and credential harvesting mechanisms, targeting sensitive accounts like GitHub.

**Discussion**: Community members expressed surprise at the fundamental security lapse, questioning why inbound remote connections were not blocked and why corporate credentials were on personal devices. Some argued that the issue is not OS-specific but rather a failure in fundamental security policies and device management, while others pointed out the difficulty of robust Linux MDM solutions compared to macOS.

**Tags**: `#cybersecurity`, `#linux`, `#data breach`, `#devops`, `#information security`

---

<a id="item-4"></a>
## [OpenAI AI Autonomously Develops and Optimizes Chip Kernels in 28 Hours](https://openai.com/index/faster-inference-with-etched/) ⭐️ 8.0/10

OpenAI has partnered with Etched to demonstrate an AI model autonomously generating and optimizing inference software for Etched's novel silicon architecture, achieving 97% of the theoretical performance limit (roofline) for a Kimi-K3 Gated MLA kernel in just 28 hours. This breakthrough significantly accelerates the traditionally time-consuming process of software development for specialized hardware, potentially revolutionizing chip design and performance optimization by leveraging AI for rapid, efficient code generation. The AI model, unfamiliar with Etched's architecture, wrote the Kimi-K3 Gated MLA kernel from scratch and optimized it to 97% of its roofline performance, with cosine similarity above 0.999, demonstrating high numerical accuracy and efficiency.

telegram · zaihuapd · Dec 19, 04:18

**Background**: The roofline model is a performance modeling tool used to estimate the theoretical performance limits of a compute kernel on specific hardware, helping identify bottlenecks. Etching in microfabrication refers to processes used to remove material from a substrate, crucial for creating chip structures.

**Discussion**: The community is impressed by the speed and efficiency of AI in generating optimized code for novel hardware, highlighting the potential for AI to drastically reduce development cycles in hardware and software engineering.

**Tags**: `#AI`, `#Hardware Acceleration`, `#Chip Design`, `#Performance Optimization`, `#OpenAI`

---

<a id="item-5"></a>
## [Fudan University Develops Edible 'Noodle Battery' for Implanted Devices](https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily) ⭐️ 8.0/10

Researchers at Fudan University have created an edible 'noodle battery' called 'B-noodle' that utilizes stomach fluid as an electrolyte to power implanted medical devices. A single 5 cm battery stores 11 milliwatt-hours of energy, which is approximately 18 times the daily requirement for devices like pacemakers. This innovation offers a potential solution for powering implanted medical devices without the need for external charging or invasive surgeries for battery replacement. It could significantly improve patient comfort and reduce the risks associated with traditional implanted power sources. The battery is designed to operate for only 24 hours due to the effects of gastrointestinal motility and digestive fluids, and its current zinc usage is close to the human safe intake limit. While tested in rodents and pigs without adverse effects, it is not yet approved for human use, and long-term safety and efficacy require further investigation.

telegram · zaihuapd · Dec 19, 11:44

**Background**: Implanted medical devices, such as pacemakers and nerve stimulators, are crucial for managing various health conditions but require a reliable power source. Traditional batteries often necessitate surgical replacement, posing risks and inconvenience. Edible batteries are a novel concept aiming to provide power from ingestible components, potentially using bodily fluids as electrolytes.

<details><summary>References</summary>
<ul>
<li><a href="https://electrek.co/2023/04/20/scientists-in-italy-invented-the-first-edible-rechargeable-battery/">Scientists in Italy invented the first edible rechargeable battery</a></li>
<li><a href="https://www.popularmechanics.com/science/energy/a43623951/scientists-invented-fully-edible-battery/">Scientists Invented a Fully Edible Battery : What Does It Do?</a></li>

</ul>
</details>

**Discussion**: The development is seen as a promising step towards less invasive medical technology, though concerns remain about the short operational lifespan and the safety of long-term zinc exposure in humans.

**Tags**: `#biomedical engineering`, `#wearable technology`, `#medical devices`, `#energy storage`, `#novel materials`

---

<a id="item-6"></a>
## [OpenAI Merges ChatGPT Chat and Work, Enhancing Reasoning and Functionality](https://t.me/zaihuapd/45890) ⭐️ 8.0/10

OpenAI is merging the "Chat" and "Work" tabs within ChatGPT, allowing users to perform tasks like asking questions, building websites, and creating presentations within a single conversation. The update also introduces an "Instant" mode that automatically increases reasoning depth for complex tasks, with a manual slider for user control. This integration streamlines the user experience by consolidating multiple functionalities into one interface, making ChatGPT a more versatile tool for both everyday queries and complex project work. It signifies a move towards more capable and adaptable AI assistants that can handle a wider range of user needs. The "Instant" mode's enhanced reasoning capabilities are designed for complex tasks, and users can manually adjust the reasoning depth via a slider. The update began rolling out to Pro users on December 14th and will expand to Plus, Business, and Enterprise users in the coming weeks.

telegram · zaihuapd · Dec 20, 00:01

**Background**: ChatGPT is a conversational AI model developed by OpenAI. The "Instant" mode, as seen in previous versions like GPT-5.3 Instant and GPT-5.5 Instant, refers to a setting that influences the model's processing speed and depth of analysis for a given request. Reasoning level controls how much computational time the model can dedicate to solving a problem.

<details><summary>References</summary>
<ul>
<li><a href="https://help.openai.com/en/articles/20001354-choosing-a-model-in-chatgpt">Choosing a model in ChatGPT | OpenAI Help Center</a></li>

</ul>
</details>

**Discussion**: Users are expressing excitement about the consolidation of features, anticipating a more efficient workflow. Some are curious about the specific performance improvements in the "Instant" mode and how it impacts response times for different types of queries.

**Tags**: `#AI`, `#ChatGPT`, `#OpenAI`, `#Product Update`, `#User Experience`

---