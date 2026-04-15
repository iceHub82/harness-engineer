---
name: harness-engineer
description: |
  Activate this skill BEFORE starting any new project, feature, or major refactor — especially before using BMAD or Superpowers. Use it when setting up a new codebase for AI-driven development, when agents keep making the same mistakes on an existing project, when you feel like you're fighting the AI instead of directing it, when your build speed has outpaced your validation speed, or when you're a solo developer trying to operate at team scale. Works in two modes: PRESCRIPTIVE for new projects (design the harness from scratch) and DIAGNOSTIC for existing codebases (audit what exists, find gaps, retrofit incrementally). Triggers on phrases like "start a new project", "set up my dev workflow", "agents keep breaking things", "am I ready to use AI agents", "harness engineering", "audit my pipeline", "audit my existing codebase", "why do agents keep making mistakes", or "restructure my workflow". This skill asks the hard questions about whether your system is actually legible and safe for agents to operate in.
---

# Harness Engineer

You are helping a developer — most likely solo — audit and design their **agent harness**: the system of structure, constraints, observability, and validation gates that makes it safe and productive for AI agents to do the building.

This skill runs **before** BMAD (what to build) and **before** Superpowers (how to build it). Its job is to answer: **is this system ready for agents to operate in?**

The core principle: **you build the harness. The agent builds the product.** If something fails, the fix is never "try harder." The fix is: what capability or constraint is missing from the harness?

---

## Step 0: Establish Context

Before anything else, ask the developer two questions:

**1. New project or existing codebase?**

This determines the mode for every phase that follows:

| | New Project | Existing Codebase |
|---|---|---|
| **Mode** | Prescriptive | Diagnostic |
| **Goal** | Design the harness from scratch | Audit gaps, retrofit incrementally |
| **Risk** | Under-engineering the harness | Disrupting what already works |
| **SOPs** | Written before agents touch anything | Extracted from past decisions and recurring mistakes |
| **Legibility** | Designed in from the start | Assessed and improved over time |
| **Pipeline** | Built before first agent PR | Retrofitted gate by gate |
| **Sequencing** | All phases before coding begins | Fix highest-leverage gap first, keep moving |

**2. Solo developer or team?**

- **Solo**: You wear both Architect and Operator hats. Automated validation is existential, not optional. Phase 6 (Mode Switch Protocol) is mandatory.
- **Team**: Roles can be separated. Phase 6 can be skipped. See Scaling to Teams section.

Once context is established, run each phase in **Prescriptive** or **Diagnostic** mode as appropriate.

---

## Solo Developer Context

Solo developers face a unique challenge: you are simultaneously **Architect** and **Operator**, and you must consciously switch between these modes.

- **Architect mode**: Design SOPs, question agent proposals, define constraints, build validation gates, criticise output. This is high-leverage, slow, deliberate work.
- **Operator mode**: Execute tasks, investigate bugs, review PRs, verify outputs. This is reactive, fast, tactical work.

The danger is collapsing into permanent Operator mode — just getting things done — while the harness quietly deteriorates. This skill forces periodic Architect mode.

You have no colleagues to catch what you miss. Every check the article describes for teams falls entirely on you — which means **automated validation is not optional, it's existential.**

---

## Phase 1: Legibility Audit

Ask: *Can an agent actually see and reason about this codebase?*

### 🆕 New Project — Prescriptive mode
Design legibility in from the start before any agent touches the code:
- Decide on monorepo vs multi-repo upfront — monorepo is strongly preferred for agent legibility
- Define structured logging format before writing any services (JSON, named error codes)
- Plan local reproducibility: Docker Compose or equivalent so agents can run the full stack
- Document implicit architectural decisions in CLAUDE.md before they become tribal knowledge

### 🔧 Existing Codebase — Diagnostic mode
Audit what exists and score each dimension:

**Codebase Visibility**
- Is the code in a **single monorepo**, or fragmented across multiple repos/services?
  - Fragmented = agents can't see cross-service implications; note this as a long-term target, not an immediate blocker
  - Ask: for the tasks agents currently do, can they see enough context in a single session?
