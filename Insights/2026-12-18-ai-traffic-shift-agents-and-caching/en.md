---
title: "The Structural Economics of Agentic AI: Deconstructing the 84% Token Price Collapse and the Rise of Machine-to-Machine Compute"
date: "2026-12-18"
lang: "en"
category: "ai"
tickers: []
notebook_id: "1f639176-2a46-446c-8ca3-659c70ad1b9e"
source_urls:
  - title: "OpenRouter年度报告：Agent吃掉79% 流量，单价一年跌84%​ | State of AI2026 | Agentic | Token消耗 | 模型价格战 | 开源大模型"
    url: "https://www.youtube.com/watch?v=QdVqiiwzcgY"
youtube:
  - title: "OpenRouter報告：AI用量暴增近25倍，單價跌84%，降價只貢獻1%"
    url: "https://youtu.be/3KFYzQaD5Mk"
    lang: "zh"
    publish_at: "2026-12-20T04:30:00Z"
  - title: "AI Token Prices Fell 84%: Caching, Not a Price War"
    url: "https://youtu.be/TRnInS9w5c0"
    lang: "en"
    publish_at: "2026-12-20T23:00:00Z"
podcast:
  - title: "OpenRouter報告：AI用量暴增近25倍，單價跌84%，降價只貢獻1%"
    url: "https://open.spotify.com/episode/5SYJmPnof5PzWiZIwVcoov"
    lang: "zh"
  - title: "AI Token Prices Fell 84%: Caching, Not a Price War"
    url: "https://open.spotify.com/episode/4HiC3DC4a8n7azl4XPWYEc"
    lang: "en"
generated_by: "NotebookLM + DeepValues editors"
disclosure: "AI-assisted"
---

# The Structural Economics of Agentic AI: Deconstructing the 84% Token Price Collapse and the Rise of Machine-to-Machine Compute

Data from the 2026 OpenRouter annual report analysis published by YouTube channel "Zuijia Paidang" reveals a fundamental shift in machine learning compute patterns, marked by platform traffic flipping from human interaction to autonomous agentic loops while average token prices collapsed 84%. Annual token volume on OpenRouter expanded 24.6-fold over the year to reach 3.13 quadrillion tokens, with weekly agent volume outpacing human traffic by 8.3x by late November 2026. Concurrently, platform-wide average costs per million paid tokens dropped from $0.88 to $0.14. A mathematical decomposition demonstrates that this price collapse was not driven by vendor price wars, but by high-hit-rate prompt caching, traffic migration to open-weights models, and an extreme structural pivot toward input-heavy context re-ingestion. This transformation fundamentally alters inference engineering, shifting systems design from base list-price negotiations to Key-Value cache optimization, dynamic composite routing, and risk-mitigating operational guardrails.

## 1. The Scaling Bottleneck: Why Machine Traffic Broke Traditional LLM Cost Models

Inference workloads transitioned from human conversational chat to iterative machine-to-machine agentic loops between late 2025 and late 2026. Annual token processing on OpenRouter expanded 24.6-fold to 3.13 quadrillion tokens. Weekly throughput grew from 5.4 trillion tokens in the first week of December 2025—where Grok 4.1 Fast alone accounted for 652 billion tokens—to 250 trillion tokens by the final week of November 2026. Growth surged in the fourth quarter: for the week ending November 9, 2026, the platform processed 182 trillion tokens (a 39-fold year-over-year increase), with nearly half of all annual volume concentrated in the final 8 weeks. Every full week following September 28, 2026, exceeded the entire annual total recorded between December 2024 and November 2025 combined. To support this volume, active inference providers expanded from 65 to 108 (out of 131 total providers operating across 3,073 endpoints throughout the year), while an average of 1.8 new models launched daily.

On February 6, 2026, agent token consumption surpassed human consumption for the first time. By the week of November 23, 2026, agents outpaced humans by an 8.3-to-1 ratio (203 trillion tokens versus 24.4 trillion tokens).

