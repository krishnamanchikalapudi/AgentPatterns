# 21. Working vs. Short-Term vs. Long-Term Memory & Semantic Context

[← Back to Playbook Overview](../README.md)

## a) What is this pattern?

Think of **Tiered Memory & Semantic Context** like how a skilled executive operates across three workspaces: (1) **Working Memory** is the single notepad open right in front of them for today's active meeting; (2) **Session-Scoped Short-Term Memory** is the project folder on their desk holding summaries of this morning's discussions; and (3) **Long-Term Persistent Memory** is the company's searchable archive and CRM timeline that tracks every client preference—and automatically crosses out old addresses when a client moves.

---

## b) Why this pattern?

### The Business Problem
Most AI teams treat memory as a single flat list of chat messages stuffed into the prompt—or dump everything blindly into a Vector Database. Dumping raw chat history causes **context bloat** and *Lost in the Middle* forgetting; dumping everything into a Vector DB causes **stale-fact hallucinations** because vector similarity cannot tell whether an old preference was overwritten last week.

### Return on Investment (ROI)
- **75–90% Token Cost Savings:** Pruning raw tool noise from Working Memory and compacting Session-Scoped Short-Term Memory keeps prompts lean across 50+ turns.
- **Zero Stale-Fact Errors:** Pairing Vector Embeddings (for fuzzy semantic context) with **Temporal Knowledge Graphs** (`Zep`/`Graphiti`) and **Relational Stores** (for exact state) ensures the agent always acts on the latest truth.
- **Consistent Cross-Channel Experience:** Customers and employees get seamless continuity across web, mobile, Slack, and voice without repeating themselves.

---

## c) When to use?

### 5 Questions to Ask Before Selecting This Option
1. **Does the agent only need context for the current single request?** *(If yes, use Working Memory only—no external memory store needed).*
2. **Must the agent remember details across multiple turns within one active session (minutes/hours)?** *(If yes, add Session-Scoped Short-Term Memory with sliding compaction).*
3. **Must the agent remember user preferences, past tickets, or business facts across days/months?** *(If yes, add Long-Term Persistent Memory).*
4. **Do those long-term facts change over time (addresses, pricing, medications, account status)?** *(If yes, use a Temporal Knowledge Graph or Relational Store—do NOT rely solely on a Vector DB).*
5. **Are you retrieving fuzzy unstructured knowledge or few-shot semantic examples?** *(If yes, use Vector Embeddings + Hybrid Search with ACL filtering).*

### Decision Checklist
- [x] Explicit separation of **Working Memory** (KV cache), **Short-Term Session Memory** (Redis/DynamoDB), and **Long-Term Persistent Memory** (Vector + Temporal Graph + SQL).
- [x] Asynchronous out-of-band memory consolidation so extraction never slows down user replies.
- [x] Strict multi-tenant isolation and 1-click GDPR/CCPA memory deletion.
- [ ] *Avoid when:* Regulatory or privacy rules mandate strictly stateless, zero-retention interactions.

### Comparison: Working vs. Short-Term vs. Long-Term Memory & Storage Substrates

| Memory Tier / Store | Lifespan | Storage Substrate | When to Use | Key Pitfall to Avoid |
|---|---|---|---|---|
| **Working Memory** | Seconds (1 turn) | Active LLM Context Window | Current reasoning scratchpad & active tool output | Stuffing raw 50KB JSON/HTML dumps directly into context |
| **Short-Term (Session-Scoped)** | Minutes–Hours | Redis / DynamoDB / SQLite | Active multi-turn conversation & checkpoint state | Growing unbounded without recursive summarization |
| **Long-Term: Vector Embeddings** | Days–Years | Vector DB (Pinecone / Qdrant / pgvector) | Fuzzy semantic search, unstructured docs, few-shot examples | Using vectors for exact IDs, math, or time-sensitive facts |
| **Long-Term: Temporal Graph** | Days–Years | Temporal KG (`Zep` / `Graphiti` / Neo4j) | Evolving user profiles, entity relationships, fact invalidation | Skipping entity-resolution and expiration rules |
| **Long-Term: Relational / KV** | Days–Years | Postgres / SQL / DynamoDB | Exact account balances, order IDs, permissions, idempotency | Storing unstructured prose without semantic indexing |

### High-Level Architecture

```mermaid
flowchart LR
    subgraph T1 ["1. Working Memory (Seconds)"]
        Win["Active Context Window<br/>(Semantic Context + Curated Prompt)"]
    end
    subgraph T2 ["2. Session-Scoped Short-Term (Minutes/Hours)"]
        Sess[("Session Store (Redis/DB)<br/>Compacted Turn Summaries")]
    end
    subgraph T3 ["3. Long-Term Persistent Memory (Months/Years)"]
        Vec[("Vector Embeddings<br/>(Semantic Similarity & Few-Shot)")]
        KG[("Temporal Knowledge Graph<br/>(Fact Validity & Timelines)")]
        SQL[("Relational Store<br/>(Exact Balances & Permissions)")]
    end

    T1 -- "Turn Compaction" --> T2
    T2 -- "Async Consolidation" --> T3
    T3 -. "ACL-Filtered Semantic Retrieval" .-> T1
```

