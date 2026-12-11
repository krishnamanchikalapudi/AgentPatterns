# 08. Enterprise RAG Patterns: Naive, Hybrid, Structured, Graph, Agentic & Beyond

[← Back to Playbook Overview](../README.md)

## a) What is this pattern?

Think of **Enterprise RAG (Retrieval-Augmented Generation)** as an evolving research desk. **Naive RAG** is a basic keyword/vector search bar that grabs the top 3 matching pages and hopes for the best. **Hybrid RAG** adds a precision librarian who checks both exact terminology (statute numbers, SKUs) and meaning, then re-ranks the results. **Structured RAG** queries live spreadsheets and SQL databases for exact numbers. **GraphRAG** maps the hidden web of relationships across thousands of documents. **Agentic RAG** puts an investigative journalist in charge—planning sub-queries, choosing the right retriever (SQL, Vector, Graph, or Web), critiquing gaps, and compiling a fact-checked, footnoted report.

---

## b) Why this pattern?

### The Business Problem
Standard "Naive RAG" breaks down rapidly in production:
- Vector embeddings miss exact product SKUs, error codes, and legal clause IDs.
- Fixed chunking slices tables and policy exclusions in half, causing orphan chunks to lose document context.
- Vector search cannot aggregate numbers ("total Q3 revenue by region") or walk multi-hop relationships ("which Tier-2 suppliers impact SKU X?").
- Single-shot retrieval blindly feeds irrelevant chunks into the prompt, causing confident hallucinations.

### Return on Investment (ROI)
- **50–70% Fewer Retrieval Failures:** Moving from Naive RAG to **Contextual Retrieval + Hybrid Search (BM25 + Dense + RRF) + Cross-Encoder Reranking** slashes missed answers immediately.
- **Exact Quantitative & Multi-Hop Accuracy:** Combining **Structured RAG (Text-to-SQL)** and **GraphRAG** eliminates arithmetic hallucinations and unlocks cross-document intelligence.
- **Weeks of Research in Minutes (Agentic RAG / Deep Research):** Autonomous **Scope → Plan → Search → Critique → Synthesize** loops automate complex regulatory, M&A, and clinical research with clickable citations.
- **Zero-Trust Security & Provenance:** Enforcing user access permissions (ACLs) *inside* the retrieval index (pre-filtering) guarantees zero unauthorized data exposure.

---

## c) The 12 Enterprise RAG Patterns (5 Core + 7 Essential Production Patterns)

### Core RAG Patterns (The 5 Foundational Tiers)

1. **Naive RAG (Standard Vector RAG)** — Fixed-size chunking → dense embedding → top-$k$ cosine similarity → prompt injection. *Analogy: Basic office search bar.* Use only for rapid prototypes or small, clean prose FAQs.
2. **Hybrid RAG (BM25 + Dense Vector + RRF + Reranking)** — Runs lexical search (BM25/SPLADE for exact SKUs, IDs, legal citations) in parallel with dense semantic search, fuses lists via **Reciprocal Rank Fusion (RRF)**, and applies a **Cross-Encoder Reranker** (retrieving top-50, reranking down to top-5). *Analogy: Precision librarian who checks both exact index terms and broad concepts.* **This is the minimum viable baseline for enterprise production.**
3. **Structured RAG (Text-to-SQL / Metadata-Filtered / Self-Querying)** — Translates natural language into validated SQL queries, API filters, or metadata predicates (`region = 'EMEA' AND year = 2026`) against relational databases and structured tables. *Analogy: Financial analyst querying the ledger directly instead of reading screenshots of spreadsheets.*
4. **GraphRAG (Knowledge Graph / LightRAG / HippoRAG)** — Extracts entities, relationships, and hierarchical community summaries into a knowledge graph to answer multi-hop traversal and corpus-wide global questions ("What are the top systemic risks across all 500 supplier audits?"). *Analogy: Crime-board string map connecting people, shell companies, and events.*
5. **Agentic RAG & Deep Research** — An autonomous agent dynamically decides *when* to retrieve, *which* retriever/tool to call (SQL vs. Hybrid Vector vs. Graph vs. live Web/MCP), decomposes multi-hop questions, critiques coverage gaps, and loops until evidence is sufficient. *Analogy: Investigative journalist cross-checking multiple sources before publishing.*

