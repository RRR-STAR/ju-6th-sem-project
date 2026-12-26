# Graph-to-Hypergraph Research Articles Search

---

## You

I want you to find out all downloadable articles related to Graph and HyperGraph. 
Context : 
I am doing a College group project on an embedded software (till now our sir didn't clear it fully what is the actual project, just we know this much that it is an embedded type project which includes Graphs and HyperGraphs as a core design and it's applications)
My side: 
At day1 sir told us what is hypergraph, how it is different from graph and how to convert it from graph or vice versa. 
And then told us to find related articles from the internet regarding this things. I am asked to find the related documents regarding Graph to HyperGraph, and it's application where it is used ? how it is used and how much it is related.

So i want you to find all documents and articles regarding my task, for last 5 years, and also give me dataset links if the article/document contains any. Because our sir told us to download the datasets as well to test on that dataset in future. Now take your time and find me all related articles and docs for the last 5 years. If there is too much then filter them according to the relevance and how much it is related to my task. Understood ?

---

## AI Studio

I have analyzed your prompt and understood your requirement: you need a curated list of downloadable articles/papers from the last 5 years (2021–2026) focusing on **Graph-to-HyperGraph (and vice versa) conversions, their core differences, and real-world applications** (especially relevant to embedded software), along with **direct dataset links** for future testing.

Because thousands of papers have been published on hypergraphs in the last 5 years, I need a few quick clarifications so I can filter and give you the most useful results:

1. **Access Type ("Downloadable"):** Should I restrict the search strictly to **free, open-access PDFs** (such as arXiv, MDPI, IEEE Open, PLOS, etc.), or do you have college library access to paywalled journals (like IEEE Xplore, Springer, Elsevier, ACM)?
2. **Embedded Systems Direction:** Even though your professor hasn't revealed the full project yet, did they mention or hint at any specific domain within embedded software? For example:
   * **VLSI / Circuit Design / FPGA partitioning** (very common for hypergraphs)
   * **IoT / Wireless Sensor Networks**
   * **Edge AI / Machine Learning on embedded devices** (e.g., Hypergraph Neural Networks)
   * **Real-time task scheduling / Hardware-Software co-design**
   * *(Or is it completely broad/unknown right now?)*
3. **Type of Articles:** Would you prefer a mix of:
   * **Survey/Review papers** (great for understanding broad applications, comparisons, and finding multiple datasets in one place), and
   * **Technical/Implementation papers** (focused specifically on Graph ↔ HyperGraph conversion algorithms like clique/star expansion, hypergraph reconstruction, etc.)?
4. **How many articles would you like?** Since finding "all" papers from the last 5 years isn't feasible in one list, would a well-filtered selection of the **top 10–15 most relevant articles** (prioritizing those that include downloadable datasets and/or GitHub repositories) work best for you, or do you need more/fewer?

Once you reply to these (even brief answers like "1. Free only, 2. Unknown..." are totally fine), I will gather the exact articles and dataset links for you.

---

## You

1. Yes 
2. Yes first one VLSI...
3. Any
4. At least find 30 most relevant articles

---

## AI Studio

Here is a curated collection of **35 free, open-access, downloadable research articles** from the last 5 years (**2021–2026**), filtered specifically for **Graph ↔ HyperGraph conversions**, **VLSI / FPGA / EDA applications**, and **foundational surveys**, followed by **direct downloadable dataset & benchmark repositories** for your future testing.

---

### Quick Context: How Graph ↔ HyperGraph Connects to VLSI
Before diving into the papers, here is how your Day-1 topic directly maps to VLSI embedded software:
* **Why Hypergraphs in VLSI?** A circuit netlist consists of logic cells/gates (*vertices*) connected by electrical wires/nets (*hyperedges*). Because a single wire typically connects 1 driver pin to $k \ge 2$ receiver pins, a simple graph cannot natively represent multi-pin nets without distortion.
* **HyperGraph → Graph Conversions:** Tools often convert circuit hypergraphs into standard graphs via **Clique Expansion** (connecting every pair of pins in a net, which causes edge explosion for high-fanout nets), **Star / Bipartite (Levi) Expansion** (creating a dummy node per net, preserving exact incidence), or **Line Graphs** (turning nets into nodes).
* **Graph → HyperGraph Conversions:** Known as **Hypergraph Reconstruction / Lifting**, where higher-order multi-node groupings are inferred back from pairwise graph data.

