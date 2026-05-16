# Founder's Playbook — Claude Code Skill

> AI-native startup building framework for Claude Code. Guides founders through Idea, MVP, Launch, and Scale stages with actionable exercises, exit criteria, and failure mode avoidance.

Based on [The Founder's Playbook: Building an AI-Native Startup](https://claude.com/blog/the-founders-playbook) by Anthropic (May 2026).

## What This Skill Does

This skill transforms Claude into a startup advisor that understands the full AI-native startup lifecycle. When triggered, it provides:

- **Stage-aware guidance** — adapts advice based on where you are (Idea / MVP / Launch / Scale)
- **Exit criteria** — clear, testable conditions for moving to the next stage
- **Failure mode warnings** — the traps that kill AI-native startups at each stage
- **Concrete exercises** — step-by-step prompts you can run with Chat, Claude Cowork, or Claude Code
- **PMF litmus tests** — Sean Ellis test and Effort test for evaluating product-market fit

## Installation

### Option 1: Direct Clone

```bash
# Clone into your Claude skills directory
git clone https://github.com/YOUR_USERNAME/founders-playbook.git ~/.claude/skills/founders-playbook
```

### Option 2: Manual Copy

```bash
# Copy the skill folder to your Claude skills directory
cp -r founders-playbook ~/.claude/skills/
```

### Verify Installation

After installing, the skill should appear in your available skills list. Restart Claude Code if needed.

## When It Triggers

The skill activates when your conversation involves:

| Trigger Phrase | Context |
|---|---|
| `startup playbook` | Looking for structured startup guidance |
| `founder framework` | Need a framework for building a company |
| `AI-native startup` | Building a startup centered on AI |
| `validate my idea` | Idea stage — problem validation |
| `build MVP` | MVP stage — translating idea to product |
| `product-market fit` | Evaluating PMF signals |
| `startup stages` | Understanding the startup lifecycle |
| `founder guidance` | General founder advice |
| `how to build a startup with AI` | AI-first startup approach |

## The Four Stages

### Stage 1: Idea

**Goal:** Validate that a real problem exists before building anything.

**Exit Criteria:**
1. Problem is real and specific (who, how often, how severely)
2. Solution addresses the actual problem (not the assumed one)
3. Enough qualitative signal to justify building an MVP

**Key Exercises:**
- Sharpen problem hypothesis to testable form
- Build competitive landscape by tier (direct, indirect, acquirers, adjacent)
- Design customer discovery interviews (flag leading questions)
- Synthesize interview notes every 5 interviews
- Build lightweight prototype with Claude Code

**Failure Modes:**
- Mistaking building for validating (prototype ≠ validation)
- Premature scaling (AI makes it too easy to build ahead of validation)
- Loss of objectivity (AI confirms what you already believe)

### Stage 2: MVP

**Goal:** Build a working product that real users actually use, without accruing compounding technical debt.

**Exit Criteria:** Genuine evidence of product-market fit — retention, revenue, or referral.

**Key Exercises:**
- Define architectural principles → save as CLAUDE.md
- Create scope document (what MVP does and does NOT do)
- Security review before any user touches the app
- Build measurement framework before launch
- Iterate toward evidence, not completeness

**Failure Modes:**
- Agentic technical debt (each AI session re-derives decisions from scratch)
- False product-market fit (launch energy ≠ PMF)
- Zero-friction scope creep (when building is effortless, scope explodes)
- Insecure by inexperience (functional code ≠ secure code)

### Stage 3: Launch

**Goal:** Turn early traction into a repeatable growth engine. Free founder attention.

**Exit Criteria:**
1. Growth is repeatable and channel-driven (CAC, LTV, payback period known)
2. Product handles production workloads (hardened infra, security, compliance)
3. Operations run without founder bottlenecks

**Key Exercises:**
- Full architectural audit of MVP codebase
- Audit operational load and categorize (automate / delegate / founder-only)
- Design lightweight product management operating system
- Security/compliance review for target market
- Enterprise gap analysis for top prospects

**Failure Modes:**
- Technical debt comes due (MVP shortcuts exposed by production traffic)
- Founder becomes the bottleneck (decisions take weeks instead of hours)
- Security and compliance deferral (real users = real exposure)
- Premature expansion (new markets before original PMF is solid)

### Stage 4: Scale

**Goal:** Build systematic growth sustained by mature organizational operations.

**Exit Criteria:** Company is sustainable even as founder steps back from day-to-day. Typically: profitability, IPO-readiness, or acquisition.

**Key Exercises:**
- Build bottleneck map of current operations
- Scale technical operations to enterprise-grade
- Build real GTM function (segmentation, messaging, sales playbook)
- Codify domain expertise into AI context
- Compound user data into defensible advantage
- Create workflow lock-in through integrations

**Failure Modes:**
- Delegating too much too fast (critical context lost)
- Building GTM too late (organic growth has a ceiling)
- Neglecting the moat (data + workflow lock-in = defensibility)

## Product Surface Selection

The skill guides you to use the right Claude tool for each task:

| Task Type | Tool | Why |
|---|---|---|
| Quick question, brainstorm, rewrite | **Chat** | Fast, no setup |
| Research, analysis, finished documents | **Claude Cowork** | Folder access, connectors, scheduled runs |
| Writing, testing, shipping code | **Claude Code** | Codebase access, diffs, git, dev environments |

## Skill Structure

```
founders-playbook/
├── SKILL.md                    # Core framework (loaded when skill triggers)
├── README.md                   # This file
└── references/                 # Detailed stage guides (loaded on demand)
    ├── idea-stage.md           # Problem hypothesis, competitive mapping, customer discovery
    ├── mvp-stage.md            # Architecture, scope, security, measurement, iteration
    ├── launch-stage.md         # Tech debt, operations, compliance, enterprise readiness
    └── scale-stage.md          # GTM, domain expertise, moat building, workflow lock-in
```

**Progressive disclosure:** `SKILL.md` (~140 lines) loads first with the framework overview. Reference files (~90 lines each) load only when you're working through a specific stage, keeping context efficient.

## Example Usage

### Validating a Startup Idea

```
User: I have an idea for a tool that helps freelancers manage invoices. 
      Can you help me validate it?

Claude: [Activates founders-playbook skill]
        Let's start with the Idea stage. First, let's sharpen your 
        hypothesis into something testable...
```

### Building an MVP

```
User: I've validated my idea and talked to 15 potential users. 
      Time to build the MVP.

Claude: [Activates founders-playbook skill]
        Great — you've met the Idea stage exit criteria. Before we 
        write any code, let's define the architecture and scope...
```

### Evaluating Product-Market Fit

```
User: We have 500 users but I'm not sure if we have real PMF.

Claude: [Activates founders-playbook skill]
        Let's apply the PMF litmus tests. First, the Sean Ellis test:
        ask your active users "How would you feel if you could no 
        longer use this product?"...
```

## PMF Litmus Tests

Two quick tests for evaluating product-market fit:

1. **Sean Ellis Test:** Ask active users "How would you feel if you could no longer use this product?" If >40% answer "very disappointed," that's a meaningful PMF indicator.

2. **Effort Test:** Pre-PMF, retention requires constant intervention (outreach, incentives, personal follow-up). Post-PMF, the product starts doing that work on its own. When things begin pulling instead of pushing, something real has changed.

## Source

Based on [The Founder's Playbook: Building an AI-Native Startup](https://claude.com/blog/the-founders-playbook) by Anthropic, published May 2026.

## License

MIT
