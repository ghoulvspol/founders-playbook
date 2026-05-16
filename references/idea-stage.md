# Idea Stage: Detailed Exercises

## Defining and Pressure-Testing the Problem Hypothesis

Your own domain expertise has already generated a hypothesis. The first job is to sharpen it until it's testable.

**Exercise:** Work with Claude to sharpen your problem statement until it's a testable hypothesis. For example, "Contract review takes too long" is not meaningfully testable. But "In-house legal teams at mid-market companies spend 3+ days per contract review cycle because redlines are managed across email threads rather than a single version-controlled document" is very testable.

**Next move:** Ask Claude to argue against your idea, and to find disconfirming evidence that refutes your hypothesis. This can surface negative market signals, failed competitors, customer behavior patterns, and structural obstacles that a supportive synthesis would have quietly deprioritized.

> **Note:** Using Claude as structured devil's advocate is a core use case at every stage of the AI startup lifecycle.

## Market Research and Competitive Landscape

### Sizing up competitors

There's a startup-specific phenomenon called **competitor neglect**: the tendency to focus so intensely on your own vision that you systematically underweight what others are doing. AI offers the antidote.

**Exercise:** Ask Claude to map your competitive landscape by tier:
- Direct competitors
- Indirect competitors
- Potential acquirers
- Adjacent players who could move into your space

Then ask it to argue for why each tier poses a genuine threat to your success, not just the version that's easiest to dismiss.

### Market research

Claude can synthesize publicly available customer feedback to surface recurring complaints and unmet needs. Doing this is essentially free qualitative research on your competitors' customers.

**Exercise:** Direct Claude Cowork to synthesize competitor reviews across your key sources and identify the top complaints that existing solutions haven't resolved. If your hypothesis addresses one or more of them, that's strong evidence of problem-solution fit.

### Trend analysis

**Exercise:** Ask Claude to identify three external trends — regulatory, technological, or demographic — that could significantly affect your market in the next two years, and to assess whether each one is a tailwind or a headwind for your specific hypothesis.

### Market sizing

Claude Cowork can extract relevant information and figures from dense industry reports, analyst filings, and market research documents.

**Exercise:** Build TAM/SAM/SOM models from publicly available data and pressure-test the assumptions behind them. Identify whether the market is expanding, consolidating, or mature. Map the buyer landscape: who holds budget, who influences decisions, and whether those are the same person.

> **Note:** The market research and competitive mapping work isn't a one-time exercise. Repeat these exercises whenever your hypothesis evolves through the MVP and Launch stages.

## Plan and Design Customer Discovery

### Who to talk to

A precise target profile is infinitely more valuable than a long contact list. Include specific job titles, company types, team structures, and seniority levels most likely to experience the problem acutely. Identify where those people are actually reachable — communities, events, LinkedIn groups, Slack workspaces.

### What to ask

Use Claude to build the interview framework: the right questions, in the right order, structured to surface what people actually do rather than what they think they would do.

**Rookie mistake:** Asking a generic, open-ended question about the future ("would you use something like this?") instead of specifically querying the relevant past ("tell me about the last time you dealt with this problem.")

**Exercise:** Draft your interview questions by hand first, ask Claude to audit them. Ask it specifically to flag any question that is leading, future-facing, too broad, or likely to produce a socially desirable answer rather than an honest one. Then ask it to suggest a follow-up probe for the two or three moments in the interview most likely to generate deflection.

If your hypothesis involves more than one persona, Claude can design different question sets for each. A finance manager and a CFO have different relationships to the same problem.

### Post-interview analysis

After each conversation, use Claude to debrief: feed it your notes and ask it to identify what confirmed your hypothesis, what challenged it, and what was genuinely surprising.

**Exercise:** After every five interviews, direct Claude Cowork to synthesize your notes and produce two lists:
1. The evidence that supports your hypothesis
2. The evidence that challenges it

If the first list is significantly longer than the second, ask Claude whether that asymmetry reflects what's actually in the data — or what you were hoping to find.

### Customer outreach and scheduling

Use Claude Cowork to automate the operational lift: building a contact list, running outreach, scheduling user interviews. It can draft personalized outreach emails at scale, manage the thread via Gmail/Calendar MCP, handle scheduling requests, and generate follow-up drafts on a defined cadence.

**Exercise:** Give Claude Cowork your validated interview target profile and ask it to build a prospect list, draft a personalized outreach sequence, and set up a tracking sheet with columns for outreach status, follow-up cadence, and interview completion.

## Design Your Final Solution Concept

You've done the validation work: the problem is real, you know who has it, and you have a solution concept that the evidence supports.

**Exercise:** Present your solution concept to Claude and ask it to identify the three assumptions your design depends on most heavily. Then ask what would have to be true for each assumption to hold, and what the consequences are if any one of them doesn't.

## Build a Lightweight Prototype with Claude Code

With a validated hypothesis and a stress-tested solution concept, you're finally ready to build something. This is the minimum surface area needed to put your idea in front of a real human and get a genuine reaction.

You're not building a real-world product yet — you're constructing a functional sample of your idea to use in customer and investor conversations.

**Exercise:** Define the single core interaction your solution depends on. Direct Claude Code to build only that. When you have it, put it in front of five people from your validated target profile and ask them to try it out. What you learn in those five conversations determines whether you keep building, or go back to the drawing board.