```
WORKLOAD OPERATIONAL PROFILE (OCTOBER 2026 METRICS)
+------------------------+-------------------+-------------------+
| Metric                 | Human Workloads   | Agent Workloads   |
+------------------------+-------------------+-------------------+
| Average Turns/Session  | 6 turns           | 112 turns         |
| Tool Call Rate         | 1%                | 80%               |
| Median Request Interval| 47 seconds        | 8.5 seconds       |
| Average Request Size   | 3,500 tokens      | 86,200 tokens     |
| Input Token Allocation | ~88%              | 99%               |
| Structured Output Rate | 25%               | 5%                |
+------------------------+-------------------+-------------------+
```

Agentic execution loops invalidated legacy inference cost models by replacing brief conversational turns with persistent context re-ingestion. At each step, an autonomous agent re-ingests system instructions, codebase context, previous tool outputs, and execution logs. By October 2026, average agent request size expanded to 86,200 tokens—99% of which were input tokens—compared to human requests averaging 3,500 tokens. This 24-fold size gap expanded from an 11-fold gap in December 2025. Within the 1% output token allocation for agents, reasoning tokens accounted for 59% of generated text. Because agentic loops continuously re-read massive context blocks to generate short incremental actions, standard cost models optimized for output generation failed.

## 2. Technical Anatomy: Prompt Caching, Input Ratios, and the Machinery of Agent Tokens

Context re-ingestion without optimization is compute-catastrophic. Re-evaluating an 86,200-token prompt on every loop forces repeated matrix-matrix multiplications across static context tensors on every auto-regressive cycle. Prompt caching mitigates this bottleneck by preserving pre-computed Key-Value (KV) cache states in high-speed memory. This transforms repetitive context processing from computationally intensive matrix multiplications into low-overhead tensor lookups. Uncached inputs cost approximately 8 times more than cached inputs, while output tokens cost nearly 28 times more than cached inputs.

```
EXECUTION PIPELINE AND COST STRUCTURE
   Workload Classification (7-Signal Classifier)
   ├── Score > 0.50  --> Agent Key (42% active keys / 79% token volume)
   └── Score < 0.25  --> Human Key
   
   Context Re-Ingestion Loop
   └── Input:Output ratio scales from 11.5:1 (Jan) to 45.7:1 (Nov platform-wide)
       (Agent ratios reach 94:1; Human ratios remain static at ~8:1)
   
   KV Cache Execution Engine
   ├── Uncached Input Cost --> ~8x Cached Input Baseline
   └── Output Token Cost   --> ~28x Cached Input Baseline
   Result: Agent cached input ratio climbs from 55% to 91% (Nov 2026)
```

### Step 1: Workload Classification
Platforms classify incoming API calls using a 7-signal weighted classifier measuring tool call frequency, request interval distributions, conversation turns per session, and input tool counts. API keys scoring above 0.5 are classified as agentic, while those below 0.25 are categorized as human. By November 2026, agentic keys represented 42% of active keys and 21% of generation calls, but generated 79% of platform tokens and 54% of financial spend.

### Step 2: Context Re-Ingestion & Input Inflation
Iterative context re-ingestion expanded the platform-wide input-to-output token ratio from 11.5 in early January 2026 to 45.7 by late November 2026. While human workloads maintained a static input-to-output ratio of ~8:1, agentic workloads expanded from 61:1 to 94:1. Domain focus heavily dictated context loading: software engineering tasks—requiring extensive code re-reading—accounted for 72% of classified tokens for Moonshot, 67% for Xiaomi, and 60% for DeepSeek, whereas Google workloads centered on data processing (31%) and creative writing (21%).

### Step 3: Cache Hit Execution
Between December 1, 2025, and November 9, 2026, the ratio of cached input tokens for agent keys rose from 55% to 91%, shrinking uncached agent inputs from 45% down to 9%. Human cached input ratios grew modestly from 20% to 27%. Among open-weights inference providers, median cache hit rates climbed from 55% (across 14 qualifying providers in January) to 91% (across 75 providers in November, with 41 exceeding 90%). SiliconFlow improved its cache rate from 16% to 91%, NVIDIA from 11% to 91%, and DeepSeek reached a 99% cache hit rate.

