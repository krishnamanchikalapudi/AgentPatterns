# 19. Budget-Aware Model Routing & Hard Cost Caps

[← Back to Playbook Overview](../README.md)

## a) What is this pattern?

Think of **Budget-Aware Model Routing** like a smart corporate travel policy paired with a prepaid debit card. If an employee is taking a 20-minute trip across town, they take a standard rideshare (**Low-Cost Fast Model**); if they are closing a \$10M client deal overseas, they book a direct business-class flight (**Frontier Reasoning Model**)—and regardless of the trip, the card has a hard spending limit (**Hard Cost Cap**) so no single errand can accidentally burn the department's monthly budget.

---

## b) Why this pattern?

### The Business Problem
In production multi-agent systems, a single ambiguous user request can silently trigger 15 retries on a frontier reasoning model, costing \$8.00 to answer a \$0.50 customer support ticket. Without real-time spend tracking and budget-aware model downgrading, enterprise AI unit economics quickly turn negative at scale.

### Return on Investment (ROI)
- **50–75% Lower Platform Inference Spend:** Dynamically dispatching routine turns to compact models (`Flash` / `Haiku` / `Mini`) while reserving frontier models for high-complexity reasoning protects gross margins.
- **Guaranteed Unit Economics:** Hard per-request, per-user, and per-tenant dollar ceilings make monthly AI cloud spend **100% forecastable** for FinOps and CFO teams.
- **Graceful Budget Degradation:** Instead of crashing abruptly when 80% of a task budget is consumed, the router gracefully steps down to a cheaper model or summarizes progress for human handoff.

---

## c) When to use?

### 5 Questions to Ask Before Selecting This Option
1. **Do you serve high-volume traffic where per-task margin directly impacts profitability?** *(If yes, Budget-Aware Routing is mandatory for sustainable FinOps).*
2. **Does your workload mix simple queries (extraction, FAQ) with hard reasoning tasks?** *(If yes, routing by complexity + remaining budget yields massive savings).*
3. **Could an adversarial user or retry loop spike your monthly LLM API bill?** *(If yes, enforce hard per-session and per-tenant cost caps).*
4. **Can you define a "cost per successful outcome" ceiling for each business workflow?** *(If yes, encode that ceiling directly into the routing governor).*
5. **Are you running low-volume (< 100 calls/day) internal R&D prototypes?** *(If yes, start with a single strong model first to establish a quality baseline before optimizing cost).*

### Decision Checklist
- [x] High-volume SaaS, customer-facing, or multi-tenant enterprise agent platforms.
- [x] Real-time token-to-dollar metering tracked per trace ID, tenant, and business unit.
- [x] Semantic caching and prefix caching enabled ahead of model routing.
- [ ] *Avoid when:* Prematurely optimizing cost before establishing an evaluation accuracy baseline.

### Comparison: Static Single-Model vs. Static Router vs. Budget-Aware Routing

| Dimension | Static Frontier Model | Static Intent Router | Budget-Aware Dynamic Router |
|---|---|---|---|
| **Cost Predictability** | Unbounded (high spike risk) | Moderate | Guaranteed hard dollar ceilings |
| **Mid-Session Adaptation** | None | Routes once at turn 1 | Adapts model tier dynamically as budget depletes |
| **FinOps Attribution** | Coarse monthly invoice | Per-intent averages | Exact cost per successful outcome & tenant |
| **Best For** | Low-volume prototypes | Predictable single-turn apps | Multi-step, high-volume production agents |

### High-Level Architecture

```mermaid
flowchart TD
    Req(["Incoming Task / Turn"]) --> Cache{"Semantic Cache Hit?<br/>(< 10ms, $0.00)"}
    Cache -- "Yes" --> FastOut(["Return Cached Result"])
    Cache -- "No" --> Ledger{"Real-Time Budget &<br/>Complexity Governor"}
    Ledger -- "Hard Logic & Budget > 30%" --> Frontier["Frontier Reasoning Model"]
    Ledger -- "Routine or Budget 10%–30%" --> Compact["Compact Fast Model + Prompt Cache"]
    Ledger -- "Budget < 10% (Cap Reached)" --> SafeStop["Graceful Summary + Human Escalation"]
    Frontier --> Meter["Update Cost Ledger ($/Outcome)"]
    Compact --> Meter
    Meter --> Out(["Verified Output"])
```