---

## d) Scorecard & Eval Pass/Fail

| Metric | Target Benchmark | Pass Criteria (Go-Live) | Fail Criteria (Block Release) |
|---|---|---|---|
| **Accuracy** | Cross-session recall & temporal invalidation | **≥ 95%** recall on multi-session facts; **≥ 98%** accuracy when newer facts supersede older ones | Agent cites expired facts or confuses two different users' memories |
| **Cost** | Context token savings vs. raw transcript | **≥ 75% token reduction** on 20+ turn sessions via working-memory pruning & compaction | Linear context growth hitting max window limit or runaway embedding bills |
| **Latency** | Memory read & semantic assembly overhead (p95) | **≤ 150 ms** for parallel memory reads; **0 ms** user-facing write delay (async consolidation) | Synchronous memory extraction blocking responses by **> 1.5s** |
| **Reliability / Business Value** | Tenant isolation & right-to-be-forgotten | **100%** tenant/user namespace isolation; verified **1-click hard purge** across Vector + Graph + SQL | Any cross-tenant memory leakage or orphaned PII after deletion request |

---

## e) Use Cases

### 1. Retail: Omnichannel Concierge with Semantic & Temporal Memory
- **Scenario:** A shopper browses on mobile in May ("looking for linen suits for a July wedding") and returns on desktop in September. **Working Memory** holds today's cart; **Short-Term Session Memory** tracks active sizing filters; **Long-Term Temporal Graph** automatically expires the July wedding event while retaining persistent brand-fit preferences and retrieving **Semantic Context** examples of matching outfits.
- **Business Benefit:** Eliminates creepy stale retargeting ("Still shopping for your July wedding?") while lifting conversion with accurate fit memory.
- **Primary KPI:** **Repeat Customer Conversion Rate** increased by **29%** and **Apparel Fit-Return Rate** reduced by **21%**.

### 2. Banking: Commercial Relationship Manager Memory & Semantic Precedent Retrieval
- **Scenario:** Before a client call, the advisory agent pulls exact credit limits from **Relational SQL**, retrieves recent meeting summaries from **Short-Term Session Memory**, checks evolving leadership/subsidiary changes from the **Temporal Knowledge Graph**, and injects matching **Semantic Context** deal templates via Vector Embeddings.
- **Business Benefit:** Gives every banker institutional-grade recall across years of client history with zero outdated balance or entity data.
- **Primary KPI:** **Relationship Manager Prep Time** cut by **85%** and **Cross-Sell Proposal Win Rate** lifted by **18%**.

### 3. Healthcare: Longitudinal Care-Management Memory Across Episodes
- **Scenario:** A chronic-care patient messages a care-coordination agent weekly. **Working Memory** handles today's symptom check; **Short-Term Memory** summarizes this week's blood-pressure readings; **Long-Term Temporal Graph** tracks active vs. discontinued medications with exact start/stop dates, while **Vector Embeddings** retrieve plain-language educational snippets matched to the patient's literacy level.
- **Business Benefit:** Never recommends advice based on a discontinued drug while personalizing daily coaching to the patient's evolving health timeline.
- **Primary KPI:** **Medication Adherence Rate** improved by **24%** and **Preventable Readmissions** reduced by **19%**.

---

## f) Foundational arXiv Papers & Further Reading

- **[MemGPT: Towards LLMs as Operating Systems (arXiv:2310.08560)](https://arxiv.org/abs/2310.08560)** — Pioneers OS-style tiered memory management paging between active context and persistent archival stores.
- **[Zep: A Temporal Knowledge Graph Architecture for Agent Memory (arXiv:2501.13956)](https://arxiv.org/abs/2501.13956)** — Formalizes bi-temporal knowledge graphs for tracking and invalidating evolving enterprise facts.
- **[Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory (arXiv:2504.19413)](https://arxiv.org/abs/2504.19413)** — Demonstrates dynamic memory extraction and consolidation cutting token overhead by 80%+.
- **[Lost in the Middle: How Language Models Use Long Contexts (arXiv:2307.03172)](https://arxiv.org/abs/2307.03172)** — Proves why active Working Memory curation beats dumping raw history into large windows.
- **[Awesome Agentic Patterns: Context Window Auto-Compaction (nibzard)](https://github.com/nibzard/awesome-agentic-patterns)** — Operational patterns for sliding-window compaction and session-scoped state.