Laboratory adoption of agent workflows varied. Anthropic released Opus 4.5 on December 1, 2025, driving its agent token share from 24% to 42% within a week. DeepSeek scaled rapidly following its V4 Flash release in late April 2026, rising from 16% agent traffic in April to 52% in May, and reaching 80% by October. By November 2026, 9 out of 10 major laboratories saw agent traffic cross 50% of total volume, with Google recording the lowest agent share at 42% (though its Gemini 4 Argon release approached 90%).

## 3. Beyond Price Wars: What Is Genuinely New in the 2026 Model Marketplace

Between January 5 and November 9, 2026, average token costs fell 81% (reaching an 84% reduction by November 23, dropping from $0.88 to $0.14 per million tokens). According to the OpenRouter annual report analysis published by YouTube channel "Zuijia Paidang," list-price reductions were not the primary cause of this decline.

### The Shapley Price Breakdown
A Shapley value decomposition isolates five distinct components driving the 81% cost reduction:

```
SHAPLEY VALUE DECOMPOSITION OF THE 81% PRICE REDUCTION
[#################################] -33 pp  Prompt Caching Adoption
[---------------------------------] -28 pp  Shift to Open-Weights Models
[-----------------]                 -16 pp  Traffic Shift Toward Input Tokens
[---]                               -3 pp   Launch of Low-Cost New Models
[+]                                 +1 pp   Net Offset from List Price Adjustments
```

1. **Prompt Caching Adoption (-33 percentage points):** Caching adoption on paid inputs grew from 28% to 85%, serving as the single largest deflationary driver.
2. **Shift to Open-Weights Models (-28 percentage points):** Traffic migration to open-weights infrastructure lowered aggregate costs.
3. **Traffic Shift Toward Input Tokens (-16 percentage points):** Input tokens are significantly cheaper than output tokens; agent context re-ingestion naturally lowered effective composite unit prices.
4. **Launch of Low-Cost New Models (-3 percentage points):** Low-cost model tiers pulled down platform weighted averages.
5. **Official List Price Adjustments (+1 percentage point):** Base list price modifications created a net *positive* 1 percentage point contribution to unit costs. Although 7 of 11 major model series cut list prices (e.g., Haiku 5.5 dropped 85% relative to Haiku 4.5; GPT-6 Luna launched 68% cheaper than GPT-5 mini), 4 major series raised prices—led by Moonshot's Kimi K3.1 Pro, which launched at $1.91 per million tokens (+175% over K2's $0.69).

Individual provider pricing trajectories varied: DeepSeek's average effective price dropped 90% (from $0.34 to $0.034/M tokens); Anthropic dropped 70% (from $2.72 to $0.82/M); Google declined 27%; and Moonshot's base price term increased by 62 percentage points due to high-end releases, though its final effective unit price fell 30% because its cache hit rate surged from 37% to 91%.

Cross-task pricing spanned a 200-fold range across 39 sub-task categories, from $0.05/M tokens for Embeddings to $10.87/M tokens for Speech Transcription. Most text tasks fell between $0.07 and $0.28/M tokens. Math and Logic tasks represented a text outlier at $1.01/M tokens—over 6 times the cost of software implementation tasks. Media generation comprised ~1% of total tokens but 12% of task expenditure.

A platform-level Simpson's Paradox also influenced composite metrics: while open-weights average prices fell 79% and closed-source average prices fell 58%, the composite platform price dropped 84%. This occurred because open-weights token volume expanded 123-fold over the year, compared to a 15-fold expansion for closed-source models, shifting platform weighting toward lower-cost open pools.

