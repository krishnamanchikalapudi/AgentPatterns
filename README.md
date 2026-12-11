# Enterprise Agentic AI Design Patterns Playbook

AI agents shift AI from passive text generators into active business problem-solvers that reason, plan, and execute multi-step workflows safely and reliably.

> **Golden Rule: Deterministic first, agentic where needed. Every pattern justified by the Scorecard.**

---

## From Idea to Production: What It Really Takes to Ship Enterprise AI

For the last few years, I have had the privilege of serving as a Consulting Director within Enterprise AI Architecture, leading talented teams of AI engineers to turn ambitious ideas into production-ready solutions.

When people hear AI, they often think about models, demos, and launch days. But the real work begins long before the launch—and continues long after it.

My journey often starts with a whiteboard conversation with product and engineering teams. An idea takes shape. A business problem becomes clearer. Then comes the hard part: designing, building, and delivering an enterprise AI solution that customers can trust and teams can operate at scale.

That means getting the architecture, data, prompts, security, and governance right. Just as importantly, it means getting the people, processes, and business objectives right.

My responsibility is to simplify that complexity into an architecture that delivers business value without introducing unnecessary risk.

Here are three lessons that have shaped my perspective:

1. **Enterprise AI is a journey, not a demo**. Success requires close collaboration with customers—from discovery and architecture through pilots, production scaling, adoption, and long-term value realization. Every stage matters.
2. **Technology alone does not guarantee success**. I have seen what works, what fails, and why. Many AI initiatives struggle not because the technology is inadequate, but because the journey from idea to production was never designed end to end. Gaps in ownership, governance, integration, reliability, and adoption can undermine even the most promising solutions.
3. **Simplicity is an architectural advantage**. Building enterprise AI requires judgment: knowing when to introduce additional complexity and when a simpler solution will deliver better results. The goal is not to use more AI or more sophisticated patterns. The goal is to solve the right problem, reliably and responsibly, at the right cost.

These lessons inspired me to document the frameworks, decisions, and playbooks I have developed through enterprise AI engagements.

📘 My upcoming book, publishing on Amazon in Q3 2027, brings these lessons together to help architects and technology leaders navigate the customer journey, lead engineering teams, design for enterprise scale, and turn promising AI concepts into production systems that deliver measurable business value.

Because the real measure of AI success isn't whether a demo works. It's whether the solution earns customer trust, achieves adoption, and delivers sustained business outcomes.

> **The Architect's Litmus Test:** *What measurable improvement in task completion, cycle time, reliability, or cost justifies introducing a more complex AI pattern instead of keeping the solution simpler?*

I'm curious: What has been the biggest challenge in your journey from AI proof of concept to production—architecture, data, governance, integration, or adoption?

---

## The 24 Enterprise Agentic AI Design Patterns

### Core Foundational Patterns (01–12)

| # | Pattern Folder | Core Analogy | Primary Business Value | Complexity Tier |
|---|---|---|---|---|
| **01** | [01. Prompt Chaining](./01-prompt-chaining/) | Factory assembly line with quality stations | High predictability & compliance on repeatable multi-step tasks | Tier 1: Workflow |
| **02** | [02. Routing](./02-routing/) | Smart hospital triage nurse / receptionist | Cuts AI spend 50–75% by matching request difficulty to the right specialist or model | Tier 1: Workflow |
| **03** | [03. Parallelization (Fan-Out / Fan-In)](./03-parallelization/) | Formula 1 pit crew / panel of independent inspectors | Slashes wait times and catches blind spots via simultaneous analysis | Tier 1: Workflow |
| **04** | [04. Tool Use & ReAct](./04-tool-use-react/) | Detective with live database access & calculator | Eliminates data hallucinations and executes real transactions via APIs/MCP | Tier 2: Single Agent |
| **05** | [05. Planning (Plan-and-Execute)](./05-planning/) | Architect drafting a blueprint before laying bricks | Solves complex 5+ step goals with upfront previews and dynamic recovery | Tier 2: Single Agent |
| **06** | [06. Reflection & Evaluator-Optimizer](./06-reflection-evaluator-optimizer/) | Writer paired with a strict chief editor | Catches 70–90% of first-draft errors against a rubric before human review | Tier 2: Single Agent |
| **07** | [07. Multi-Agent Orchestrator & Handoffs](./07-multi-agent-orchestrator/) | General contractor managing licensed trade specialists | Scales across deep domains & security boundaries without prompt bloat | Tier 3: Multi-Agent |
| **08** | [08. Agentic RAG & Deep Research](./08-agentic-rag-deep-research/) | Investigative journalist cross-checking sources | Delivers 100% cited, permission-filtered answers from internal & web data | Tier 2/3: Knowledge |
| **09** | [09. Memory & Context Engineering](./09-memory-context-engineering/) | Concierge doctor's chart + clean working desk | Remembers user preferences across sessions while cutting token bloat 75%+ | Tier 2/3: State |
| **10** | [10. Human-in-the-Loop & Governance](./10-human-in-the-loop-governance/) | Corporate expense approval limits by dollar tier | Automates 85%+ of routine work while gating high-risk actions behind 1-click sign-off | P0: Governance |
| **11** | [11. Guardrails & Policy-as-Code](./11-guardrails-policy-as-code/) | Airport security scanners + building circuit breakers | Blocks prompt injections, PII leaks, and unauthorized spend in testable code | P0: Safety |
| **12** | [12. Durable Execution & Computer Use](./12-durable-execution-computer-use/) | GPS-tracked freight train with universal track adapters | Survives crashes over multi-hour jobs and automates legacy "no-API" portals | Tier 4: Autonomous |

### Advanced Production Micro-Architectures (13–24)

| # | Pattern Folder | Core Analogy | Primary Business Value | Complexity Tier |
|---|---|---|---|---|
| **13** | [13. Inversion of Control (IoC) & Agent-Driven Harness](./13-inversion-of-control-agent-driven/) | Pilot inside a flight-control computer envelope | Harness owns loops, budgets, credentials, and checkpoints—zero runaway sessions | P0/P1: Runtime |
| **14** | [14. Action-Selector Pattern](./14-action-selector-pattern/) | Bank teller behind glass with fixed action buttons | Provable control-flow resistance to prompt injection via Pydantic allowlists | P0: Security |
| **15** | [15. Planner-Worker Separation](./15-planner-worker-separation/) | Chief architect dispatching focused build crews | Cuts long-running token spend 60–80% and prevents goal drift over 50+ steps | Tier 3: Long-Running |
| **16** | [16. Ephemeral Sub-Agent Spawning](./16-sub-agent-spawning/) | Lead detective sending researchers into separate rooms | Isolates noisy logs and risky scans in disposable sandboxes | Tier 3: Multi-Agent |
| **17** | [17. Parallel Tool Execution & Map-Reduce](./17-parallel-tool-map-reduce/) | Restaurant kitchen prep + executive briefing desk | Cuts multi-API latency 3x–8x and scales bulk analysis beyond context limits | Tier 2: Performance |
| **18** | [18. Judge-Gated Finding Exchange](./18-judge-gated-finding-exchange/) | Peer-reviewed journal / newsroom fact-checking desk | Stops cascading hallucinations between parallel sub-agents | Tier 3: Verification |
| **19** | [19. Budget-Aware Model Routing](./19-budget-aware-model-routing/) | Corporate travel policy + prepaid spending card | Guarantees per-task dollar ceilings and cuts platform inference spend 50–75% | P1: FinOps |
| **20** | [20. Multi-Model Orchestration (Oracle vs. Worker)](./20-multi-model-orchestration/) | Specialist surgical team (surgeon, tech, auditor) | Pairs frontier reasoning Oracles with fast Workers and cross-provider Verifiers | Tier 3: Multi-Model |
| **21** | [21. Working vs. Short-Term vs. Long-Term Memory](./21-tiered-memory-semantic-context/) | Notepad + desk folder + searchable CRM timeline | Eliminates stale-fact errors by combining Working, Session, Vector, Graph, and SQL stores | Tier 2/3: Memory |
| **22** | [22. HITL Feedback & Continuous Learning Loops](./22-feedback-learning-loops/) | Senior partner redlines upgrading the firm playbook | Converts every human edit into golden evals and improved `SKILL.md` playbooks | P2: Learning |
| **23** | [23. MCP & A2A Protocol Interop with OAuth 2.0](./23-mcp-a2a-oauth-interop/) | USB-C tool plugs + diplomatic passports | Standardizes internal tool access (MCP) and cross-org agents (A2A) with zero-trust OAuth 2.0 | P0/P3: Protocols |
| **24** | [24. Chain-of-Thought, Scaling & Agent Evals](./24-chain-of-thought-agent-evals/) | Airline flight simulator + black-box flight recorder | Eliminates silent prompt regressions with 3-layer trajectory + outcome CI evals | P2: Evaluation |

---

## Executive Decision Tree: Choosing the Right Pattern

```mermaid
flowchart TD
    Start(["New Business Problem"]) --> Safety["Always Apply P0 Foundations:<br/>10. Human-in-the-Loop + 11. Guardrails"]
    Safety --> Q1{"Are the steps fixed<br/>and predictable?"}
    Q1 -- "Yes: Sequential" --> P1["01. Prompt Chaining"]
    Q1 -- "Yes: Distinct Intents" --> P2["02. Routing"]
    Q1 -- "Yes: Independent Subtasks" --> P3["03. Parallelization"]
    Q1 -- "No: Needs Dynamic Decisions" --> Q2{"Single Domain or<br/>Multi-Domain?"}
    Q2 -- "Single Agent + Live APIs" --> P4["04. Tool Use & ReAct"]
    Q2 -- "5+ Dependent Milestones" --> P5["05. Planning"]
    Q2 -- "Needs Strict Rubric Polish" --> P6["06. Reflection & Evaluator"]
    Q2 -- "Needs Deep Document Research" --> P8["08. Agentic RAG & Deep Research"]
    Q2 -- "Needs Cross-Session Continuity" --> P9["09. Memory & Context Eng."]
    Q2 -- "Multiple Distinct Domains (>20 Tools)" --> P7["07. Multi-Agent Orchestrator"]
    P5 --> Q3{"Long-Running or<br/>Legacy GUI (No API)?"}
    P7 --> Q3
    Q3 -- "Yes" --> P12["12. Durable Execution & Computer Use"]
```

## Enterprise Evaluation Scorecard

Before promoting any agent pattern to production—or upgrading from a simpler pattern to a more complex one—measure performance across these dimensions:

| Dimension | Business & Operational Metrics | Target Production Benchmark |
|---|---|---|
| **Business Value** | Task completion rate, straight-through resolution rate, cycle-time reduction, CSAT, ROI | ≥ 85% straight-through resolution; measurable ROI > 3x implementation cost |
| **Accuracy & Quality** | Evidence-grounded citation rate, tool/schema accuracy, rubric pass rate, correction rate | ≥ 98% schema & tool validity; 0 ungrounded claims in regulated paths |
| **Reliability** | End-to-end success rate, timeout recovery, zero duplicate side-effects (idempotency), rollback rate | 100% idempotent mutations; ≥ 99.5% completion on retried runs |
| **Performance (Latency)** | p50/p95 response time, time to first progress update | p95 ≤ 3.5s (interactive); immediate initial streaming progress token |
| **Cost** | Cost per completed task (`\$`/task), tokens per task, tool calls per task | Bounded token spend; fan-out multipliers strictly capped ($n \le 5$) |
| **Security & Governance** | Zero unauthorized actions, zero PII/PHI leaks, 100% high-risk approval compliance | 100% gated human sign-off on Tier-3 actions; 0 prompt injection breaches |
| **Maintainability** | Change-failure rate, regression escapes, mean time to detect (MTTD), 1-click rollback time | MTTD < 5 min via trace observability; < 1 min zero-downtime rollback |

---


---

## Comprehensive Architecture Foundations & System Taxonomy

Beyond high-level analogies, production agentic AI systems require rigorous architectural foundations across orchestration topologies, memory hierarchies, protocol boundaries, lifecycle governance, and security models.

