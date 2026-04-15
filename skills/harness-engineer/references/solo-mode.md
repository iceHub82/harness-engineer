# Solo Developer Reference

## The Core Challenge

As a solo developer using AI agents, you face a structural problem that teams don't: **you are simultaneously the Architect and the Operator**, and there is nobody else to catch what falls through the cracks.

This means:
- Every automated check a team distributes across people falls entirely on you
- Your CLAUDE.md has no peer review — you are the only author and the only reader
- When an agent makes a mistake, there is no senior engineer to escalate to
- Your self-healing loop is your on-call team

This is not a disadvantage. It is a design constraint. The harness compensates for it.

---

## The Two Modes

### Architect Mode
High-leverage, deliberate, slow. This is where you design the system.

**What you do in Architect mode:**
- Design or audit SOPs and CLAUDE.md
- Question agent proposals — find the holes before approving
- Build or improve validation gates
- Review error patterns and add guardrails
- Decide architecture and system boundaries

**Triggers to enter Architect mode:**
- Starting any task that will take more than 2 hours
- An agent has failed the same way 3+ times
- You're about to approve a PR touching core infrastructure
- Something went wrong in production you don't fully understand
- You haven't reviewed your CLAUDE.md in more than 2 weeks
- You feel like you're fighting the agent instead of directing it

### Operator Mode
Reactive, fast, tactical. This is where you execute tasks with the system.

**What you do in Operator mode:**
- Execute well-defined tasks with agent assistance
- Investigate bugs using AI-generated diagnosis
- Review PRs against a clear spec
- Do UI/CSS refinements
- Run verification steps

**Triggers to enter Operator mode:**
- Harness is green, task is well-scoped
- You have a clear definition of done
- The agent has clear constraints to work within

---

## The Architect Mode Checklist

Before approving any significant agent output, run this mentally:

- [ ] What failure modes did the agent not address?
- [ ] What security boundaries does this touch?
- [ ] What technical debt is this accumulating?
- [ ] What would I need to add to the harness to prevent this class of mistake next time?
- [ ] If this goes wrong in production, will my self-healing loop catch it?
- [ ] Is my CLAUDE.md still accurate after this change?

If you cannot answer all five confidently, stay in Architect mode.

---

## The Minimum Viable Solo Harness

If you are starting from nothing, this is the order of operations:

### Week 1 — Non-negotiable foundations
1. **CLAUDE.md** with architecture constraints and forbidden patterns
2. **CI with typecheck + unit tests** on every PR
3. **Error alerting** (Sentry or equivalent) sending to your phone/email

### Week 2 — Velocity enablers
4. **Automated deployment** (no manual steps to production)
5. **Feature flags** (kill switch without a deploy)
6. **Structured logging** (JSON, queryable)

### Month 1 — Closing the loop
7. **Daily health summary** (scheduled job querying your logs)
8. **E2E tests** in CI
9. **AI review passes** on PRs (3 parallel: quality, security, dependencies)

### Month 2+ — Self-healing
10. **Auto-triage** (errors clustered, tickets auto-created with context)
11. **Regression detection** (closed issues reopen if error recurs)
12. **Auto-close on resolution** (loop verifies fix and closes ticket)

You do not need all of these before you start using agents. You need items 1-3 before agents touch production code. Everything else improves leverage incrementally.

---

## Extracting SOPs from an Existing Codebase

If you already have a codebase and no documented SOPs, extract them in this order:

### Step 1: Mine your own corrections
Go back through the last 20 agent sessions. What did you have to correct?
- Each correction is a missing SOP
- Write it down as an explicit rule in CLAUDE.md

### Step 2: Find the implicit knowledge
Ask yourself: what would a competent new developer get wrong on their first PR?
- Every answer is a constraint that needs to be documented

### Step 3: Document forbidden patterns
What has the agent done that you definitely don't want repeated?
- These become explicit "never do X" rules in CLAUDE.md

### Step 4: Write the definition of done
For your most common task type (bug fix, new feature, refactor), write a clear definition of done that includes:
- What tests must pass
- What code review criteria must be met
- What documentation must be updated
- How to know it's actually complete

---

## Scaling to a Team

When you grow beyond solo, the harness principles remain identical. The main changes:

| Solo | Team |
|------|------|
| You switch between Architect and Operator | Dedicated Architect (1-2 people) and Operator roles |
| CLAUDE.md maintained by you alone | CLAUDE.md reviewed like code, owned by Architects |
| Self-healing loop is your on-call | Loop alerts distributed to team |
| You catch every agent mistake | Senior engineers focus on architectural critique |
| Mode-switching is personal discipline | Role boundaries are structural |

**Key observation from practice:** Junior engineers adapt faster than senior engineers. They have less to unlearn. When onboarding operators, lean into this — give them well-scoped tasks with clear harness constraints and let the system do the rest.