### 7 Essential Production RAG Patterns Often Missed

6. **Corrective RAG (CRAG) & Self-RAG** — Grades retrieved chunk relevance *before* generation; if relevance is low or ambiguous, rewrites the query or falls back to an alternate index/web search (CRAG), and critiques sentence-level citation faithfulness (Self-RAG).
7. **Contextual Retrieval & Hierarchical (Parent-Child / Late-Chunking) RAG** — Prepends chunk-specific document/section context before indexing (`Anthropic Contextual Retrieval`) so chunks never lose meaning when isolated, and indexes small child chunks for precision while returning the full parent section for generation context.
8. **Multimodal / Vision RAG (`ColPali` / Slide & Chart RAG)** — Embeds PDF pages, financial bar charts, CAD diagrams, and slide decks directly as visual patches via Vision-Language Models instead of destructive text-only OCR that scrambles tables and charts.
9. **Adaptive / Routed RAG (Multi-Source Router + Abstention)** — Classifies query complexity upfront: skips retrieval for conversational turns, dispatches simple lookups to fast Hybrid RAG, routes numeric queries to Structured SQL, and triggers Agentic/Graph RAG only for complex multi-hop reasoning—cleanly abstaining ("I don't know") when evidence is absent.
10. **Cache-Augmented Generation (CAG) / Long-Context Prefix Caching** — When the target knowledge base fits inside a cached long-context window (e.g., < 200k tokens like a single RFP, codebase module, or policy manual), pins the full corpus in provider prefix cache—eliminating retrieval recall errors and cutting repeat query cost/latency by up to 75%.
11. **Zero-Trust Security-First RAG (Pre-Filtered ACLs, Provenance & Quarantine)** — Enforces caller document-level ACLs *inside* the vector/graph index query (pre-filtering, never post-filtering), tracks immutable source version/freshness metadata, and spotlights retrieved text as untrusted data to defeat indirect prompt injection.
12. **Query-Transformation RAG (HyDE, Multi-Query & Step-Back Prompting)** — Bridges vocabulary mismatches between short user questions and formal enterprise docs by generating hypothetical document passages (`HyDE`), expanding into multiple parallel query phrasings, or stepping back to higher-level concepts before searching.

---

## d) When to Use Which RAG Pattern?

### 5 Questions to Ask Before Selecting a RAG Option
1. **Does the entire knowledge base fit comfortably in a single cached context (< 200k tokens) and change infrequently?** *(If yes, use **CAG / Prefix Caching**—skip vector infrastructure entirely).*
2. **Does the question require exact aggregations, counts, math, or structured filtering (revenue, balances, dates)?** *(If yes, use **Structured RAG / Text-to-SQL**—never approximate math with vector chunks).*
3. **Do users search for exact identifiers (SKUs, error codes, statute numbers) alongside natural-language concepts?** *(If yes, **Hybrid RAG + Reranking + Contextual Retrieval** is your mandatory baseline).*
4. **Does the answer require connecting facts across 3+ documents, entity networks, or global themes across the entire corpus?** *(If yes, add **GraphRAG / LightRAG** or **Agentic RAG**).*
5. **Are critical facts locked inside PDF charts, tables, and slide decks—or restricted by per-user permissions?** *(If yes, layer **Multimodal Vision RAG (`ColPali`)** and **Zero-Trust Pre-Filtered ACL RAG**).*

### High-Level Decision Tree

```mermaid
flowchart TD
    Q(["Enterprise Knowledge Query"]) --> ACL["Always Enforce: Zero-Trust Pre-Filtered ACLs & Provenance"]
    ACL --> Fit{"Corpus < 200k tokens<br/>& static?"}
    Fit -- "Yes" --> CAG["Cache-Augmented Generation (CAG)<br/>Prefix-Cached Full Context"]
    Fit -- "No" --> Type{"Query & Data Type?"}
    Type -- "Numbers / Tables / Filters" --> Struct["Structured RAG<br/>(Self-Query + Text-to-SQL)"]
    Type -- "Charts / Slides / Visual PDFs" --> Vision["Multimodal Vision RAG<br/>(ColPali / VLM Index)"]
    Type -- "Single-Hop Prose + Exact IDs" --> Hybrid["Hybrid RAG<br/>(Contextual + BM25 + Vector + Rerank)"]
    Type -- "Multi-Hop Entities / Global Themes" --> Graph["GraphRAG / LightRAG"]
    Type -- "Open-Ended / Multi-Source Research" --> Agentic["Agentic RAG + CRAG / Self-RAG<br/>(Plan → Search → Critique → Synthesize)"]
```