```mermaid
flowchart TB
    subgraph ClientAndInterface ["1. Interface & Experience Layer"]
        User(["Enterprise User / API Consumer"])
        ClientApp["Client Application (Web / Mobile / Slack / Voice)"]
        UIProto["Front-End Agent UI (AG-UI / A2UI / MCP Apps)"]
    end

    subgraph SecurityBoundary ["2. Zero-Trust Security & Identity Gate"]
        OAuthAS["OAuth 2.0 Authorization Server / IdP (OIDC)"]
        TokenExchange["Token Exchange (RFC 8693) / Scoped Delegation"]
        InputGuardrails["Input Guardrails (Injection Scan, PII Scrubbing)"]
    end

    subgraph OrchestrationAndLifecycle ["3. Orchestration & Control Plane (AIDLC)"]
        Orchestrator["Agent Orchestrator (Supervisor / State Graph / Router)"]
        AIDLCGov["AIDLC Lifecycle & Quality Gates (Discover -> Verify -> Operate)"]
        HandoffEngine["Scoped Handoff & Swarm Coordinator"]
    end

    subgraph AgentAndSubAgentRuntime ["4. Agent & Sub-Agent Execution Boundary"]
        PrimaryAgent["Primary Domain Agent"]
        SubAgentPool["Sandboxed Sub-Agents (Specialized Workers)"]
        SkillLib["Agent Skills Catalog (SKILL.md / Progressive Disclosure)"]
    end

    subgraph MemoryHierarchy ["5. Tiered Memory Subsystem"]
        ShortTermMem["Short-Term Working Memory (Context Window Buffer)"]
        LongTermMem["Long-Term Persistent Memory (Store)"]
        VecDB["Vector Store & Dense Embeddings (Similarity Search)"]
        GraphMem["Temporal Knowledge Graph (Zep / Graphiti / Triples)"]
    end

    subgraph ProtocolInteroperability ["6. Protocol & Tool Interoperability Layer"]
        A2ABoundary["A2A Protocol (Agent-to-Agent / Cross-Organization / Signed Agent Cards)"]
        MCPHost["MCP Client Host (Agent-to-Tool / Dynamic Discovery)"]
        RemoteMCPServers["Remote / Local MCP Tool Servers (APIs / DBs / Terminals)"]
        PartnerAgents["Partner & Supplier External Agents (A2A JSON-RPC)"]
    end

    subgraph ObservabilityAndFinOps ["7. Observability, Evaluation & FinOps"]
        OpenTelemetry["OpenTelemetry Distributed Tracing (Span / Trace IDs)"]
        AgentEvals["Agent Evals & LLM-as-a-Judge (Trajectory / Outcome Evals)"]
        FinOpsEngine["FinOps Governor (Cost/Task, Token Budgets, Cache Deflection)"]
    end

    %% Connections
    User --> ClientApp
    ClientApp --> UIProto
    UIProto --> InputGuardrails
    InputGuardrails --> OAuthAS
    OAuthAS --> TokenExchange
    TokenExchange --> Orchestrator
    Orchestrator --> AIDLCGov
    Orchestrator --> PrimaryAgent
    PrimaryAgent --> SubAgentPool
    PrimaryAgent --> SkillLib

    PrimaryAgent --> ShortTermMem
    ShortTermMem --> LongTermMem
    LongTermMem --> VecDB
    LongTermMem --> GraphMem

    PrimaryAgent --> A2ABoundary
    PrimaryAgent --> MCPHost
    MCPHost --> RemoteMCPServers
    A2ABoundary --> PartnerAgents

    Orchestrator -.-> OpenTelemetry
    PrimaryAgent -.-> OpenTelemetry
    OpenTelemetry --> AgentEvals
    OpenTelemetry --> FinOpsEngine
```

---

## 1. Deterministic vs. Probabilistic AI: The Architectural Spectrum

A foundational architectural failure in enterprise AI is treating every problem as a prompt engineering challenge. Production systems must balance **deterministic guarantees** with **probabilistic flexibility**.

| Dimension | Deterministic Execution | Probabilistic AI (LLMs / Agents) | Hybrid Enterprise Pattern (Optimal) |
|---|---|---|---|
| **Underlying Mechanism** | Code, state machines, rule engines, SQL, AST parsers | Transformer neural networks, temperature sampling, next-token prediction | Deterministic orchestration wrapping probabilistic cognitive nodes |
| **Input / Output Mapping** | $f(x) 	o y$ (Identical inputs produce identical outputs with 100% mathematical certainty) | $P(y \mid x)$ (Stochastic distribution; temperature $\ge 0$ can yield variation) | Schema-enforced structured outputs (`response_schema`, Pydantic validation) |
| **Error Modes** | Syntax errors, unhandled exceptions, logical bugs (fail fast and loud) | Hallucinations, instruction drift, sycophancy, silent semantic degradation | Gated quality checks, deterministic verifiers, and compiler feedback |
| **Execution Cost** | Negligible ($\sim \$0.000001$ per rule / CPU cycle) | Moderate to high ($\$0.15$ to $\$15.00$ per million tokens, plus inference compute) | Tiered complexity routing: code first, small models second, frontier models last |
| **Best Suited For** | Arithmetic, payment execution, database writes, auth, syntax checks | Unstructured text parsing, intent classification, multi-lingual synthesis, open reasoning | CodeAct: LLM writes and inspects code; runtime executes in a deterministic sandbox |

> **Architectural Principle:** Never allow a probabilistic LLM to perform arithmetic, enforce RBAC permissions, or directly commit unvalidated financial transactions. Use deterministic code rails to guard, validate, and execute state-changing actions.

---

## 2. Agent Workflows vs. Agent Pipelines vs. Autonomous Loops

The industry uses "agent" loosely. Enterprise architects must distinguish between **three distinct operational tiers**:

```mermaid
flowchart LR
    subgraph Pipeline ["A. Deterministic Pipeline"]
        direction LR
        P1["Prompt 1: Extract"] --> P2["Code Gate: Validate"] --> P3["Prompt 2: Enrich"] --> P4["Final Output"]
    end

    subgraph Workflow ["B. Stateful Dynamic Workflow"]
        direction LR
        W1["Router"] --> W2{"Classify"}
        W2 -- "Intent A" --> WA["Agent Subtree"]
        W2 -- "Intent B" --> WB["Deterministic API"]
        WA --> WSynth["Aggregator / State Join"]
        WB --> WSynth
    end

    subgraph AutonomousLoop ["C. Autonomous Agent Loop"]
        direction TB
        L1["Goal & Context"] --> L2["Reason & Plan (LLM)"]
        L2 --> L3["Action Selection (Tool Call)"]
        L3 --> L4["Execution & Observation (Env)"]
        L4 --> L5{"Goal Met or Budget Hit?"}
        L5 -- "No" --> L2
        L5 -- "Yes" --> L6["Verified Deliverable"]
    end
```

1. **Agent Pipelines (Prompt Chaining):** Fixed, immutable sequence where Step $N$ feeds Step $N+1$. Transitions are hardcoded. Ideal for document ingestion, contract extraction, and batch transformations.
2. **Agent Workflows (Dynamic DAGs / State Graphs):** Directed Acyclic Graphs or state machines where control flow can branch based on intermediate evaluation criteria, but valid states and transitions are pre-declared in code (e.g., LangGraph, AWS Step Functions, Temporal).
3. **Autonomous Agent Loops (ReAct / Plan-and-Execute):** Open-ended runtime loops where the model inspects its current state, dynamically selects tools, observes external output, and iterates toward a goal. Requires strict loop breakers, token budgets, and checkpoint recovery.

---

## 3. Multi-Agent Systems, Sub-Agents & Orchestration Topologies

When single-agent prompts grow unwieldy (>15 tools, conflicting domain personas, or mixed security boundaries), architects partition cognition across **specialized agent topologies**:

```mermaid
flowchart TD
    subgraph Topo1 ["1. Supervisor-Worker (Hub & Spoke)"]
        Sup["Supervisor Agent"] --> W1["Specialist Worker A"]
        Sup --> W2["Specialist Worker B"]
        Sup --> W3["Specialist Worker C"]
        W1 -. "Typed Output" .-> Sup
        W2 -. "Typed Output" .-> Sup
        W3 -. "Typed Output" .-> Sup
    end

    subgraph Topo2 ["2. Hierarchical Sub-Agents (Deep Nesting)"]
        Parent["Parent Orchestrator"] --> Sub1["Lead Engineering Agent"]
        Parent --> Sub2["Lead Quality Agent"]
        Sub1 --> Worker11["Frontend Sub-Agent"]
        Sub1 --> Worker12["Backend Sub-Agent"]
    end

    subgraph Topo3 ["3. Scoped Handoffs (Decentralized Transfer)"]
        TriageAgent["Triage Agent"] -- "Pruned Context Handoff" --> BillingAgent["Billing Specialist"]
        BillingAgent -- "Escalation Handoff" --> FraudAgent["Fraud Specialist"]
    end

    subgraph Topo4 ["4. Collaborative Blackboard"]
        BB[("Shared Structured Blackboard / Event Log")]
        Ag1["Diagnostic Agent"] <--> BB
        Ag2["Remediation Agent"] <--> BB
        Ag3["Comms SRE Agent"] <--> BB
    end
```

### Architectural Comparison of Multi-Agent Patterns

| Pattern | Topology | Context Sharing | Communication Contract | Enterprise Failure Mode to Prevent |
|---|---|---|---|---|
| **Supervisor Orchestrator** | Central Hub & Spokes | Star (All context flows through Supervisor) | Typed JSON schemas (Pydantic / JSON-Schema) | **Supervisor Bottleneck:** Coordinator context overflows or becomes an expensive middleman pass-through. |
| **Hierarchical Sub-Agents** | Tree / Nested DAG | Scoped downward; aggregated upward | Task ledgers and progress checkpoints | **Cascading Hallucination:** Error at depth 3 compounds into total task derailment at root. |
| **Scoped Handoffs (Swarm)** | Point-to-Point Control Transfer | Pruned state packet passed forward; caller exits | Schema-validated handoff payload | **Ping-Pong Loops:** Two agents bouncing tickets back and forth without reaching a terminal state. |
| **Adversarial Debate & Judge** | Multi-Proposer + Evaluator | Independent parallel contexts | Structured argument briefs | **Groupthink & Confirmation Bias:** Proposers agree prematurely without exploring counter-evidence. |
| **Collaborative Blackboard** | Shared State Store / Bus | Pub/Sub state log (Redis, Postgres, Kafka) | State diff events and conflict resolution rules | **Race Conditions & Non-Determinism:** Multiple agents editing the same state keys simultaneously. |

---

## 4. MCP vs. A2A: Protocols for Tools vs. Protocols for Agents

A frequent point of enterprise confusion is choosing between **Model Context Protocol (MCP)** and **Agent-to-Agent Protocol (A2A)**. They are complementary layers in the agent protocol stack, not competitors.

```mermaid
flowchart LR
    subgraph EnterpriseAgent ["Enterprise Host Agent"]
        AgentCore["Agent Reasoning Core (LLM)"]
    end

    subgraph MCPConnectivity ["MCP: Agent-to-Tool / Data Boundary"]
        AgentCore -- "JSON-RPC (stdio / SSE / HTTP)" --> MCPClient["MCP Host Client"]
        MCPClient --> Server1["Database MCP Server"]
        MCPClient --> Server2["Filesystem MCP Server"]
        MCPClient --> Server3["ERP API MCP Server"]
    end

    subgraph A2AConnectivity ["A2A: Agent-to-Agent Boundary"]
        AgentCore -- "A2A JSON-RPC + OAuth2 / MTLS" --> A2AGateway["A2A Client Gateway"]
        A2AGateway -- "Agent Card Discovery" --> PartnerAgent["External Partner / Supplier Agent"]
        PartnerAgent --> PartnerMCP["Partner Internal Tools (MCP)"]
    end
```

### Comprehensive Comparison: MCP vs. A2A

| Feature / Dimension | Model Context Protocol (MCP) | Agent-to-Agent Protocol (A2A) |
|---|---|---|
| **Primary Purpose** | Connects an **agent to tools, data, and resources** | Connects an **agent to other autonomous agents** |
| **Standardization Body** | Open standard (Anthropic, Linux Foundation / LF AI & Data) | Open standard (v1.0 March 2026; Linux Foundation) |
| **Typical Interaction Model** | Synchronous Request-Response (or long-running Task stream) | Multi-turn, asynchronous, collaborative negotiation |
| **Discovery Mechanism** | Tool list introspection (`tools/list`, `resources/list`) | Agent Cards (`/.well-known/agent.json`), cryptographically signed |
| **Context Sharing** | Tool parameters and raw execution output returned to model | Scoped, summarized business intent; intermediate scratchpad hidden |
| **Security & Auth** | Local stdio, or Remote HTTP/SSE with OAuth 2.0 (RFC 9207) | Mutual TLS (mTLS), OAuth 2.0 Bearer tokens, DID / VC verifiable claims |
| **Statefulness** | Stateless per tool invocation (except explicit Task objects) | Stateful conversation sessions across minutes, hours, or days |
| **When to Use** | Exposing SQL queries, file I/O, REST APIs, or local system tools | Cross-organization workflows, vendor handoffs, inter-department delegation |

### When to Use What? The Decision Rubric

```mermaid
flowchart TD
    StartCheck{"What are you connecting to?"} --> CheckTarget{"Target capability type?"}
    CheckTarget -- "Deterministic Action / Data API / DB" --> IsShared{"Is it within the same app or shared across apps?"}
    IsShared -- "Single app, internal code" --> DirectCall["Plain Function Call / Internal SDK"]
    IsShared -- "Shared across apps / Standardized tool" --> UseMCP["Model Context Protocol (MCP) Server"]

    CheckTarget -- "Autonomous Entity that Reasons / Negotiates" --> CheckOrg{"Across trust boundary / team / vendor?"}
    CheckOrg -- "Same team, same codebase" --> SubAgent["Framework Sub-Agent (LangGraph / AutoGen / Crew)"]
    CheckOrg -- "Across teams, microservices, or vendors" --> UseA2A["Agent-to-Agent Protocol (A2A)"]
```

