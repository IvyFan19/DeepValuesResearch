---
title: "Best Partners TV on Anthropic’s Post-Quantum Cryptography Breakthrough: What AI-Driven Cryptanalysis Means for Digital Infrastructure"
date: "2026-12-02"
lang: "en"
category: "investing"
tickers: []
notebook_id: "84c04f32-0a8f-4364-acbf-4947d4e976b7"
source_urls:
  - title: "AI找到后量子密码破绽？Anthropic四篇论文的真相 | 密码学 | 格密码| Anthropic | Claude | ML-KEM | ML-DSA | NIST | 量子算法 | Lean4"
    url: "https://www.youtube.com/watch?v=X1chTdTHC2s"
  - title: "DEEPVALUES MONITOR BRIEF"
youtube:
  - title: "Anthropic的AI找出後量子密碼破綻：需2的1000次方次運算"
    url: "https://youtu.be/YKjg8QPgzFY"
    lang: "zh"
  - title: "Claude's 541 Pages of Math Find a Post-Quantum Flaw"
    url: "https://youtu.be/BR9EM-IJsdY"
    lang: "en"
podcast:
  - title: "Anthropic的AI找出後量子密碼破綻：需2的1000次方次運算"
    url: "https://open.spotify.com/episode/333oxMr88H9Im8MLywlEFU"
    lang: "zh"
  - title: "Claude's 541 Pages of Math Find a Post-Quantum Flaw | AI Explained"
    url: "https://open.spotify.com/episode/0b6W8ZnvcTtZQhhKZysaqQ"
    lang: "en"
generated_by: "NotebookLM + DeepValues editors"
disclosure: "AI-assisted"
---

# Best Partners TV on Anthropic’s Post-Quantum Cryptography Breakthrough: What AI-Driven Cryptanalysis Means for Digital Infrastructure

In late November 2026, tech industry concern escalated following rumors that an unreleased Claude research model developed by Anthropic had uncovered structural weaknesses in modern cryptography. Anthropic subsequently open-sourced four theoretical research papers totaling 541 pages alongside formal proof code written in Lean 4. While sensationalist headlines raised alarm over recently standardized post-quantum cryptography (PQC) protocols such as ML-KEM and ML-DSA, rigorous technical analysis confirms that the primary offensive algorithm is a "Galactic Algorithm" requiring over $2^{1000}$ quantum operations to execute—rendering real-world enterprise infrastructure entirely safe from immediate attack. Crucially, the remaining three papers actually reinforced the mathematical foundations of non-structured lattice cryptography. For long-term value investors, the significance of this event lies not in emergency software patching, but in recognizing that AI is exponentially accelerating pure mathematical discovery loops, turning corporate "crypto-agility" into a vital determinant of long-term capital allocation efficiency, structural margin resilience, and enterprise moat durability.

## Who published it

The technical narrative surrounding this cryptanalytic event was analyzed on the Chinese-language technology channel 最佳拍档 (Best Partners TV), hosted by Da Fei. The channel focuses on delivering structured evaluations of frontier artificial intelligence research, peer-reviewed paper releases, and structural shifts across the global technology ecosystem.

For long-term value investors, assessing analytical breakdowns of post-quantum cryptography is far from a theoretical exercise. Modern enterprise software-as-a-service (SaaS) platforms, global banking rails, cloud providers, and digital commerce ecosystems depend on public-key encryption as essential operational infrastructure. If foundational cryptographic standards suffer structural erosion, the financial burden of upgrading infrastructure, refactoring legacy software, and managing protocol migrations directly impacts corporate capital expenditures and return on invested capital (ROIC). Tracking AI-driven cryptanalysis allows investors to separate temporary operational noise from permanent value destruction across corporate moats.

## What was said

### Timeline of the Event
The public unveiling of Anthropic’s research unfolded across a six-day sequence:

*   **November 25**: Scott Aaronson, a theoretical computer scientist at the University of Texas at Austin, published a post on his personal blog noting reliable reports that a leading AI laboratory possessed an unreleased, major cryptanalytic breakthrough. This triggered initial public speculation that classical prime-factorization schemes such as RSA had been broken.
*   **November 29**: Steve Weis—an Anthropic security engineer, MIT computer science PhD, and researcher who had previously utilized Claude to factor RSA-896 in September—posted a link to `cirg.org`. The domain hosted a statement announcing the Cryptography Incident Review Group, listing 21 prominent cryptographers including Dan Boneh of Stanford University and Chris Peikert, a key pioneer in lattice-based cryptography. Early industry commentary followed immediately: cryptographer Nadim Kobeissi confirmed he had reviewed an advance copy and affirmed its importance while noting it had zero bearing on RSA; Peter Shor stated he found no concrete evidence supporting claims that RSA had fallen; and Aaronson summarized the industry rumors via a metaphor, stating he heard a "cat in the bag" with others suspecting venomous snakes inside.
*   **November 30**: Anthropic officially published four open-source papers comprising 541 pages to GitHub, accompanied by a complete Lean 4 formal verification repository. Concurrently, the Cryptography Incident Review Group issued its independent assessment, revealing that panel members had been evaluating draft papers since November 16.