---

### Part 1: Graph ↔ HyperGraph Conversions, Expansions & Information Loss (13 Articles)
*Directly addresses how to convert Graphs to HyperGraphs (and vice versa), Clique/Star/Line/Bipartite expansions, and what information is lost during conversion.*

| # | Article Title & Year | Relevance to Your Task (How & Why It's Used) | Free Download |
| :--- | :--- | :--- | :--- |
| **1** | **From Graphs to Hypergraphs: Hypergraph Projection and its Remediation** *(2024)* | Directly studies the Graph ↔ HyperGraph conversion problem; proves mathematically what structural information is lost when projecting a hypergraph to a graph and introduces a learning-based method to recover it (evaluated on 8 real-world datasets). | [PDF](https://arxiv.org/pdf/2401.08519.pdf) \| [Abs](https://arxiv.org/abs/2401.08519) |
| **2** | **Supervised Hypergraph Reconstruction** *(2022)* | Formulates the task of reconstructing a real-world hypergraph back from its projected pairwise graph using domain knowledge and analyzes worst-case information loss. | [PDF](https://arxiv.org/pdf/2211.13343.pdf) \| [Abs](https://arxiv.org/abs/2211.13343) |
| **3** | **MARIOH: Multiplicity-Aware Hypergraph Reconstruction** *(2025)* | Reconstructs original hypergraphs from projected pairwise graphs by exploiting edge multiplicity and pruning candidate hyperedges. | [PDF](https://arxiv.org/pdf/2504.00522.pdf) \| [Abs](https://arxiv.org/abs/2504.00522) |
| **4** | **Adaptive Expansion for Hypergraph Learning (AdE)** *(2025)* | Shows why fixed-weight clique/bipartite expansions lose information, and proposes an adaptive clique-expansion method that converts hypergraphs into weighted graphs while preserving higher-order structure (7 benchmark datasets). | [PDF](https://arxiv.org/pdf/2502.15564.pdf) \| [Abs](https://arxiv.org/abs/2502.15564) |
| **5** | **Are Hypergraph Benchmarks Truly Higher Order? An Information Theoretic Evaluation** *(2026)* | Introduces an information-theoretic metric (*mutual information gap*) to measure exactly how much task-relevant information is lost when reducing a hypergraph to its clique-expanded graph. | [PDF](https://arxiv.org/pdf/2612.10327.pdf) \| [Abs](https://arxiv.org/abs/2612.10327) |
| **6** | **The WidthWall: A Strict Expressivity Hierarchy for Hypergraph Neural Networks** *(2026)* | Precisely characterizes the structural motifs lost by clique expansion and predicts when graph-reduction baselines fail compared to true hypergraphs. | [PDF](https://arxiv.org/pdf/2605.13690.pdf) \| [Abs](https://arxiv.org/abs/2605.13690) |
| **7** | **Data Reductions for the Strong Maximum Independent Set Problem in Hypergraphs** *(2026)* | Directly benchmarks native hypergraph algorithms against converting to a clique-expanded graph—showing native hypergraph reduction is **4.8× faster** and uses **2.7× less memory**. | [PDF](https://arxiv.org/pdf/2602.10781.pdf) \| [Abs](https://arxiv.org/abs/2602.10781) |
| **8** | **Unsupervised Multi-Scale Gromov-Wasserstein Hypergraph Alignment** *(2026)* | Clearly contrasts direct higher-order hypergraphs vs. **clique expansion** (collapses hyperedges) vs. **bipartite expansion** (inflates graph size to nodes + hyperedges). | [PDF](https://arxiv.org/pdf/2608.29635.pdf) \| [Abs](https://arxiv.org/abs/2608.29635) |
| **9** | **Hypergraph Clustering Using Ricci Curvature: An Edge Transport Perspective** *(2024/2025)* | Directly compares transforming a hypergraph via **line expansion** vs. **clique expansion**, showing line expansion handles large hyperedges much better. | [PDF](https://arxiv.org/pdf/2412.15695.pdf) \| [Abs](https://arxiv.org/abs/2412.15695) |
| **10** | **Instruction Set and Language for Hypergraphs (IsalHG)** *(2026)* | Compares native compact string encoding of hypergraphs against the standard conversion to a **2-colored Levi (bipartite incidence) graph**. | [PDF](https://arxiv.org/pdf/2607.10194.pdf) \| [Abs](https://arxiv.org/abs/2607.10194) |
| **11** | **DLGNet: Hyperedge Classification through Directed Line Graphs** *(2024)* | Formalizes converting a **directed hypergraph** into a **Directed Line Graph (DLG)** with a spectral Laplacian—highly relevant because VLSI signal nets are directed (source pin → sink pins). | [PDF](https://arxiv.org/pdf/2410.06969.pdf) \| [Abs](https://arxiv.org/abs/2410.06969) |
| **12** | **Topological Simplifications of Hypergraphs** *(2021)* | Explores simplifying vertices and hyperedges by transforming hypergraphs into both their **line graph** and **clique expansion** representations. | [PDF](https://arxiv.org/pdf/2104.11214.pdf) \| [Abs](https://arxiv.org/abs/2104.11214) |
| **13** | **Hypergraph Reconstruction from Noisy Pairwise Observations** *(2022/2023)* | Reconstructs higher-order hypergraphs from noisy pairwise graph observations using MCMC, proving higher accuracy than pairwise graph models. | [PDF](https://arxiv.org/pdf/2208.06503.pdf) \| [Abs](https://arxiv.org/abs/2208.06503) |

---

### Part 2: VLSI, FPGA & EDA Hypergraph Applications (16 Articles)
*Directly addresses where and how hypergraphs (and graph/bipartite/clique/star conversions) are used in VLSI physical design, netlist partitioning, placement, congestion prediction, and multi-FPGA embedded prototyping.*

| # | Article Title & Year | Relevance to Your Task (VLSI / EDA Application) | Free Download |
| :--- | :--- | :--- | :--- |
| **14** | **HyperEF 2.0: Spectral Hypergraph Coarsening via Krylov Subspace Expansion and Resistance-based Local Clustering** *(2025)* | **Must-Read Bridge Paper:** Exploits **both clique and star expansions** of hyperedges to approximate effective resistances for coarsening & partitioning real-world VLSI netlists, outperforming hMETIS, KaHyPar, and SpecPart. | [PDF](https://arxiv.org/pdf/2511.06600.pdf) \| [Abs](https://arxiv.org/abs/2511.06600) |
| **15** | **HySpecPro: Scalable Hypergraph Partitioning via Spectral Projection Optimization** *(2026, DAC)* | GPU-accelerated VLSI hypergraph partitioner that converts netlists into a **bipartite Laplacian** to compute spectral embeddings, scaling linearly for massive chips (tested on Titan23). | [PDF](https://arxiv.org/pdf/2607.00055.pdf) \| [Abs](https://arxiv.org/abs/2607.00055) |
| **16** | **ComPart: Community-Guided Post-Coarsening for High-Quality Hypergraph Partitioning** *(2026)* | Explicitly targets **embedded systems (heterogeneous MPSoCs & multi-FPGA prototyping)** and mathematically generalizes graph locally-dense decomposition to hypergraphs. | [PDF](https://arxiv.org/pdf/2606.18131.pdf) \| [Abs](https://arxiv.org/abs/2606.18131) |
| **17** | **EvoPart: An Open, Lightweight, and Strong Hypergraph Partitioner Evolved with LLM Coder** *(2026)* | Produces a compact 1,186-line single-file C++ VLSI partitioner (22.5× smaller than KaHyPar) achieving lower cuts on **ISPD98** and **Titan23** benchmarks—great code reference for an embedded software project. | [PDF](https://arxiv.org/pdf/2612.32951.pdf) \| [Abs](https://arxiv.org/abs/2612.32951) |
| **18** | **RESHPart (FRESHPart): Feedback-Reshaped Spectral Embedding for Hypergraph Partitioning** *(2026)* | Analyzes spectral embedding geometry of VLSI circuit hypergraphs and reshapes the Laplacian via feedback; beats hMETIS by up to 25.2% on **Titan23** benchmarks. | [PDF](https://arxiv.org/pdf/2611.05729.pdf) \| [Abs](https://arxiv.org/abs/2611.05729) |
| **19** | **RePart: Efficient Hypergraph Partitioning with Logic Replication Optimization for Multi-FPGA System** *(2026, ISEDA)* | Topology-aware multilevel hypergraph partitioning with logic replication for Multi-FPGA VLSI emulation; tested on **Titan23** with open-source GitHub code. | [PDF](https://arxiv.org/pdf/2604.00780.pdf) \| [Abs](https://arxiv.org/abs/2604.00780) |
| **20** | **SAAP: An Efficient Spatial-Aware Analytic Partitioning Algorithm of VLSI Netlists for Parallel Routing** *(2026)* | Bridges logical hypergraph partitioning with 2D physical spatial constraints in VLSI layouts to accelerate parallel routing. | [PDF](https://arxiv.org/pdf/2604.16357.pdf) \| [Abs](https://arxiv.org/abs/2604.16357) |
| **21** | **A Direct k-Way Hypergraph Partitioning Algorithm for Optimizing the Steiner Tree Metric** *(2023)* | Directly maps a **logical circuit hypergraph $H$** onto a **weighted physical routing graph $G$**, minimizing wirelength (Steiner tree metric) by 7% on VLSI instances. | [PDF](https://arxiv.org/pdf/2309.16694.pdf) \| [Abs](https://arxiv.org/abs/2309.16694) |
| **22** | **K-SpecPart: Supervised Embedding Algorithms and Cut Overlay for Improved Hypergraph Partitioning** *(2023)* | Landmark VLSI multi-way partitioner combining spectral graph theory, vertex embeddings, and ILP cut-overlay; up to 20% better cuts than hMETIS/KaHyPar on ISPD98 & Titan23. | [PDF](https://arxiv.org/pdf/2305.06167.pdf) \| [Abs](https://arxiv.org/abs/2305.06167) |
| **23** | **SHyPar: A Spectral Coarsening Approach to Hypergraph Partitioning** *(2024/2025)* | Uses hyperedge effective resistances and max-flow community detection for multilevel VLSI hypergraph coarsening; open-source code available. | [PDF](https://arxiv.org/pdf/2410.10875.pdf) \| [Abs](https://arxiv.org/abs/2410.10875) |
| **24** | **HyperEF: Spectral Hypergraph Coarsening by Effective-Resistance Clustering** *(2022, ICCAD)* | Foundational VLSI spectral coarsening framework achieving 70× speedup over hMETIS on real circuit netlists; open-source code available. | [PDF](https://arxiv.org/pdf/2210.14813.pdf) \| [Abs](https://arxiv.org/abs/2210.14813) |
| **25** | **Scalable High-Quality Hypergraph Partitioning (Mt-KaHyPar)** *(2023)* | Comprehensive paper on the industry-standard open-source shared-memory graph & hypergraph partitioner, evaluated on 800+ real-world graphs and hypergraphs. | [PDF](https://arxiv.org/pdf/2303.17679.pdf) \| [Abs](https://arxiv.org/abs/2303.17679) |
| **26** | **Deterministic Parallel High-Quality Hypergraph Partitioning** *(2025)* | Solves reproducibility/determinism in parallel hypergraph partitioning—a critical requirement in VLSI EDA toolchains. | [PDF](https://arxiv.org/pdf/2504.12013.pdf) \| [Abs](https://arxiv.org/abs/2504.12013) |
| **27** | **VLSI Hypergraph Partitioning with Deep Learning** *(2024)* | Compares GNN pooling-based partitioning vs. classical partitioners on VLSI hypergraph netlists and introduces synthetic VLSI netlist benchmarks with known cut upper bounds. | [PDF](https://arxiv.org/pdf/2409.01387.pdf) \| [Abs](https://arxiv.org/abs/2409.01387) |
| **28** | **DE-HNN: An Effective Neural Model for Circuit Netlist Representation** *(2024, AISTATS)* | Models digital VLSI circuit netlists directly as **directed hypergraphs** (instead of standard graphs) to predict place-and-route outcomes; releases public netlist datasets & code. | [PDF](https://arxiv.org/pdf/2404.00477.pdf) \| [Abs](https://arxiv.org/abs/2404.00477) |
| **29** | **LHNN: Lattice Hypergraph Neural Network for VLSI Congestion Prediction** *(2022)* | Introduces the **Lattice Hypergraph (LH-graph)** combining 2D physical grid geometry with circuit netlist hypergraph topology to predict routing congestion. | [PDF](https://arxiv.org/pdf/2203.12831.pdf) \| [Abs](https://arxiv.org/abs/2203.12831) |

---

### Part 3: Surveys, EDA Circuit Foundations, Formal Verification & Dataset Papers (6 Articles)
*Best for literature review, understanding big-picture differences between graphs and hypergraphs, and discovering standard benchmarks.*

| # | Article Title & Year | Relevance to Your Task | Free Download |
| :--- | :--- | :--- | :--- |
| **30** | **More Recent Advances in (Hyper)Graph Partitioning** *(2022)* | **Best Starting Survey:** Covers practical algorithms for both Graph and Hypergraph partitioning (multilevel, parallel, streaming) and their applications in VLSI & scientific computing. | [PDF](https://arxiv.org/pdf/2205.13202.pdf) \| [Abs](https://arxiv.org/abs/2205.13202) |
| **31** | **Graph Computation Meets Circuit Algebra: A Task-Aligned Analysis of GNNs for EDA** *(2026)* | Explains how VLSI circuit graphs/hypergraphs differ from generic graphs across timing analysis (DAGs), placement (hypergraph wirelength), routing congestion, and IR drop. | [PDF](https://arxiv.org/pdf/2605.08291.pdf) \| [Abs](https://arxiv.org/abs/2605.08291) |
| **32** | **A Survey on Hypergraph Neural Networks: An In-Depth and Step-By-Step Guide** *(2024, KDD)* | Step-by-step guide explaining hypergraph input structures (clique/star/incidence matrices), message passing, and diverse real-world applications. | [PDF](https://arxiv.org/pdf/2404.01039.pdf) \| [Abs](https://arxiv.org/abs/2404.01039) |
| **33** | **A Survey on Centrality and Importance Measures in Hypergraphs** *(2025/2026, ACM CSUR)* | Systematic review of 39 hypergraph centrality measures compared to classical graph centrality, including runtime and empirical benchmarks. | [PDF](https://arxiv.org/pdf/2512.00107.pdf) \| [Abs](https://arxiv.org/abs/2512.00107) |
| **34** | **Unsat Core Prediction through Polarity-Aware Representation Learning over Clause-Literal Hypergraphs** *(2026)* | Relevant to EDA formal verification (SAT solving); demonstrates why modeling clauses as **hypergraphs + incidence graphs** outperforms bipartite graph representations. | [PDF](https://arxiv.org/pdf/2605.04819.pdf) \| [Abs](https://arxiv.org/abs/2605.04819) |
| **35** | **Hypergraphx-data: A Repository for Higher-Order Network Data** *(2026)* | Introduces an open, reproducible catalog of real-world hypergraph datasets (weighted, directed, temporal, multiplex) in open JSON format for benchmarking. | [PDF](https://arxiv.org/pdf/2605.18166.pdf) \| [Abs](https://arxiv.org/abs/2605.18166) |

---

### Part 4: Downloadable Datasets & Open-Source Code Repositories (For Testing)
Your professor asked you to download datasets for future testing. Below are the exact standard **VLSI circuit netlist datasets** (used by almost every VLSI paper above) and **general hypergraph datasets**:

#### A. VLSI & Circuit Hypergraph Benchmarks (Start Here for VLSI!)
1. **ISPD98 & Titan23 VLSI Hypergraph Benchmarks (TILOS AI Institute)**
   * **Link:** [https://github.com/TILOS-AI-Institute/HypergraphPartitioning](https://github.com/TILOS-AI-Institute/HypergraphPartitioning)
   * **What's inside:** The two most famous VLSI circuit hypergraph suites (**ISPD98** and **Titan23**) ready to download in standard `.hgr` (hMETIS) text format, plus Python evaluators, leaderboards, and open-source **SpecPart / K-SpecPart** code.
2. **CircuitNet (Open-Source EDA Chip Design Dataset — N28, N14, N45)**
   * **Link:** [https://github.com/circuitnet/CircuitNet](https://github.com/circuitnet/CircuitNet) | Portal: [https://circuitnet.github.io/](https://circuitnet.github.io/)
   * **What's inside:** Large-scale chip design dataset containing LEF/DEF layouts, gate-level netlists, and graph/congestion data for ML-for-EDA testing.
3. **DE-HNN Circuit Netlist Dataset (SKY130-HS RocketTile & Superblue Circuits)**
   * **Link:** [https://github.com/TILOS-AI-Institute/DEHNN](https://github.com/TILOS-AI-Institute/DEHNN)
   * **What's inside:** Directed hypergraph representations of digital IC netlists (12 Superblue circuits + SKY130 RocketTile) alongside PyTorch/DGL code.
4. **RePart (Multi-FPGA Partitioning Code & Titan23 Benchmarks)**
   * **Link:** [https://github.com/Welement-zyf/RePart](https://github.com/Welement-zyf/RePart)
   * **What's inside:** Multi-FPGA hypergraph partitioning code and links to the Titan23 FPGA hypergraph benchmarks.
5. **Open-Source VLSI Partitioner Tools (for comparing your future algorithms):**
   * **Mt-KaHyPar (C++):** [https://github.com/kahypar/mt-kahypar](https://github.com/kahypar/mt-kahypar)
   * **SHyPar (Julia/C++):** [https://github.com/Feng-Research/SHyPar](https://github.com/Feng-Research/SHyPar)
   * **HyperEF (Julia/C++):** [https://github.com/Feng-Research/HyperEF](https://github.com/Feng-Research/HyperEF)

#### B. General Hypergraph Datasets (Great for Testing Graph ↔ HyperGraph Conversion Scripts)
6. **Hypergraphx-data Portal (Paper #35):** [https://hgx-team.github.io/hypergraphx-data](https://hgx-team.github.io/hypergraphx-data) — Browse and download clean, standardized JSON hypergraphs.
7. **XGI-DATA (CompleX Group Interactions):** [https://github.com/xgi-org/xgi-data](https://github.com/xgi-org/xgi-data) (Docs: [https://xgi.readthedocs.io/](https://xgi.readthedocs.io/)) — Open JSON hypergraph datasets loadable in 2 lines of Python.
8. **Austin R. Benson's Hypergraph Datasets (Cornell):** [https://www.cs.cornell.edu/~arb/data/](https://www.cs.cornell.edu/~arb/data/) — The most widely cited general benchmark collection (coauthorship, reviews, email, etc.).
9. **HIF-Datasets (Hypergraph Interchange Format):** [https://github.com/Jpickard1/HIF-datasets](https://github.com/Jpickard1/HIF-datasets) — Standardized `.hif` hypergraph files.
10. **DeepHypergraph (DHG) Library:** [https://github.com/iMoonLab/DeepHypergraph](https://github.com/iMoonLab/DeepHypergraph) — Includes built-in Python utilities for Graph ↔ HyperGraph conversion, generators, and public datasets.

---

### Suggested Reading Order for Your Group
If you want to impress your professor quickly without getting overwhelmed by all 35 PDFs at once, divide these **5 starter papers** among your team first:
1. **Paper #30** (`2205.13202`) — Gives the cleanest overview of Graph vs. Hypergraph partitioning.
2. **Paper #1** (`2401.08519`) — Directly answers *"Graph to HyperGraph and vice versa"* and information loss.
3. **Paper #14** (`2511.06600`) — Shows how **Clique & Star expansions** are actively used in real **VLSI** netlist partitioning.
4. **Paper #21** (`2309.16694`) — Shows how a **logical circuit hypergraph** maps to a **physical routing graph**.
5. **Dataset #1** (`TILOS-AI-Institute/HypergraphPartitioning`) — Download the `ISPD98` `.hgr` files first (they are simple text files where each line is a hyperedge/net, making them super easy to write a C/C++/Python converter for!).