---

## 5. Skills vs. Prompts vs. MCP Tools

Enterprises struggle to organize their prompt libraries. The modern agent architecture distinguishes between **Prompts**, **Skills**, and **Tools**:

```mermaid
flowchart TD
    UserQuery(["User Task"]) --> SystemPrompt["1. System Prompt / AGENTS.md (Always Loaded: Global Identity & Rules)"]
    SystemPrompt --> SkillRegistry{"2. Skill Discovery (Progressive Disclosure)"}
    SkillRegistry -- "Description Match" --> LoadSkill["Load SKILL.md on Demand (Playbook, Scripts, Templates)"]
    LoadSkill --> ExecuteAction["3. Tool / MCP Execution (Actions, Verbs, APIs)"]
    ExecuteAction --> Response(["Verified Business Result"])
```

| Element | What It Is | Lifecycle & Loading | Token Cost Impact | Primary Use Case |
|---|---|---|---|---|
| **System Prompt** | Foundational persona, hard safety rules, output schema rules | Loaded on **100% of calls** in the conversation | Fixed overhead ($500 - 2,000$ tokens per call) | Global behavior, brand voice, core security guardrails |
| **Agent Skill (`SKILL.md`)** | Reusable operational playbook with instructions, reference schemas, and tested scripts | **Progressive Disclosure:** Model only sees 1-sentence description until task requires loading full skill | Dynamic loading (loads $1,000 - 4,000$ tokens only when activated) | Multi-step repeatable tasks (e.g., quarterly financial reconciliations, SOC2 evidence gathering) |
| **Tool / MCP Tool** | Executable function interface (`name`, `description`, `input_schema`) | Schema registered in tool catalog; executed when LLM emits function call JSON | Schema consumes tokens; output payload consumes context tokens | Performing concrete actions: database read, API POST, file write, Python code execution |
| **Dynamic Semantic Prompt** | Prompt template populated at runtime with retrieved variables and semantic examples | Assembled dynamically per user turn | Variable based on retrieved context | Few-shot in-context learning with domain-specific golden examples |

---

## 6. Tiered Memory Architecture: Short-Term, Long-Term, Semantic & Graph

An agent without structured memory is either amnesic (forgets everything between turns) or context-bloated (crams millions of raw tokens into the window until recall collapses).

```mermaid
flowchart TB
    subgraph MemoryTiers ["Enterprise Tiered Memory Subsystem"]
        subgraph WorkingMem ["Tier 1: Short-Term Working Memory"]
            ContextWindow["Active Model Context Window"]
            Scratchpad["ReAct Thought Scratchpad"]
            SlidingBuffer["Sliding Turn Buffer + Compaction"]
        end

        subgraph SessionMem ["Tier 2: Episodic Session Memory"]
            ConversationStore[("Key-Value Session State (Redis / DynamoDB)")]
            AsyncSummarizer["Async Background Context Compressor"]
        end

        subgraph PersistentMem ["Tier 3: Long-Term Persistent Memory"]
            SemanticStore[("Vector Store: Embeddings & Fact Chunks")]
            GraphStore[("Temporal Knowledge Graph: Entities, Relations, Timelines (Zep / Graphiti)")]
            StructuredProfile[("User / Organization Semantic Profile (Postgres / JSON)")]
        end
    end

    WorkingMem <--> AsyncSummarizer
    AsyncSummarizer --> SessionMem
    SessionMem --> PersistentMem
    PersistentMem -. "Context-Curated Retrieval" .-> WorkingMem
```

### When to Use What: Vector Embeddings vs. Knowledge Graphs vs. Relational Stores

| Memory & Storage Type | Underlying Technology | Query Paradigm | Strengths | Enterprise Weaknesses | Best Use Case |
|---|---|---|---|---|---|
| **Short-Term Working Memory** | Transformer KV Cache / Context Window Buffer | Direct in-context attention | Zero retrieval latency, perfect immediate recall | Limited by context window size; costs grow linearly with conversation length | Active multi-step reasoning turn, intermediate tool output buffer |
| **Vector DB & Dense Embeddings** | Cosine similarity across floating-point vectors (HNSW / IVFFlat) | Semantic similarity search ($k$-NN) | Handles fuzzy, thematic queries; unstructured document search | **No temporal awareness;** misses exact keyword matches; cannot perform multi-hop graph walks | Unstructured document RAG, policy FAQs, style guidelines |
| **Temporal Knowledge Graphs** | Graph databases (Neo4j, AWS Neptune) or Graphiti/Zep engine | Graph traversal (Cypher / NetworkX) + temporal edge invalidation | **Multi-hop reasoning;** tracks *when* facts change and invalidates outdated assertions | Higher indexing overhead; requires entity extraction pipeline | Cross-session customer profiles, multi-tier supply chains, corporate entity graphs |
| **Relational / Key-Value Stores** | Postgres, DynamoDB, Redis, SQLite | Exact match SQL / key lookup | 100% deterministic, ACID transactions, sub-millisecond retrieval | No semantic search; requires structured schema | User account balances, order statuses, idempotency keys, session states |

### Enterprise RAG Patterns Spectrum: Naive → Hybrid → Structured → Graph → Agentic (+ 7 Production Essentials)

See the full playbook in [08. Enterprise RAG Patterns](./08-agentic-rag-deep-research/). Never default to Naive RAG in production—select the exact retrieval pattern justified by your data structure and query complexity:

| # | RAG Pattern | Core Mechanism | When to Use |
|---|---|---|---|
| **1** | **Naive RAG** | Fixed chunking → dense vector top-$k$ | Rapid prototypes and small, clean prose FAQs only |
| **2** | **Hybrid RAG** | BM25 lexical + dense vector + RRF + Cross-Encoder Rerank | **Mandatory enterprise baseline** (handles exact SKUs, clause IDs & semantics) |
| **3** | **Structured RAG** | Self-query metadata filters & Text-to-SQL over relational tables | Quantitative math, aggregations, dates, inventory, and BI queries |
| **4** | **GraphRAG / LightRAG** | Entity-relation knowledge graph + community summaries | Multi-hop entity networks (UBO, supply chains) & corpus-wide global questions |
| **5** | **Agentic RAG & Deep Research** | Autonomous `Plan → Search → Critique → Synthesize` loop | Open-ended, multi-source investigations across SQL, Vector, Graph & Web |
| **6** | **Corrective (CRAG) & Self-RAG** | Pre-generation relevance grading + web fallback + faithfulness critique | Regulated clinical, legal, and fiduciary domains requiring near-100% grounding |
| **7** | **Contextual & Parent-Child RAG** | Prepend document context to chunks; index small children, return full parents | Long contracts, technical manuals, and policies where isolated chunks lose meaning |
| **8** | **Multimodal / Vision RAG (`ColPali`)** | Visual patch embeddings over PDFs, charts, tables & slide decks | Earnings decks, CAD diagrams, and PDFs where text-only OCR destroys layout |
| **9** | **Adaptive / Routed RAG** | Upfront query router skipping RAG or picking Simple vs. SQL vs. Agentic | Mixed-complexity assistants optimizing cost, latency & clean abstention |
| **10** | **Cache-Augmented Generation (CAG)** | Pin bounded corpus (< 200k tokens) in provider long-context prefix cache | Single RFPs, product manuals, or static codebases—zero retrieval recall loss |
| **11** | **Zero-Trust ACL & Provenance RAG** | Pre-filtered document ACLs inside index + freshness + Spotlighting | **Mandatory for all internal / multi-tenant enterprise RAG** |
| **12** | **Query-Transformation (`HyDE`)** | Hypothetical document expansion, multi-query & step-back prompting | Short, vague user queries with vocabulary mismatch against formal docs |

---

## 7. Enterprise Security: OAuth 2.0, Identity Propagation & Secrets Isolation

Securing agentic systems requires moving beyond static API keys to **zero-trust identity propagation** across models, orchestrators, sub-agents, and tools.

```mermaid
sequenceDiagram
    autonumber
    actor User as End User
    participant Client as Client Application
    participant IdP as Identity Provider (OAuth2 / OIDC)
    participant Orch as Agent Orchestrator
    participant SubAgent as Sandboxed Sub-Agent
    participant Tool as Remote MCP Tool / Enterprise API

    User->>Client: Initiate request ("Transfer funds to Vendor X")
    Client->>IdP: Authenticate user (Auth Code Flow + PKCE)
    IdP-->>Client: User Access Token (claims: sub, roles, scopes)
    Client->>Orch: API Request + User Bearer Token
    Orch->>IdP: Token Exchange (RFC 8693) for Delegated Agent Token
    IdP-->>Orch: Scoped Agent Token (limited lifetime, down-scoped permissions)

    rect rgb(240, 248, 255)
        Note over Orch,SubAgent: Secrets Isolation: Model Context NEVER sees OAuth tokens
        Orch->>SubAgent: Dispatch Task (Parameters only; tokens stripped)
        SubAgent->>SubAgent: Reason & Output Tool Call (transfer_funds)
    end

    Orch->>Tool: Execute Tool Call + Scoped Delegated Token in Authorization Header
    Tool->>Tool: Validate Token Claims, Tenant ID & Resource Scopes
    Tool-->>Orch: Tool Execution Result
    Orch-->>Client: Final Verified Response
```

### Security Checklist for Production Agents

- [x] **Secrets Isolation:** Long-lived credentials, database connection strings, and OAuth client secrets are **never injected into model prompts or system context**. The agent emits symbolic tool requests; the execution harness injects credentials out-of-band.
- [x] **Identity Propagation (RFC 8693):** Downstream MCP servers and APIs validate the end-user's identity via delegated OAuth 2.0 tokens. Agents never operate with blanket "god-mode" administrative credentials.
- [x] **Risk-Tiered Autonomy:** Read actions execute straight through; write actions require policy checks; irreversible actions (financial transfers, data deletions) trigger deterministic Human-in-the-Loop checkpoints.
- [x] **Runtime Sandboxing:** Untrusted code execution (CodeAct), shell tools, and browser automation run in isolated ephemeral containers/microVMs (e.g., Firecracker, gVisor) with network egress filters.
- [x] **Instruction Hierarchy & Spotlighting:** External inputs (emails, web pages, PDFs) are tagged as untrusted data channels to neutralize indirect prompt injection attacks.

---

## 8. Enterprise FinOps: Token Economics & Cost per Outcome

FinOps for AI agents shifts the focus from **provider cost per million tokens** to **total cost per completed business outcome**.

$$	ext{Cost per Successful Task} = rac{\sum (	ext{Model Tokens} + 	ext{Tool Executions} + 	ext{Vector Queries} + 	ext{Human Review Hours})}{	ext{Total Successful Outcomes}}$$

```mermaid
flowchart LR
    Request(["Incoming Request"]) --> SemanticCache{"Semantic Cache Hit?"}
    SemanticCache -- "Yes (<10ms, $0.00)" --> CachedOut(["Instant Cached Response"])
    SemanticCache -- "No" --> Classify{"Complexity Classifier"}
    Classify -- "Routine (75% volume)" --> CheapModel["Fast Low-Cost Model (Flash / Haiku / Mini)"]
    Classify -- "Complex Reasoning (25%)" --> FrontierModel["Frontier Reasoning Model (Pro / Opus / Thinking)"]
    CheapModel --> BudgetGovernor{"Token & Step Governor"}
    FrontierModel --> BudgetGovernor
    BudgetGovernor -- "Within Budget" --> TaskExec["Execute with Prompt Caching"]
    BudgetGovernor -- "Budget Exceeded" --> FallbackLoop["Circuit Breaker / Human Escalation"]
```

### Enterprise FinOps Governance Levers

1. **Semantic Caching:** Vector similarity matching on incoming requests deflects 30–60% of repeat queries at $\sim \$0.00$ incremental model cost.
2. **Context Prefix Caching:** Pinning invariant system instructions, tool definitions, and few-shot examples in provider prompt caches reduces input token costs by **up to 75%** and cuts first-token latency by **50%**.
3. **Cascade Routing:** Triaging 70–80% of routine traffic to lightweight models and reserving frontier reasoning models for high-complexity queries cuts blended platform spend by **50–70%**.
4. **Hard Step & Token Ceilings:** Enforcing maximum loop counts (e.g., max 6 steps) and per-task spend budgets prevents infinite tool-calling loops from generating $\$100+$ single-session runaway bills.

---

## 9. Comprehensive AI Evaluation Framework (LLM Evals vs. Agent Evals)

Evaluating autonomous agents requires assessing the entire decision trajectory, not just the text of the final response.

