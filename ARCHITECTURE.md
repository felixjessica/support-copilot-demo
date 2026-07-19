# Architecture: Multi-Agent Support Copilot

Design document for the system behind the [live demo](https://jessicaofoh.github.io/support-copilot-demo/). The demo implements this architecture with a deterministic simulation engine; the design below is model-agnostic — each agent's engine is a swappable cost/quality decision.

---

## Problem statement

A SaaS company receives **5,000+ support tickets daily** across email, chat, and web forms. Today every ticket lands in one undifferentiated L1 queue where a human categorizes and routes it by hand. The results:

- Average first response: **4 hours**, against a **1-hour enterprise SLA** that is frequently missed
- 100% of tickets touched by a human — including the ~40% that are repetitive, KB-answerable questions
- No systematic SLA monitoring; breaches are discovered when customers escalate

**Goal:** a system that triages, routes, and resolves tickets automatically — while only acting autonomously where it can verify itself.

## Requirements

**Functional**

- Triage every ticket by urgency, category, and customer tier (enterprise vs. standard)
- Route technical issues to engineering, billing to finance, account issues to L2
- Auto-respond to common questions **only with knowledge-base citations**
- Escalate unresolved and at-risk tickets to humans **with full context attached**
- Keep an audit trail for every routing decision

**Non-functional**

- Enterprise SLA < 1 hour, standard SLA < 4 hours
- Handle 5,000+ tickets/day with 10× headroom
- ≥ 95% routing accuracy against a labeled golden set
- Graceful degradation: no single component failure stops intake

---

## Option A — Single agent

One agent reads the ticket, checks the CRM, searches the KB, analyzes, responds, and escalates — sequentially.

| | |
|---|---|
| Processing time | 30–60 s per ticket (sequential) |
| Daily capacity | ~2,500 tickets (below current volume) |
| SLA compliance | ~70% |

**Pros:** simple to build, one context, easy to debug.
**Cons:** sequential (slow), one context doing five jobs, can't specialize per ticket type, doesn't scale to the volume.

## Option B — Multi-agent (chosen)

A fast triage agent classifies every ticket; specialist agents analyze **in parallel**; a routing agent decides the destination; a background agent watches SLA clocks continuously.

| | |
|---|---|
| Processing time | 5–10 s per ticket (parallel paths) |
| Daily capacity | 50,000+ tickets |
| Auto-resolution | ~40% (KB-answerable volume) |
| SLA compliance | 98%+ |

**The decision driver:** a 1-hour SLA at 5,000+ tickets/day is a parallelization problem, not a prompt problem.

### Agent definitions

| Agent | Responsibility | Tools | Engine tier | Runs |
|---|---|---|---|---|
| Triage | Urgency, category, customer tier | CRM | Fast/cheap (e.g. Haiku) | Entry point |
| Technical | Analyze engineering issues | Logs, docs, issue tracker | Deep (e.g. Sonnet) | Parallel |
| Billing | Payment and account issues | Billing API | Fast/cheap | Parallel |
| Knowledge Base | Find existing solutions, draft cited responses | KB search | Fast/cheap | Parallel |
| Routing | Final destination + attached context | Ticket system | Fast/cheap | After analysis |
| Escalation | Continuous SLA watch, pre-breach alerts | Alerts | Fast/cheap | Background |

**Model selection is a per-agent product decision:** only deep technical analysis earns the expensive model; every high-volume, well-scoped job runs on the cheapest engine that clears the eval bar.

### System architecture

```mermaid
flowchart TD
    T[Ticket: email / chat / web form] --> TR[Triage Agent<br/>urgency · category · tier]
    TR --> TE[Technical Agent<br/>logs & docs]
    TR --> BI[Billing Agent<br/>billing API]
    TR --> KB[KB Search Agent<br/>cited answers]
    TE --> RO[Routing Agent]
    BI --> RO
    KB --> RO
    RO --> AR[Auto-resolve<br/>with KB citation]
    RO --> HQ[Human queue<br/>with context attached]
    RO --> ES[Escalation]
    SLA[Escalation Agent<br/>background SLA watch] -.monitors all open tickets.-> HQ
    SLA -.pre-breach alert.-> ES
```

### Ticket workflow with guardrails

```mermaid
flowchart TD
    A[Ticket arrives] --> B[Triage: classify + CRM tier lookup]
    B --> C{Confidence >= 0.80?}
    C -- No --> H1[Human triage queue<br/>+ clarifying-question draft]
    C -- Yes --> D[Parallel analysis:<br/>Technical / Billing / KB]
    D --> E{KB-answerable?}
    E -- Yes --> F{KB citation found?}
    F -- Yes --> G[Auto-resolve:<br/>cited response sent]
    F -- No --> H2[Route to human<br/>+ flag KB gap]
    E -- No --> I[Route to specialist queue<br/>with analysis attached]
    I --> J{Enterprise P1?}
    J -- Yes --> K[Arm SLA escalation watch]
    J -- No --> L[Standard SLA clock]
```

Two guardrails are structural, not optional:

1. **Citation-required generation** — no KB source, no auto-send. Prevents hallucinated policy answers reaching customers.
2. **Confidence threshold (0.80)** — below it, the system does not guess; the ticket goes to a human with a clarifying-question draft, and the case feeds the failure-analysis queue.

### Sequence (parallel execution)

```mermaid
sequenceDiagram
    participant C as Customer
    participant TR as Triage
    participant TE as Technical
    participant BI as Billing
    participant KB as KB Search
    participant RO as Routing
    C->>TR: Ticket
    TR->>TR: Classify + CRM tier (seconds)
    par parallel analysis
        TR->>TE: technical context
    and
        TR->>BI: billing context
    and
        TR->>KB: search for solutions
    end
    TE-->>RO: findings
    BI-->>RO: findings
    KB-->>RO: cited answer or none
    RO->>C: Auto-resolve (cited) OR route with context
```

### SLA monitoring (background)

```mermaid
flowchart TD
    S[Every 5 minutes] --> A[Scan all open tickets]
    A --> B[Check each SLA clock<br/>enterprise 60 min · standard 240 min]
    B --> C{At risk?}
    C -- Yes --> D[Alert queue owner]
    C -- Breached --> E[Escalate to human lead]
    C -- No --> S
    D --> S
    E --> S
```

Escalation happens **before** the deadline, not after. If the watchdog itself crashes, a dead-man switch alerts operations — silence is itself a signal.

---

## Failure mode analysis

| Failure | Impact | Mitigation |
|---|---|---|
| Hallucinated answer in auto-response | Wrong policy quoted to a customer | Citation-required generation: no KB source, no auto-send |
| Confident mis-classification | Ticket stalls in wrong queue | Confidence threshold; misroutes feed back into the golden set |
| Triage agent down | All intake stalls | Fall back to round-robin routing — slower, never stopped |
| CRM unavailable | Can't identify customer tier | **Fail toward the stricter promise:** treat everyone as enterprise |
| KB search fails | No auto-responses | Degraded mode: all tickets route to humans |
| SLA watchdog crashes | Breaches go unseen | Dead-man switch alerts operations |

## Evaluation strategy

The eval suite is the product's regression test — no prompt, engine, or KB change ships without beating it. See the [eval sheet](./Eval%20Sheet%20-%20Multi-Agent%20Support%20Copilot.xlsx) for the full golden set and run history.

| Eval | Method | Bar |
|---|---|---|
| Routing accuracy | 200-ticket hand-labeled golden set, re-run on every change | ≥ 95% |
| Triage quality | Precision/recall per category and tier, errors segmented by cause | ≥ 90% per class |
| Groundedness | Every auto-response claim cites a KB article; judge + 5% human spot-check | 100% cited |
| Escalation timeliness | Simulated breach scenarios; at-risk tickets flagged pre-deadline | 100% pre-breach |
| **Counter-metric** | Reopen rate on auto-resolved tickets vs. human baseline | ≤ baseline |

The counter-metric is what keeps the headline honest: if customers keep coming back, the 40% deflection is fake efficiency.

## Design principles

1. **SLAs drive architecture** — the 1-hour promise dictated parallelization, not preference.
2. **Model selection is per-agent, not per-product** — the cheapest engine that clears the eval bar wins the job.
3. **The AI may only act where it can cite its source.**
4. **When the system can't know, it fails toward the safer promise.**
5. **Design for failure up front** — graceful degradation, never total failure.

---

*Architecture developed from an agentic-architecture exercise in the Udacity Claude Code course, extended with the confidence-threshold and citation guardrails, the evaluation harness, and the working implementation in this repository. — Jessica Ofoh*
