# 15. Planner-Worker Separation for Long-Running Agents

[← Back to Playbook Overview](../README.md)

## a) What is this pattern?

Think of **Planner-Worker Separation** like a chief surgeon and a team of surgical technicians—or a software architect paired with a build crew. If the chief architect spends all day reading 10,000 lines of noisy build logs and hammering nails, they lose sight of the overall blueprint and burn out. Instead, a high-reasoning **Planner** maintains the master roadmap in a clean ledger and dispatches focused work orders to fast, disposable **Workers** who handle the noisy execution and return only crisp status summaries.

---

## b) Why this pattern?

### The Business Problem
Long-running tasks (codebase migrations, multi-hour financial audits, 50-document compliance reviews) fail when run inside a single agent context. Raw terminal logs, API payloads, and intermediate retries rapidly fill the context window, causing the model to forget original constraints (*Lost in the Middle*) while paying frontier-model token prices on every single minor step.

### Return on Investment (ROI)
- **60–80% Lower Token Spend on Long Jobs:** The expensive frontier reasoning model is invoked only at the start and at major milestones; cheap, fast worker models handle 90% of the heavy lifting.
- **Higher Completion Rates Over Long Horizons:** Keeping the Planner's context free of noisy execution logs prevents goal drift across 20–100+ step workflows.
- **Clean Recovery Across Sessions:** Because the master plan lives in a durable ledger (Markdown/JSON/DB), a new session can pick up seamlessly after a crash or overnight pause.

---

## c) When to use?