| Dimension | LLM Evaluation (Single Turn) | Agent Evaluation (Multi-Step Trajectory) | Production Verification Tooling |
|---|---|---|---|
| **What is Measured** | Output text quality: fluency, sentiment, summarization faithfulness | Trajectory validity: tool selection, argument accuracy, plan efficiency, state transitions, goal completion | SWE-bench, $	au$-bench, GAIA, AgentDojo |
| **Success Metric** | Perplexity, BLEU/ROUGE, LLM-as-a-Judge score | Task Success Rate (Pass@1), Goal Resolution Rate, Step Efficiency | Custom Golden Test Suites, Deterministic Test Runners |
| **Input State** | Static prompt + context | Dynamic environment: database rows, external API responses, file trees | Ephemeral sandbox environments, mock API ledgers |
| **Failure Detection** | Hallucinated facts, toxic tone, ungrounded claims | Infinite retry loops, unauthorized API mutations, dropped context during handoff | OpenTelemetry span analyzers, trace replay engines |

---

## 10. The AI-Driven Development Lifecycle (AIDLC)

Bringing agentic systems to production requires replacing ad-hoc prototyping with a structured **AI-Driven Development Lifecycle (AIDLC)** that embeds security, evals, and governance into every delivery phase:

```mermaid
flowchart LR
    D1["1. Discover & Scope"] --> D2["2. Specify & Data Classify"]
    D2 --> D3["3. Architecture & Contracts"]
    D3 --> D4["4. Sandbox Build & Tools"]
    D4 --> D5["5. Continuous Evals & Red-Teaming"]
    D5 --> D6["6. Gated Release & Canaries"]
    D6 --> D7["7. Operate, Trace & FinOps"]
    D7 -. "Production Feedback Loop" .-> D1
```

1. **Discover & Scope:** Identify measurable business problem, target KPI, baseline cost, and justify agent autonomy over deterministic code via the Evaluation Scorecard.
2. **Specify & Classify:** Define data classification tiers (Public, Confidential, PII/PHI), acceptable risk boundaries, and user sign-off criteria.
3. **Architecture & Contracts:** Specify typed schemas for tools (MCP), agent boundaries (A2A), identity propagation (OAuth2), and state persistence.
4. **Sandbox Build & Progressive Disclosure:** Build specialized skills (`SKILL.md`), isolate execution in containers, and configure least-privilege tool access.
5. **Continuous Evaluation & Red-Teaming:** Run automated regression benchmarks across golden task suites; execute prompt-injection and jailbreak attacks (`AgentDojo`).
6. **Gated Canary Release:** Deploy behind feature flags with shadow evaluation; enforce 100% human-in-the-loop sign-off on irreversible actions.
7. **Operate, Trace & FinOps:** Monitor distributed OpenTelemetry spans, trace IDs, token budgets, error recovery rates, and cost per successful outcome.

---

---

## Advanced Agentic Patterns & Production Micro-Architectures
*(Synthesized from enterprise production benchmarks and the `nibzard/awesome-agentic-patterns` catalog)*

While the 12 core patterns define foundational topologies, production systems require specialized **micro-architectural patterns** to manage the messy realities of runtime execution: token limits, parallel tool thrashing, state corruption across long horizons, and non-deterministic agent drift.

```mermaid
flowchart TB
    subgraph ControlAndRouting ["Control, IoC & Dispatch"]
        IoC["Inversion of Control (Runtime Harness Driven)"]
        ActionSel["Action-Selector Pattern (Pydantic Decoupled Execution)"]
        BudgetRouter["Budget-Aware Model Routing (Token/Cost Guardrails)"]
        MultiModel["Multi-Model Orchestration (Oracle vs. Worker Allocation)"]
    end

    subgraph MemoryHierarchyAdvanced ["Memory Subsystems & Working Context"]
        WorkingCtx["Working Memory (Active Attention & KV Cache)"]
        ShortTermSess["Session-Scoped Short-Term Memory (Sliding Buffer & Compaction)"]
        LongTermStore["Long-Term Persistent Memory (Store & Graphiti)"]
        SemanticContext["Semantic Context Assembly (Dynamic Few-Shot RAG)"]
    end

    subgraph LongRunningExecution ["Execution, Parallelism & Long-Running Work"]
        PlannerWorker["Planner-Worker Separation (Strategic vs. Execution Separation)"]
        SubAgentSpawn["Ephemeral Sub-Agent Spawning (Isolated Child Workspaces)"]
        ParallelTools["Parallel Tool Dispatch (Non-Interfering Concurrent Execution)"]
        MapReduce["Agentic Map-Reduce (Fan-Out Aggregation)"]
    end

    subgraph SafetyVerification ["Safety, Verification & Governance"]
        JudgeGated["Judge-Gated Finding Exchange (Inter-Agent Validation Firewall)"]
        HITLLoop["Human-in-the-Loop & Feedback Loops (Dual Maker-Checker Gates)"]
        SecOAuth["Zero-Trust OAuth 2.0 / A2A / MCP Identity Bus"]
    end

    ControlAndRouting --> LongRunningExecution
    LongRunningExecution --> MemoryHierarchyAdvanced
    LongRunningExecution --> SafetyVerification
```

---

### [Pattern 13: Inversion of Control (IoC) & Agent-Driven vs. Harness-Driven Execution](./13-inversion-of-control-agent-driven/)

In traditional software, your procedural code calls an agent library as a passive function (`response = model.call()`). In **Inversion of Control (IoC)**, the framework/runtime harness retains the main event loop, lifecycle hooks, state persistence, and security gates, while the model functions as a pluggable cognitive decision component.

```mermaid
sequenceDiagram
    autonumber
    participant Harness as Runtime Harness (IoC Container)
    participant Model as LLM / Agent Reasoning Core
    participant Rail as Policy & Budget Guardrail
    participant Tool as MCP / Environment Sandbox

    Harness->>Harness: Load State Checkpoint & Assemble Invariant System Prompt
    Harness->>Rail: Validate Active Step Budget & Cost Envelope
    Rail-->>Harness: Budget Approved (Tokens Remaining: 42,000)
    Harness->>Model: Invoke Model with Context Packet (Read-Only)
    Model-->>Harness: Emit Desired Action Intent (`order_parts(sku=123)`)
    Note over Harness,Model: IoC: Agent requests action; Harness controls execution
    Harness->>Rail: Check Preconditions & OAuth2 Delegation Scopes
    Rail-->>Harness: Precondition Passed
    Harness->>Tool: Execute Tool in Sandbox & Capture Metrics
    Tool-->>Harness: Return Tool Observation
    Harness->>Harness: Persist Checkpoint to Store (State Ledger)
    Harness->>Model: Feed Observation or Terminate on Goal Condition
```

* **The Architectural Shift:** The agent never directly opens network sockets or runs code on the host. The harness controls timeouts, retries, checkpointing, and token budgets. If the model spins in a hallucination loop, the harness terminates the session deterministically.
* **Failure Modes Prevented:** Unchecked infinite retry loops, runaway API costs, uncommitted state loss on process crash, and sandbox escapes.

---

### [Pattern 14: Action-Selector Pattern (Pydantic Decoupled Execution)](./14-action-selector-pattern/)

Directly executing arbitrary function names and free-form arguments emitted by an LLM is a major security and reliability hazard. The **Action-Selector Pattern** decouples intent classification from code execution by restricting model outputs to an enumeration of validated Action IDs mapped to strict Pydantic schemas.

```mermaid
flowchart LR
    UserInput(["User / Tool Input"]) --> Selector["Action Selector (Constrained Classifier)"]
    Selector -- "Matches Intent" --> Allowlist{"Action Allowlist<br/>[ACTION_READ, ACTION_TRANSFER, ACTION_DISPUTE]"}
    Allowlist -- "Approved Action ID" --> SchemaCheck["Pydantic Schema Validator & Coercer"]
    Allowlist -- "Unknown / Disallowed" --> Reject(["Deterministic Rail Rejection"])
    SchemaCheck -- "Schema Valid" --> Dispatcher["Deterministic Enterprise Dispatcher (OAuth 2.0 Injected)"]
    SchemaCheck -- "Schema Invalid" --> AutoRetry["Format Repair Feedback (Max 2)"]
    Dispatcher --> Execute[("Target API / DB")]
```

* **Zero Prompt Injection in Tool Execution:** Raw, untrusted tool observations (e.g., scraped web text, incoming emails) never enter the selector prompt without explicit **Spotlighting** delimitation.
* **Deterministic Parameter Coercion:** If the model emits a string representation of a float or an unformatted date, Pydantic handles coercion outside the model context, avoiding costly LLM repair calls.

---

### [Pattern 15: Planner-Worker Separation for Long-Running Tasks](./15-planner-worker-separation/)

When a single agent attempts to plan a 20-step codebase migration or multi-day audit while also executing low-level shell commands and editing files, the context window rapidly fills with command outputs. By step 8, the original goal drifts out of attention (*Lost in the Middle*). 

**Planner-Worker Separation** enforces a strict architectural boundary between a **Strategic Planner** (running on an advanced model) and one or more **Tactical Workers** (running on fast, specialized models).

```mermaid
flowchart TB
    Task(["Complex High-Level Objective"]) --> Planner["Strategic Planner (Frontier Reasoning Model)"]
    Planner --> PlanLedger[("Durable Plan Ledger<br/>- Step Checklist<br/>- Preconditions & Invariants<br/>- Success Criteria")]
    
    subgraph ExecutionBoundary ["Tactical Execution Boundary"]
        Dispatcher["Task Dispatcher (IoC Harness)"]
        Worker1["Worker Agent 1: Scrape & Parse (Flash / Mini)"]
        Worker2["Worker Agent 2: Code Transform (Fast Coder)"]
        Worker3["Worker Agent 3: Test Runner (Deterministic)"]
    end

    PlanLedger --> Dispatcher
    Dispatcher --> Worker1
    Dispatcher --> Worker2
    Dispatcher --> Worker3

    Worker1 -. "Pruned Summary Only" .-> PlanLedger
    Worker2 -. "Diff & Test Status" .-> PlanLedger
    Worker3 -. "Pass/Fail Assertion" .-> PlanLedger

    PlanLedger --> Review{"Milestone Reached?"}
    Review -- "No / Blocked" --> Planner
    Review -- "Yes" --> Finalize(["Verified Task Completion"])
```

* **Context Isolation:** Tactical workers execute inside isolated context sandboxes. Their intermediate tool noise (e.g., thousands of lines of compiler logs or curl responses) is discarded. Only a pruned, schema-validated summary is posted back to the Planner's ledger.
* **Token Savings:** Saves $60–80\%$ on input tokens because the expensive Planner is only invoked at milestones or on plan invalidation, not on every terminal command.

---

### [Pattern 16: Ephemeral Sub-Agent Spawning with Scoped Workspaces](./16-sub-agent-spawning/)

Rather than having long-lived specialist agents constantly running in background memory, a primary agent dynamically spawns **ephemeral sub-agents** for isolated, parallel, or risky investigations.

```mermaid
sequenceDiagram
    autonumber
    participant Main as Primary Agent (Main Context)
    participant Harness as Sub-Agent Lifecycle Manager
    participant Child as Ephemeral Sub-Agent (Fresh Sandbox)
    participant Evals as Output Scrubber & Validator

    Main->>Harness: Spawn Request (Target Task: "Audit dependency tree for CVEs")
    Harness->>Harness: Create Branch Workspace (Isolated Virtual Filesystem)
    Harness->>Child: Initialize Sub-Agent (Pruned Context + Scoped Tools Only)
    Child->>Child: Execute 15 Terminal Commands & Dependency Graph Analysis
    Child-->>Harness: Raw Finding: "Found 2 Critical CVEs in package.json"
    Harness->>Evals: Validate & Scrub Output Schema
    Evals-->>Harness: Validated Brief
    Harness->>Harness: Destroy Child Container & Branch Workspace (Wipe Temp State)
    Harness-->>Main: Deliver Clean 3-Sentence Finding (Zero Workspace Clutter)
```

* **Workspace Isolation:** Sub-agents receive a copy-on-write branch or ephemeral directory. Even if a sub-agent executes a destructive command (`rm -rf` or file corruptions), the primary agent's workspace is completely protected.
* **Context Cleanliness:** The primary agent receives only the final structured finding, preserving its working memory for high-level user coordination.

---

### [Pattern 17: Parallel Tool Execution & Agentic Map-Reduce](./17-parallel-tool-map-reduce/)

Sequential tool execution is the #1 cause of unacceptably high latency in production agents. When a task requires querying 10 accounts, scraping 5 URLs, or checking 8 compliance rules, **Parallel Tool Execution** and **Agentic Map-Reduce** parallelize IO-bound tasks concurrently.

```mermaid
flowchart LR
    Goal(["Analyze 10 Vendor Invoices"]) --> Splitter["Agentic Map / Fan-Out Dispatcher"]
    
    subgraph ParallelWorkers ["Concurrent Worker Threads"]
        T1["Worker 1: Parse Invoice A"]
        T2["Worker 2: Parse Invoice B"]
        T3["Worker 3: Parse Invoice C"]
        TN["Worker N: Parse Invoice N"]
    end

    Splitter --> T1
    Splitter --> T2
    Splitter --> T3
    Splitter --> TN

    T1 --> Reducer["Agentic Reduce / Synthesizer"]
    T2 --> Reducer
    T3 --> Reducer
    TN --> Reducer

    Reducer --> Consolidated(["Consolidated Accounts Payable Audit"])
```

