# 16. Ephemeral Sub-Agent Spawning with Scoped Workspaces

[← Back to Playbook Overview](../README.md)

## a) What is this pattern?

Think of **Ephemeral Sub-Agent Spawning** like a lead detective sending three field researchers into separate library rooms with strict instructions: *"Find the answer to this one question, leave all your scratch paper in that room, and bring me back a single one-page brief."* When a primary agent encounters a noisy, parallelizable, or risky sub-task, it spawns a temporary child agent inside an isolated workspace, collects only the clean verified result, and immediately destroys the temporary workspace.

---

## b) Why this pattern?

### The Business Problem
If a primary agent explores 40 files, browses 15 web pages, or runs experimental scripts directly in its own main conversation and workspace, two disasters happen: its context window gets flooded with dead-end search noise, and experimental edits can accidentally corrupt the user's primary files or production state.

### Return on Investment (ROI)
- **Pristine Primary Context:** Offloading noisy search and analysis keeps the main agent sharp, fast, and focused on the user's core goal—improving final answer accuracy by **20–35%**.
- **Safe Parallel Exploration:** Spawning 3–5 sub-agents concurrently cuts deep research and codebase investigation latency by **60–75%**.
- **Zero Blast-Radius Contamination:** Each sub-agent runs with strictly down-scoped permissions and an ephemeral branch/sandbox that is wiped upon completion.

---

## c) When to use?

### 5 Questions to Ask Before Selecting This Option
1. **Will this sub-task generate thousands of tokens of throwaway search logs or intermediate output?** *(If yes, spawn a sub-agent to isolate the noise).*
2. **Can 2 or more sub-investigations run independently in parallel?** *(If yes, spawn parallel sub-agents and aggregate their briefs).*
3. **Does this sub-task need stricter security permissions than the parent (e.g., read-only)?** *(If yes, spawn a least-privilege read-only sub-agent).*
4. **Are the parent and child inside the same codebase/platform?** *(If yes, use framework Sub-Agent Spawning; if across companies/teams, use [23. A2A Protocol](../23-mcp-a2a-oauth-interop/)).*
5. **Does the sub-task require constant back-and-forth with the end user?** *(If yes, keep it in the main agent or use a Scoped Handoff rather than a hidden background sub-agent).*

### Decision Checklist
- [x] Deep codebase exploration, log forensics, or multi-document fact-finding.
- [x] Risky code testing or web scraping that must run inside a disposable sandbox/branch.
- [x] Strict recursion depth limit (`max_depth <= 2`) and child token budgets are enforced.
- [ ] *Avoid when:* The sub-task is a simple single API call (just call the tool directly).

### Comparison: Sub-Agent Spawning vs. Persistent Multi-Agent vs. A2A

| Dimension | Ephemeral Sub-Agent Spawning | Persistent Supervisor Multi-Agent | A2A Remote Agent |
|---|---|---|---|
| **Lifecycle** | Created on demand, destroyed after task | Long-lived domain services | Independent external service |
| **Workspace** | Ephemeral sandbox / git branch | Shared or service-owned state | External vendor infrastructure |
| **Network Boundary** | Same runtime / orchestrator | Internal microservices | Cross-org HTTP + OAuth 2.0 |
| **Best For** | Noisy research, parallel file/log scans | Permanent departmental domains | Partner/vendor agent collaboration |

### High-Level Architecture

```mermaid
sequenceDiagram
    autonumber
    participant Main as Primary Agent
    participant Mgr as Sub-Agent Manager
    participant Child as Ephemeral Sub-Agent (Read-Only Sandbox)
    participant Val as Output Schema Scrubber

    Main->>Mgr: Spawn Sub-Agent (Task + Max 5 Steps + Read-Only Scope)
    Mgr->>Child: Provision Isolated Workspace & Fresh Context
    Child->>Child: Inspect 30 Files / Run Diagnostics
    Child-->>Mgr: Return Structured Brief
    Mgr->>Val: Validate Schema & Strip Noise
    Mgr->>Child: Destroy Sandbox & Ephemeral State
    Val-->>Main: Deliver Clean 1-Paragraph Finding
```