### The Core Cryptographic Argument
Classical public-key cryptography—predicated on RSA and Elliptic Curve Cryptography (ECC)—relies on the computational difficulty of big integer factorization and discrete logarithms. In 1994, Peter Shor proved theoretically that a sufficiently powerful, fault-tolerant quantum computer could solve these mathematical problems in polynomial time. To protect global infrastructure, the National Institute of Standards and Technology (NIST) conducted an eight-year selection process (2016–2024) evaluating 82 candidate algorithms, culminating in August 2024 with the release of the first official PQC standards: **ML-KEM** (for key encapsulation) and **ML-DSA** (for digital signatures).

Both ML-KEM and ML-DSA rely on lattice-based cryptography, which buries cryptographic keys within high-dimensional geometric point grids spanning hundreds or thousands of dimensions. Recovering a private key requires solving hardness problems such as the Shortest Vector Problem (SVP) or Closest Vector Problem (CVP). 

To ensure lattice algorithms were computationally light enough to execute efficiently on mobile hardware and high-throughput network interfaces, cryptographers introduced algebraic symmetry into the underlying grids, creating **structured lattices** (specifically Module Lattices). This mathematical trade-off significantly reduces key sizes and computational latency. However, it introduces subtle algebraic patterns that academic cryptographers feared could serve as attack vectors. Indeed, as early as 2022, Scott Aaronson questioned why NIST chose to "dance on the edge of the cliff" by standardizing Ring-LWE and Module-LWE rather than adopting generic non-structured lattices. At the time, practical cryptographers responded that non-structured lattice key sizes were simply too large for modern network bandwidth constraints.

Claude’s offensive breakthrough targeted this exact theoretical vulnerability. In a 283-page paper, the unreleased research model derived a quasi-polynomial time quantum algorithm that exploits algebraic symmetries within module lattices to solve SVP, Shortest Independent Vector Problems (SIVP), CVP, Module Learning With Errors (Module-LWE), and specific classes of NTRU lattices substantially faster than any previously known method. In essence, the research demonstrated that adding algebraic structure to lattices creates an exploitable mathematical blueprint.

### Why Current Encryption Remains Safe
Despite the mathematical breakthrough, active digital security systems remain uncompromised due to three operational constraints:

1.  **Asymptotic Complexity vs. Operational Reality ("Galactic Algorithm")**: The discovered algorithm is a classic "Galactic Algorithm"—an approach with superior theoretical efficiency as problem dimensions approach infinity, but burdened by constant factors so massive that real-world execution is impossible. The Cryptography Incident Review Group calculated that attacking even the lowest security tiers (ML-KEM-512 or ML-DSA-44) under optimal attacker conditions requires $>2^{1000}$ quantum operations. For scale, the observable universe contains approximately $10^{80}$ atoms, and roughly $2^{58}$ seconds have elapsed since the Big Bang.
2.  **Hardware Mismatch**: Running the algorithm requires a fault-tolerant quantum computer equipped with billions of logical qubits. Contemporary experimental quantum hardware remains constrained to thousands of physical qubits.
3.  **Parameter Mismatch**: Claude’s mathematical efficiency scales as the algebraic degree of individual lattice components grows large. However, NIST standard designers fixed the single-component degree of ML-KEM and ML-DSA at 256, achieving higher security tiers (512, 768, 1024) by increasing component counts rather than scaling component degree. Under standardized production parameters, Claude's algorithm executes several orders of magnitude *slower* than existing classical lattice attacks.

Anthropic explicitly affirmed that these theoretical findings impose zero operational risk on current production deployments, and ML-KEM and ML-DSA remain the strongest standardized public-key mechanisms available.

## What the documents show

### Analysis of Anthropic's Open-Source Papers
While news coverage focused on the single offensive breakthrough, three of Anthropic's four papers focused on reinforcing defensive cryptography:

*   **Worst-Case to Average-Case Reductions**: The researchers constructed a new approximation framework using minimal and smooth filters, relaxing the mathematical bounds required to prove that random instances of lattice problems are as difficult as worst-case scenarios. The paper successfully reduced Short Integer Solution (SIS), Subspace Avoidance, Module-LWE, and quantum approximate Decision-SVP directly to Search-SVP, while demonstrating that the statistical distance between noisy random integer lattices and ideal Haar-random lattices is negligible.
*   **Dual Attack Inverse Theorems**: Analyzing dual attacks—the primary historical vector used to cryptanalyze lattice systems—Claude derived the inverse theorem of dual attacks. This established a quantum two-way equivalence between SVP and LWE under small-noise regimes, provided formal proofs of IND-CPA security for Regev's public-key scheme, and proved an impossibility theorem showing classical black-box reductions cannot compress approximation factors by constant amounts unless non-structured lattice SVP can be solved in classical quasi-polynomial time.
*   **Classical Reduction Bounds**: The research derived pure classical adaptive reductions showing that breaking specific public-key encryption schemes is at least as hard as solving Decision-SVP under strict approximation bounds without relying on quantum assumptions.

The overall outcome reversed market assumptions: Claude attempted to identify structural weaknesses in non-structured lattices, failed to find any, and instead solidified their mathematical foundations with rigorous proofs.

### Formal Verification via Lean 4
To eliminate AI hallucinations, Anthropic mandated that every mathematical proof be formally encoded and verified in Lean 4. The research team enforced strict constraints:
*   No unproven mathematical conjectures were permitted.
*   No external published theorems could be cited without re-proving them from base axioms within the codebase.
*   To prevent algorithmic timing manipulation, researchers built a standard 64-bit Quantum Random Access Machine (QRAM) simulator in ~1,000 lines of Lean 4 code. Mathematical objects (matrices, lattice bases, polyhedra) were mapped directly to 64-bit machine words, enabling Lean 4 to track exact instruction step counts.

The formal verification repository contains **132 main theorems** and **190 intermediate propositions**, derived exclusively from Lean’s **3 primitive base axioms**. The full codebase compiles in just over one hour on a standard 12-core, 12 GB RAM machine.

However, a critical limitation exists: while Lean 4 guarantees internal formal logic, the translation between human natural language statements across the 541 paper pages and the formal Lean code definitions relies on AI self-comparison. Human mathematicians have not yet conducted a line-by-line manual audit of all 541 pages, leaving an unverified human-check gap between natural language claims and machine-checked proofs.

### Recommendations from the Review Group
The Cryptography Incident Review Group provided strategic guidance across three sectors:

*   **Deploying Organizations**: Enterprises must **not** pause PQC migrations. RSA and ECC remain drastically more vulnerable to near-term quantum hardware than lattice standards. Organizations should implement maximum parameter sizes, deploy hybrid encryption (pairing classical and PQC algorithms), and architect systems for deep "crypto-agility."
*   **Standards Bodies (NIST)**: Standardizers must accelerate diversification across mathematical primitives by incorporating non-lattice options, including SLH-DSA (stateless hash functions) and HQC (key encapsulation via error-correcting codes).
*   **AI Research Laboratories**: Frontier AI labs should establish transparent, long-term industry collaborations and publicly share negative results, failed cryptanalysis paths, and compute expenditures.

## The Buffett reading

### Business Quality & Economic Moats
Encryption serves as non-negotiable capital infrastructure for modern commercial platforms. A collapse in baseline cryptographic security would undermine software business models, digital banking, and cloud storage. However, Anthropic's findings indicate that the post-quantum transition represents routine asset maintenance rather than structural capital destruction. High-quality enterprises with clean architecture can absorb these migrations within standard operating budgets.

### Capital Allocation & Crypto-Agility
This event highlights **crypto-agility** as a key indicator of organizational software quality and capital discipline. Crypto-agility refers to a system’s ability to swap underlying cryptographic primitives, key lengths, and signature protocols via configuration changes without altering core application code.

For enterprise management teams, legacy codebases tied to hard-coded cryptographic algorithms represent an **unfunded capital liability**. When migration becomes mandatory, non-agile firms incur an "invisible capex tax," diverting substantial free cash flow and engineering talent away from product innovation toward emergency code refactoring. Conversely, agile architectures turn security updates into standard operational maintenance.

### The "Big Key Era" Cost Trade-off
If ongoing cryptanalysis erodes institutional confidence in structured module lattices, global software infrastructure may be forced to retreat to non-structured, generic lattices. This shift would trigger a "Big Key Era," driving concrete financial friction across global tech infrastructure:
*   **Expanded Key Sizes**: Keys and signatures expanding by orders of magnitude.
*   **Latency Drag**: Slower TLS handshakes and elevated network connection latency.
*   **Margin Compression**: For high-throughput payment networks, SaaS platforms, and enterprise API gateways, transmitting and processing significantly larger keys across millions of concurrent connections increases cloud server compute, memory footprints, and network bandwidth egress charges, directly compressing gross margins.