### Open-Weights vs. Closed-Source Split
Open-weights volume grew from 31% in December 2025 to 78% of total platform tokens by late November 2026. However, closed-source providers retained ~75% of total revenue spend throughout the year, with total closed-source dollar spend expanding nearly 6-fold between January and mid-November 2026. Open-weights token volume was concentrated among Chinese laboratories (7 of the top 10 open-weights labs), which generated 83% of open-weights tokens (and 87% over the final 8 weeks). DeepSeek captured 46% of open-weights tokens and 31% of open-weights spend. Moonshot processed only 4% of open-weights tokens but captured 21% of open-weights spend due to Kimi K3’s premium pricing ($0.66/M tokens vs. GPT-6.1 Sol at $0.53/M). Meta's Llama series dropped from 33% of open-weights token volume in January 2025 to less than 0.1% by November 2026.

```
CLOSED-SOURCE 4-LABORATORY REVENUE SHARE TRAJECTORY (2026)
+------------------------+-----------+-----------+-----------+-----------+
| Snapshot Date          | Anthropic | OpenAI    | Google    | xAI       |
+------------------------+-----------+-----------+-----------+-----------+
| June 2026              | 68%       | --        | --        | --        |
| Sept 3 (GPT-6 Astra)   | 40%       | 39%       | --        | --        |
| Oct (Claude Opus 5.5)  | 52%       | --        | --        | --        |
| Nov (Gemini 4 Neon)    | 44%       | 27%       | 25%       | 2.9%      |
+------------------------+-----------+-----------+-----------+-----------+
```

In software engineering, Anthropic led weekly spending in 44 out of 52 weeks. Opus 4.5 held 74% of coding spend in mid-January, but by late November, leading Gemini 4 Neon held 17%, while an open-weights trio—Moonshot (13%), Zhipu (12%), and DeepSeek (9%)—combined for 34% of coding spend against Anthropic's 39%. Coding token volume cycled through 14 weekly leader models across the year: Grok Code Fast 1 led the first 9 weeks (peaking at 42%), Xiaomi MiMo-V2.5 led 11 consecutive weeks (peaking at 44%), and Tencent Hy4 Flash captured 42% in mid-November.

### Hyper-Accelerated Model Churn
By November 2026, 84% of platform token volume flowed to models less than 3 months old (30% to models under 1 month old), while models older than 6 months fell from 19.9% to 4.9% market share. Peak market share proved temporary: GPT-5.6 Luna peaked at 18% weekly volume on September 7, 2026, but lost over half its share within two weeks. DeepSeek V4.1 Flash captured 28% of tokens on October 5, but its internal variant—V4.1 Flash 1017 ($0.02/M tokens)—launched two weeks later, capturing 20% of platform volume and reducing the base version to 10%.

Early launch-week adopters demonstrated higher 4th-week retention than subsequent cohorts (the "Cinderella Glass Slipper Effect"). For Opus 5.5, launch-week cohort retention was 30% versus 19% for later cohorts; for GPT-5.6 Luna, 34% versus 11%; and for V4 Flash, 32% versus 18%. High-spending accounts (> $10,000/month) averaged calls to 44 distinct models across 8 laboratories monthly in October (up from 23 in June).

