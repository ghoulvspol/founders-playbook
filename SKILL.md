---
name: founders-playbook
description: "AI-native startup building framework based on Anthropic's Founder's Playbook. Guides founders through four startup stages (Idea, MVP, Launch, Scale) with AI-powered exercises, decision frameworks, exit criteria, and failure mode avoidance. Should be used when founders are validating ideas, building MVPs, launching products, or scaling startups using Claude and AI tools. Trigger on: startup playbook, founder framework, how to build a startup with AI, AI-native startup, validate my idea, build MVP, startup stages, product-market fit, founder guidance."
---

# Founder's Playbook: Building an AI-Native Startup

A practical framework for building startups at every stage, remapped for what AI makes possible in 2026.

## Core Philosophy

The founder's role is shifting from individual contributor to **orchestrator of agents**. AI compresses timelines: validation cycles that took months now take afternoons. A working prototype no longer requires a co-founder with the right stack.

**Three AI capability pillars for lean startups:**
1. **Conversational intelligence and research** — on-call expert for every domain
2. **Agentic coding** — the engineer who's always available, never blocked
3. **Workflow automation** — on-demand, automated ops team

## Product Surface Selection

Choose the right Claude surface for each task:

| Task | Surface | Why |
|------|---------|-----|
| A question, a rewrite, quick brainstorm | **Chat** | Fast, conversational, no setup |
| Research, analysis, finished document from files | **Claude Cowork** | Folder access, connectors, scheduled runs |
| Writing, testing, shipping software | **Claude Code** | Codebase access, diffs, git, dev environments |

## The Four Stages

### Stage 1: Idea

**Goal:** Research-oriented validation — assemble solid evidence that a real problem exists before committing to build.

**Exit criteria (all three must be YES):**
1. Is the problem real and specific? Can name exactly who experiences it, how often, how severely, what they currently do.
2. Does your solution address the actual problem? Not the assumed one — the one validation revealed.
3. Do you have enough signal to justify building? Qualitative evidence that committing to an MVP is reasoned, not faith.

**Key exercises:** See `references/idea-stage.md` for detailed exercises on problem hypothesis, competitive mapping, customer discovery, and solution design.

**Failure modes to avoid:**
- **Mistaking building for validating** — a prototype is not validation; real user conversations are
- **Premature scaling** — AI makes it effortless to scale execution ahead of validation
- **Loss of objectivity** — AI confirms what you already believe; use it as devil's advocate

### Stage 2: MVP

**Goal:** Translate a validated problem into a working product that real users will actually use, while avoiding technical debt that compounds.

**Exit criteria:** Genuine evidence of product-market fit — proof that a specific group of users finds the product valuable enough to return (retention), pay (revenue), or refer others.

**Key exercises:** See `references/mvp-stage.md` for architecture definition, scope enforcement, security review, measurement framework, and iteration guidance.

**Failure modes to avoid:**
- **Agentic technical debt** — without specs and architectural constraints, each AI session re-derives decisions from scratch
- **False product-market fit** — launch energy from friends/HN is not PMF
- **Zero-friction scope creep** — when building feels effortless, there's always one more feature to add
- **Insecure by inexperience** — AI generates functional code, not inherently secure code

### Stage 3: Launch

**Goal:** Turn early traction into a repeatable, sustainable growth engine. Build operational systems that free founder attention.

**Exit criteria (all three):**
1. Growth is repeatable and channel-driven (CAC, LTV, payback period are known)
2. Product can handle production workloads (hardened infrastructure, security, compliance)
3. Operations run without founder bottlenecks (processes and automation exist)

**Key exercises:** See `references/launch-stage.md` for technical debt remediation, operational systems, security/compliance, and product management processes.

**Failure modes to avoid:**
- **Technical debt comes due** — MVP shortcuts exposed by production traffic
- **Founder becomes the bottleneck** — decisions that took an hour now take a week
- **Security and compliance deferral** — real users = real exposure
- **Premature expansion** — new markets before original PMF is solid

### Stage 4: Scale

**Goal:** Build systematic growth sustained by mature organizational operations. The founder's role re-centers from builder to public-facing executive.

**Exit criteria (threshold event):** Company is sustainable even as founder is increasingly not running day-to-day operations. Typically: sustainable profitability, IPO-readiness, or acquisition.

**Key exercises:** See `references/scale-stage.md` for enterprise readiness, GTM function, domain expertise codification, and moat building.

**Failure modes to avoid:**
- **Delegating the operational layer** — hand off too much too fast and critical context is lost
- **Scaling technical operations** — customers evaluate your organization, not just product
- **Building GTM too late** — organic growth has a ceiling; founder hustle isn't a GTM strategy

## Building the Moat (Scale Stage Focus)

Three compounding advantages for AI-native startups:

1. **Domain expertise into AI context** — convert founder knowledge into structured, searchable context via Skills and CLAUDE.md files
2. **Compound user data** — behavioral signals from real usage are time-locked and impossible for copycats to recreate
3. **Workflow lock-in** — the deeper users embed your product into daily operations, the higher the switching cost

## Quick Reference: Common Exercises by Stage

| Stage | Exercise | Tool |
|-------|----------|------|
| Idea | Sharpen problem hypothesis to testable form | Chat |
| Idea | Build competitive landscape by tier | Cowork |
| Idea | Design interview questions and flag leading questions | Chat |
| Idea | Synthesize interview notes after every 5 interviews | Cowork |
| MVP | Define architectural principles and save as CLAUDE.md | Chat |
| MVP | Create scope document (what MVP does and does NOT do) | Chat |
| MVP | Security review before any user touches the app | Code |
| MVP | Build measurement framework before launch | Chat |
| Launch | Full architectural audit of MVP codebase | Code |
| Launch | Audit operational load and categorize tasks | Cowork |
| Launch | Design lightweight product management OS | Chat |
| Launch | Run security/compliance review for target market | Code |
| Scale | Build bottleneck map of current operations | Chat |
| Scale | Enterprise gap analysis for top prospects | Chat |
| Scale | Build GTM resources (segmentation, messaging, sales playbook) | Chat + Cowork |
| Scale | Workflow integration audit for top 10 customers | Chat |

## PMF Litmus Tests

When evaluating whether you've achieved product-market fit:

- **Sean Ellis test:** Ask active users "How would you feel if you could no longer use this product?" If >40% answer "very disappointed," that's a meaningful PMF indicator.
- **Effort test:** Pre-PMF, retention requires constant intervention (outreach, incentives, personal follow-up). Post-PMF, the product starts doing that work on its own. When things begin pulling instead of pushing, something real has changed.

## Source

Based on [The Founder's Playbook: Building an AI-Native Startup](https://claude.com/blog/the-founders-playbook) by Anthropic (May 2026).
