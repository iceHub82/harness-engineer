# Harness-engineer

> *A Claude Code skill that asks the hard questions before agents touch your codebase.*

Most teams bolt AI onto their existing process and wonder why it keeps breaking things. The problem is not the model. The problem is the system around the model.

**Harness engineering** is the practice of designing that system — the structure, constraints, observability, and validation gates that make it safe and productive for AI agents to do the building. When something fails, the fix is never "try harder." The fix is: what capability is missing from the harness?

This skill runs that audit for you.

---

## The AI-First Development Trilogy

`harness-engineer` is designed to work as the first step in a three-skill stack:

```
harness-engineer  →  BMAD  →  Superpowers
   Is the system       What to    How to build
   agent-ready?        build      it correctly
```

| Skill | Domain | Question it answers |
|-------|--------|-------------------|
| **harness-engineer** | Infrastructure | Is my system ready for agents? |
| **[BMAD](https://github.com/bmad-code-org/BMAD-METHOD)** | Product | What should we build and how is it structured? |
| **[Superpowers](https://github.com/obra/superpowers)** | Execution | How do we build it with discipline? |

BMAD handles product discovery, PRDs, architecture, and sprint planning. Superpowers enforces TDD, structured planning, subagent execution, and code review. **harness-engineer is the prerequisite for both** — it ensures the system they operate in is legible, validated, and observable before a single line of agent-generated code is written.

---

## What It Does

When you activate this skill, it walks you through six phases:

1. **Legibility Audit** — Can an agent actually see and reason about your codebase? Checks monorepo structure, structured logging, and local reproducibility.

2. **Bottleneck Audit** — What in your pipeline is slower than your build time? Identifies where agent velocity is being wasted.

3. **Validation Harness Design** — What gates must exist before agent code reaches production? Designs a deterministic CI/CD pipeline with AI review passes and feature flags.

4. **SOP Definition, ADRs, and Spec-Driven Development** — What does the agent need to know and why? Builds or audits your `CLAUDE.md`, captures architectural decisions as ADRs so agents know *why* rules exist, and establishes a spec-driven development workflow so agents implement the right thing before writing a line of code.

5. **Self-Healing Loop Design** — What happens when things go wrong at 3am? Designs error detection, triage, and auto-resolution.

6. **Mode Switch Protocol** *(solo developers)* — How do you consciously switch between Architect mode (designing the system) and Operator mode (executing tasks)?

---

## Two Modes

The skill detects your context upfront and adjusts:

**🆕 New Project — Prescriptive mode**
Design the harness from scratch before agents touch anything. All phases run as design exercises. The output is a complete harness blueprint before a single line of code is written.

**🔧 Existing Codebase — Diagnostic mode**
Audit what exists and find the gaps. Each phase scores your current state and produces a prioritised retrofit plan. Critical blockers are separated from nice-to-haves so you can keep shipping while improving.

---

## Solo Developer First

This skill is designed primarily for solo developers operating at team scale with AI agents. The key insight: when you work solo, **you are simultaneously the Architect and the Operator**, and there is nobody else to catch what falls through the cracks.

Every automated check a team distributes across people falls entirely on you — which means automated validation is not optional, it is existential.

The skill includes a **Mode Switch Protocol** that helps you consciously switch between:
- **Architect mode** — design SOPs, question agent proposals, build validation gates
- **Operator mode** — execute tasks, investigate bugs, review PRs

The skill also scales cleanly to teams. See the [solo-mode reference](skills/harness-engineer/references/solo-mode.md) for the full breakdown.

---

## Installation

### Direct install (recommended to start)

From within Claude Code:
```bash
/plugin marketplace add iceHub82/harness-engineer
/plugin install harness-engineer@harness-engineer
```

Or clone and install locally:
```bash
git clone https://github.com/iceHub82/harness-engineer.git
cp -r harness-engineer/skills/harness-engineer ~/.claude/skills/
```

### Manual skill-only install
```bash
mkdir -p ~/.claude/skills/harness-engineer
curl -o ~/.claude/skills/harness-engineer/SKILL.md \
  https://raw.githubusercontent.com/iceHub82/harness-engineer/main/skills/harness-engineer/SKILL.md
```

Restart Claude Code after installation.

---

## Usage

The skill activates automatically on phrases like:

- *"start a new project"*
- *"set up my dev workflow"*
- *"agents keep breaking things"*
- *"am I ready to use AI agents"*
- *"audit my pipeline"*
- *"audit my existing codebase"*
- *"why do agents keep making the same mistakes"*
- *"harness engineering"*

Or trigger it explicitly:
```
Run a harness engineering audit on this project
```

---

## What You Get

The skill produces **artifacts**, not just conversation. These must exist as actual files before handoff to BMAD or Superpowers:

**For new projects:**
- `CLAUDE.md` — architecture constraints, forbidden patterns, definition of done
- A pipeline config (CI yaml or `harness/pipeline.md`) — at minimum typecheck + unit tests
- `harness/mode-switch.md` or mode-switch protocol written into CLAUDE.md
- A signed readiness checklist confirming all items before proceeding

**For existing codebases:**
- A scored audit across all five dimensions with ✅ / ⚠️ / ❌ per item
- A critical blockers list — items that must be resolved before agents write production code
- A gap-filling plan with sequenced priorities
- An extracted and formalised CLAUDE.md based on existing implicit rules

---

## Known Limitations

This skill was tested in practice and demonstrated a specific failure mode worth being honest about.

**The conversation trap**: it is easy to use the six phases as a discussion framework and then move on — treating the developer's "sounds good" as permission to proceed to BMAD or Superpowers before any concrete artifacts exist. This is wrong. Discussion without deliverables is not harness engineering.

The v1.1 update addresses this directly. The skill now:
- Warns explicitly about the "sounds good" trap
- Requires three concrete artifacts before handoff (CLAUDE.md, pipeline config, mode-switch protocol)
- Presents a signed readiness checklist the developer must explicitly approve
- Distinguishes between approving the framework and completing the harness

If you use this skill and find yourself in BMAD before those files exist — you did not finish the harness. Go back.

---

## Reference Files

The skill includes two reference documents loaded on demand:

- [`references/solo-mode.md`](skills/harness-engineer/references/solo-mode.md) — Deep dive on the Architect/Operator mode switch, the minimum viable solo harness, and how to extract SOPs from an existing codebase
- [`references/pipeline-templates.md`](skills/harness-engineer/references/pipeline-templates.md) — Ready-to-use pipeline configs for .NET/Azure DevOps, Node.js/GitHub Actions, Python/GitHub Actions, AI review passes, feature flag patterns, and a `CLAUDE.md` template

---

## Background

This skill was derived from:
- Peter Pang, *"Why Your AI-First Strategy Is Probably Wrong"* (LinkedIn, April 2026) — the CREAO case study that describes rebuilding an entire engineering workflow around agents
- OpenAI's harness engineering concept (February 2026)
- Anthropic's research on effective agent harnesses for long-running development

The core principle throughout: *when something fails, the fix is never "try harder." The fix is: what capability is missing, and how do we make it legible and enforceable for the agent?*

---

## Contributing

PRs welcome. The most useful contributions are:

- Additional pipeline templates for other stacks
- Edge cases the audit phases don't currently handle
- Solo developer patterns that aren't covered
- Real-world examples of harness improvements and their impact

---

## License

MIT