### 12-Pattern RAG Comparison Matrix

| RAG Pattern | Latency (p95) | Cost Profile | Best For | Primary Failure Mode if Misused |
|---|---|---|---|---|
| **1. Naive RAG** | Very Fast (< 1.5s) | Lowest | Prototypes, small clean prose FAQs | Misses exact IDs, loses chunk context, hallucinates on bad top-$k$ |
| **2. Hybrid RAG + Rerank** | Fast (1.5–2.5s) | Low | **Default enterprise production baseline** | Still fails on multi-hop cross-doc reasoning or SQL math |
| **3. Structured RAG (SQL/Meta)** | Fast (1.5–3.0s) | Low | Finance, BI, inventory, exact filtering & math | Schema drift or unsafe unvalidated SQL execution |
| **4. GraphRAG / LightRAG** | Moderate (3–6s) | Medium–High (indexing) | Multi-hop entity networks, global corpus summaries | High indexing cost if used for simple single-doc lookups |
| **5. Agentic RAG / Deep Research** | High (4–90s) | High | Open-ended multi-source investigations | Runaway search loops if step/budget caps are missing |
| **6. Corrective (CRAG) / Self-RAG** | Moderate (2.5–5s) | Medium | Regulated domains requiring high faithfulness | Unnecessary web fallback when internal corpus is authoritative |
| **7. Contextual & Parent-Child** | Fast (+offline index cost) | Low at query time | Long policies, legal contracts, technical manuals | Paying one-time indexing LLM cost on rapidly changing scratch docs |
| **8. Multimodal / Vision RAG** | Moderate (2–4s) | Medium | Pitch decks, earnings charts, engineering diagrams | Overkill for plain-text markdown or HTML docs |
| **9. Adaptive / Routed RAG** | Dynamic (0.5–6s) | Optimal (saves 40%+) | Mixed-complexity enterprise assistants | Misrouting hard multi-hop questions to simple single-shot search |
| **10. CAG (Prefix Caching)** | Ultra-Fast (< 1.5s) | Very Low on repeat hits | Single RFPs, product manuals, bounded codebases (< 200k) | Fails once corpus exceeds context limit or changes every minute |
| **11. Zero-Trust ACL RAG** | +20–50 ms filter | Negligible | **Mandatory for all multi-tenant / internal enterprise apps** | Post-filtering instead of pre-filtering (causes empty results & leaks) |
| **12. Query-Transformation (HyDE)** | +300–600 ms | Low | Vague user queries with vocabulary mismatch | Hypothetical answer (`HyDE`) introduces wrong entities on exact lookups |

---

## e) Scorecard & Eval Pass/Fail

| Metric | Target Benchmark | Pass Criteria (Go-Live) | Fail Criteria (Block Release) |
|---|---|---|---|
| **Accuracy** | Recall@k, citation faithfulness & ACL safety | **≥ 95%** Recall@10 before rerank; **≥ 98%** claim-to-citation faithfulness; **0** ACL permission leaks | **> 2%** unsupported claims, post-filter ACL leakage, or using Vector RAG for SQL math |
| **Cost** | Retrieval + reranking + indexing cost per query | **≤ \$0.02** (Hybrid/Structured); **≤ \$0.06** (Agentic/CRAG); **≤ \$0.50** (Deep Research) | Unbounded re-query loops when corpus genuinely lacks the answer |
| **Latency** | Retrieval + critique + synthesis latency (p95) | **≤ 2.5s** (Hybrid/CAG); **≤ 4.0s** (Agentic/CRAG); **≤ 90s** (Deep Research) | **> 8.0s** on simple single-hop FAQ lookups |
| **Reliability / Business Value** | Abstention precision & freshness | **≥ 95%** clean abstention ("I don't know") when ungrounded; **0** superseded/expired docs cited | Guessing from pre-training memory or citing outdated policy versions |

---

## f) Industry Use Cases

