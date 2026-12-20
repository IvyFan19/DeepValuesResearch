---
title: "Why AI Must Remain an Open Science: Evaluating Tiered Openness, Frontier Concentration, and Public Infrastructure"
date: "2026-12-15"
lang: "en"
category: "ai"
tickers: []
notebook_id: "fc85bc44-c617-4702-ade2-6ab799615539"
source_urls:
  - title: "Could You Patent the Sun? Why AI Must Remain an Open Science, Especially Now"
    url: "https://drfeifei.substack.com/p/could-you-patent-the-sun-why-ai-must"
youtube:
  - title: "Why Fei-Fei Li Wants AI Open: Transparency Fell 58 to 40"
    url: "https://youtu.be/TAiQlEGAMFI"
    lang: "en"
    publish_at: "2026-12-18T15:00:00Z"
  - title: "李飛飛：AI必須保持開放，但Meta Llama 2安全防護不到200美元就被拆除"
    url: "https://youtu.be/OVl6RO1_fFY"
    lang: "zh"
    publish_at: "2026-12-22T04:30:00Z"
podcast:
  - title: "Why Fei-Fei Li Wants AI Open: Transparency Fell 58 to 40"
    url: "https://open.spotify.com/episode/3CshoQCYJVONWh7wIAhibi"
    lang: "en"
  - title: "李飛飛：AI必須保持開放，但Meta Llama 2安全防護不到200美元就被拆除"
    url: "https://open.spotify.com/episode/2CyMRmhM63uhlKQBhHUWU0"
    lang: "zh"
generated_by: "NotebookLM + DeepValues editors"
disclosure: "AI-assisted"
---

# Why AI Must Remain an Open Science: Evaluating Tiered Openness, Frontier Concentration, and Public Infrastructure

The open Artificial Intelligence (AI) ecosystem research initiative is a strategic effort to balance private commercial development with public scientific access, ensuring foundational capabilities remain transparent, auditable, and broadly accessible. Recent empirical evaluations reveal a critical divergence: while frontier model capabilities are accelerating toward automated recursive self-improvement, model transparency among leading private laboratories has declined, with average disclosure scores dropping from 58 to 40 out of 100 within a single year. This widening information and resource asymmetry threatens to concentrate scientific discovery within a small group of corporate entities. Preserving open science through public compute infrastructure and tiered access frameworks is essential to ensure scientific progress, enable independent safety auditing, maintain public accountability, and democratize AI-driven breakthroughs across disciplines ranging from medicine to astrophysics.

## 1. The Challenge: Private Frontier Concentration vs. Public Scientific Infrastructure

AI research faces a structural transition from decades of open scientific collaboration to concentrated development within a small group of private frontier laboratories. As Dr. Fei-Fei Li highlights, a clear historical parallel occurred in June 2000 during the White House announcement of the draft human genome. That event brought together Francis Collins, who directed the publicly funded Human Genome Project, and Craig Venter of Celera Genomics, a private firm. President Clinton characterized the draft genome as "the most important, most wondrous map ever produced by humankind."

The contrasting trajectories of those two genomic initiatives illustrate the long-term trade-offs between private commercial products and public infrastructure. Celera Genomics placed its sequence behind a private paywall. Conversely, the publicly funded initiative led by Collins released its data immediately into the public domain for universal access. Over subsequent decades, the public dataset served as the foundation for modern biomedical science, enabling advances such as personalized precision oncology and mRNA-based COVID-19 vaccines. While private commercial entities capture immediate monetary returns, public scientific infrastructure yields compounding, long-term societal value.

In AI, private frontier laboratories operate under market incentives. Closed development allows firms to protect proprietary investments, recover capital expenditures, maintain competitive advantage, and address safety or security concerns. However, an exclusively closed ecosystem creates severe public sector deficits. When frontier models remain behind proprietary interfaces, non-corporate scientists cannot inspect underlying model architectures, training methodologies, or internal representations. 

This environment is further strained by an escalating compute disparity. Academic research teams frequently attempt foundational work using a handful of Graphics Processing Units (GPUs), whereas private frontier labs train state-of-the-art models on clusters containing tens or hundreds of thousands of GPUs. Without deliberate public investment, access to cutting-edge research tools will be dictated by corporate priorities, leaving public scientific institutions unable to evaluate or participate in frontier progress.

## 2. How Open Science Drives AI: Incremental Evolution and the Gardening Analogy

The historical progression of AI demonstrates that key breakthroughs emerged through open scientific collaboration. From the 1950s onward, AI developed as an uncoordinated, cumulative effort shared publicly through peer-reviewed literature and open datasets.