* **Latency Reduction:** End-to-end wall-clock time drops from $\sum_{i=1}^n t_i$ to $\max(t_i) + t_{	ext{reduce}}$. For 10 parallel lookups averaging 1.5 seconds, response time drops from **15 seconds to under 2 seconds**.
* **Failure Resilience:** Non-critical worker timeouts (e.g., 1 vendor URL unreachable) are isolated via fallback defaults, preventing a single slow dependency from blocking the entire pipeline.

---

### [Pattern 18: Judge-Gated Finding Exchange Between Sub-Agents](./18-judge-gated-finding-exchange/)

When multiple sub-agents collaborate (e.g., in a code-review swarm or financial risk committee), allowing them to talk directly to one another without supervision causes **cascading error propagation** and **hallucination amplification**. 

The **Judge-Gated Finding Exchange** forces all inter-agent discoveries through an independent validation firewall before other agents can consume them.

```mermaid
flowchart TB
    SubAgentA["Specialist Agent A (Tax Law)"] -- "Raw Discovery / Assertion" --> Gate{"Validation Judge / Gate<br/>- Strict Schema Compliance<br/>- Citation Faithfulness Check<br/>- Hallucination Filter"}
    Gate -- "Rejected: Unverified Claim" --> SubAgentA
    Gate -- "Approved: Verified Fact with Citation" --> SharedLedger[("Curated Knowledge Bus / Shared State")]
    SharedLedger --> SubAgentB["Specialist Agent B (Corporate Structuring)"]
    SharedLedger --> SubAgentC["Specialist Agent C (Audit Compliance)"]
```

* **Independent Evaluation:** The Judge uses an isolated context window with deterministic rubric tests (regex, AST, database assertions) or an adversarial critic model.
* **Elimination of Groupthink:** Prohibits agents from validating their own output or rubber-stamping peers' assumptions without ground-truth citations.

---

### [Pattern 19: Budget-Aware Model Routing & Cost-Adaptive Optimization](./19-budget-aware-model-routing/)

Enterprise agents must operate within explicit unit-economics constraints. **Budget-Aware Model Routing** continuously calculates token consumption, remaining task budget, and complexity signals to route dynamically between model tiers.

```mermaid
flowchart TD
    In(["Incoming Task"]) --> CostTracker{"Active Session Cost & Step Ledger"}
    CostTracker -- "Task Budget Remaining > $0.50 & Hard Logic" --> Tier1["Frontier Model (Claude Opus / GPT-4o / Gemini Pro)"]
    CostTracker -- "Task Budget Constrained or Routine Extraction" --> Tier2["Cost-Optimized Model (Claude Haiku / GPT-4o-mini / Gemini Flash)"]
    CostTracker -- "Budget Near Exhaustion (< $0.05)" --> Tier3["Deterministic Fallback API / Human Escalation"]
    Tier1 --> Exec["Execute Tool / Step"]
    Tier2 --> Exec
    Tier3 --> Exec
    Exec --> CostTracker
```

* **Hard Stop Controls:** Enforces hard financial circuit breakers (e.g., max \$2.00 per task run, max 8 total steps, max 3 retries).
* **Dynamic Model Switching:** A session can start with a frontier model for initial architectural planning, switch to ultra-low-cost models for batch code edits, and switch back to a frontier model for final verification.

---

### [Pattern 20: Multi-Model Orchestration (Oracle vs. Worker Paradigm)](./20-multi-model-orchestration/)

Different LLMs excel at fundamentally different tasks. Rather than standardizing on a single model provider across an entire enterprise workflow, **Multi-Model Orchestration** pairs complementary models according to their empirical strengths:

| Architectural Role | Recommended Model Characteristic | Best-in-Class Archetype | Responsibility in Workflow |
|---|---|---|---|
| **The Oracle / Architect** | High reasoning benchmark, large context, strong system prompt compliance | Frontier Reasoning Models (OpenAI o1/o3, Gemini 2.0 Flash Thinking, Claude 3.5 Sonnet) | Upfront task decomposition, conflict arbitration, security review, edge-case analysis |
| **The Worker / Executor** | Fast time-to-first-token (TTFT), low cost per million tokens, high tool-calling speed | Compact Tier Models (Gemini Flash, Claude Haiku, GPT-4o-mini) | Parsing unstructured inputs, running repetitive API lookups, preliminary draft generation |
| **The Verifier / Critic** | High adversarial factuality, deterministic schema scoring | Specialized Validator / Fine-Tuned Small Model (Llama-Guard, Mistral NeMo) | Post-generation safety screening, hallucination cross-examination, PII redaction |

---

### [Pattern 21: Context Window Management: Working vs. Short-Term vs. Long-Term Memory](./21-tiered-memory-semantic-context/)

A structured comparison of how context and memory transition across temporal boundaries:

```mermaid
flowchart LR
    subgraph WMem ["1. Working Memory (Seconds)"]
        ActiveTokens["Active Attention Window"]
        KVBuffer["KV Cache Buffer"]
        ScratchpadTokens["Current Turn Scratchpad"]
    end

    subgraph SMem ["2. Short-Term Memory (Minutes / Session)"]
        SlidingWindow["Sliding Turn History"]
        CompactState["Auto-Compacted Checkpoints"]
        SessionVars["Session Key-Value State"]
    end

    subgraph LMem ["3. Long-Term Memory (Days / Months / Years)"]
        VectorDB["Vector Database (Semantic Embeddings)"]
        Graphiti["Temporal Knowledge Graph (Facts & Invalidation)"]
        UserArchive["Cold Storage User Profiles"]
    end

    WMem -- "Turn Ends: Compress & Prune" --> SMem
    SMem -- "Session Ends: Extract Entities & Consolidate" --> LMem
    LMem -. "Semantic Retrieval & Entity Injection" .-> WMem
```

| Memory Tier | Retention Duration | Storage Substrate | Retrieval Latency | Cost Profile | Compaction & Eviction Strategy |
|---|---|---|---|---|---|
| **Working Memory** | Single execution step (1–60 seconds) | Model Attention Context (RAM / GPU VRAM) | $0$ ms (in-context) | Highest (billed on every forward pass) | Aggressive pruning; discard raw tool outputs after observation extraction. |
| **Short-Term Memory** | Active session / conversation (minutes to hours) | In-memory key-value store (Redis, DynamoDB, SQLite) | $5 - 25$ ms | Low | Sliding window with automated recursive LLM summarization. |
| **Long-Term Memory** | Cross-session / persistent (months to years) | Vector DB (Pinecone, Qdrant) + Knowledge Graph (Zep, Neo4j) | $50 - 250$ ms | Very Low (storage cost only until retrieved) | Entity extraction, importance decay scoring, and temporal invalidation. |

---

### [Pattern 22: Human-in-the-Loop Feedback & Learning Loops](./22-feedback-learning-loops/)

Production agents do not improve in a vacuum. A mature enterprise architecture implements **closed feedback loops** where human corrections, approvals, and rejections actively update agent behavior.

```mermaid
flowchart TD
    ActionProposed["Agent Proposes Action (Tier 3 Risk)"] --> Gate{"Policy Checkpoint"}
    Gate -- "Exceeds Autonomy Threshold" --> ApprovalUI["Human Reviewer Dashboard (Slack / Web Card)"]
    ApprovalUI -- "1-Click Approve" --> CommitAction["Execute Action & Commit"]
    ApprovalUI -- "Human Edits Draft" --> DiffEngine["Capture Semantic Diff & Correction"]
    ApprovalUI -- "Human Rejects" --> RejectAction["Rollback Transaction (Saga Compensate)"]

    DiffEngine --> EvalStore[("Enterprise Golden Dataset / Regression Suite")]
    EvalStore --> FineTune["Weekly Prompt / Few-Shot Update & Skill Refinement"]
    FineTune -. "Deployed to Next Version" .-> ActionProposed
```

* **Dual Benefit:** Human-in-the-loop is not just a risk mitigation guardrail; it is the **primary data generation engine** for continuous agent improvement.
* **Golden Task Harvesting:** Every human correction to an agent's draft is automatically sanitized, anonymized, and committed to the golden regression evaluation suite.

---

## The Enterprise Decision Matrix: Choosing the Right Option

Before choosing an architectural pattern, answering these **5 mandatory qualification questions** prevents over-engineering and aligns technology with business risk.

```mermaid
flowchart TD
    Q1{"Q1: Are the execution steps fixed & known in advance?"}
    Q1 -- "Yes (100% Deterministic)" --> P_Chain["Use Pattern 01: Prompt Chaining / Code Pipeline"]
    Q1 -- "No (Dynamic)" --> Q2{"Q2: What is the financial / clinical cost of a mistake?"}
    
    Q2 -- "High / Irreversible (Money, Delete, Health)" --> P_HITL["Must Gate with Pattern 10: HITL + Pattern 14: Action-Selector"]
    Q2 -- "Low / Informational" --> Q3{"Q3: Does the task require multiple distinct systems (>15 tools)?"}
    
    Q3 -- "Yes (Multi-Domain)" --> Q4{"Q4: Are the systems within one team or across org boundaries?"}
    Q3 -- "No (Single Domain)" --> P_ReAct["Use Pattern 04: Tool Use & ReAct / Pattern 05: Planning"]
    
    Q4 -- "Across Teams / Vendors" --> P_A2A["Use Pattern 07: Multi-Agent with A2A Protocol"]
    Q4 -- "Same Codebase / Microservice" --> P_SubAgent["Use Pattern 16: Ephemeral Sub-Agents with MCP Tools"]
    
    P_A2A --> Q5{"Q5: Does the task take longer than 60 seconds?"}
    P_SubAgent --> Q5
    P_ReAct --> Q5
    P_Chain --> Q5
    
    Q5 -- "Yes (Minutes / Hours)" --> P_Durable["Must Enforce Pattern 12: Durable Checkpoint-Resume + Pattern 15: Planner-Worker"]
    Q5 -- "No (Sub-minute)" --> P_Standard["Standard Synchronous Execution with Token Budgets"]
```

### The 5 Architecture Qualification Questions

#### Question 1: Are the execution steps and decision logic known in advance?
* **If Yes:** Stop. Do not build an autonomous agent. Build a **deterministic pipeline (Pattern 01)** or hardcoded state machine with bounded LLM extraction steps.
* **If No:** Use an **agentic loop (Pattern 04)** or **Plan-and-Execute (Pattern 05)** with runtime tool selection.

#### Question 2: What is the maximum business, legal, or financial blast radius of an incorrect action?
* **If High (Irreversible mutations, wire transfers, patient record updates):** Require **Risk-Tiered Governance (Pattern 10)**, **Action-Selector decoupling (Pattern 14)**, and **Judge-Gated validation (Pattern 18)**.
* **If Low (Read-only search, drafting internal copy):** Allow higher autonomous freedom with fast cascade routing.

#### Question 3: Does the task require more than 15 tools or span conflicting security domains?
* **If Yes:** Do not use a monolithic single agent. Partition cognition across **Supervisor Orchestrator (Pattern 07)**, **Planner-Worker Separation (Pattern 15)**, or **Sub-Agent Spawning (Pattern 16)**.
* **If No:** Keep a single focused agent with native MCP tools to avoid multi-agent coordination overhead.

#### Question 4: Is collaboration occurring across organizational/vendor boundaries or within a single codebase?
* **If Cross-Organization / Cross-Team:** Adopt the **Agent-to-Agent Protocol (A2A)** with signed Agent Cards and OAuth2 tokens.
* **If Same Codebase:** Use internal function calls or framework sub-agents; A2A introduces unnecessary network serialization latency.

#### Question 5: Does task completion require more than 60 seconds or span multiple user sessions?
* **If Yes:** You must implement **Durable Execution & Checkpointing (Pattern 12)** and **Tiered Memory (Pattern 21)**. Synchronous HTTP connections will drop and crash long-running state.
* **If No:** Use lightweight, in-memory working context with streaming tokens and strict timeouts.

---

### Comparative Evaluation Matrix Across All Architectural Paradigms

