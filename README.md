# Claude Workflow Kit

A portable kit for running a disciplined three-agent workflow
(audit → plan+execute → adversarial review) when using AI coding
assistants on software projects.

## What this is

A method, plus the scaffolding to apply it consistently across
projects. Distilled from real use on a non-trivial codebase with
8+ tasks, including refactors, debugging sessions, and bugs
discovered after merge.

## What's inside

```
claude-workflow-kit/
├── README.md                       ← this file
├── WORKFLOW.md                     ← the method (read this first)
├── ORCHESTRATOR_PROMPT.md          ← system prompt for thinking-partner LLM
├── CLAUDE.md.template              ← starter template for project memory
└── .claude/
    ├── workflow/
    │   ├── init-task.sh            ← creates a task folder
    │   ├── tasks/                  ← per-task artifacts go here
    │   └── templates/
    │       ├── P1-audit.template.md
    │       ├── P2-plan-execute.template.md
    │       └── P3-adversarial-review.template.md
    └── skills/
        ├── critical-software-engineering/
        │   └── SKILL.md
        └── adversarial-reviewer/
            └── SKILL.md
```

## How to use it on a new project

```bash
# From the kit root, copy into your project
cp -r claude-workflow-kit/.claude /path/to/your/project/
cp claude-workflow-kit/CLAUDE.md.template /path/to/your/project/CLAUDE.md
# Edit CLAUDE.md to reflect your project's stack and conventions
```

Then for each task:

1. Read `WORKFLOW.md` if you haven't (do this once).
2. Open your thinking-partner LLM in a separate chat and paste
   `ORCHESTRATOR_PROMPT.md` plus your project's `CLAUDE.md`.
3. Describe your task to the thinking-partner. It will generate
   the three prompts (P1, P2, P3) calibrated to your task.
4. Run `./.claude/workflow/init-task.sh <task-slug>` to create the
   task folder.
5. Open your coding assistant (Claude Code) and paste P1. Read
   the audit output it produces.
6. Bring the audit back to your thinking-partner. Approve or
   redirect. Then paste P2 to the coding assistant.
7. After implementation, open a SEPARATE coding assistant session
   for the adversarial review and paste P3.
8. If APPROVE: merge. If APPROVE WITH CHANGES or REJECT: fix and
   re-review.

## What this method optimizes for

- **Audit trail.** Every change has a written diagnosis, plan,
  and review. Six months later you can understand why.
- **Scope discipline.** The audit and plan bound what gets
  changed. Scope creep is caught by the reviewer.
- **Quality over speed.** Each task takes longer than ad-hoc
  prompting, but the diff merges cleanly and rarely needs to be
  redone.
- **Compound learning.** The CLAUDE.md grows with each task,
  encoding traps so they don't bite twice.

## What this method does NOT do

- It does not eliminate human judgment. The orchestrator role is
  yours (with or without a thinking-partner LLM).
- It does not work well for trivial tasks (one-line fixes, copy
  edits). Skip the workflow there.
- It does not work well for exploratory research ("what is this
  codebase?"). Just chat freely until you have a concrete task.
- It does not guarantee bug-free output. It is a forcing function
  for quality, not a magic spell.

## When to read what

- **Just want to try it on one task?** Read `WORKFLOW.md` sections
  1-3, then jump to "How to use it" above.
- **Want to understand the philosophy?** `WORKFLOW.md` in full.
- **Want to apply it across a team?** `WORKFLOW.md` + share this
  kit with the team. The skills are written to be picked up
  automatically by Claude Code; the prompt templates are starting
  points to adapt.

## A note on the orchestrator

The most valuable, hardest-to-document part of this workflow is
having a thinking-partner LLM in the loop. `ORCHESTRATOR_PROMPT.md`
configures any sufficiently capable model into that role.

If you skip the thinking-partner and just use the workflow with
your coding assistant alone, you still get the audit trail and
scope discipline. But you lose the upstream layer that catches
bad decisions before they become bad prompts.

I recommend trying both modes. Start with just the workflow on a
small task. Then on a more complex task, add the thinking-partner
and notice the difference.

## License

Use freely. Adapt freely. If you improve it, share back.