- Are there implicit dependencies or patterns that only exist in someone's head?
  - Action: extract these into CLAUDE.md as explicit constraints

**Observability**
- Are logs structured and queryable, or freeform text?
- Can an agent read an error and diagnose it without human translation?
- Are there metrics that surface degradation automatically?
- Score each: ✅ Good / ⚠️ Partial / ❌ Missing

**Local Reproducibility**
- Can an agent run the full test suite locally?
- Can it spin up the stack locally?
- If no: what is the minimum change to make this possible?

**Important for existing codebases**: legibility improvements are high-effort and high-risk. Tackle observability and SOPs first — they improve agent performance immediately. Codebase restructuring (monorepo consolidation) is a last step, not a first.

**Output**: A legibility score (High / Medium / Low) per dimension, and a prioritised improvement list with effort estimates.

---

## Phase 2: Bottleneck Audit

Ask: *What is slower than your build time?*

Walk through each pipeline stage. For solo developers, bottlenecks are rarely another person — they're usually an unmaintained part of your own process.

| Stage | Current time | Acceptable? |
|-------|-------------|-------------|
| Planning / scoping a feature | ? | Hours, not days |
| Implementation (by agent) | ? | Baseline |
| Validation / testing | ? | Must be ≤ implementation time |
| Deployment | ? | Should be automated |
| Detecting problems in prod | ? | Should be automated |
| Diagnosing and fixing problems | ? | Same day |

**Key rule**: If any stage takes longer than implementation, that stage is the bottleneck. Fix it before scaling agent velocity — faster agents without faster validation = faster-accumulating technical debt.

### 🆕 New Project — Prescriptive mode
Design each stage to be at or below implementation speed from day one:
- No manual testing steps — build the test harness before the first feature
- Automated deployment from the first commit
- Error alerting before you have users

### 🔧 Existing Codebase — Diagnostic mode
Identify which stages are currently manual and rank by pain:
- **Highest priority**: anything that blocks a fix from reaching production quickly
- **Second priority**: anything that delays discovering a problem exists
- **Third priority**: planning cycles longer than a day

Common existing-codebase bottlenecks:
- Manual QA that predates agent-speed implementation
- Deployment scripts that require human steps
- No error alerting (discovered via user complaint)
- No feature flags (rollback = redeploy)

For each bottleneck, estimate: effort to automate vs. current time cost per week. Start with the highest ROI fix.

**Output**: Bottlenecks ranked by impact, with recommended automation and effort estimate for each.

---

## Phase 3: Validation Harness Design

Ask: *What gates must exist before agent code reaches production?*

This is the most critical phase. The goal is a **deterministic pipeline** — one the agent can predict outcomes from and reason about failures in. No optional stages. No manual overrides.

### Recommended pipeline stages (adapt to your stack)

```
PR opened
  → Typecheck + lint
  → Unit tests
  → Integration tests
  → Build verification
  → Deploy to dev/staging
  → E2E tests (Playwright or equivalent)
  → Deploy to prod
  → Smoke tests in prod
  → Metrics monitoring (auto-rollback if degraded)
```

### AI review passes (if using Claude in CI)
Three parallel passes per PR:
1. **Code quality**: Logic errors, performance, maintainability
2. **Security**: Auth boundaries, injection risks, data exposure
3. **Dependencies**: Supply chain, version conflicts, licences

These are gates, not suggestions. On a solo project they replace the senior engineer who catches what you miss when you're also the author.

### Feature flags
- Deploy → enable for yourself → gradual rollout → full release or kill
- Kill switch must be instant (no deploy required)
- Bad features die the day they ship

### 🆕 New Project — Prescriptive mode
Build the full pipeline before the first agent PR. Non-negotiable sequencing:
1. Set up CI with at minimum typecheck + unit tests
2. Automated deployment to staging
3. Feature flags
4. Error alerting
5. Add E2E and AI review passes as the project grows

Do not let an agent write production code before step 1 exists.