| Architectural Pattern | Latency Profile | Cost Multiplier | Failure Mode Risk | Enterprise Security Posture | Best Starting Archetype |
|---|---|---|---|---|---|
| **01. Prompt Chaining** | Fast (p95 < 3s) | Lowest ($1.0	imes$ baseline) | Step failure cascades if unhandled | High (Deterministic gates at every step) | Batch data onboarding, document extraction |
| **02. Routing** | Ultra-Fast (< 500ms) | Low ($0.3 - 0.5	imes$ baseline) | Misclassification of edge intents | High (Fallback defaults on low confidence) | Omnichannel support intake, multi-tier SLAs |
| **03. Parallelization** | Concurrent (< 4s total) | Moderate ($n 	imes$ workers) | Straggler workers delaying aggregator | Medium (Parallel data leakage risks) | Multi-angle risk review, localized marketing |
| **04. Tool Use & ReAct** | Interactive (2–6s) | Moderate ($1.5 - 2.5	imes$) | Infinite loop on unclear tool output | High (Requires strict MCP schema checks) | Live operational queries, CRM updates |
| **05. Planning (Plan-and-Execute)** | Deliberate (5–12s) | Moderate ($2.0 - 3.0	imes$) | Infeasible plan generation | High (Draft-Preview-Approve checkpoints) | Supply chain recovery, audit preparation |
| **06. Reflection / Evaluator** | Iterative (4–10s) | Moderate ($2.0 - 4.0	imes$) | Diminishing return over-editing | High (Objective rubric scoring) | Legal contracts, code generation, clinical appeals |
| **07. Multi-Agent Orchestrator** | High (6–18s) | High ($2.5 - 5.0	imes$) | Supervisor bottleneck / ping-ponging | High (Isolated domain tokens & contracts) | M&A due diligence, multidisciplinary healthcare |
| **13. Inversion of Control (IoC)** | Bounded by Harness | Optimized via Budgets | Minimal (Harness terminates rogue runs) | Highest (Zero model control of host/auth) | Regulated banking & clinical control planes |
| **14. Action-Selector** | Instant Validation | Low | Format mismatch if schema rejects | Highest (Provable prompt-injection immunity) | Financial transactions, database mutations |
| **15. Planner-Worker** | Asynchronous | Optimized ($60\%$ token savings) | Planner-worker context misalignment | High (Pruned summaries only to planner) | Multi-hour code migrations, regulatory audits |
| **16. Sub-Agent Spawning** | Isolated Parallel | Low to Moderate | Orphaned child workspaces if unpruned | High (Ephemeral sandbox destruction) | Dependency vulnerability auditing, web research |
| **17. Parallel Tools (Map-Reduce)** | Sub-second per branch | Scales with dataset size | Reducer context overflow on large fan-in | Medium (Requires worker egress limits) | Bulk document processing, portfolio screening |
| **18. Judge-Gated Exchange** | Moderate (+500ms gate) | Low additional check cost | Judge false-rejection of subtle findings | Highest (Zero cross-agent hallucination) | Forensic fraud detection, oncology boards |
| **19. Budget-Aware Routing** | Dynamic | Lowest Guaranteed Ceiling | Premature task abort if budget too tight | High (Enforces deterministic spend limits) | SaaS multi-tenant enterprise agent platforms |
| **20. Multi-Model Orchestration** | Balanced | Cost-Optimal ($40-60\%$ lift) | Schema incompatibility across providers | High (Provider diversity prevents outages) | Complex code generation and architectural synthesis |

---

## 52-Week Enterprise Implementation Curriculum

This systematic 52-week curriculum guides enterprise architecture, data, and platform teams through a structured journey from basic deterministic outputs to full autonomous production control planes.

```mermaid
timeline
    title 52-Week Enterprise Agentic AI Roadmap
    Quarter 1 (Weeks 01-13) : Foundations, Tool Calling & Model Context Protocol (MCP) : Deterministic Outputs : Native Tools : MCP Server/Client
    Quarter 2 (Weeks 14-26) : Agentic RAG, Knowledge Graphs & Enterprise Memory : CRAG & Self-RAG : GraphRAG : Temporal & Episodic Memory
    Quarter 3 (Weeks 27-39) : Multi-Agent Systems & Enterprise Orchestration : Prompt Chaining : Supervisor Graphs : Agent-to-Agent (A2A) Protocols
    Quarter 4 (Weeks 40-52) : Guardrails, FinOps, Evaluation & Production Scale : Dual Guardrails : LLM-as-a-Judge : Durable Checkpoints & Control Plane
```

### Foundations, Tool Use & Model Context Protocol (MCP)

| Week | Industry | Problem Statement & The Opportunity | Business Capabilities Enabled | AI Agent Pattern Reference Name |
| :--- | :--- | :--- | :--- | :--- |
| **01** | **Retail** | Unstructured customer return comments hide batch defects; automating triage cuts defective inventory write-offs by 18%. | Reverse Logistics Triage, SKU Defect Detection, Supplier Quality Scoring | Deterministic Structured Outputs (`response_schema`) |
| **02** | **Banking** | Static fee tables cause 40% digital onboarding abandonment; stateful advisory boosts account completion by 30%. | Digital Onboarding, Product Suitability Matching, Audit Session Persistence | Stateful Multi-Turn Conversational Memory |
| **03** | **FinTech** | Manual cross-system payout debugging takes hours; automated ledger/KYC tool lookups drop MTTR to 45 seconds. | Payment Exception Handling, Ledger Reconciliation, Webhook Diagnostics | Native Function Calling (`tools`) |
| **04** | **Insurance** | Manual property hazard checks bottleneck underwriters; autonomous multi-step verification speeds triage by 5x. | Automated Risk Triage, Hazard Verification, Underwriting Pre-Screening | Explicit ReAct Loop (`Thought -> Action -> Observation`) |
| **05** | **FinTech** | Compliance teams miss real-time regulatory bulletins; grounded web scanning eliminates manual tracking and hallucinated links. | Regulatory Horizon Scanning, Change Management, Verified Citation Grounding | Search-Grounded Verification Agent |
| **06** | **Services** | Routing L1 helpdesk resets to heavy models wastes compute; tiered routing cuts inference costs by 80% while meeting P1 SLAs. | Intelligent Ticket Triage, SLA Governance, Model FinOps Routing | Dual-Model Complexity Router (`flash-lite` + `flash`) |
| **07** | **Banking** | Treasury analysts spend days reconciling settlement CSV breaks; sandboxed code generation automates discrepancy math in seconds. | Nostro/Vostro Reconciliation, Exception Calculation, Automated Financial Scripting | Sandboxed Code-Execution Agent |
| **08** | **Insurance** | Auto damage photo backlog delays claims by 5 days; multimodal visual appraisal generates line-item estimates in 10 seconds. | First Notice of Loss (FNOL) Triage, Visual Damage Appraisal, Parts Pricing Lookup | Multimodal Vision-to-Tool Agent |
| **09** | **Healthcare** | Evening EHR charting causes severe physician burnout; ambient audio extraction recovers 2 hours daily via instant SOAP notes. | Clinical Documentation Improvement (CDI), ICD-10 Coding Assist, FHIR Ingestion | Multimodal Audio-to-Structured-Schema Agent |
| **10** | **Retail** | Manual store aisle audits miss stockouts; long-context video perception boosts on-shelf availability by 4%. | Planogram Compliance, Visual Merchandising Audit, Store Replenishment Alerts | Long-Context Temporal Video Perception Agent |
| **11** | **Healthcare** | Legacy EHR silos block safe AI access; wrapping patient vitals and allergies in MCP standardizes clinical tool interoperability. | Clinical Data Interoperability, Standardized Tool Exposure, Drug-Allergy Checking | Model Context Protocol (MCP) Server (`stdio`) |
| **12** | **Retail** | Disconnected inventory databases and vendor files delay reorders; an MCP Host bridges SQLite stock and file systems automatically. | Automated Inventory Replenishment, Purchase Order Drafting, Multi-System Orchestration | Dynamic Multi-Server MCP Client Host |
| **13** | **FinTech** | Preparing AML Suspicious Activity Reports takes 3 hours per alert; unifying MCP ledgers and web screening cuts prep to 3 minutes. | AML Case Investigation, Adverse Media Screening, Regulatory SAR Filing | Composite Tool + Grounding + Schema Copilot |

### Agentic RAG, Knowledge Graphs & Enterprise Memory

| Week | Industry | Problem Statement & The Opportunity | Business Capabilities Enabled | AI Agent Pattern Reference Name |
| :--- | :--- | :--- | :--- | :--- |
| **14** | **Insurance** | Naive text splitting breaks policy exclusion clauses; semantic boundary chunking prevents costly coverage misinterpretations. | Policy Document Ingestion, Legal Clause Preservation, High-Precision Indexing | Agentic Semantic Boundary Chunker |
| **15** | **Retail** | Keyword search fails on nuanced shopper style prompts; self-querying metadata extraction lifts e-commerce conversion by 12%. | Conversational Commerce, Dynamic Attribute Extraction, Catalog Discovery | Self-Querying Metadata Filter RAG |
| **16** | **Healthcare** | Outdated local hospital protocols risk patient safety; grading retrieved chunks with web fallback ensures current clinical guidance. | Clinical Decision Support (CDS), Evidence Relevance Grading, Literature Fallback | Corrective RAG (CRAG) |
| **17** | **Banking** | Unverified AI claims violate wealth management rules; self-reflection loops verify every sentence against fund prospectuses. | Fiduciary Compliance Review, Hallucination Prevention, Strict Source Attribution | Self-Reflective RAG (Self-RAG) |
| **18** | **Services** | Vector search misses exact legal statute numbers; combining BM25 lexical search with dense embeddings optimizes precedent discovery. | Legal Discovery, Contract Clause Retrieval, Cross-Encoder Reranking | Hybrid Lexical-Vector Reranking RAG |
| **19** | **FinTech** | Shell-company ownership rings hide in raw registry text; automated entity-relation extraction maps beneficial ownership graphs. | Ultimate Beneficial Owner (UBO) Discovery, Entity Resolution, AML Network Mapping | Knowledge Graph Triple Extractor |
| **20** | **Retail** | Tier-2 supplier shutdowns cause blind SKU delays; natural-language-to-graph traversal quantifies downstream revenue at risk instantly. | Multi-Tier Supply Chain Visibility, Blast-Radius Impact Analysis, Risk Mitigation | GraphRAG (Cypher/Network Traversal Agent) |
| **21** | **Banking** | Branch leaders wait days for BI SQL reports; self-correcting SQL generation democratizes instant deposit and delinquency analytics. | Self-Service Financial BI, Autonomous Schema Introspection, Syntax Error Recovery | Self-Correcting Text-to-SQL Loop |
| **22** | **Retail** | Associates forget VIP shopper sizing and past return frustrations; dual memory lifts repeat luxury clienteling spend by 22%. | VIP Clienteling Personalization, Long-Term Preference Profiling, Interaction History | Dual Episodic & Semantic Memory Architecture |
| **23** | **Services** | Re-indexing massive 400-page client RFPs wastes tokens; pinning full discovery repositories in cache slashes query latency and cost by 75%. | Enterprise Bid Management, RFP Compliance Matrix Generation, Inference FinOps | Long-Context Prefix Caching Agent |
| **24** | **FinTech** | Key unit economics hide inside pitch deck bar charts; visual slide indexing unlocks rapid M&A due diligence across PDF decks. | Investment Due Diligence, Visual Chart & Table Indexing, Financial Benchmarking | Multimodal Vision RAG |
| **25** | **Healthcare** | Months of noisy wearable telemetry overwhelm care nurses; nightly memory compaction distills 90 days of logs into a 1-page brief. | Remote Patient Monitoring (RPM), Longitudinal Summarization, Physician Handoff | Background Memory Consolidation & Pruning Loop |
| **26** | **Insurance** | Underwriters juggle disconnected PDFs, broker networks, and loss tables; a unified router synthesizes all three in one query. | Commercial Lines Underwriting, Multi-Source Risk Synthesis, Holistic Exposure View | Unified Vector + GraphRAG + SQL Router |

### Multi-Agent Systems & Enterprise Orchestration

