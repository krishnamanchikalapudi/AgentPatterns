# 13. Inversion of Control (IoC) & Agent-Driven Harness

[← Back to Playbook Overview](../README.md)

## a) What is this pattern?

Think of **Inversion of Control (IoC)** like the relationship between a commercial airline pilot and the aircraft's flight-control computer. In traditional software, your code calls an AI model like a simple calculator. In an IoC agent harness, the **runtime platform owns the control loop, safety envelopes, fuel gauges (token budgets), and landing gear (tool execution)**—the AI model simply proposes the next maneuver, and the harness decides whether it is safe, within budget, and authorized to execute.

---

## b) Why this pattern?

### The Business Problem
When teams let an LLM drive its own execution inside an ad-hoc `while` loop with direct access to APIs and host shells, a single misbehaving prompt can trigger infinite retries, exhaust \$500 in API credits overnight, corrupt production data, or lose all progress on a server restart.

### Return on Investment (ROI)
- **Zero Runaway Bills:** The IoC harness enforces hard step ceilings, wall-clock timeouts, and token caps outside the model, eliminating runaway loop incidents by **100%**.
- **Enterprise-Grade Auditability:** Every proposed action, policy check, and tool observation passes through one central runtime bus, producing automatic OpenTelemetry audit traces.
- **Pluggable Model Independence:** Because the harness owns state and control flow, swapping from one LLM provider to another requires changing a single config line—not rewriting business logic.

---

## c) When to use?

### 5 Questions to Ask Before Selecting This Option
1. **Does the agent run more than 2 autonomous steps in a loop?** *(If yes, you need an IoC harness to govern loop termination and state).*
2. **Could a hallucinated retry loop cause significant cost or API rate-limit exhaustion?** *(If yes, hard harness budgets are mandatory).*
3. **Do compliance or security teams require every tool call to be intercepted before execution?** *(If yes, IoC middleware enforces policy-as-code deterministically).*
4. **Must you support swapping LLM providers without rewriting workflow logic?** *(If yes, decouple the cognitive model from the runtime harness).*
5. **Can a simple linear script with 1–2 fixed LLM calls solve the problem?** *(If yes, use [01. Prompt Chaining](../01-prompt-chaining/) instead of a full IoC agent runtime).*

### Decision Checklist
- [x] You are building **agent-driven workflows** where the model chooses actions dynamically at runtime.
- [x] You require deterministic enforcement of **timeouts, retries, OAuth 2.0 token injection, and cost ceilings**.
- [x] You need **crash-resilient state checkpoints** between agent turns.
- [ ] *Avoid when:* The task is a stateless, single-turn text generation or summarization call.

### Comparison: Procedural Script vs. Agent-Driven IoC Harness

| Dimension | Traditional Procedural Call (`app -> llm`) | Agent-Driven IoC Harness (`harness <-> llm`) |
|---|---|---|
| **Who Owns Control Flow?** | Hardcoded application logic | Runtime harness manages loop; LLM proposes next action |
| **Budget & Loop Safety** | Ad-hoc try/catch blocks | Deterministic step caps, cost ceilings, circuit breakers |
| **Credential Handling** | Often leaked into prompts or scripts | Strictly isolated in harness; injected out-of-band |
| **Best For** | Fixed 1–3 step pipelines | Dynamic, multi-step production agents |

### High-Level Architecture

```mermaid
sequenceDiagram
    autonumber
    participant Harness as IoC Runtime Harness
    participant Guard as Policy & Budget Gate
    participant Model as Pluggable LLM Core
    participant Tool as Sandboxed MCP Tool

    Harness->>Guard: Check Remaining Token & Step Budget
    Guard-->>Harness: Approved (Step 3/8, $0.12 spent)
    Harness->>Model: Pass Curated Context Packet
    Model-->>Harness: Propose Action Intent (JSON)
    Harness->>Guard: Validate Schema, Risk Tier & OAuth Scope
    Guard-->>Harness: Authorized
    Harness->>Tool: Execute Action Out-of-Band
    Tool-->>Harness: Return Tool Observation
    Harness->>Harness: Save Durable Checkpoint
```

---

## d) Scorecard & Eval Pass/Fail

| Metric | Target Benchmark | Pass Criteria (Go-Live) | Fail Criteria (Block Release) |
|---|---|---|---|
| **Accuracy** | Policy & termination compliance | **100%** of proposed actions intercepted by harness policy hooks before execution | Any tool execution bypassing harness middleware or unvalidated side effects |
| **Cost** | Hard budget ceiling enforcement | **100%** of sessions halt cleanly at configured token/dollar ceiling | Any runaway loop exceeding max step or cost cap |
| **Latency** | Harness interception overhead (p95) | **≤ 50 ms** per turn for policy, budget, and checkpoint logging | Harness middleware adding **> 300 ms** per step |
| **Reliability / Business Value** | Trace completeness & crash recovery | **100%** OpenTelemetry span coverage; **≥ 99.5%** clean recovery from worker restarts | Silent crashes or unlogged tool calls during failure recovery |

---

## e) Use Cases

### 1. Retail: Autonomous Inventory Rebalancing Agent
- **Scenario:** An IoC harness runs an hourly inventory-rebalancing loop across 400 stores. The LLM proposes inter-store transfers based on local weather and demand spikes; the harness enforces warehouse capacity rules, shipping cost ceilings, and ERP OAuth tokens before committing transfer orders.
- **Business Benefit:** Gives stores dynamic, AI-driven inventory optimization while guaranteeing no single run can breach freight budgets.
- **Primary KPI:** **Out-of-Stock Rate** reduced by **22%** with **0 freight-budget overruns**.

### 2. Banking: Automated Regulatory Incident Response Harness
- **Scenario:** When an anomalous wire pattern triggers an alert, an IoC runtime governs the investigation agent—injecting scoped read-only database tokens, enforcing a 90-second SLA timeout, checkpointing every query result for auditors, and gating account holds behind human sign-off.
- **Business Benefit:** Meets strict Model Risk Management (MRM) governance standards by keeping control flow and credentials outside the AI model.
- **Primary KPI:** **Mean Time to Triage (MTTT)** reduced by **68%** with **100% audit trace completeness**.

### 3. Healthcare: Clinical Trial Eligibility Screening Runtime
- **Scenario:** An IoC harness orchestrates nightly patient-chart screening against 50 active oncology trials. The harness strips HIPAA PHI before calling the model, enforces per-patient token caps, validates eligibility criteria deterministically, and queues matched candidates for research nurses.
- **Business Benefit:** Scales clinical trial recruitment across thousands of charts while guaranteeing HIPAA boundary enforcement on every turn.
- **Primary KPI:** **Eligible Trial Identification Rate** increased by **3.2x** with **0 PHI exposure incidents**.

---

## f) Foundational arXiv Papers & Further Reading

- **[Awesome Agentic Patterns: Inversion of Control (nibzard)](https://github.com/nibzard/awesome-agentic-patterns)** — Production catalog detailing runtime harness control over agent loops and pluggable cognitive steps.
- **[Defeating Prompt Injections by Design (CaMeL, arXiv:2503.18813)](https://arxiv.org/abs/2503.18813)** — Demonstrates separating control flow and capability enforcement from untrusted LLM data flow.
- **[Building Effective Agents (Anthropic Engineering)](https://www.anthropic.com/engineering/building-effective-agents)** — Industry guidance on balancing harness-controlled loops with model autonomy.