### 1. Retail: Unified Omnichannel Commerce & Supply-Chain RAG
- **Scenario:** Combines **Structured RAG** (self-querying metadata filters for size/color/price + live inventory SQL), **Hybrid + Contextual RAG** (product care manuals & return policies), **GraphRAG** (multi-tier supplier blast-radius impact when a Tier-2 factory halts), and **Multimodal Vision RAG** (catalog lookbooks & store planogram audits).
- **Business Benefit:** Eliminates both "no results found" search dead-ends and blind supply-chain disruptions.
- **Primary KPI:** **Conversational Search Conversion Rate** lifted by **15%** and **Supplier Risk Investigation Time** reduced from 40 hours to **20 minutes**.

### 2. Banking: Fiduciary Compliance, M&A Diligence & Self-Service BI
- **Scenario:** Routes quantitative branch/deposit queries to **Structured RAG (Self-Correcting Text-to-SQL)**; indexes pitch-deck bar charts via **Multimodal Vision RAG (`ColPali`)**; maps shell-company UBO networks via **GraphRAG**; and enforces **Self-RAG + Zero-Trust Pre-Filtered ACLs** on cross-jurisdictional Basel III/DORA policy interpretation.
- **Business Benefit:** Guarantees 100% clause-level citation traceability and exact financial math with zero desk-to-desk permission leaks.
- **Primary KPI:** **Policy Gap & M&A Diligence Cycle Time** cut by **75%** with **0 ungrounded fiduciary claims**.

### 3. Healthcare: Point-of-Care Clinical Guidance & Longitudinal Evidence Synthesis
- **Scenario:** Uses **Hybrid + Contextual Retrieval** over institutional pharmacy protocols, **Corrective RAG (CRAG)** with authoritative PubMed/FDA fallback when local hospital guidelines are outdated, **Structured RAG** against FHIR lab/eGFR tables, and **Zero-Trust ACL + Provenance** gating.
- **Business Benefit:** Delivers bedside, citation-verified clinical answers while guaranteeing clinicians never act on expired protocols.
- **Primary KPI:** **Clinical Evidence Lookup Time** reduced from 20 minutes to **15 seconds** and **Adverse Drug Event (ADE) Rate** reduced by **18%**.

---

## g) Foundational arXiv Papers & Further Reading

- **[Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Naive RAG, arXiv:2005.11401)](https://arxiv.org/abs/2005.11401)** — Original RAG paper grounding generation in dense vector retrieval.
- **[Precise Zero-Shot Dense Retrieval without Relevance Labels (HyDE, arXiv:2212.10496)](https://arxiv.org/abs/2212.10496)** — Query transformation via hypothetical document embeddings.
- **[Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection (arXiv:2310.11511)](https://arxiv.org/abs/2310.11511)** — Adaptive retrieval and self-critique of citation support.
- **[Corrective Retrieval Augmented Generation (CRAG, arXiv:2401.15884)](https://arxiv.org/abs/2401.15884)** — Retrieval confidence grading with query-rewrite and web fallback.
- **[From Local to Global: GraphRAG (arXiv:2404.16130)](https://arxiv.org/abs/2404.16130)**, **[HippoRAG (arXiv:2405.14831)](https://arxiv.org/abs/2405.14831)** & **[LightRAG (arXiv:2410.05779)](https://arxiv.org/abs/2410.05779)** — Knowledge-graph and dual-level retrieval for multi-hop and global queries.
- **[ColPali: Efficient Document Retrieval with Vision Language Models (arXiv:2407.01449)](https://arxiv.org/abs/2407.01449)** — Multimodal visual retrieval over PDFs, tables, and charts without destructive OCR.
- **[Don't Do RAG: When Cache-Augmented Generation is All You Need (CAG, arXiv:2412.15605)](https://arxiv.org/abs/2412.15605)** — Preloading bounded knowledge into cached long-context windows.
- **[Anthropic: Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval)** — Prepending chunk-specific context + hybrid BM25 + reranking, reducing retrieval failures by up to 67%.
- **[Agentic Retrieval-Augmented Generation: A Survey (arXiv:2501.09136)](https://arxiv.org/abs/2501.09136)** & **[BrowseComp (arXiv:2504.12516)](https://arxiv.org/abs/2504.12516)** — Autonomous multi-step Agentic RAG and Deep Research benchmarks.
