# 24. Chain-of-Thought, Inference-Time Scaling & Continuous Agent Evals

[← Back to Playbook Overview](../README.md)

## a) What is this pattern?

Think of **Chain-of-Thought + Continuous Agent Evals** like an airline flight simulator paired with a black-box flight recorder. **Chain-of-Thought & Inference-Time Scaling** teaches the pilot to "show their work" and think longer on tricky stormy landings instead of rushing an answer. **Continuous Agent Evals** runs every prompt, model, or tool change through 100 simulated stormy landings *before* takeoff—scoring not just whether the plane landed (**Outcome Eval**), but whether the pilot followed every checklist step safely (**Trajectory Eval**).

---

## b) Why this pattern?

### The Business Problem
Shipping an AI agent based on "vibe checks" (testing 3 happy-path prompts manually) is the #1 reason enterprise AI projects fail after launch. A minor tweak to a system prompt or a silent LLM vendor update can quietly break tool calling on 15% of customer queries—and without continuous trajectory evaluation, you only find out when angry customers call support.

### Return on Investment (ROI)
- **Zero Silent Production Regressions:** Running automated Golden Task suites on every pull request catches **95%+ of prompt, tool, and model regressions** before deployment.
- **Compute-Optimal Reasoning:** Pairing **Inference-Time Scaling** (allocating extra thinking tokens only on hard tasks) with empirical eval curves prevents overpaying for slow thinking on trivial tasks.
- **Faster, Safer Release Velocity:** Teams ship weekly prompt and model upgrades with confidence instead of freezing changes out of fear of breaking production.

---

## c) When to use?

### 5 Questions to Ask Before Selecting This Option
1. **Are you deploying an agent to real customers, employees, or regulated workflows?** *(If yes, Continuous Agent Evals are non-negotiable P0/P2 engineering hygiene).*
2. **Does your task involve multi-step reasoning, math, or policy trade-offs where rushing causes errors?** *(If yes, enable Chain-of-Thought / dynamic Inference-Time Scaling budgets).*
3. **Do you only evaluate final text answers, or do tool calls and state changes matter?** *(For agents, you MUST evaluate both **Trajectory** (tools/args/safety) and **Final Outcome**).*
4. **Have you calibrated your LLM-as-a-Judge scores against human domain experts?** *(Mandatory—uncalibrated LLM judges suffer from verbosity and self-preference bias).*
5. **Can deterministic assertions (regex, JSON schema, unit tests, SQL checks) grade part of the task?** *(Always run deterministic graders first; reserve LLM-as-a-Judge strictly for subjective criteria).*