The technical lineage of modern deep learning highlights this step-by-step evolution:
1. **1960s:** Rosenblatt introduced the perceptron, establishing early mathematical models of artificial neurons.
2. **1970s:** Fukiyama developed the neocognitron, introducing hierarchical network structures for visual pattern recognition.
3. **1980s:** Hinton's work on backpropagation formalized algorithms that enabled multi-layer neural networks to learn internal representations.
4. **1990s:** YeCun's exploration of Convolutional Neural Networks (CNN) laid the structural groundwork for image processing.
5. **2000s:** Dr. Li's ImageNet initiative established big data benchmarks, demonstrating that structured datasets combined with compute capacity could drive empirical computer vision breakthroughs.
6. **2017:** Google published the transformer architecture paper—the structural core of modern large language models.

This multi-decade advancement relied on parallel developments in microprocessors and computing hardware spanning the past century. Crucially, these historical milestones occurred without centralized coordination. Independent research groups did not follow a master roadmap; instead, they drew upon shared findings, built on open foundations, and corrected collective errors.

Dr. Li illustrates this dynamic using a "Gardening vs. Chess" analogy. A game of chess relies on centralized control, where managers or boards place pieces and attempt to map out every future move. Open science operates like gardening: researchers plant seeds of inquiry across diverse domain soils without knowing their ultimate yield. Shared openly, these seeds receive collective cultivation, allowing unexpected breakthroughs to blossom over time. Historically, almost every major architectural leap in AI was initially dismissed by mainstream consensus as an unpromising dead end until open experimentation proved its viability.

## 3. What Is Genuinely New: High-Concentration Frontier Models and Recursive Self-Improvement

The technical landscape departs from historical open-science norms due to a rapid drop in model transparency paired with the emergence of automated technical capabilities. Findings from the Stanford Foundation Model Transparency Index document this shift: average transparency disclosure scores among frontier AI laboratories fell from 58 to 40 out of 100 within a single year.

This transparency drop coincides with the emergence of *recursive self-improvement*, where models generate substantial portions of their own code, execute automated synthetic data generation, and automate downstream research tasks. While recursive self-improvement represents a major engineering milestone, it introduces structural risks:
* **Compounding Flaws:** When automated systems build subsequent model iterations, subtle algorithmic or alignment flaws can compound rapidly without human oversight catching them.
* **Verification Deficits:** Without external visibility, open code, or independent audit mechanisms, the scientific community cannot verify whether self-improving systems maintain structural integrity or safety guardrails.
* **Information Isolation:** Essential insights regarding internal model behavior remain confined to private development teams.

Recent mathematical achievements demonstrate both the power of frontier models and the scientific limitations of closed access. In September 2026, OpenAI reported an automated proof regarding Navier-Stokes equations, acknowledged by Fields Medalist Charles Fefferman as a solved result. Similarly, Anthropic researcher Levent Alpöge worked with Claude to generate a proof addressing the Riemann hypothesis. 

Both proofs await formal peer review, and the underlying frontier models used to produce them remain unreleased to the broader academic community. Because access is restricted to internal teams or standard user interfaces and Application Programming Interfaces (APIs), independent researchers in fields like marine biology, anthropology, climate science, or history cannot inspect the internal mechanics or adapt the models to their own domain problems.

## 4. Why Tiered Openness Matters for AI Builders, Researchers, and Broader Science

Open weights and technical transparency offer utility that external API access cannot replicate. Direct access to weights, code, and datasets allows independent engineers to conduct mechanistic interpretability, optimize execution efficiency, and adapt models within resource-constrained environments.

For technical builders, open-weight models enable critical efficiency gains outside frontier labs:
* **Compute Efficiency:** Research teams have fine-tuned multi-billion parameter models on a single GPU, reducing computational entry barriers.
* **Sample Efficiency:** Open optimization techniques allow smaller models to achieve competition-grade mathematical reasoning using fewer training examples.
* **Interpretability Auditing:** Weight matrix access enables researchers to analyze internal concept storage, mapping latent representations to improve predictability and control.

Across scientific fields, open models drive empirical discoveries. For example:
* **PRIMO (Astrophysics):** Astronomers used the open-source PRIMO model to re-analyze public Event Horizon Telescope data, sharpening the first image of a supermassive black hole.
* **Chemprop (Biomedicine):** MIT's open Chemprop model screened chemical compound libraries to discover *halicin*, a novel antibiotic capable of killing drug-resistant bacteria.

To harmonize scientific progress with risk management, Dr. Li proposes a framework of **Tiered Openness**, structuring model disclosure across four operational tiers:

| Access Tier | Target Artifacts | Operational Mechanics | Target Audience |
| :--- | :--- | :--- | :--- |
| **Tier 1: Open by Default** | Academic datasets, evaluation benchmarks, architectural specs | Unrestricted public release for training and comparative evaluation | Global research community, academic institutions |
| **Tier 2: Open Weights & Code** | Capable mid-size models, inference code, data parameters | Direct download of weights and model code for local fine-tuning | Developers, domain scientists, independent engineers |
| **Tier 3: Controlled Access** | Sensitive, specialized, or high-capability models | Secure, vetted infrastructure modeled after biomedical data registries | Vetted academic, government, and non-profit researchers |
| **Tier 4: Independent Pre-Release** | Frontier systems undergoing initial safety evaluation | Pre-deployment red-teaming and empirical risk auditing | Independent safety auditing bodies and regulators |

## 5. Safety, Governance, and Open Questions: Evaluating Marginal Risk

Evaluating AI safety requires analyzing the trade-offs between open-source models and closed architectures. Open weights carry unrecallable risks: once weights are downloaded, end-users control safety alignment. Demonstrating this vulnerability, researchers stripped safety guardrails from Meta’s Llama 2-Chat for under $200 of cloud compute. Furthermore, Princeton researchers found that standard post-training safety alignment is often shallow, shaping only the initial words of a response while leaving harmful knowledge structures intact.

However, closed models also present risks, relying on self-policing by private developers while remaining susceptible to API jailbreaks. Conversely, open science enables robust defense mechanisms:
* **Circuit Breakers:** Open-weights research produced architectural "circuit breakers" that monitor and interrupt harmful internal reasoning chains during inference.
* **Targeted Unlearning & Filtering:** Researchers developed biothreat data filtering capable of removing hazardous biological knowledge so thoroughly that it withstood 10,000 steps of adversarial fine-tuning designed to restore the data.
* **Standardized Safety Benchmarks:** Academic teams used open models to construct standardized evaluation suites like HarmBench and JailbreakBench, which frontier labs now use to grade their own systems.

Safety dynamics can be understood by comparing software security with biological safety paradigms. In software engineering, open code improves security: public inspection allows third parties to patch vulnerabilities before exploitation. In dual-use biology, a released pathogen cannot be recalled, requiring secrecy from the start. AI risk sits between these extremes. Governance must evaluate releases based on *marginal risk*—measuring the net risk a model adds beyond existing public information against the auditing capabilities gained through open inspection.

Safety data should not remain private corporate property. In mature, high-risk sectors—such as civil aviation, finance, and biotechnology—safety compliance and incident data are matters of public record. Strengthening public oversight requires three key policy actions:
1. **Fund Public Compute Infrastructure:** Full congressional authorization and funding for the National AI Research Resource (NAIRR) to provide non-corporate researchers with competitive compute capacity.
2. **Implement NIH-Style Controlled Data Registries:** Adapting controlled-access structures from the National Institutes of Health (NIH) to grant vetted researchers secure access to sensitive weights and datasets without unvetted public proliferation.
3. **Establish Rapid Cross-Jurisdictional Coordination:** Creating governance protocols capable of coordinating within hours or days if a frontier model demonstrates uncontrolled self-improvement.

## 6. Key numbers

* **1955:** Year Jonas Salk waived patent rights for the polio vaccine, asking, "Could you patent the sun?"
* **June 2000:** Announcement date of the draft human genome, contrasting Collins' publicly funded Human Genome Project with Venter's private Celera Genomics initiative.
* **58 to 40 out of 100:** The one-year decline in average transparency disclosure scores among frontier AI labs on the Stanford Foundation Model Transparency Index.
* **Under $200:** Compute cost required for researchers to strip safety alignment training from Meta’s Llama 2-Chat model.
* **10,000 steps:** Number of adversarial fine-tuning steps withstood by open-model biothreat data filtering without restoring hazardous knowledge.

## 7. What would change this picture

1. **Legislative Funding of Public Infrastructure:** Official Congressional authorization and full-scale funding for the National AI Research Resource (NAIRR) to provide compute resources to academic researchers.
2. **Adoption of Standardized Transparency Indices:** Formal commitment by major frontier labs to reverse transparency declines and meet public disclosure benchmarks on indices like Stanford’s Foundation Model Transparency Index.
3. **Implementation of Controlled-Access Research Frameworks:** Establishment of government-supported, NIH-style controlled access protocols enabling vetted non-corporate researchers to audit unreleased frontier models.
4. **Formal Governance for Recursive Self-Improvement:** Regulatory standard implementation requiring independent pre-release testing and cross-jurisdictional monitoring for models displaying automated self-improvement.

To explore more open-source AI research and analysis, visit the DeepValues Research site or test your models with the DeepValues app.

## 8. Sources

Could You Patent the Sun? Why AI Must Remain an Open Science, Especially Now by Dr. Fei-Fei Li (Substack, Dec 15, 2026)
