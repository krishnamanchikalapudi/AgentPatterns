# 18. Judge-Gated Finding Exchange Between Sub-Agents

[← Back to Playbook Overview](../README.md)

## a) What is this pattern?

Think of **Judge-Gated Finding Exchange** like a peer-reviewed scientific journal or a newsroom fact-checking desk. If three investigative reporters share unverified rumors directly with each other, one small mistake quickly snowballs into a front-page retraction. Instead, before any specialist agent can share a discovery with peer agents or the master plan, an **independent Judge** checks the evidence, verifies every citation, and blocks unsupported claims at the gate.

---

## b) Why this pattern?

### The Business Problem
In multi-agent swarms and parallel research teams, **hallucination amplification** is a silent killer: Agent A invents a plausible-sounding figure or misreads a clause, passes it to Agent B, and Agent B builds an entire financial model or legal recommendation on top of Agent A's error—making the final output look authoritative while being completely wrong.

### Return on Investment (ROI)
- **Stops Cascading Hallucinations:** Intercepting ungrounded assertions between agents cuts downstream multi-agent error rates by **65–85%**.
- **Eliminates Peer Groupthink:** Because the Judge runs in a fresh, independent context with deterministic checks (citations, math, schema assertions), it never rubber-stamps a peer's mistake.
- **Higher Executive Trust:** Every fact that enters the shared state ledger carries a verified provenance badge, slashing manual QA review time.

---

## c) When to use?

### 5 Questions to Ask Before Selecting This Option
1. **Do outputs from one agent feed directly as inputs/assumptions into other agents?** *(If yes, unverified handoffs create compounding error risk).*
2. **Are the findings high-stakes (financial, legal, clinical, security, M&A)?** *(If yes, a Judge Gate is mandatory between parallel branches).*
3. **Can claims be verified against ground-truth sources, tools, or deterministic rules?** *(If yes, combine tool-backed verification with an LLM Judge).*
4. **Have you observed agents agreeing too easily or repeating each other's errors?** *(If yes, Judge-Gated exchange eliminates sycophancy).*
5. **Is the workflow a simple single-agent task with no inter-agent handoffs?** *(If yes, use [06. Reflection & Evaluator-Optimizer](../06-reflection-evaluator-optimizer/) instead).*

### Decision Checklist
- [x] Multi-agent workflows where parallel sub-agents publish findings to a shared ledger or blackboard.
- [x] High-compliance domains where every shared assertion must carry a verifiable source link.
- [x] Bounded rejection retries (e.g., max 2 rejections before flagging the item as "Unverified").
- [ ] *Avoid when:* Sub-agents only return independent final sections that never cross-pollinate.

### Comparison: Direct Agent-to-Agent Chat vs. Judge-Gated Finding Exchange

| Dimension | Unfiltered Peer-to-Peer / Blackboard | Judge-Gated Finding Exchange |
|---|---|---|
| **Error Propagation** | High (errors compound exponentially) | Contained at the originating agent |
| **Auditability** | Poor (messy chat transcripts) | High (every shared fact has a Judge pass record) |
| **Latency Overhead** | Lowest | Slight (+400–800 ms per gate check) |
| **Best For** | Informal brainstorming | Regulated enterprise multi-agent workflows |

### High-Level Architecture

```mermaid
flowchart TB
    A1["Sub-Agent A (Financials)"] -- "Proposed Finding + Citations" --> Gate{"Independent Judge Gate<br/>(Fresh Context + Tool Verify)"}
    A2["Sub-Agent B (Legal Risk)"] -- "Proposed Finding + Citations" --> Gate
    Gate -- "Reject: Unsupported / Contradicted" --> Feedback["Return Specific Critique (Max 2 Retries)"]
    Feedback --> A1
    Feedback --> A2
    Gate -- "Approve: Evidence Verified" --> Bus[("Curated Shared Knowledge Bus")]
    Bus --> Synth["Downstream Agents & Executive Synthesizer"]
```