### Decision Checklist
- [x] **Golden Task Dataset** (50–500 real + edge-case scenarios including adversarial red-team prompts).
- [x] **3-Layer Grading Pyramid:** Deterministic Assertions (schemas/tests) → Trajectory Grader (tool accuracy/step efficiency) → Calibrated LLM-as-a-Judge.
- [x] **Dynamic Thinking Budgets:** Scale CoT / reasoning tokens proportionally to query difficulty (`s1` / thinking-budget controls).
- [ ] *Avoid when:* Running uncalibrated LLM-as-a-Judge without human agreement baselines (Cohen's Kappa $\kappa < 0.80$).

### Comparison: LLM Evals (Single-Turn) vs. Agent Evals (Multi-Step Trajectory)

| Dimension | Traditional LLM Eval | Production Agent Eval |
|---|---|---|
| **Scope Evaluated** | Single prompt → text response | Full multi-step trajectory: Plan → Tools → State → Final Outcome |
| **Grading Method** | BLEU/ROUGE, semantic similarity, LLM-as-Judge | Deterministic state assertions + tool-arg validation + trajectory efficiency + calibrated Judge |
| **Test Environment** | Static CSV of Q&A pairs | Sandboxed mock APIs, seeded databases, replayable traces (`τ-bench`, `SWE-bench`) |
| **Security Testing** | Toxicity / tone filters | Indirect prompt injection, privilege escalation, budget-exhaustion red-teaming (`AgentDojo`) |

### High-Level Architecture

```mermaid
flowchart LR
    Change(["Prompt / Skill / Model / Tool Change"]) --> CI["CI/CD Eval Harness"]
    CI --> Sim["Sandboxed Golden Tasks<br/>(Happy Path + Edge Cases + Red Team)"]
    Sim --> Agent["Agent Under Test<br/>(Dynamic CoT / Thinking Budget)"]
    Agent --> Trace["OpenTelemetry Trajectory Trace"]
    Trace --> G1["Layer 1: Deterministic Graders<br/>(Schema, State Diff, Unit Tests)"]
    Trace --> G2["Layer 2: Trajectory Grader<br/>(Tool Accuracy, Step Count, Cost)"]
    Trace --> G3["Layer 3: Calibrated LLM-as-Judge<br/>(Groundedness, Tone, Policy)"]
    G1 --> Gate{"Release Scorecard Gate"}
    G2 --> Gate
    G3 --> Gate
    Gate -- "Pass" --> Canary["Shadow / Canary Production Rollout"]
    Gate -- "Fail" --> Block(["Block Merge & Surface Diff"])
```

---

## d) Scorecard & Eval Pass/Fail

| Metric | Target Benchmark | Pass Criteria (Go-Live) | Fail Criteria (Block Release) |
|---|---|---|---|
| **Accuracy** | Pass@1 outcome & Judge-Human alignment | **≥ 95%** Pass@1 on Golden Tasks; **≥ 0.85** Judge-Human agreement ($\kappa$); **0** safety regressions | Any regression **> 1%** on critical tasks or uncalibrated Judge drifting from human scores |
| **Cost** | Eval suite CI cost & CoT token efficiency | Full PR eval suite runs for **≤ \$5.00**; dynamic thinking budget caps CoT tokens on easy queries | Thinking tokens enabled at max budget on trivial FAQ queries |
| **Latency** | CI feedback speed & CoT thinking latency | PR eval suite completes in **≤ 5 minutes**; live CoT streaming hides time-to-first-token lag | Slow 2-hour eval runs causing developers to bypass CI gates |
| **Reliability / Business Value** | Multi-run consistency (Pass^k) | **≥ 90%** `Pass^3` reliability (passes 3 consecutive runs on the same task despite stochasticity) | Flaky agent passing 1/3 runs due to non-deterministic tool selection |

---

## e) Use Cases

### 1. Retail: Continuous Regression Testing for Omnichannel Shopping Agent
- **Scenario:** Before updating seasonal return-policy prompts or upgrading models, the CI Eval Harness replays 300 golden shopper conversations (including multi-item exchanges, expired promo codes, and jailbreak attempts) against a mocked ERP sandbox—verifying deterministic refund math, tool-call order, and brand tone before canary rollout.
- **Business Benefit:** Eliminates broken checkout/refund regressions during high-stakes retail peaks.
- **Primary KPI:** **Production Prompt Regression Escapes** reduced by **94%** and **Release Cadence** increased from monthly to **daily**.

### 2. Banking: Model Risk Management (MRM) Validation for Credit & Treasury Agents
- **Scenario:** To satisfy SR 11-7 regulatory governance, a banking AI platform runs automated **Trajectory + Outcome Evals** across 500 historical loan and treasury scenarios, measuring `Pass^3` consistency, deterministic ratio math, citation faithfulness, and adversarial prompt-injection block rates—generating an immutable compliance scorecard for every release.
- **Business Benefit:** Turns a 6-week manual model-validation bottleneck into a repeatable, auditor-ready automated pipeline.
- **Primary KPI:** **Model Risk Validation Cycle Time** cut by **70%** with **100% deterministic math verification**.

### 3. Healthcare: Clinical Safety & Dosage Faithfulness Evaluation Suite
- **Scenario:** Before deploying any update to a triage or discharge-summary agent, 400 physician-curated clinical vignettes run through a 3-layer eval pipeline: deterministic dosage/allergy checks, CoT diagnostic reasoning audits, and specialist-calibrated LLM-as-a-Judge scoring for patient readability and red-flag escalation.
- **Business Benefit:** Guarantees zero silent clinical safety regressions when updating models or hospital protocols.
- **Primary KPI:** **Clinical Red-Flag Recall** maintained at **100%** and **Dosage Faithfulness** verified at **≥ 99.8%** across every release.

---

## f) Foundational arXiv Papers & Further Reading

- **[Chain-of-Thought Prompting Elicits Reasoning in Large Language Models (arXiv:2201.11903)](https://arxiv.org/abs/2201.11903)** — The seminal paper proving that explicit step-by-step reasoning unlocks complex problem-solving.
- **[Scaling LLM Test-Time Compute Optimally (arXiv:2408.03314)](https://arxiv.org/abs/2408.03314)** & **[s1: Simple Test-Time Scaling (arXiv:2501.19393)](https://arxiv.org/abs/2501.19393)** — Formalize dynamic inference-time thinking budgets and budget forcing.
- **[DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via RL (arXiv:2501.12948)](https://arxiv.org/abs/2501.12948)** — Demonstrates emergent self-verification and long chain-of-thought reasoning via reinforcement learning.
- **[τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains (arXiv:2406.12045)](https://arxiv.org/abs/2406.12045)** — Introduces `Pass^k` consistency evaluation for stateful multi-turn agents.
- **[SWE-bench (arXiv:2310.06770)](https://arxiv.org/abs/2310.06770)**, **[GAIA (arXiv:2311.12983)](https://arxiv.org/abs/2311.12983)**, **[G-Eval (arXiv:2303.16634)](https://arxiv.org/abs/2303.16634)** & **[MT-Bench / LLM-as-a-Judge (arXiv:2306.05685)](https://arxiv.org/abs/2306.05685)** — Core benchmarks and calibrated judge methodologies for agent evaluation.
