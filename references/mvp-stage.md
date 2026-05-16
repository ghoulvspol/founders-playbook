# MVP Stage: Detailed Exercises

## Define Your Architecture Before You Build

Before Claude Code writes a line of production code, use Claude to define and document the architectural decisions that will govern everything built in this stage.

Without this context, each session starts from scratch and Claude Code is forced to infer its own structural assumptions. Letting Claude Code build without guardrails produces a codebase that will be functional but structurally incoherent.

**Exercise:** Before opening Claude Code, open Claude and describe what you're building: the core problem it solves, the users it serves, and the scale you realistically expect in the next six months. Ask it to help you define:
- The architectural principles that should govern your MVP build
- The dependencies to avoid given your constraints
- The tradeoffs you're consciously accepting at this stage

Next, save this output as CLAUDE.md markdown file(s). This is your **architectural context document**: the first artifact of your build, and the one every subsequent session depends on. CLAUDE.md files serve as project-level instructions for Claude Code, providing project-specific context automatically read by the Agent SDK.

## Define and Enforce Your MVP Scope

Scope creep without friction is one of the defining failure modes of AI-era MVPs. When adding a feature takes an afternoon instead of a sprint, the traditional forcing function against scope creep no longer exists.

**Exercise:** Create a scope document that describes:
- What your MVP product does
- What it deliberately does not do
- Feature amendment criteria: what specific evidence from real users would justify adding something new

When new feature ideas surface, use Claude to pressure-test whether it's genuine signal from users or founder enthusiasm dressed up as product thinking.

## Build Your MVP with Claude Code

Once architecture and scope are defined, Claude Code becomes the primary MVP build tool. Use it to generate, test, debug, and iterate on your codebase, but treat each session as an execution of product decisions you have already made.

**Session template approach:**
1. Start each Claude Code session by revisiting your scope document and providing your CLAUDE.md architectural context document
2. End each session by updating it with any decisions the session surfaced
3. The goal is a codebase whose structure you can explain, not just a codebase that runs

**Exercise:** Create a simple session template for your Claude Code work that includes the architectural context document, the specific task for this session, and any constraints or patterns to observe. At the end of each session, add a brief log entry to the context document that details what was built, what decisions were made, and what assumptions the session introduced. Five minutes of documentation per session is cheap insurance against architectural drift.

## Security Review Before Any User Touches It

As an AI-native startup founder, your responsibility is to know what's in your codebase, understand any potential exposure vectors, and not ship obvious vulnerabilities to real users.

Claude can do a useful first-pass security review of AI-generated code and help identify common vulnerabilities. It is not a substitute for security tooling or a human reviewer at higher stakes.

**Exercise:** Before deploying to any real users, run your core application code through Claude with a specific brief:
- Review for authentication and session handling
- Data exposure in API responses
- Input validation and injection risks
- Dependencies with known vulnerabilities

Treat each finding seriously and assess whether it requires a fix, with human review for anything that touches authentication, secrets, or data handling.

## Build Your Measurement Framework Before Launch

The founders who mis-identify early traction as product-market fit are typically the same ones who started tracking data after launch. The antidote is to establish your measurement framework before the first user shows up.

**Exercise:** Use Claude to define:
- Which metrics matter for your specific product
- What the benchmarks are
- Retention benchmarks, activation criteria, Day 7 and Day 30 targets
- What patterns would constitute genuine product-market fit versus flattering noise
- What a false positive looks like (signups without activation, revenue without retention, initial enthusiasm without repeat usage)

When the data arrives, ask Claude to make the adversarial case against your own traction: what would a skeptic say about these numbers?

## Manage Discovery and User Feedback Logistics

Once real users are in the product, the operational layer expands fast. Claude Cowork handles the important-but-tedious work like building and maintaining user contact lists, running outreach sequences, scheduling feedback sessions, triaging bug reports, and tracking iteration cycles.

Keep a human in the collection loop for nuanced exploration. A user saying "this is great but I wish it could also..." requires interpretation: Is it a core need or a nice-to-have? Is it specific to this customer or representative of a segment?

**Exercise:** Configure Claude Cowork to run your MVP-stage feedback loop: draft outreach, schedule feedback sessions, design structured intake for bug reports and feature requests, and write up a weekly synthesis. Review the synthesis yourself first; then ask Claude to analyze the information to catch any significant points you may have overlooked.

## Iterate Toward Evidence, Not Toward Completeness

The MVP stage ends when you have genuine evidence of product-market fit, no matter how "finished" the product feels.

### PMF Litmus Tests

- **Sean Ellis test:** Ask active users "How would you feel if you could no longer use this product?" If >40% answer "very disappointed," that's a meaningful PMF indicator.
- **Effort test:** Pre-PMF, retention requires constant intervention. Post-PMF, the product starts doing that work on its own. When things begin pulling instead of pushing, something real has changed.

Ultimately, no single data point confirms product-market fit because it's a pattern that has to hold across multiple iteration cycles.

## Pivot When the Evidence Demands It

What if you just can't seem to arrive at product-market fit? The fact that your results don't confirm the direction you started from is not failure — it's the system working.

**Exercise:** If you've completed three or more iteration cycles without meaningful movement toward your PMF benchmarks, use Claude to run a diagnostic:
- Feed it your retention data, user feedback, and original problem hypothesis
- Ask three questions:
  1. Is there a segment in this data responding differently than the rest?
  2. Is the gap between designed value and experienced value a positioning problem or a product problem?
  3. What would have to be true for the current product to find genuine PMF, and is that scenario realistic?

Let the answers determine whether you adjust, pivot, or return to the Idea stage.