| Week | Industry | Problem Statement & The Opportunity | Business Capabilities Enabled | AI Agent Pattern Reference Name |
| :--- | :--- | :--- | :--- | :--- |
| **27** | **Retail** | Manual handoffs delay seasonal product launches by weeks; chained specialist agents generate localized omnichannel copy in 60 seconds. | Product Information Management (PIM), SEO Copywriting, Multi-Region Localization | Sequential Prompt-Chaining Pipeline |
| **28** | **Services** | Ambiguous client SOWs cause project scope creep; decomposing specs into estimated agile epics accelerates delivery kickoff. | Technical Project Scoping, Agile Backlog Generation, Effort Estimation | Planner-Executor Hierarchical Pattern |
| **29** | **Banking** | Translating legacy credit policies into tested code takes weeks; automated test-critique loops deliver 100% verified scoring rules. | Credit Policy Automation, Automated Unit Test Generation, Code Verification | Generator-Critic Reflection Loop |
| **30** | **Insurance** | Sequential peril reviews slow commercial quotes; parallel Fire, Flood, and Solvency sub-agents issue binding quotes 3x faster. | Multi-Peril Risk Assessment, Concurrent Underwriting, Automated Quote Aggregation | Parallel Fan-Out / Map-Reduce Orchestration |
| **31** | **Healthcare** | Uncoordinated Pharmacy, PT, and Billing sign-offs delay hospital discharges; a Supervisor agent orchestrates real-time bed clearance. | Inpatient Care Coordination, Discharge Bottleneck Resolution, Bed Turnaround Ops | Centralized Supervisor State Graph |
| **32** | **FinTech** | Investment committees suffer from confirmation bias; structured Bull vs. Bear agent debate produces balanced, risk-weighted memos. | Investment Committee Governance, Adversarial Risk Analysis, Thesis Synthesis | Multi-Agent Adversarial Debate & Judge |
| **33** | **Banking** | Autonomous agents cannot legally bind high-value commercial loans; stateful execution pauses enforce human maker-checker sign-off. | Credit Approval Governance, Maker-Checker Compliance, Stateful Checkpointing | Human-in-the-Loop (HITL) Interrupt Graph |
| **34** | **Services** | Legacy framework migrations burn thousands of consulting hours; cyclic compile-and-repair loops automate 60% of code refactoring. | Legacy Application Modernization, Automated Dependency Upgrades, Self-Healing Builds | Cyclic State Machine with Compiler Feedback |
| **35** | **Retail** | Customers hate repeating order details across support transfers; decentralized context handoffs unify Orders, Refunds, and Styling. | Omnichannel Contact Center, Warm Context Transfer, Customer Retention | Decentralized Swarm Handoff Pattern |
| **36** | **Healthcare** | Manual Prior Authorization back-and-forth delays care by 14 days; cross-system agent negotiation resolves medical necessity in minutes. | Utilization Management, Automated Prior Authorization, Payer-Provider Interop | Agent-to-Agent (A2A) JSON-RPC Protocol |
| **37** | **FinTech** | Siloed war-room chats prolong payment gateway outages; a shared blackboard lets SRE, DB, and Comms agents isolate root causes together. | Major Incident Management, Collaborative Root-Cause Triage, Automated Status Comms | Shared Blackboard Collaborative Architecture |
| **38** | **Insurance** | Hurricane claim surges crash API rate limits; a priority token-bucket governor queues emergency FNOL claims with zero 429 errors. | Catastrophe Claims Surge Management, API Quota Governance, Priority Triage Queuing | Token-Bucket Rate Governor & Priority Queue |
| **39** | **Services** | Consulting partners spend 40 hours building transformation proposals; a multi-agent crew generates architecture decks in 5 minutes. | Pre-Sales Solution Architecture, Proposal Automation, Executive Slide Generation | Multi-Agent Role Crew with Document Compiler |

### Enterprise Guardrails, FinOps, Evaluation & Production Scale

| Week | Industry | Problem Statement & The Opportunity | Business Capabilities Enabled | AI Agent Pattern Reference Name |
| :--- | :--- | :--- | :--- | :--- |
| **40** | **Banking** | Regulators reject black-box credit AI; OpenTelemetry span tracing provides full audit lineage of every prompt and tool call. | Model Risk Management (MRM), Fiduciary Audit Lineage, Latency Observability | OpenTelemetry Instrumentation & Span Tracing |
| **41** | **Healthcare** | Clinical leaders cannot deploy unverified triage bots; automated golden-dataset grading proves 100% dosage and protocol faithfulness. | Clinical AI Safety Validation, Automated Regression Benchmarking, Faithfulness Scoring | LLM-as-a-Judge Evaluation Pipeline |
| **42** | **Retail** | Prompt-injection attackers trick retail bots into issuing 99% discounts; pre-flight guardrail classifiers block promo abuse in 120ms. | Brand & Margin Protection, Adversarial Jailbreak Defense, Policy Enforcement | Dual Input/Output Guardrail Proxy |
| **43** | **Healthcare** | Cloud APIs cannot receive raw patient PHI under HIPAA; local PII scrubbing anonymizes data on-premise before cloud inference. | HIPAA Privacy Compliance, Local PHI De-Identification, Token Re-Hydration | Zero-Trust Local PII Scrubbing Middleware |
| **44** | **Retail** | Black Friday order status floods spike latency and API usage; vector semantic caching deflects 65% of repeat queries in 6ms at $0 cost. | Peak Traffic Resiliency, Inference FinOps Optimization, Sub-10ms Response Caching | Vector Similarity Semantic Cache Proxy |
| **45** | **Banking** | Data-residency rules forbid cloud processing of raw account PII; sovereign routing splits sensitive queries to local models and research to cloud. | Data Sovereignty Compliance, Air-Gapped Failover, Hybrid Cloud Orchestration | Hybrid Cloud-to-Local Sovereign Router |
| **46** | **Insurance** | Brokers waste hours re-keying ACORD PDFs into legacy portals without APIs; headless visual browser agents automate form entry end-to-end. | Legacy Carrier Portal RPA, ACORD Form Extraction, Straight-Through Processing | Multimodal Headless Browser Automation Agent |
| **47** | **FinTech** | Merchants lose 70% of chargebacks by missing dispute deadlines; webhook-triggered agents compile shipping and auth rebuttal packets automatically. | Chargeback Representment, Automated Evidence Packaging, Merchant Revenue Recovery | Event-Driven Webhook Autonomous Worker |
| **48** | **Retail** | High-consideration shoppers want natural spoken styling advice; low-latency bi-directional voice streaming enables interruptible voice commerce. | Conversational Voice Concierge, Hands-Free Catalog Discovery, VIP Accessibility | Real-Time Bi-Directional Multimodal Live Agent |
| **49** | **Services** | Proprietary client file formats break standard ETL pipelines; meta-agents write, sandbox-test, and register custom Python parsers on the fly. | Automated Client Data Onboarding, Dynamic Tool Synthesis, Self-Healing ETL | Self-Evolving Meta-Tool Creator Agent |
| **50** | **FinTech** | Long-running M&A research jobs lose progress on network drops; durable SQLite DAG checkpointing guarantees crash-resilient resumption. | Institutional M&A Due Diligence, Fault-Tolerant Batch Execution, State Recovery | Durable Checkpointed DAG Worker Queue |
| **51** | **Insurance** | InsurTechs struggle to productize notebook agents for mobile apps; distroless containers on serverless free tiers deliver auto-scaling REST APIs. | AI Microservice Productization, OpenAPI Contract Publishing, Zero-Cost Auto-Scaling | Containerized Serverless Agent Microservice |
| **52** | **Enterprise** | Fragmented departmental bots create shadow AI risk; a unified control plane governs MCP tools, GraphRAG, PII guardrails, and telemetry. | Enterprise AI Governance, Multi-Agent Control Plane, Standardized Reference Platform | Governed Enterprise Agentic Reference Architecture |

---

## Adoption Sequence & Architectural Reference Catalog

**P0: Safety + Tools → P1: Reasoning / Planning / Orchestration / Reliability → P2: RAG / Memory / Eval → P3: Multi-Agent → P4: Advanced**

### P0: Safety (Must Have — Patterns [10](./10-human-in-the-loop-governance/) & [11](./11-guardrails-policy-as-code/))