---

## d) Scorecard & Eval Pass/Fail

| Metric | Target Benchmark | Pass Criteria (Go-Live) | Fail Criteria (Block Release) |
|---|---|---|---|
| **Accuracy** | Signal-to-noise compression ratio | Sub-agent returns **≥ 95%** of critical facts in **≤ 10%** of the raw token volume | Sub-agent drops key evidence or dumps raw unpruned logs into parent context |
| **Cost** | Bounded spawn fan-out & depth | Hard caps enforced (`max_children <= 5`, `max_depth <= 2`, per-child token cap) | Recursive spawning bombs (sub-agents spawning unbounded sub-agents) |
| **Latency** | Parallel child execution speedup (p95) | Parallel spawns complete within **≤ 1.3x** slowest child + **≤ 500 ms** sandbox spin-up | Slow container cold-starts (> 5s) erasing parallel gains |
| **Reliability / Business Value** | Workspace hygiene & teardown | **100%** ephemeral sandboxes cleaned up on success, error, or timeout | Leaked orphaned containers, temp branches, or corrupted parent files |

---

## e) Use Cases

### 1. Retail: Competitive Price & Promotion Intelligence Sweep
- **Scenario:** A category manager asks why running-shoe sales dipped in the Midwest. The primary merchandising agent spawns 4 ephemeral sub-agents in parallel—one checks competitor promos in isolated browser sandboxes, one scans regional return comments, one inspects warehouse stockouts, and one audits paid-search ad spend—returning a single crisp root-cause brief.
- **Business Benefit:** Synthesizes cross-channel commercial intelligence in seconds without polluting the manager's chat context.
- **Primary KPI:** **Commercial Root-Cause Analysis Time** reduced from 3 days to **45 seconds**.

### 2. Banking: Third-Party Dependency & CVE Security Audit
- **Scenario:** Before a quarterly core-banking release, a DevSecOps agent spawns ephemeral read-only sub-agents across 12 microservice repositories in isolated git branches to inspect lockfiles, trace transitive vulnerabilities, and verify patch compatibility—destroying all temp branches immediately afterward.
- **Business Benefit:** Parallelizes security verification across dozens of repos with zero risk of modifying production branches.
- **Primary KPI:** **Pre-Release Vulnerability Triage Time** cut by **82%** with **100% repo isolation**.

### 3. Healthcare: Multi-Record Patient History Synthesis Before Consult
- **Scenario:** A specialist preparing for a complex referral has 400 pages of outside PDFs (labs, imaging, notes from 3 hospitals). The primary clinical assistant spawns 3 ephemeral sub-agents—one per specialty domain (Labs, Imaging, Meds)—each extracting a structured, date-stamped timeline before being wiped from memory.
- **Business Benefit:** Prevents context overflow on massive external medical records while preserving zero-retention privacy hygiene.
- **Primary KPI:** **Specialist Pre-Consult Chart Review Time** cut from 35 minutes to **3 minutes**.

---

## f) Foundational arXiv Papers & Further Reading

- **[Awesome Agentic Patterns: Sub-Agent Spawning (nibzard)](https://github.com/nibzard/awesome-agentic-patterns)** — Details spawning isolated child agents for shardable work and context-window hygiene.
- **[Curated Code Context Window (nibzard)](https://github.com/nibzard/awesome-agentic-patterns)** — Uses search sub-agents to inject only tight, relevant snippets into the primary agent's context.
- **[Why Do Multi-Agent LLM Systems Fail? (MAST, arXiv:2503.13657)](https://arxiv.org/abs/2503.13657)** — Explains how bounding child scope and output contracts avoids multi-agent coordination failures.