### 5 Questions to Ask Before Selecting This Option
1. **Will the task take more than 10 tool calls or run longer than 2 minutes?** *(If yes, a single context window will suffer from noise and token bloat).*
2. **Do individual execution steps generate large, noisy outputs (logs, HTML, large tables)?** *(If yes, isolate that noise inside disposable Worker contexts).*
3. **Can you separate high-level strategic judgment from repetitive tactical execution?** *(If yes, pairing a frontier Planner with fast Workers cuts cost dramatically).*
4. **Must the job survive process restarts or span multiple work sessions?** *(If yes, persist the Planner's task ledger externally).*
5. **Is the entire task solvable in 2–4 quick tool calls?** *(If yes, use [04. Tool Use & ReAct](../04-tool-use-react/)—Planner-Worker adds unnecessary coordination overhead).*

### Decision Checklist
- [x] Long-horizon tasks (code migrations, multi-source investigations, batch reconciliations).
- [x] Significant cost spread between frontier reasoning models and fast execution models.
- [x] Need for explicit progress visibility (milestone ledger) for human stakeholders.
- [ ] *Avoid when:* Sub-second interactive chat latency is the top priority.

### Comparison: Single ReAct Loop vs. Planner-Worker Separation

| Dimension | Single ReAct Agent | Planner-Worker Separation |
|---|---|---|
| **Context Hygiene** | Polluted by every raw tool output | Planner stays clean; Workers absorb raw noise |
| **Model Cost Profile** | Pays frontier model price on every step | Frontier model for planning; small models for execution |
| **Horizon Limit** | Degrades after ~8–12 steps | Scales reliably to 50–100+ steps |
| **Auditability** | Long unstructured transcript | Explicit durable Plan Ledger with milestone states |

### High-Level Architecture

```mermaid
flowchart TB
    Goal(["Long-Horizon Business Goal"]) --> Planner["Strategic Planner<br/>(Frontier Reasoning Model)"]
    Planner <--> Ledger[("Durable Plan & Progress Ledger")]
    Ledger --> Disp["IoC Task Dispatcher"]
    Disp --> W1["Worker 1 (Fast Model):<br/>Extract & Parse"]
    Disp --> W2["Worker 2 (Fast Model):<br/>Transform / Edit"]
    Disp --> W3["Worker 3 (Deterministic):<br/>Run Tests & Verify"]
    W1 -. "Pruned Summary Only" .-> Ledger
    W2 -. "Diff & Status" .-> Ledger
    W3 -. "Pass/Fail Proof" .-> Ledger
    Ledger --> Done{"All Milestones<br/>Verified?"}
    Done -- "Blocked / Drift" --> Planner
    Done -- "Complete" --> Out(["Verified Long-Run Deliverable"])
```

---

## d) Scorecard & Eval Pass/Fail

| Metric | Target Benchmark | Pass Criteria (Go-Live) | Fail Criteria (Block Release) |
|---|---|---|---|
| **Accuracy** | Long-horizon milestone completion | **≥ 90%** end-to-end completion on 20+ step golden benchmarks; **0** skipped prerequisites | Goal drift mid-run or Worker hallucinations accepted without verification |
| **Cost** | Token reduction vs. single frontier agent | **≥ 55% total cost reduction** vs. running all steps on the Planner model | Frequent unnecessary re-planning driving costs above single-agent baseline |
| **Latency** | Throughput & milestone cadence | Independent worker steps execute in parallel; live milestone updates every **≤ 30s** | Serial execution blocking hours-long batch jobs unnecessarily |
| **Reliability / Business Value** | Session handoff & crash resilience | **100%** clean resume from durable ledger after simulated worker crash | Lost progress or repeated work after context reset |

---

## e) Use Cases

### 1. Retail: Multi-Region Seasonal Assortment & Pricing Migration
- **Scenario:** Updating 25,000 seasonal SKUs across 12 regional storefronts takes hours. The **Planner** decomposes the rollout by category and region into a durable ledger; **Workers** validate supplier feeds, generate localized attributes, and run automated pricing-margin tests—reporting only exceptions back to the Planner.
- **Business Benefit:** Automates massive seasonal merchandising cutovers with zero manual spreadsheet tracking.
- **Primary KPI:** **Seasonal Merchandising Cutover Time** reduced from 2 weeks to **6 hours** with **65% lower AI compute spend**.

### 2. Banking: Core Legacy-to-Cloud Codebase Modernization
- **Scenario:** Migrating 400 legacy Java/COBOL payment modules requires sustained accuracy over days. The **Planner** maps module dependencies and defines interface contracts; **Workers** refactor individual modules in isolated sandboxes, run unit/parity test suites, and return only passing diffs or concrete test failures.
- **Business Benefit:** Keeps architectural integrity intact across hundreds of files without blowing out context windows.
- **Primary KPI:** **Legacy Migration Throughput** increased by **4x** with **99.5% automated regression-test parity**.

### 3. Healthcare: Multi-Hospital Annual Quality & Accreditation Audit
- **Scenario:** Preparing Joint Commission accreditation evidence across 15 hospital departments spans thousands of SOPs and training logs. The **Planner** maintains the 120-item compliance checklist; **Workers** inspect individual department folders, extract missing sign-off dates, and update the central audit binder.
- **Business Benefit:** Compresses months of nurse-manager audit preparation into an overnight verified run.
- **Primary KPI:** **Accreditation Prep Staff Hours** reduced by **75%** and **Pre-Audit Gap Detection** increased by **40%**.

---

## f) Foundational arXiv Papers & Further Reading

- **[Awesome Agentic Patterns: Planner-Worker Separation for Long-Running Agents (nibzard)](https://github.com/nibzard/awesome-agentic-patterns)** — Production blueprint for decoupling strategic planning from tactical worker execution.
- **[Magentic-One: A Generalist Multi-Agent System for Solving Complex Tasks (arXiv:2411.04468)](https://arxiv.org/abs/2411.04468)** — Introduces the dual-ledger Orchestrator (Task Ledger + Progress Ledger) managing specialist workers.
- **[ReWOO: Decoupling Reasoning from Observations for Efficient Augmented Language Models (arXiv:2305.18323)](https://arxiv.org/abs/2305.18323)** — Demonstrates 5x token efficiency by separating upfront planning from noisy execution observations.
- **[Effective Harnesses for Long-Running Agents (Anthropic Engineering)](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)** — Practical guide to initializer agents, durable progress artifacts, and multi-session continuity.