---

## d) Scorecard & Eval Pass/Fail

| Metric | Target Benchmark | Pass Criteria (Go-Live) | Fail Criteria (Block Release) |
|---|---|---|---|
| **Accuracy** | Quality retention after cost routing | **≥ 98%** of all-frontier evaluation accuracy retained across golden task suite | Cost routing drops task completion rate by **> 3%** (false economy) |
| **Cost** | Cost per successful outcome & cap enforcement | **≥ 50% cost reduction** vs. all-frontier baseline; **0** sessions exceeding hard cost cap | Cheaper model causes extra retries that raise total cost per successful outcome |
| **Latency** | Router + cache lookup overhead (p95) | **≤ 100 ms** budget/cache lookup; **≥ 30%** semantic cache deflection on repeat traffic | Heavy LLM router adding **> 600 ms** before first useful token |
| **Reliability / Business Value** | FinOps attribution & graceful cap behavior | **100%** spend attributed by product/tenant/workflow; clean fallback on budget exhaustion | Hard crashes or blank error screens when a session hits its cost limit |

---

## e) Use Cases

### 1. Retail: Peak-Season (Black Friday) Support & Shopping Concierge
- **Scenario:** During holiday traffic spikes (10x normal volume), a Budget-Aware Router intercepts 60% of repeat order-status and return-policy questions via semantic cache (\$0 cost), routes standard sizing questions to a compact model (\$0.001), and reserves the frontier model strictly for complex multi-item gift styling—capped at \$0.08 per shopper session.
- **Business Benefit:** Protects e-commerce margins during peak traffic without degrading VIP shopper experience.
- **Primary KPI:** **Cost per Resolved Contact** cut by **68%** with **\$0 holiday budget overruns**.

### 2. Banking: Multi-Tenant Corporate Treasury & Research Platform
- **Scenario:** A bank offers an AI research assistant to 2,000 commercial clients with tiered subscription plans. The Budget-Aware Governor enforces per-tenant monthly token quotas, dynamically blends prefix-cached compact models for standard balance lookups with frontier models for M&A peer comparisons, and triggers automatic alerts at 80% quota utilization.
- **Business Benefit:** Aligns AI compute spend directly with client revenue tiers and prevents noisy-neighbor cost spikes.
- **Primary KPI:** **Platform Gross Margin on AI Features** maintained at **≥ 75%** across all client tiers.

### 3. Healthcare: High-Volume Claims & Prior-Auth Document Triage
- **Scenario:** A health network processes 50,000 clinical attachments daily. Routine fax classification and demographic extraction run on ultra-cheap compact models (\$0.0005/page); only ambiguous medical-necessity edge cases escalate to a frontier reasoning model—strictly bounded at \$0.12 per claim.
- **Business Benefit:** Makes enterprise-wide document automation economically viable at hospital-system scale.
- **Primary KPI:** **Cost per Processed Claim** reduced from \$4.20 (manual) to **\$0.04**, delivering **> 10x ROI**.

---

## f) Foundational arXiv Papers & Further Reading

- **[Awesome Agentic Patterns: Budget-Aware Model Routing with Hard Cost Caps (nibzard)](https://github.com/nibzard/awesome-agentic-patterns)** — Production blueprint for real-time spend ceilings and dynamic tier downgrading.
- **[FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance (arXiv:2305.05176)](https://arxiv.org/abs/2305.05176)** — Demonstrates up to 90% cost reduction via cascade routing and prompt adaptation.
- **[RouteLLM: Learning to Route LLMs with Preference Data (arXiv:2406.18665)](https://arxiv.org/abs/2406.18665)** — Trains cost-aware routers that optimize the accuracy-vs-cost Pareto frontier.
- **[Hybrid LLM: Cost-Efficient and Quality-Aware Query Routing (arXiv:2404.14618)](https://arxiv.org/abs/2404.14618)** — Formalizes quality-aware dynamic routing between small and large language models.
