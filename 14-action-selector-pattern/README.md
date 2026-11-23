# 14. Action-Selector Pattern (Schema-Constrained Execution)

[← Back to Playbook Overview](../README.md)

## a) What is this pattern?

Think of the **Action-Selector Pattern** like a bank teller working behind bullet-proof glass with a fixed menu of pre-approved transaction buttons. Instead of handing an AI model a blank keyboard and letting it type arbitrary commands or SQL queries, the model acts strictly as an **intent decoder**: it picks one approved Action ID from a locked allowlist and fills in a strictly validated form (Pydantic / JSON Schema), while deterministic code executes the action safely behind the glass.

---

## b) Why this pattern?

### The Business Problem
In standard tool-calling agents, untrusted external text (like a customer email, vendor invoice, or scraped web page) re-enters the model's prompt alongside powerful write tools. A hidden prompt injection can trick the model into invoking dangerous tools, altering payee addresses, or exfiltrating sensitive records.

### Return on Investment (ROI)
- **Provable Control-Flow Security:** Restricting the model to a closed allowlist of Action IDs—and preventing raw tool outputs from re-entering the selector prompt—neutralizes indirect prompt-injection hijacking.
- **Eliminates Schema & Formatting Crashes:** Deterministic Pydantic/JSON validators coerce types and catch malformed arguments before they ever touch downstream enterprise APIs.
- **Lower Inference Cost:** Because the selector only classifies intent and extracts typed parameters, it runs reliably on fast, inexpensive small models (`Flash` / `Haiku` / `Mini`).

---

## c) When to use?

### 5 Questions to Ask Before Selecting This Option
1. **Does the agent trigger high-risk mutations (payments, refunds, account changes, deletions)?** *(If yes, Action-Selector is strongly preferred over open-ended ReAct).*
2. **Does the agent read untrusted external inputs (emails, PDFs, web pages) before acting?** *(If yes, isolate untrusted text from action selection to block prompt injection).*
3. **Can all valid business actions be enumerated in a finite allowlist (e.g., 5–25 actions)?** *(If yes, Action-Selector gives near-100% reliability).*
4. **Do downstream enterprise APIs reject loosely formatted parameters?** *(If yes, strict Pydantic schema coercion eliminates API 400 errors).*
5. **Does the task require open-ended coding or novel multi-hop tool discovery?** *(If yes, use sandboxed [04. Tool Use & ReAct](../04-tool-use-react/) or `CodeAct` instead).*

### Decision Checklist
- [x] High-security workflows where **control-flow hijacking must be impossible by design**.
- [x] Finite, well-defined catalog of enterprise operations (CRM, ERP, Core Banking, EHR).
- [x] Strict compliance environments requiring deterministic audit logs of every selected Action ID.
- [ ] *Avoid when:* The user needs free-form exploratory data science or arbitrary code generation.

### Comparison: Open Tool-Calling (ReAct) vs. Action-Selector Pattern

| Dimension | Open Tool-Calling (ReAct) | Action-Selector Pattern |
|---|---|---|
| **LLM Role** | Autonomous controller & tool caller | Constrained intent decoder & parameter extractor |
| **Prompt-Injection Risk** | High (tool outputs re-enter control loop) | Very Low (allowlist + isolated execution boundary) |
| **Model Tier Needed** | Medium to Frontier | Fast, low-cost small models |
| **Flexibility** | High (open-ended exploration) | Bounded (pre-approved action menu) |

### High-Level Architecture

```mermaid
flowchart LR
    In(["User Request"]) --> Sel["Action-Selector LLM<br/>(Enum + Typed Schema)"]
    Sel --> Allow{"Action ID in<br/>Approved Allowlist?"}
    Allow -- "No" --> Block(["Deterministic Rejection"])
    Allow -- "Yes" --> Schema["Pydantic / JSON Schema<br/>Validator & Coercer"]
    Schema -- "Invalid" --> Repair["Bounded Repair Retry (Max 2)"]
    Schema -- "Valid" --> Exec["Deterministic Dispatcher<br/>(Injects OAuth 2.0 Token)"]
    Exec --> API[("Enterprise System of Record")]
```

