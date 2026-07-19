# Multi-Agent Support Copilot — AI PM Portfolio Project

**Live demo:** https://jessicaofoh.github.io/support-copilot-demo/

**Architecture:** the full design document — agents, workflow, failure modes, and evals, with diagrams — is in [ARCHITECTURE.md](./ARCHITECTURE.md).

A working demo of an agentic architecture for customer support at 5,000+ tickets/day: fast triage, specialist agents in parallel, citation-required auto-responses, and SLA monitoring — designed for graceful failure.

Built by **Jessica Ofoh** · ofohjessica@gmail.com

---

## What it demonstrates

Paste a support ticket (or click a sample) and watch the pipeline run: **triage → parallel analysis (technical / billing / knowledge base) → routing**, ending in one of four decisions:

| Decision | When |
|---|---|
| ✅ Auto-resolve, with KB citation | High confidence **and** a knowledge-base source — no citation, no auto-send |
| → Route to specialist queue | Confident classification, human-judgment work |
| 🟡 Human triage | Confidence below 0.80 — the system does not guess |
| ⚠ Route + SLA escalation armed | Enterprise P1 — background watchdog tracks the 1-hour clock |

### Guardrails you can trigger in the demo
- **Citation-required generation** — try the "No-KB question" sample: it looks auto-resolvable, but with no KB article to cite, it routes to a human and flags the KB gap.
- **Confidence threshold** — try the "Vague ticket" sample: low-information input drops to human triage with a clarifying-question draft.
- **Fail toward the stricter promise** — an unrecognized customer domain is treated as enterprise, not standard.

### Evals built in
The **"Run mini golden set"** button scores the routing engine against 20 labeled tickets live. The full evaluation harness — a 200-ticket golden set, per-run accuracy across three iterations (82% → 91% → 95.5%), and a failure log segmented by cause — is in [`Eval Sheet - Multi-Agent Support Copilot.xlsx`](./Eval%20Sheet%20-%20Multi-Agent%20Support%20Copilot.xlsx).

---

## How it works

- **Single self-contained HTML file** — no build, no server, no dependencies. Open `index.html` or visit the live link.
- **Simulation engine by default:** deterministic rules stand in for the LLM agents so the demo runs anywhere, offline, at zero cost.
- **Optional live mode:** paste an Anthropic API key into the header field and triage runs on Claude Haiku directly in your browser (the key is never stored or sent anywhere else).

## Honest framing

- All tickets and customer data are **synthetic**, generated for this demo.
- The architecture originates from an agentic-architecture exercise in the Udacity Claude Code course; the guardrails, evaluation harness, golden set, and this working implementation are my extensions of it.
- The engine is deliberately swappable — the design (workflow, evals, failure modes, guardrails) is the product decision; the model behind it is a cost-quality choice.

## Design principles

1. **SLAs drive architecture** — a 1-hour enterprise promise at 5,000 tickets/day is a parallelization problem, not a prompt problem.
2. **Model selection is per-agent** — only deep technical analysis earns a frontier model; high-volume, well-scoped jobs run on the cheapest model that clears the eval bar.
3. **The AI may only act where it can cite its source.**
4. **When the system can't know, it fails toward the safer promise.**
5. **No change ships without beating the golden set.**