---

## d) Scorecard & Eval Pass/Fail

| Metric | Target Benchmark | Pass Criteria (Go-Live) | Fail Criteria (Block Release) |
|---|---|---|---|
| **Accuracy** | False-accept rate on hallucinated findings | **< 1%** unverified or contradicted findings passing the Judge Gate; **≥ 98%** citation faithfulness | Judge approves ungrounded claims or suffers > 10% false-rejections on valid facts |
| **Cost** | Judge compute overhead | Judge overhead **≤ 15%** of total workflow cost (using targeted verification models) | Judge re-reading full raw corpora on every minor finding |
| **Latency** | Gate verification latency (p95) | **≤ 800 ms** per finding validation (run asynchronously per branch) | Serialized Judge bottleneck stalling parallel sub-agents |
| **Reliability / Business Value** | Bounded rejection loops | Hard cap at **2 rejections** per finding, after which item is tagged `UNVERIFIED_ESCALATE` | Endless ping-pong rejection loops between sub-agent and Judge |

---

## e) Use Cases

### 1. Retail: Automated Product Safety & Recall Cross-Examination
- **Scenario:** When customer complaints spike on an electronics SKU, Sub-Agent A analyzes warranty claims, Sub-Agent B inspects supplier component lot numbers, and Sub-Agent C reviews social media photos. Every proposed root-cause link must pass a **Judge Gate** that cross-checks actual lot timestamps and SKU serial ranges before entering the recall-committee brief.
- **Business Benefit:** Prevents both costly false-alarm recalls and missed genuine safety defects.
- **Primary KPI:** **False-Positive Recall Escalations** reduced by **70%** and **Safety Triage Accuracy** increased to **98.5%**.

### 2. Banking: Institutional Investment Committee (Bull vs. Bear) Diligence
- **Scenario:** Before an investment vote, a Bull Agent and a Bear Agent research a target company in parallel. Every financial ratio, revenue growth claim, or litigation risk they post to the shared memo passes through an independent **Judge Gate** that verifies the exact figure against SEC EDGAR filings via deterministic tools.
- **Business Benefit:** Eliminates fabricated financial metrics from investment memos while preserving adversarial debate.
- **Primary KPI:** **Analyst Fact-Checking Time** cut by **80%** with **0 unverified financial figures** reaching committee.

### 3. Healthcare: Multidisciplinary Sepsis & Diagnostic Differential Board
- **Scenario:** Parallel diagnostic sub-agents analyze lab trends, radiology impressions, and nursing vitals for a deteriorating ICU patient. A **Judge Gate** verifies every proposed clinical finding against raw EHR timestamps and reference ranges before presenting the unified differential summary to the attending physician.
- **Business Benefit:** Prevents alarm fatigue and ensures clinicians only see evidence-grounded, timestamp-verified clinical signals.
- **Primary KPI:** **Clinical Alert False-Positive Rate** reduced by **45%** and **Physician Trust Score** increased to **94%**.

---

## f) Foundational arXiv Papers & Further Reading

- **[Awesome Agentic Patterns: Judge-Gated Finding Exchange Between Parallel Sub-Agents (nibzard)](https://github.com/nibzard/awesome-agentic-patterns)** — Production pattern for firewalling inter-agent communication with an independent validation gate.
- **[CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing (arXiv:2305.11738)](https://arxiv.org/abs/2305.11738)** — Proves that independent, tool-backed verification dramatically outperforms self-checking.
- **[Why Do Multi-Agent LLM Systems Fail? (MAST, arXiv:2503.13657)](https://arxiv.org/abs/2503.13657)** — Identifies inter-agent misalignment and missing verification gates as top causes of multi-agent collapse.
- **[Judging LLM-as-a-Judge with MT-Bench (arXiv:2306.05685)](https://arxiv.org/abs/2306.05685)** — Establishes calibration best practices and bias mitigation for LLM judges.
