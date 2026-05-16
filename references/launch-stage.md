# Launch Stage: Detailed Exercises

## Remediate Technical Debt Before It Compounds

Your MVP codebase works, but it needs a systematic remediation pass.

**Exercise:**
1. Direct Claude Code to audit your MVP codebase and produce a prioritized list of structural weaknesses, test coverage gaps, and refactoring candidates
2. Feed that list to Claude and ask it to sequence the remediation work across sprints:
   - Any significant issues that need to be addressed first
   - Things that can be handled in parallel with feature development
   - Things that can wait

This is also the moment to document the architectural decisions you made during the MVP stage (the ones that lived in your head). Getting them into a CLAUDE.md now ensures that every future Claude Code session starts from a shared understanding of how the system was designed and why.

## Build the Systems That Replace Founder Attention

Use Claude Cowork to run a structured audit of your current operational load:
- Document every recurring task
- Every decision that lands on your desk
- Every workflow that only happens because you personally remember to do it

Have Claude Cowork categorize this inventory into:
- What can be automated entirely
- What needs a human but not necessarily you
- What genuinely requires founder judgment

**Exercise:** Ask Claude to design the workflow logic for the automation candidates: what triggers each workflow, what the decision rules are, what the output looks like, and where it goes when it's done.

## Stand Up Product Management Processes

The Launch stage requires lightweight, repeatable processes that can run without founder intervention.

Use Claude to design:
- How your product timeline and work cycles will be structured
- What a spec needs to include before Claude Code touches a feature
- How bug reports get triaged and routed
- What your weekly metrics report covers and how it's distributed

Once process design is done, use Claude Cowork to build and run the operational layer:
- Scheduling sprint ceremonies
- Routing incoming bug reports to the right place
- Compiling weekly metrics from connected data sources
- Maintaining the feedback loop that keeps user signals flowing into product decisions

**Exercise:** Ask Claude to design a lightweight product management operating system: a defined sprint cadence, a minimum spec template, a bug triage decision tree, and a weekly metrics brief that pulls from your actual data sources. Then set up Claude Cowork to implement and run the system's recurring operational elements.

## Make Security and Compliance a Product Workstream

Use Claude Code to surface code-level issues that frequently come up in SOC 2, GDPR, or HIPAA audits and standards that your target market requires.

**Exercise:** Run a code-level security review with Claude Code oriented to the frameworks your target market requires. Feed the output to Claude and ask it to produce:
1. A prioritized security remediation sequence
2. A list of the documentation and controls you'll need to produce to satisfy a compliance review from a prospective enterprise buyer

Build the compliance workstream into your development cycle rather than running it as a one-time project. For founders approaching enterprise contracts or international markets, Claude Code security scan can help prepare for an independent security assessment.

> **Note:** AI scans are an aid but not a substitute for qualified compliance review.

## Prepare for Enterprise Readiness

As you scale, buyers need reassurance that your product and your organization can be trusted as long-term infrastructure.

**Exercise:** Pick your three most demanding prospects or identify three ideal customers you'd love to sign. Ask Claude to produce a gap analysis: what documentation, SLAs, and support infrastructure would an enterprise procurement team at each of these accounts expect to see before signing a multi-year contract, and where do you currently fall short?

Use the output to sequence the technical and documentation work across Claude Code and Claude Cowork.