## What is not known

The following variables remain unresolved and mark the limits of current analytical visibility:

*   Whether future theoretical refinements can compress the astronomical constant factors ($>2^{1000}$) down to computationally practical execution levels.
*   The precise timeline required for human cryptographers to complete a full line-by-line manual audit of all 541 paper pages alongside the Lean 4 code.
*   How rapidly commercial SaaS vendors and legacy enterprise IT departments will implement true crypto-agility versus remaining locked into rigid standards.
*   The exact compute resources, API expenditures, and hardware infrastructure required for future, unannounced AI-driven cryptanalytic research.

## The lesson for a patient investor

The ultimate takeaway for value investors is that cryptographic security relies on *empirical hardness assumptions* rather than absolute physical impossibilities. Digital trust holds only as long as underlying mathematical problems remain computationally intractable.

Historically, cryptographic evaluation moved on multi-decade timelines. Shor published his quantum algorithm in 1994, yet standard bodies required 30 years (1994–2024) to test and deploy PQC standards. Today, frontier AI systems are compressing mathematical feedback loops from decades down to hours, backed by significant compute investments:

*   **HAWK-256 Break**: Anthropic previously demonstrated that Claude derived a key recovery attack on the HAWK-256 PQC signature candidate in 60 hours at an API compute cost of ~$100,000. The attack halved effective security from $2^{64}$ to $2^{38}$, forcing developers to withdraw HAWK after it had survived two years of human expert review.
*   **Reduced AES-128 Attack**: Claude attacked a 7-round variant of AES-128 using a novel "Möbius bridge" fingerprint structure, achieving a 200x to 800x speedup over prior methods at an API compute cost of ~$100,000.
*   **Lightweight Ciphers**: Claude recovered 13-round keys for the LEA algorithm using $<2^{30}$ plaintexts in under an hour on a desktop PC, and successfully breached 6-round Serpentine encryption.
*   **Pure Mathematics Accelerations**: Frontier models across the industry (including Google Gemini resolving open Erdős problems, OpenAI addressing the unit distance conjecture, and Anthropic working on the Jacobi conjecture) demonstrate expanding capabilities in automated mathematical discovery.

When automated systems analyze complex mathematical structures faster than human institutions can evaluate and patch them, structural adaptability becomes a core competitive advantage. For patient investors, long-term enterprise value lies not in assuming static technology environments, but in allocating capital to resilient companies with proactive risk management, modular codebases, and healthy balance sheets capable of compounding capital through accelerating technology cycles.

## Key numbers

*   **4 papers / 541 pages**: The volume of research published by Anthropic on GitHub, backed by a Lean 4 formal verification repository.
*   **3 primitive axioms**: The minimal foundational axioms of Lean 4 upon which all 132 main theorems and 190 intermediate propositions in the codebase were proved.
*   **~1,000 lines of Lean code**: The codebase defining a 64-bit Quantum RAM (QRAM) simulator used to track instruction step counts.
*   **12 cores / 12 GB RAM / >1 hour**: The hardware specification and compilation time required to formally build the Lean 4 proof library.
*   **$>2^{1000}$ quantum operations**: The computational operations required for Claude's attack on baseline ML-KEM-512 / ML-DSA-44 parameters.
*   **$\sim 10^{80}$ atoms / $\sim 2^{58}$ seconds**: Physical metrics representing total estimated atoms in the observable universe and seconds elapsed since the Big Bang.
*   **Billions vs. Thousands**: The scale gap between logical qubits required for the theoretical attack (billions) and current physical qubits in physics labs (thousands).
*   **Degree 256**: The fixed component degree chosen by NIST for ML-KEM and ML-DSA, which bypassed the mathematical scaling vector exploited by Claude’s algorithm.
*   **8 years / 82 candidates**: The NIST PQC selection window (2016–2024) and initial pool of evaluated candidate algorithms.
*   **60 hours / ~$100,000 API cost**: The time and compute expenditure required by Claude to break HAWK-256 (reducing security from $2^{64}$ to $2^{38}$).
*   **200x to 800x speedup**: The performance gain achieved by Claude’s Möbius bridge attack on 7-round AES-128 at a ~$100,000 API compute cost.
*   **$<2^{30}$ plaintexts / $<1$ hour**: The data and time needed for Claude to recover 13-round keys of the LEA algorithm on a desktop computer.