- **Human-in-the-Loop** — Gate irreversible or high-risk actions behind explicit human approval.
  - Ref: [Constitutional AI, arXiv:2212.08073](https://arxiv.org/abs/2212.08073)
- **Risk-Tiered Autonomy** — Scale agent freedom to action risk (read < write < spend/delete).
  - Ref: [AgentDojo, arXiv:2406.13352](https://arxiv.org/abs/2406.13352)
- **Least-Privilege Tooling + Identity Propagation + Secrets Isolation** — Agents act only with the caller's scoped identity; secrets never enter model context.
  - Ref: [Defeating Prompt Injections by Design (CaMeL), arXiv:2503.18813](https://arxiv.org/abs/2503.18813)
- **Sandboxed Execution & Runtime Isolation** — Execute untrusted code, shell commands, and browser sessions inside isolated containers/microVMs with strict filesystem and network egress boundaries.
  - Ref: [SWE-agent, arXiv:2405.15793](https://arxiv.org/abs/2405.15793)
  - Ref: [OSWorld, arXiv:2404.07972](https://arxiv.org/abs/2404.07972)
- **Policy-as-Code + Guardrails** — Enforce rules outside the prompt, in programmable and testable rails.
  - Ref: [NeMo Guardrails, arXiv:2310.10501](https://arxiv.org/abs/2310.10501)
  - Ref: [Llama Guard, arXiv:2312.06674](https://arxiv.org/abs/2312.06674)
- **Prompt-Injection Defense** — Treat all retrieved/tool content as untrusted data, never as instructions.
  - Ref: [Indirect Prompt Injection, arXiv:2302.12173](https://arxiv.org/abs/2302.12173)
  - Ref: [The Instruction Hierarchy, arXiv:2404.13208](https://arxiv.org/abs/2404.13208)
  - Ref: [Spotlighting, arXiv:2403.14720](https://arxiv.org/abs/2403.14720)
- **Audit Trace** — Log every decision, tool call, and approval for replay and forensics.

### P0: Tools (Patterns [04](./04-tool-use-react/) & [12](./12-durable-execution-computer-use/))

- **Tool Use** — Let the model call external APIs/functions to act and fetch facts.
  - Ref: [Toolformer, arXiv:2302.04761](https://arxiv.org/abs/2302.04761)
  - Ref: [Gorilla, arXiv:2305.15334](https://arxiv.org/abs/2305.15334)
  - Ref: [ToolLLM, arXiv:2307.16789](https://arxiv.org/abs/2307.16789)
- **CodeAct** — Use executable code as the unified action space.
  - Ref: [CodeAct, arXiv:2402.01030](https://arxiv.org/abs/2402.01030)
- **Agent-Computer Interface (ACI) + Computer Use** — Design token-efficient, ergonomic action/observation wrappers (or GUI/browser automation) tailored to how models perceive state and recover from errors.
  - Ref: [SWE-agent (ACI), arXiv:2405.15793](https://arxiv.org/abs/2405.15793)
  - Ref: [OSWorld, arXiv:2404.07972](https://arxiv.org/abs/2404.07972)
  - Ref: [WebArena, arXiv:2307.13854](https://arxiv.org/abs/2307.13854)
- **Parallel Function Calling** — Run independent tool calls concurrently to cut latency.
  - Ref: [LLMCompiler, arXiv:2312.04511](https://arxiv.org/abs/2312.04511)
- **Contract-Grounded + Structured Output + Read-Validate-Write-Verify** — Validate schemas before and after every side-effecting call.
  - Ref: [CRITIC, arXiv:2305.11738](https://arxiv.org/abs/2305.11738)
- **MCP + A2A** — Standard protocols for tool access (MCP) and agent-to-agent interop (A2A).
  - Ref: [Model Context Protocol spec](https://modelcontextprotocol.io)
  - Ref: [A2A Protocol spec](https://a2a-protocol.org)

### P1: Core Reasoning (Patterns [04](./04-tool-use-react/) & [06](./06-reflection-evaluator-optimizer/))

- **ReAct** — Interleave reasoning with tool actions and observations.
  - Ref: [arXiv:2210.03629](https://arxiv.org/abs/2210.03629)
- **Inference-Time Scaling / Test-Time Compute** — Allocate dynamic thinking budgets, search, and verification at inference time based on task difficulty rather than relying solely on larger pre-trained models.
  - Ref: [Scaling LLM Test-Time Compute, arXiv:2408.03314](https://arxiv.org/abs/2408.03314)
  - Ref: [DeepSeek-R1, arXiv:2501.12948](https://arxiv.org/abs/2501.12948)
  - Ref: [s1: Simple Test-Time Scaling, arXiv:2501.19393](https://arxiv.org/abs/2501.19393)
- **Self-Ask** — Decompose a question into sub-questions answered one at a time.
  - Ref: [arXiv:2210.03350](https://arxiv.org/abs/2210.03350)
- **Self-Consistency** — Sample multiple reasoning paths and take the majority answer.
  - Ref: [arXiv:2203.11171](https://arxiv.org/abs/2203.11171)
- **Self-Refine** — Generate, critique, and revise with the same model.
  - Ref: [arXiv:2303.17651](https://arxiv.org/abs/2303.17651)
- **Reflexion** — Store verbal lessons from failures to improve the next attempt.
  - Ref: [arXiv:2303.11366](https://arxiv.org/abs/2303.11366)
- **Self-Debug** — Use execution feedback to repair generated code.
  - Ref: [arXiv:2304.05128](https://arxiv.org/abs/2304.05128)
- **Tree of Thoughts** — Explore and backtrack across branching reasoning paths.
  - Ref: [arXiv:2305.10601](https://arxiv.org/abs/2305.10601)
- **Graph of Thoughts** — Merge, refine, and reuse thoughts as a graph.
  - Ref: [arXiv:2308.09687](https://arxiv.org/abs/2308.09687)
- **Evidence-Grounded + Stop-When-Sufficient + Ask-Before-Assuming** — Cite evidence, halt when enough, and clarify ambiguity instead of guessing.

### P1: Planning (Pattern [05](./05-planning/))

- **Plan-and-Execute / Plan-and-Solve** — Plan first, then execute steps, replanning only on failure.
  - Ref: [Plan-and-Solve, arXiv:2305.04091](https://arxiv.org/abs/2305.04091)
  - Ref: [ReWOO, arXiv:2305.18323](https://arxiv.org/abs/2305.18323)
- **Hierarchical Decomposition (Least-to-Most)** — Break a hard task into ordered, simpler subtasks.
  - Ref: [Least-to-Most, arXiv:2205.10625](https://arxiv.org/abs/2205.10625)
  - Ref: [Chain-of-Thought, arXiv:2201.11903](https://arxiv.org/abs/2201.11903)
- **Dependency-Aware / Symbolic Planning** — Offload planning to a classical planner for validity guarantees.
  - Ref: [LLM+P, arXiv:2304.11477](https://arxiv.org/abs/2304.11477)
  - Ref: [LLM-Modulo, arXiv:2402.01817](https://arxiv.org/abs/2402.01817)
- **Parallel Planning** — Compile a task DAG and run independent steps concurrently.
  - Ref: [LLMCompiler, arXiv:2312.04511](https://arxiv.org/abs/2312.04511)
- **Plan Validation + Precondition-Action-Postcondition + Draft-Preview-Approve-Commit** — Check feasibility before acting and preview before committing.
  - Ref: [SayCan, arXiv:2204.01691](https://arxiv.org/abs/2204.01691)

### P1: Orchestration (Patterns [01](./01-prompt-chaining/), [02](./02-routing/), [03](./03-parallelization/), [06](./06-reflection-evaluator-optimizer/), [07](./07-multi-agent-orchestrator/), [08](./08-agentic-rag-deep-research/), [12](./12-durable-execution-computer-use/))

- **Deterministic Workflow with Agentic Steps** — Fixed control flow, with LLM judgment only inside bounded nodes.
  - Ref: [Anthropic, Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)
- **Prompt Chaining & Routing** — Sequence narrow LLM steps with programmatic gates, or classify inputs up front to dispatch to specialized prompts/models.
  - Ref: [Anthropic, Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)
- **Supervisor Orchestrator** — One coordinator routes work to specialist workers.
  - Ref: [AutoGen, arXiv:2308.08155](https://arxiv.org/abs/2308.08155)
  - Ref: [Magentic-One, arXiv:2411.04468](https://arxiv.org/abs/2411.04468)
- **Evaluator-Optimizer** — A generator and a separate evaluator loop until criteria pass.
  - Ref: [Self-Refine, arXiv:2303.17651](https://arxiv.org/abs/2303.17651)
- **Fan-Out / Fan-In (Sectioning & Voting)** — Run parallel workers on independent subtasks or ensemble perspectives and aggregate results.
  - Ref: [Mixture-of-Agents, arXiv:2406.04692](https://arxiv.org/abs/2406.04692)
- **Iterative Deep Research (Scope-Plan-Search-Critique-Synthesize)** — Multi-step investigative loop that decomposes open-ended queries, executes parallel retrieval/browsing, verifies coverage gaps, and synthesizes cited reports.
  - Ref: [BrowseComp, arXiv:2504.12516](https://arxiv.org/abs/2504.12516)
  - Ref: [Agentic RAG Survey, arXiv:2501.09136](https://arxiv.org/abs/2501.09136)
- **Event-Driven + Queue + Durable + Checkpoint-Resume** — Persist state and progress artifacts across sessions so long-running tasks survive crashes, context resets, and human waits.
  - Ref: [MemGPT, arXiv:2310.08560](https://arxiv.org/abs/2310.08560)
- **Saga / Compensation + Human Escalation** — Undo partial side-effects on failure and escalate to a human.

### P1: Reliability (Patterns [02](./02-routing/), [11](./11-guardrails-policy-as-code/), [12](./12-durable-execution-computer-use/))

- **Timeouts, Retry Classification, Backoff/Jitter, Circuit Breaker, Idempotency, Durable Replay, Health Checks** — Standard distributed-systems hygiene applied to agent loops.
- **Hard Operational Budgets & Loop Breakers** — Enforce strict caps on steps, wall-clock time, token spend, and repeated identical tool calls to prevent runaway loops.
- **Fallback / Cascade Routing** — Try cheap models first and escalate only when needed.
  - Ref: [FrugalGPT, arXiv:2305.05176](https://arxiv.org/abs/2305.05176)
  - Ref: [RouteLLM, arXiv:2406.18665](https://arxiv.org/abs/2406.18665)

### P2: RAG & Memory (Patterns [08](./08-agentic-rag-deep-research/) & [09](./09-memory-context-engineering/))

- **RAG** — Ground generation in retrieved documents.
  - Ref: [arXiv:2005.11401](https://arxiv.org/abs/2005.11401)
- **Agentic RAG / Self-RAG** — The model decides when to retrieve and critiques what it retrieved.
  - Ref: [Self-RAG, arXiv:2310.11511](https://arxiv.org/abs/2310.11511)
  - Ref: [Agentic RAG Survey, arXiv:2501.09136](https://arxiv.org/abs/2501.09136)
- **Corrective RAG** — Score retrieval quality and fall back to re-search when poor.
  - Ref: [arXiv:2401.15884](https://arxiv.org/abs/2401.15884)
- **GraphRAG** — Use knowledge graphs for multi-hop and global questions.
  - Ref: [GraphRAG, arXiv:2404.16130](https://arxiv.org/abs/2404.16130)
  - Ref: [HippoRAG, arXiv:2405.14831](https://arxiv.org/abs/2405.14831)
  - Ref: [LightRAG, arXiv:2410.05779](https://arxiv.org/abs/2410.05779)
- **Contextual Retrieval + Hybrid Search + Parent-Child + Query Transformation (`HyDE`) + Reranking** — Prepend chunk-specific context before indexing, index small children while returning parent sections, combine BM25 and dense retrieval, expand/rewrite queries, and rerank for precision.
  - Ref: [Anthropic, Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval)
  - Ref: [HyDE, arXiv:2212.10496](https://arxiv.org/abs/2212.10496)
  - Ref: [IRCoT, arXiv:2212.10509](https://arxiv.org/abs/2212.10509)
  - Ref: [Rewrite-Retrieve-Read, arXiv:2305.14283](https://arxiv.org/abs/2305.14283)
  - Ref: [RankGPT, arXiv:2304.09542](https://arxiv.org/abs/2304.09542)
- **Structured RAG (Text-to-SQL / Self-Querying) + Multimodal Vision RAG (`ColPali`) + Cache-Augmented Generation (CAG)** — Route numeric queries to SQL, index visual charts/PDFs natively via vision embeddings, and pin bounded static corpora (< 200k tokens) in long-context prefix caches.
  - Ref: [ColPali, arXiv:2407.01449](https://arxiv.org/abs/2407.01449)
  - Ref: [Don't Do RAG (CAG), arXiv:2412.15605](https://arxiv.org/abs/2412.15605)
- **Access-Controlled (Pre-Filtered ACL) + Provenance + Quarantine + Freshness** — Enforce ACLs inside the index at retrieval time, track sources, isolate untrusted content, and expire stale data.
- **Context Engineering + Isolation + Compaction + Working Memory** — Curate what enters the window and summarize or offload the rest.
  - Ref: [MemGPT, arXiv:2310.08560](https://arxiv.org/abs/2310.08560)
  - Ref: [Generative Agents, arXiv:2304.03442](https://arxiv.org/abs/2304.03442)
  - Ref: [Lost in the Middle, arXiv:2307.03172](https://arxiv.org/abs/2307.03172)
- **Episodic, Semantic & Temporal Graph Memory** — Extract, consolidate, and invalidate facts across sessions with temporal validity windows rather than appending raw transcripts.
  - Ref: [Zep (Temporal KG), arXiv:2501.13956](https://arxiv.org/abs/2501.13956)
  - Ref: [Mem0, arXiv:2504.19413](https://arxiv.org/abs/2504.19413)
- **Skill Library** — Store verified, reusable procedures the agent can retrieve and compose.
  - Ref: [Voyager, arXiv:2305.16291](https://arxiv.org/abs/2305.16291)

### P2: Evaluation (Applied Across All 12 Patterns)

- **Golden Tasks + Trace-Based Eval + Deterministic Verification** — Regression-test agents on fixed tasks, scoring trajectories and outcomes across multi-turn tool and environment interactions.
  - Ref: [SWE-bench, arXiv:2310.06770](https://arxiv.org/abs/2310.06770)
  - Ref: [τ-bench, arXiv:2406.12045](https://arxiv.org/abs/2406.12045)
  - Ref: [GAIA, arXiv:2311.12983](https://arxiv.org/abs/2311.12983)
  - Ref: [OSWorld, arXiv:2404.07972](https://arxiv.org/abs/2404.07972)
- **LLM-as-Judge** — Use a model to score outputs where rules can't, and calibrate against humans.
  - Ref: [G-Eval, arXiv:2303.16634](https://arxiv.org/abs/2303.16634)
  - Ref: [MT-Bench / LLM-as-a-Judge, arXiv:2306.05685](https://arxiv.org/abs/2306.05685)
- **Shadow / Canary + Versioning** — Roll out prompt, model, and tool changes gradually with fast rollback.

### P3: Multi-Agent (ONLY IF SCORECARD JUSTIFIES — Pattern [07](./07-multi-agent-orchestrator/))

- **Supervisor + Delegation with Typed Contracts** — Specialists receive typed tasks and return typed, verifiable results.
  - Ref: [Magentic-One, arXiv:2411.04468](https://arxiv.org/abs/2411.04468)
  - Ref: [MetaGPT, arXiv:2308.00352](https://arxiv.org/abs/2308.00352)
- **Scoped Handoffs (Routine + Context Transfer)** — Transfer active control to a specialist agent with a pruned, schema-validated state payload rather than nested middleman calls.
  - Ref: [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)
- **Debate** — Multiple agents argue and converge to improve factuality and reasoning.
  - Ref: [arXiv:2305.14325](https://arxiv.org/abs/2305.14325)
  - Ref: [arXiv:2305.19118](https://arxiv.org/abs/2305.19118)
- **Mixture of Agents** — Layered agents refine one another's outputs.
  - Ref: [arXiv:2406.04692](https://arxiv.org/abs/2406.04692)
- **Independent Verification** — A separate agent with separate context checks the result using tools.
  - Ref: [CRITIC, arXiv:2305.11738](https://arxiv.org/abs/2305.11738)
- **Capability Routing + Registry + Budget Control** — Route by declared capability and cap per-agent spend and steps.
- **Know the failure modes** — Study why multi-agent systems fail before adding one.
  - Ref: [Why Do Multi-Agent LLM Systems Fail? (MAST), arXiv:2503.13657](https://arxiv.org/abs/2503.13657)
- **Avoid:** Peer-to-Peer / Blackboard / Group Collaboration (poor auditability).

### P4: Advanced (ONLY AFTER P0–P3)

- Memory consolidation, adaptive RAG, compute-optimal multi-agent test-time scaling, and MoA only with measured business value.

---

## Appendix: Research Techniques (Not Production Patterns)

- **Chain-of-Thought** — [arXiv:2201.11903](https://arxiv.org/abs/2201.11903)
- **Quiet-STaR** — [arXiv:2403.09629](https://arxiv.org/abs/2403.09629)
- **Buffer of Thoughts** — [arXiv:2406.04271](https://arxiv.org/abs/2406.04271)
- **LATS** — [arXiv:2310.04406](https://arxiv.org/abs/2310.04406)
- **ReWOO** — [arXiv:2305.18323](https://arxiv.org/abs/2305.18323)
- **LLMCompiler** — [arXiv:2312.04511](https://arxiv.org/abs/2312.04511)
- **SayCan** — [arXiv:2204.01691](https://arxiv.org/abs/2204.01691)
- **LLM+P** — [arXiv:2304.11477](https://arxiv.org/abs/2304.11477)

## Appendix: Frameworks & Systems

- **AutoGen** — [arXiv:2308.08155](https://arxiv.org/abs/2308.08155)
- **Magentic-One** — [arXiv:2411.04468](https://arxiv.org/abs/2411.04468)
- **MetaGPT** — [arXiv:2308.00352](https://arxiv.org/abs/2308.00352)
- **Letta / MemGPT** — [arXiv:2310.08560](https://arxiv.org/abs/2310.08560)
- **Zep / Graphiti** — [arXiv:2501.13956](https://arxiv.org/abs/2501.13956)
- **Mem0** — [arXiv:2504.19413](https://arxiv.org/abs/2504.19413)
- **Voyager** — [arXiv:2305.16291](https://arxiv.org/abs/2305.16291)
- **Generative Agents** — [arXiv:2304.03442](https://arxiv.org/abs/2304.03442)
- **SWE-agent** — [arXiv:2405.15793](https://arxiv.org/abs/2405.15793)
- **OpenAI Agents SDK** — [docs](https://openai.github.io/openai-agents-python/)
- **Anthropic Agent SDK** — [docs](https://docs.anthropic.com/en/docs/agents-and-tools/claude-agent-sdk)
- **Google ADK (Agent Development Kit)** — [docs](https://google.github.io/adk-docs/)
- **CrewAI** — [docs](https://docs.crewai.com/) (no arXiv)
- **LangGraph** — [docs](https://langchain-ai.github.io/langgraph/)