Usage also diverged from benchmark rankings: among top 10 models on the Artificial Analysis Intelligence Index in November 2026, only Claude Opus 5.5 and Sonnet 5.5 held >1% token share. Conversely, DeepSeek V4.1 Flash 1017 (ranked #19) combined with its base version to process over one-third of all platform tokens, driven by its $0.02/M price point compared to Opus 5.5 at $0.59/M.

## 4. Systems Architecture Implication: Enterprise Routing, Latency Realities, and Infrastructure Guardrails

Enterprise engineering teams adjusted deployment architectures across three core operational areas:

### Hub-and-Spoke Infrastructure
Roughly 60% of enterprise organizations implemented multi-model hub-and-spoke routing, pairing a flagship orchestration model with specialized secondary models. Average monthly models utilized per paid account grew from 3.2 to 4.6 between January and November 2026. By November, top 10% startup accounts routed traffic across an average of 19 models from 8 laboratories (up from 15 models across 7 labs in January), while top 10% enterprise accounts used 18 models. Median startups deployed 4 models across 3 labs; median enterprise accounts used 3 models across 2 labs. In a longitudinal sample of 2,734 enterprise accounts, 57% increased daily token volume between June and November 2026, yet 31% maintained flat or declining financial spend (33% among startups).

### Real-Time Composite Routing
In mid-October 2026, platform routing transitioned from static input-price sorting to dynamic composite evaluation engines. Routers score endpoints across six real-time variables: effective price (including cache hit probability), Time-to-First-Token (TTFT), throughput (tokens/sec), endpoint reliability, rate limits, and output quality.

Endpoints qualify for the execution "green zone" if their total transaction cost falls within 1.3x of the optimal provider. For DeepSeek V4.1 Flash 1017, green-zone endpoints expanded from 3 of 10 on October 17 to 8 of 58 on November 30. This dynamic compressed the price ceiling needed to guarantee a 100 tok/s throughput SLA from $0.026 to $0.002 per million tokens. By November, 27 of 51 providers for V4.1 Flash 1017 and 22 of 41 for GLM 5.3 Flash qualified for green-zone routing for at least one day. Provider density for open models averaged 4.4 unweighted and 38 token-weighted providers (up from 9 in 2025), with prices for V4.1 Flash 1017 spanning a 17-fold range across 50 simultaneous providers ($0.0064 to $0.107/M tokens).

### Guardrail and Compliance Metrics
Platforms deployed 247,000 operational guardrails, with 43% enforcing spend limits. In October, 95% of capped accounts operated below 80% of their limit, with only 2.0% hitting the hard cap, demonstrating that spend caps function as circuit breakers against unconstrained loops rather than daily capacity limits.

```
ENTERPRISE GUARDRAIL AND COMPLIANCE CONFIGURATION
+-----------------------------------+--------------------+
| Deployment Parameter              | Platform Metric    |
+-----------------------------------+--------------------+
| Active Operational Guardrails     | 247,000 total      |
| Spend Limit Enforcement Share     | 43% of guardrails  |
| Capped Accounts Operating <80%    | 95% of accounts    |
| Zero Data Retention Account Share | 3.2% of accounts   |
| Zero Data Retention Token Share   | 16% of volume      |
| Zero Data Retention Revenue Share | 22% of spend       |
+-----------------------------------+--------------------+
```

Large enterprises prioritized model allow/block lists (27%) and provider constraints (25%), while hobbyists prioritized provider restriction lists (38%). Zero Data Retention (ZDR) endpoints were configured by 3.2% of accounts (and 37% of large enterprise accounts), but generated 16% of token volume and 22% of revenue spend (up from 9% a year prior).

## 5. System Limits, Market Anomalies, and Open Questions

Despite rapid throughput expansion, technical constraints and domain anomalies persist across inference markets:

### The Jevons Paradox Plateau
Between October 5 and November 16, 2026, weekly platform revenue plateaued between 7.6x and 8.2x baseline levels, even as token volume expanded from 31x to 44x. Spend did not break out until late November, reaching 8.4x baseline (at 52x token volume). This temporary plateau resulted from developer cost discipline and ultra-low-cost models (such as DeepSeek V4.1 Flash 1017 at $0.02/M tokens) absorbing volume previously routed to higher-cost tiers. Similar plateaus occurred in late 2024 (7 weeks) and late 2025 (6 weeks), both preceding multi-month revenue expansions of ~4-fold.

### Model Retention Disparities
Account retention across provider ecosystems remained low. For user cohorts first trying a laboratory between December 2025 and April 2026, 6th-month retention peaked at 41%:

```
6-MONTH ACCOUNT RETENTION RATES (DEC 2025 - APR 2026 COHORTS)
[#####################] 41% DeepSeek
[---------------------] 38% Google
[-----------------]     37% Anthropic
[-------------]         30% OpenAI
[-------]               16% Xiaomi
```

Zhipu recorded strong initial retention (65% in Month 2), but dropped to 20% by Month 6. DeepSeek opened at 53% in Month 2 but stabilized over time to lead at Month 6. DeepSeek's May and June 2026 cohorts achieved 3rd-month retention of 65% and 68%, outperforming Anthropic's 51% and 53% over the same timeframe.

### Workload-Specific Domain Defenses
Standard pricing dynamics did not apply across all domains:
* **Software Safety Evaluations:** Open-weights models captured majority token and spend share, with GLM 5.3 accounting for 31% of category spend.
* **Roleplay Workloads:** Highly resistant to low-cost substitution; Anthropic's Sonnet 4.5 held a 17% spend share over a year post-launch due to distinct creative output traits.
* **Media Workloads:** Multi-purpose models were bypassed for specialized engines such as Nano Banana 2 (image) and Seedance 2.5 (video).
* **Single-Task Models:** Specialized models dominated specific niches, such as TypeSafe's Jev processing 99% of its volume in data classification.

To explore these architectural shifts further or test real-time composite routing strategies directly, engineers can examine the open-source benchmarks on the DeepValues Research site or experiment with workloads using the DeepValues app.

## Key numbers

*   **Annual Token Volume Growth (Dec 2025 – Nov 2026):** Platform token processing grew 24.6-fold annually to 3.13 quadrillion tokens, surging from 5.4 trillion tokens in the first week of December 2025 to 250 trillion tokens in the final week of November 2026.
*   **Average Token Price Collapse (Jan 2026 – Nov 2026):** Platform-wide average cost per million paid tokens fell 84%, dropping from $0.88 (week of Jan 5, 2026) to $0.14 (week of Nov 23, 2026).
*   **Human vs. Agent Crossover (Feb 6, 2026 & Nov 2026):** Agent token consumption surpassed human consumption for the first time on February 6, 2026; by the week of November 23, 2026, agents outpaced humans by 8.3x (203 trillion tokens vs. 24.4 trillion tokens).
*   **Agent Workload Concentration (Nov 2026):** Classified agent keys represented 42% of active keys and 21% of generation calls, but generated 79% of total tokens and 54% of total financial spend.
*   **Prompt Caching Adoption Rates (Dec 2025 – Nov 2026):** Agent cached input token ratios rose from 55% (week of Dec 1, 2025) to 91% (week of Nov 9, 2026); open-weights inference provider median cache rates rose from 55% (Jan 2026) to 91% (Nov 2026).
*   **Open-Weights Token vs. Revenue Share (Nov 2026):** Open-weights models captured 78% of total platform token volume (week of Nov 23, 2026), but closed-source models retained roughly 75% of total dollar expenditure throughout the year.
*   **Model Obsolescence Rate (Nov 2026):** 84% of platform token traffic flowed to models released within the preceding 3 months (with 30% to models less than 1 month old); models older than 6 months fell to a 4.9% token share.
*   **Zero Data Retention (ZDR) Footprint (2026):** Accounts requesting ZDR represented 3.2% of total active accounts, but generated 16% of total token volume and 22% of total platform revenue spend.

## What would change this picture

*   **Sustained Weekly Revenue Breakouts:** Watching whether weekly spend resumes 4x growth trajectories following the late November breakout past 8.4x, or if persistent high cache rates and sub-$0.05 models permanently flatten elasticity.
*   **Open-Weights Monetization in Software Engineering:** Observing whether Chinese open-weights providers (holding 34% of coding spend in November 2026) can cross compliance and ZDR hurdles to overtake Anthropic's leading spending share (39%).
*   **Inference Provider Margin Compression Under Strict SLAs:** Tracking provider margin viability as routing rules strictly enforce 100 tok/s throughput, zero data retention, and sub-1.3x cost envelopes simultaneously.
*   **Shift in Base Human Input Ratios:** Monitoring if the human workload input-to-output ratio (stagnant at ~8:1 throughout 2026) shifts as structured outputs (currently 25% of human requests vs 5% of agent requests) become automated by front-end clients.

## Sources

OpenRouter年度报告：Agent吃掉79% 流量，单价一年跌84% | State of AI2026 | Agentic | Token消耗 | 模型价格战 | 开源大模型 (Analysis by Da Fei, YouTube Channel "最佳拍档" / Zuijia Paidang)