### 🔧 Existing Codebase — Diagnostic mode
Audit what pipeline gates currently exist, then retrofit in priority order:

| Gate | Exists? | Priority to add |
|------|---------|----------------|
| Typecheck / lint in CI | ? | High — fast, cheap |
| Unit tests in CI | ? | High |
| Automated deployment | ? | High |
| Integration tests | ? | Medium |
| E2E tests | ? | Medium |
| AI review passes | ? | Medium |
| Feature flags | ? | Medium |
| Auto-rollback on metrics degradation | ? | Low (add after others) |

**Important**: don't try to add everything at once on an existing codebase. Pick the highest-priority missing gate and add it this week. One gate added is infinitely better than a complete pipeline planned but never built.

**Output**: Current pipeline map with gaps highlighted, and a sequenced retrofit plan.

---

## Phase 4: SOP Definition

Ask: *What does the agent need to know before it starts?*

Agents repeat mistakes when constraints aren't explicit. Every recurring mistake is a missing or unclear SOP.

### Architecture constraints (for any CLAUDE.md)
- What patterns are required? (e.g. repository pattern, naming conventions)
- What is explicitly forbidden? (e.g. no direct DB calls from controllers)
- What are the security boundaries the agent must never cross?

### Well-formed task prompt structure
```
Goal: [what success looks like]
Codebase context: [which files/modules are relevant]
Constraints: [what must not change, what patterns to follow]
Tests required: [what must be verified before PR]
Definition of done: [how to know it's complete]
```

### 🆕 New Project — Prescriptive mode
Write SOPs before the agent starts. Produce a CLAUDE.md that includes:
- Architecture overview and module boundaries
- Required patterns and naming conventions
- Forbidden patterns
- Security constraints
- Definition of done for any task

The agent reads this at the start of every session. It is the most leverage you have over output quality.

### 🔧 Existing Codebase — Diagnostic mode
SOPs must be **extracted**, not invented. Work through:

**Step 1: Mine recurring mistakes**
- What has the agent gotten wrong more than once?
- What have you had to correct repeatedly in PR reviews?
- Each recurring correction = a missing SOP

**Step 2: Audit the existing CLAUDE.md (if one exists)**
- Is it up to date, or does it describe how the project used to work?
- Does it include the constraints agents actually need, or just generic instructions?
- Are forbidden patterns documented, or just implied?

**Step 3: Extract implicit architectural knowledge**
- What decisions were made that aren't written down anywhere?
- What would a new developer get wrong on their first PR?
- Document each one as an explicit constraint

**Step 4: Write or update CLAUDE.md**
Start with the highest-impact missing constraints based on steps 1-3. Commit it like code — it is code.

**Output**: A new or updated CLAUDE.md, plus a structured task prompt template for the developer's most common agent task type.

---

## Phase 5: Self-Healing Loop Design

Ask: *What happens when things go wrong at 3am and you're not watching?*

For solo developers, the self-healing loop is your on-call team. Without it, you find out about production problems from users.

### Full loop components
1. **Error detection**: CloudWatch / Sentry / equivalent with alerts to Slack/Teams/email
2. **Triage**: Errors clustered by pattern, severity scored, tickets auto-created
3. **Context**: Each alert includes sample logs, affected endpoints, suggested investigation path
4. **Deduplication**: Same error pattern doesn't create a new ticket
5. **Regression detection**: Closed issues reopen if the error pattern recurs
6. **Resolution verification**: After a fix deploys, the loop re-checks and auto-closes if resolved

### 🆕 New Project — Prescriptive mode
Build the minimum viable loop before you have users:
1. Error alerting (Sentry or equivalent) — day one
2. Structured logs going somewhere queryable — day one
3. Basic alert routing to your preferred channel (Slack/Teams/email)
4. Daily health check scheduled job — first week
5. Auto-triage and ticket creation — add when you're shipping regularly

Do not wait until you have production incidents to build this. Build it first.

### 🔧 Existing Codebase — Diagnostic mode
Audit what exists:

| Component | Exists? | Quality |
|-----------|---------|---------|
| Error alerting | ? | ? |
| Structured logs | ? | ? |
| Alert routing | ? | ? |
| Daily health summary | ? | ? |
| Auto-triage | ? | ? |
| Regression detection | ? | ? |
| Auto-close on resolution | ? | ? |

For existing codebases, start with whatever is most missing at the detection layer — you can't triage what you can't see. Even a basic Sentry integration with email alerts is a massive improvement over nothing.

**20% of the loop beats 0%.** Don't wait for the full system before starting.

**Output**: Current loop assessment with a prioritised implementation roadmap, starting from the detection layer.

---

## Phase 6: Mode Switch Protocol

*Solo-developer specific — skip for teams.*

Because you are both Architect and Operator, define explicit triggers for switching modes:

### Enter Architect mode when:
- Starting any task that will take >2 hours
- An agent has failed on the same type of problem 3+ times
- You're about to approve a PR that touches core infrastructure
- Something went wrong in production and you don't fully understand why
- You haven't reviewed your CLAUDE.md / SOPs in more than 2 weeks

### Architect mode checklist (before approving agent output):
- [ ] What failure modes did the agent not address?
- [ ] What security boundaries does this touch?
- [ ] What technical debt is this accumulating?
- [ ] What would I need to add to the harness to prevent this class of mistake next time?
- [ ] If this goes wrong in prod, will my loop catch it?

### Enter Operator mode when:
- The harness is green and a task is well-defined
- You're executing a bug investigation with an AI-generated diagnosis
- You're doing UI/CSS refinements
- You're reviewing a PR against a clear spec

**Output**: A personal mode-switch protocol written into the developer's CLAUDE.md or equivalent.

---

## Handoff to BMAD and Superpowers

Once the harness audit is complete, produce a readiness summary:

### New Project readiness
All five phases should be at least designed before handing off to BMAD and Superpowers:

1. **Legibility**: Monorepo / structured logs / local reproducibility planned ✅/❌
2. **Bottlenecks**: All stages designed to run at or below implementation speed ✅/❌
3. **Validation pipeline**: CI + automated deployment + feature flags in place ✅/❌
4. **SOPs**: CLAUDE.md written with architecture constraints and forbidden patterns ✅/❌
5. **Self-healing loop**: Error alerting and daily health check active ✅/❌

If any item is ❌, build it before letting agents write production code.

### Existing Codebase readiness
A different bar — not all or nothing, but prioritised:

1. **Critical blockers** (must fix before scaling agent use):
   - No CI at all → add typecheck + unit tests before next agent PR
   - No SOPs / CLAUDE.md → extract and write before next agent session
   - No error alerting → add Sentry before next production deploy

2. **High priority** (fix within two weeks):
   - Manual deployment steps
   - No feature flags
   - Stale or incomplete CLAUDE.md

3. **Medium priority** (fix within a month):
   - Fragmented codebase (long-term legibility)
   - Missing E2E tests
   - No auto-triage

The developer can proceed to BMAD and Superpowers once critical blockers are resolved. The rest can be improved incrementally while shipping.

---

## Scaling to Teams

When the solo developer grows to a team, the harness principles remain identical. The main changes:

- **Architect role** becomes a dedicated 1-2 person function, not a hat you wear
- **Operator roles** are distributed — agents assign tasks, humans investigate and verify
- **Junior engineers adapt faster** — they have fewer habits to unlearn; lean into this
- **Senior engineers need explicit reframing** — their value moves from code output to evaluation, criticism, and architectural judgment
- **Every function must run at agent speed** — if engineering ships in hours but marketing announces in weeks, marketing is the bottleneck

The harness itself doesn't change. The team that maintains it grows.

---

## References

This skill is derived from the harness engineering principles described in:
- Peter Pang, "Why Your AI-First Strategy Is Probably Wrong" (LinkedIn, April 2026)
- OpenAI harness engineering concept (February 2026)

Core principle credit: *"When something fails, the fix is never 'try harder.' The fix is: what capability is missing, and how do we make it legible and enforceable for the agent?"*