---

## d) Scorecard & Eval Pass/Fail

| Metric | Target Benchmark | Pass Criteria (Go-Live) | Fail Criteria (Block Release) |
|---|---|---|---|
| **Accuracy** | Action ID selection & parameter extraction | **≥ 99%** valid Action ID selection; **100%** schema compliance before dispatch | Any unapproved action ID executed or **< 96%** parameter extraction accuracy |
| **Cost** | Selector inference cost per request | **≤ \$0.002** per action selection using compact structured-output models | Using frontier reasoning models for simple menu selection |
| **Latency** | Selection + schema validation overhead (p95) | **≤ 600 ms** end-to-end before API dispatch | **> 1.5 seconds** just to classify and validate parameters |
| **Reliability / Business Value** | Prompt-injection immunity & API error rate | **100%** block rate on control-flow hijacking tests (`AgentDojo`); **< 0.5%** downstream 400 errors | Any indirect prompt injection causing an unintended action selection |

---

## e) Use Cases

### 1. Retail: Fraud-Proof Refund & Loyalty Points Dispatcher
- **Scenario:** Customer support messages (including potentially adversarial refund requests) pass through an Action-Selector restricted to 6 approved IDs (`CHECK_ORDER`, `ISSUE_PARTIAL_CREDIT`, `START_EXCHANGE`, `CANCEL_UNSHIPPED`, `RESEND_RECEIPT`, `ESCALATE_HUMAN`). Deterministic code enforces dollar caps and executes the ERP call.
- **Business Benefit:** Eliminates viral chatbot jailbreaks while automating routine post-purchase service.
- **Primary KPI:** **Unauthorized Credit/Discount Leakage** reduced to **\$0** with **84% automated resolution rate**.

### 2. Banking: Invoice Payment & Beneficiary Change Gateway
- **Scenario:** Corporate accounts-payable emails are parsed by an Action-Selector that can only emit `STAGE_INVOICE_PAYMENT` or `FLAG_VENDOR_DISCREPANCY`—it physically has no action ID to modify vendor bank account (IBAN) records, defeating business-email-compromise prompt injections.
- **Business Benefit:** Automates invoice intake while making unauthorized payee redirection architecturally impossible.
- **Primary KPI:** **Invoice Processing Cost** cut by **70%** with **100% block rate on IBAN-hijacking attacks**.

### 3. Healthcare: Patient Portal Administrative Action Router
- **Scenario:** Patient messages are mapped strictly to approved EHR administrative actions (`REQUEST_REFILL`, `SCHEDULE_FOLLOWUP`, `UPDATE_INSURANCE`, `URGENT_NURSE_CALLBACK`). No action ID exists to alter dosages or discharge summaries, ensuring clinical safety by construction.
- **Business Benefit:** Automates high-volume clinic inbox tasks with zero risk of unintended clinical record mutations.
- **Primary KPI:** **Administrative Inbox Resolution Time** reduced by **60%** with **0 unauthorized EHR writes**.

---

## f) Foundational arXiv Papers & Further Reading

- **[Awesome Agentic Patterns: Action-Selector Pattern (nibzard)](https://github.com/nibzard/awesome-agentic-patterns)** — Defines the Action-Selector pattern for isolating LLM intent decoding from tool execution.
- **[Design Patterns for Securing LLM Agents against Prompt Injections (arXiv:2506.08837)](https://arxiv.org/abs/2506.08837)** — Formalizes the Action-Selector and Plan-Then-Execute security patterns with provable control-flow resistance.
- **[Defeating Prompt Injections by Design (CaMeL, arXiv:2503.18813)](https://arxiv.org/abs/2503.18813)** — Establishes capability-based isolation between untrusted data and privileged actions.
