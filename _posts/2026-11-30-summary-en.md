---
layout: default
title: "Horizon Summary: 2026-11-30 (EN)"
date: 2026-11-30
lang: en
---

> From 29 items, 8 important content pieces were selected

---

1. [Nearly 2 Billion Credentials Exposed in Publicly Accessible Database](#item-1) ⭐️ 8.0/10
2. [TrojanMaxxing: Efficient Backdoor Injection in VLMs via Weight-Space Programming](#item-2) ⭐️ 8.0/10
3. [EU Regulations Make Low-Cost Email Services Economically Unfeasible](#item-3) ⭐️ 8.0/10
4. [inclusionAI Releases Ling-1T, a Trillion-Parameter Non-Chain-of-Thought Model](#item-4) ⭐️ 8.0/10
5. [Nvidia Controls AI Chip Allocation, Dictating Supply to Cloud Giants](#item-5) ⭐️ 8.0/10
6. [UT Dallas Team Encodes Data in Living Human Cells Using DNA CODEC](#item-6) ⭐️ 8.0/10
7. [Amazon to Sell Custom AI Chips, Aiming for Fourth Major Business Pillar](#item-7) ⭐️ 8.0/10
8. [ASML and TSMC Plan Larger EUV Photomasks for Increased Efficiency](#item-8) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Nearly 2 Billion Credentials Exposed in Publicly Accessible Database](https://www.expressvpn.com/research/2billion-credentials-exposed) ⭐️ 8.0/10

A publicly accessible database has been discovered containing nearly 2 billion user credentials, including email addresses and passwords. This massive exposure of credentials significantly increases the risk of account takeovers and identity theft for a vast number of users, impacting personal and potentially corporate security. The database was found to be unprotected and accessible to anyone, raising immediate concerns about the security practices of the entity responsible for its storage.

hackernews · basilgohar · Nov 29, 17:26 · [Discussion](https://news.ycombinator.com/item?id=50690043)

**Background**: Credentials, typically consisting of usernames and passwords, are used to authenticate users to online services. A data breach occurs when sensitive or confidential information is accessed or disclosed without authorization. Such incidents can lead to identity theft, financial loss, and other forms of cybercrime.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Data_breach">Data breach</a></li>

</ul>
</details>

**Discussion**: Community members are inquiring about whether the exposed dataset has been or can be indexed by services like 'Have I Been Pwned' and are discussing related unrelated leaks and potential mitigation strategies such as using Syncthing with Keepass.

**Tags**: `#cybersecurity`, `#data breach`, `#privacy`, `#information security`

---

<a id="item-2"></a>
## [TrojanMaxxing: Efficient Backdoor Injection in VLMs via Weight-Space Programming](https://arxiv.org/abs/2611.27425) ⭐️ 8.0/10

Researchers have introduced TrojanMaxxing, a novel method for injecting one-shot backdoors into Vision-Language Models (VLMs) by directly manipulating their weights in the weight space. This technique allows for the creation of hidden triggers that cause the VLM to produce specific, attacker-desired outputs when presented with certain inputs. This breakthrough poses significant security risks to VLMs, which are increasingly integrated into various applications, as it demonstrates a highly efficient way to compromise their integrity and reliability. The ability to inject backdoors with minimal effort could be exploited by malicious actors to manipulate AI systems, impacting trust and safety in AI deployments. TrojanMaxxing leverages weight-space programming, a technique where LLMs directly read and write the weights of other neural networks without traditional training loops. The 'one-shot' nature implies the backdoor can be injected with a single operation, making it stealthy and difficult to detect through standard model auditing.

hackernews · hvp1621 · Nov 29, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50689903)

**Background**: Vision-Language Models (VLMs) are AI systems that combine computer vision and natural language processing, enabling them to understand and generate content from both images and text. Weight-space programming is a machine learning approach that treats a neural network's weights as a programmable medium, allowing direct manipulation of model behavior without gradient descent. Backdoors in AI models are hidden functionalities that are activated by specific triggers, causing the model to behave maliciously.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Vision_Language_Models_(VLM)">Vision Language Models (VLM)</a></li>
<li><a href="https://en.wikipedia.org/wiki/Weight-space_programming">Weight-space programming</a></li>

</ul>
</details>

**Discussion**: Community members debated whether these AI 'backdoors' align with traditional definitions, noting they manipulate output rather than fundamentally altering model logic. Some suggested treating AI models like software binaries, emphasizing the need for caution with untrusted models, while others speculated about state-sponsored actors leveraging such techniques for espionage.

**Tags**: `#AI Security`, `#VLM`, `#Machine Learning`, `#Cybersecurity`, `#Backdoors`

---

<a id="item-3"></a>
## [EU Regulations Make Low-Cost Email Services Economically Unfeasible](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/) ⭐️ 8.0/10

The author explains that the cost of regulatory compliance, particularly due to the EU's NIS2 directive, makes it impossible to offer a €1 email inbox service. This highlights how stringent cybersecurity regulations can significantly increase operational costs for small businesses and service providers, potentially limiting competition and innovation in the digital market. The NIS2 directive imposes cybersecurity requirements on a wide range of entities, including providers of publicly available electronic communications services, necessitating legal counsel and potentially costly security measures.

hackernews · amaccuish · Nov 29, 18:35 · [Discussion](https://news.ycombinator.com/item?id=50690685)

**Background**: The NIS2 Directive is an EU cybersecurity law aimed at harmonizing and strengthening cybersecurity measures across member states. It expands the scope of the original NIS Directive to cover more sectors and entities deemed critical infrastructure or essential services, including digital infrastructure providers.

<details><summary>References</summary>
<ul>
<li><a href="https://digital-strategy.ec.europa.eu/en/policies/nis2-directive">NIS2 Directive: securing network and information systems</a></li>
<li><a href="https://www.sentinelone.com/cybersecurity-101/cybersecurity/what-is-nis2/">What Is NIS2? EU Cybersecurity Directive Explained - SentinelOne</a></li>
<li><a href="https://advisera.com/articles/what-is-nis2/">What is NIS2? An easy-to-understand guide | Advisera</a></li>

</ul>
</details>

**Discussion**: Commenters discussed the ambiguity of legal definitions within NIS2, the potential for misinterpretation, and compared it to similar regulatory burdens in other sectors and regions, such as e-waste handling for hardware sales.

**Tags**: `#NIS2`, `#EU Regulations`, `#Cybersecurity`, `#SaaS Costs`, `#Compliance`

---

<a id="item-4"></a>
## [inclusionAI Releases Ling-1T, a Trillion-Parameter Non-Chain-of-Thought Model](https://t.me/zaihuapd/45436) ⭐️ 8.0/10

inclusionAI has launched Ling-1T, the first flagship non-chain-of-thought model in its Ling 2.0 series, boasting one trillion total parameters and approximately 50 billion active parameters per token. The model was pre-trained on over 20 trillion high-quality reasoning-dense tokens and supports a context length of up to 128K. The release of Ling-1T signifies a major advancement in large language models, particularly with its trillion-parameter scale and its claim as a flagship non-chain-of-thought model. This development could push the boundaries of AI capabilities in complex reasoning tasks and influence future LLM architectures. Ling-1T demonstrates strong performance on complex reasoning benchmarks, including code generation, software development, competitive math, professional math, and logical reasoning. It is built on the Ling 2.0 architecture and utilizes a significant amount of reasoning-dense data for training.

telegram · zaihuapd · Nov 29, 13:08

**Background**: Non-chain-of-thought (non-CoT) models are a type of AI model that aims to achieve high performance without explicitly showing intermediate reasoning steps, potentially offering faster and cheaper inference compared to CoT models. Active parameters are the subset of a model's total parameters utilized during a single computation, such as generating a token, which contrasts with dense models where all parameters are active.

<details><summary>References</summary>
<ul>
<li><a href="https://benchlm.ai/best/non-reasoning-models">Best Non-Reasoning LLMs (November 2026) — Ranked by Benchmark ...</a></li>

</ul>
</details>

**Discussion**: The announcement has generated excitement about the potential of trillion-parameter models and the non-chain-of-thought approach. Some users are keen to see benchmarks and comparisons with existing leading models, while others are discussing the implications of active vs. total parameters for efficiency.

**Tags**: `#AI`, `#Large Language Models`, `#Deep Learning`, `#NLP`

---

<a id="item-5"></a>
## [Nvidia Controls AI Chip Allocation, Dictating Supply to Cloud Giants](https://www.theinformation.com/articles/unpacking-mystery-getting-chip-allocation-nvidia) ⭐️ 8.0/10

According to executives from server manufacturers like Dell and Supermicro, Nvidia holds the ultimate decision-making power over the allocation of its AI chips to major cloud providers. Nvidia collaborates with these manufacturers to determine how many chips each cloud customer receives. This strategic control allows Nvidia to maintain strong relationships with its key AI cloud customers and prevent them from switching to competitors like AMD or Google's TPUs. It is crucial for Nvidia to ensure a sufficient base of customers reliant on its chips, especially amid concerns of future AI chip oversupply. Nvidia's CEO, Jensen Huang, is closely monitoring chip distribution among cloud clients. Server manufacturers integrate Nvidia's chips into their products before selling them directly to cloud providers, acting as intermediaries in the supply chain.

telegram · zaihuapd · Nov 30, 01:42

**Background**: Nvidia is a leading designer of GPUs, which are essential for training and running large AI models. Competitors like AMD and Google, with its Tensor Processing Units (TPUs), are vying for market share in the rapidly growing AI chip sector. The demand for AI chips has surged due to the widespread adoption of generative AI technologies.

<details><summary>References</summary>
<ul>
<li><a href="https://techxplore.com/news/2026-11-ai-chips-special-nvidia.html">What are AI chips, and what's so special about Nvidia's?</a></li>
<li><a href="https://en.wikipedia.org/wiki/AMD">AMD - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The discussion highlights Nvidia's dominant market position and its effective strategies for maintaining customer loyalty and managing supply. Some might view this as a necessary measure to stabilize the market, while others may express concerns about potential monopolistic practices.

**Tags**: `#AI chips`, `#Nvidia`, `#Supply Chain`, `#Market Strategy`, `#Cloud Computing`

---

<a id="item-6"></a>
## [UT Dallas Team Encodes Data in Living Human Cells Using DNA CODEC](https://news.utdallas.edu/science-technology/data-storage-in-living-cells-2026/) ⭐️ 8.0/10

Researchers at UT Dallas have developed a DNA CODEC technology that encodes digital information into the genomes of living human cells, enabling secure storage and retrieval even after multiple cell divisions. This method successfully encoded 272 characters of a song into human kidney cells, which were accurately read after 10 cell divisions over a month. This breakthrough offers a novel method for secure data storage within biological systems, with potential applications in creating traceable genetic archives for genetically engineered cells and enhancing data security through biological encryption. The DNA CODEC technology combines high-density encoding with molecular obfuscation, requiring a separate 'masking sequence' as a key for information retrieval. Without the key, the data could have over 10^179 possible restoration results, making it highly secure. A small population of cells could store hundreds of megabytes, scaling to gigabytes with multi-locus writing.

telegram · zaihuapd · Nov 30, 02:05

**Background**: DNA (Deoxyribonucleic acid) is a molecule that carries the genetic instructions for the development, functioning, growth, and reproduction of all known organisms. The sequence of bases along DNA's backbone encodes biological information. Genetic engineering involves the artificial manipulation of DNA to modify an organism's traits.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nature.com/articles/s41467-026-78917-8.pdf">DNA CODEC: compressed obfuscated DNA encoding in cells for ...</a></li>

</ul>
</details>

**Discussion**: The community has expressed excitement about the potential for ultra-secure, biological data storage and the implications for traceability in genetic engineering. Some discussions revolve around the feasibility and scalability of such methods for widespread adoption.

**Tags**: `#Biotechnology`, `#Data Storage`, `#DNA Computing`, `#Genetic Engineering`, `#Cryptography`

---

<a id="item-7"></a>
## [Amazon to Sell Custom AI Chips, Aiming for Fourth Major Business Pillar](https://www.ithome.com/1/034/264.htm) ⭐️ 8.0/10

Amazon CEO Andy Jassy announced that the company will begin selling its self-developed AI chips to external businesses, a move founder Jeff Bezos believes could establish a multi-billion dollar business and become Amazon's fourth major pillar after Prime, online stores, and AWS. This strategic shift allows Amazon to leverage its custom silicon investments beyond its own cloud services, potentially disrupting the AI chip market dominated by companies like Nvidia and offering new revenue streams. The company projects this chip business could reach an annual scale of $50 billion if chips are sold directly, with potential to double to $100 billion by late 2027 based on current growth rates, and aims to challenge established players like Nvidia and AMD.

telegram · zaihuapd · Nov 30, 05:55

**Background**: Amazon has been developing custom AI chips like Trainium for training and Inferentia for inference to optimize performance and cost within its AWS cloud services. Selling these chips externally signifies a move to monetize these internal hardware developments in a highly competitive semiconductor market.

<details><summary>References</summary>
<ul>
<li><a href="https://aws.amazon.com/ai/machine-learning/trainium/">AI Accelerator - AWS Trainium - AWS - aws.amazon.com</a></li>
<li><a href="https://aws.amazon.com/ai/machine-learning/inferentia/">AI Chip - Amazon Inferentia - AWS</a></li>
<li><a href="https://techcrunch.com/2026/03/22/an-exclusive-tour-of-amazons-trainium-lab-the-chip-thats-won-over-anthropic-openai-even-apple/">An exclusive tour of Amazon's Trainium lab, the chip that's ...</a></li>

</ul>
</details>

**Discussion**: The announcement has generated excitement about Amazon's potential to challenge Nvidia's dominance in the AI chip space, with some noting the significant investment and technical hurdles involved in competing at this level.

**Tags**: `#AI Chips`, `#Amazon`, `#Business Strategy`, `#Semiconductors`

---

<a id="item-8"></a>
## [ASML and TSMC Plan Larger EUV Photomasks for Increased Efficiency](https://cn.nikkei.com/industry/itelectric-appliance/64910-2026-11-30-11-13-41.html) ⭐️ 8.0/10

ASML and TSMC are collaborating to expand the size of EUV photomasks from the current 6x6 inches to 6x12 inches. This initiative aims to potentially double the exposure efficiency in semiconductor manufacturing. This represents the first update to photomask size standards in over 30 years and is crucial for enabling future semiconductor manufacturing processes beyond the 2nm node. The increased efficiency could lead to more cost-effective and advanced chip production. The companies plan to establish a large-scale photomask trial production line by 2031 and commercialize new exposure equipment by 2033. The new 6x12 inch format is expected to be used for processes beyond 2nm.

telegram · zaihuapd · Nov 30, 06:42

**Background**: EUV lithography uses extreme ultraviolet light at a wavelength of around 13.5 nm to pattern semiconductor wafers. A photomask, also known as a reticle, acts as a precision stencil, transferring circuit patterns onto a substrate. Photomasks are typically made on low-thermal-expansion glass substrates with specialized coatings.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/EUV_lithography">EUV lithography - Wikipedia</a></li>
<li><a href="https://www.agcem.com/products/euv-mask-blanks/">EUV Mask Blanks | AGCEA - AGC Electronics America Photomasks explained: types, uses, and how to choose the ... TSMC, Samsung, and Intel Back 12-Inch Photomask Standard to ... Modeling, Designing, and Measuring EUV Photomasks High-NA EUV photomask push targets 12-inch mask pilot line</a></li>
<li><a href="https://en.wikipedia.org/wiki/Semiconductor_manufacturing_processes">Semiconductor manufacturing processes</a></li>

</ul>
</details>

**Discussion**: The community views this as a significant technological advancement, noting that doubling exposure efficiency is a major leap. There is anticipation for how this will impact future chip manufacturing costs and capabilities, especially for next-generation nodes.

**Tags**: `#semiconductor manufacturing`, `#EUV lithography`, `#ASML`, `#TSMC`, `#chip technology`

---