# Three-Agent Workflow for Software Development with AI Coding Assistants

A method for shipping non-trivial software changes with AI coding
assistants (Claude Code, similar agentic CLI tools) while keeping
quality high, scope tight, and decisions auditable.

This workflow has been refined through one substantial project
(a block editor with 8+ tasks, several involving structural refactors,
debugging sessions, and discovered bugs handled as sibling tasks).
It is generic enough to apply to any software project where:

- You use an AI coding assistant that can execute shell commands and
  edit files (e.g. Claude Code).
- The work involves multiple sequential changes that benefit from
  audit trails.
- You want disciplined scope rather than fast-and-loose AI execution.

---

## 1. The core idea

A single AI agent given a complex task tends to drift: it scopes
creep, it implements its own diagnosis instead of yours, it tests
the wrong things, and the human ends up reviewing a large diff after
the fact without leverage to redirect.

The solution is to **split the work into three roles**, each played
by a separate agent session, with the human as orchestrator deciding
between them:

| Phase | Role | Mode | Output |
|-------|------|------|--------|
| 1 | **Audit** (read-only) | plan mode | `01-audit.md` |
| 2 | **Plan + Execute** (new session) | plan mode → execute | `02-plan.md` + `03-diff.patch` |
| 3 | **Adversarial review** (separate session) | plan mode | `04-review.md` |

Between each phase, the human reads the artifact, approves or
redirects, and only then unleashes the next phase. The agent never
implements without a written plan, and the plan never lands without
adversarial review.

---

## 2. Why three agents and not one

Each role has a different optimal posture:

- **Audit** must say "I don't know yet" and ask. Its job is to
  diagnose, not to fix. Mixing it with execution destroys honesty:
  an agent that knows it will implement next is biased to
  over-confidence about the diagnosis.

- **Plan + Execute** must implement faithfully against the audit's
  diagnosis. It does NOT re-diagnose. If it disagrees with the
  audit, it stops and asks. This separation prevents the
  "implementer-as-architect" trap.

- **Adversarial review** must be free of context contamination. A
  reviewer that helped write the code is biased to approve it. A
  fresh session with no memory of the implementation reasoning is
  what catches the subtle bugs.

Empirically, this separation catches things a single-agent loop
misses. The reviewer regularly rejects PRs the implementer was
sure about — and the rejections are usually right.

---

## 3. Phase by phase

### Phase 1 — Audit

The agent reads the codebase, manually reproduces any reported bug,
and writes a diagnostic document. **It does not modify code.**

A good audit:

- Identifies the relevant files and quotes them with `file:line`.
- Diagnoses the root cause, not the symptom.
- Distinguishes "I know this" from "I assume this — need to verify".
- Proposes the minimum work needed.
- States risks and side effects.
- Ends with explicit open questions for the user.

A bad audit:

- Skips reading files and pattern-matches from intuition.
- Provides "definitive" diagnoses without evidence.
- Hides scope estimates ("just a quick fix" without measuring).
- Confuses bug symptoms with bug causes.

**The human reads the audit before approving Phase 2.** Decisions
that the audit surfaces (UX choices, scope trade-offs, "should we
also fix X while here") get answered by the human, not the agent.

### Phase 2 — Plan + Execute

Two sub-phases in one session.

**2A — Plan (plan mode).** The agent writes a step-by-step plan
based on the approved audit, including:

- Exact files and line ranges that will change.
- Test plan (with failing state and passing state described as
  observables, not as "tests will pass").
- Files explicitly NOT to modify.
- Manual verification steps.
- Rollback strategy.
- Diff budget (e.g. "< 60 lines"; if exceeded, justify).

The agent **stops and waits** for explicit human approval here.

**2B — Execute.** The agent implements the plan, runs all
verification commands, and reports verbatim output. It saves the
final `git diff` to `03-diff.patch`.

If verification fails, the agent stops — does not retry blindly.

### Phase 3 — Adversarial review

A SEPARATE session, opened with no context from Phase 2. The
reviewer reads:

- The audit (`01-audit.md`).
- The plan (`02-plan.md`).
- The diff (`03-diff.patch`).
- Every file the diff touched, in full.
- Adjacent code that the change interacts with.
- The tests added by the diff.

The reviewer applies the `adversarial-reviewer` skill (see
`/.claude/skills/adversarial-reviewer/`) and produces `04-review.md`
with a verdict: **APPROVE / APPROVE WITH CHANGES / REJECT**.

If REJECT or APPROVE WITH CHANGES, the human takes the review back
to a fresh Phase 2B session to apply fixes, then re-runs the
adversarial review. Two rounds is normal; three is the upper limit
before pair-debugging is more efficient than another agent round.

---

## 4. The artifacts directory

All workflow documents live at:

```
<repo_root>/.claude/workflow/tasks/<TASK_SLUG>/
├── 01-audit.md
├── 02-plan.md
├── 03-diff.patch
└── 04-review.md
```

`<TASK_SLUG>` is a short, kebab-case identifier like
`T4-context-menu` or `T7b-code-block-scroll-fix`.

**Always at the monorepo root**, never inside a submodule. Agents
working inside a submodule will otherwise interpret relative paths
relative to the submodule and write documents in the wrong place.

A helper script `init-task.sh` creates the folder with the right
permissions and adds it to `.gitignore` if you don't want to commit
the work-in-progress documents. See `claude-workflow-kit/.claude/`
for the template.

---

## 5. The human's role

This is the part most often missed in documentation about
AI-assisted workflows.

The human is not a passive reviewer of the AI's output. The human
is the **orchestrator**:

- Decides when to launch each phase.
- Reads the audit and answers its open questions.
- Approves or redirects the plan before execution.
- Decides what to do when the reviewer rejects.
- Notices when manual verification reveals bugs the tests missed.

For the orchestrator role to work well, having an LLM-driven
thinking partner (the role I personally occupy in the conversation
that produced this method) is enormously valuable. Not to execute,
but to:

- Anticipate trap conditions before the audit catches them.
- Confront the user when a decision is questionable.
- Generate calibrated prompts for each phase.
- Frame the next decision when the previous answer arrives.

If you have access to such a thinking partner, see
`ORCHESTRATOR_PROMPT.md` in the kit for a system prompt that
configures any sufficiently capable LLM into that role.

---

## 6. Sibling tasks for newly-discovered bugs

When manual verification of a completed task reveals additional
bugs (not regressions — genuinely new bugs that were latent), do
NOT extend the current task. Open a sibling task.

Convention: `<original>` followed by a letter:

- `T7` original task.
- `T7b` follow-up after manual verification finds bugs.
- `T7c` second follow-up if T7b also reveals bugs.

This:

- Keeps each merge traceable. The reviewer's APPROVE applies to a
  defined scope.
- Prevents scope creep against an already-approved review.
- Surfaces if a component is consuming too many rounds (3+
  sibling tasks on the same component = signal to consider a
  structural refactor or a pair-debug session, see §8).

---

## 7. The CLAUDE.md as institutional memory

Every project should have a `CLAUDE.md` at its root. It is the
first thing the AI reads in every session. It accumulates:

- The repository map (where things live).
- The stack and conventions (TypeScript strict? pnpm? specific
  test framework?).
- How to verify changes (typecheck command, lint command, dev
  server command).
- Submodule workflow if applicable.
- **Known traps**: gotchas discovered through real bugs, grouped
  by area (editor, tests, JavaScript quirks, git, etc.).

The CLAUDE.md grows with the project. When a bug is fixed and the
cause was a non-obvious trap, add a one-liner to CLAUDE.md so the
trap doesn't reappear.

Keep it under ~200 lines. If it grows beyond that, reorganize into
sub-sections. If it grows beyond ~400, split into separate skills.

**Important**: keep the project's CLAUDE.md (specific traps) separate
from `WORKFLOW.md` (the method itself). The method is portable
across projects; the traps are not.

---

## 8. Failure modes and when to step out of the workflow

The three-agent workflow is not magic. It fails predictably in
certain conditions, and recognizing them saves time.

### Failure mode 1 — Reviewer approves bugs

Symptom: the reviewer says APPROVE, but manual testing reveals the
bug. The reviewer's tests passed, but they tested structural
properties (`scrollHeight > clientHeight`, `count === 1`) instead
of user-observable behavior (the content actually scrolls).

Mitigation: for behavioral bugs (interaction, scroll, drag, hover,
keyboard), tests must exercise real input (`page.mouse.wheel(...)`,
pointer drag) and assert that observable state changed (different
content visible, element position changed). Structural assertions
prove existence, not behavior.

When this happens twice on the same task, **step out of the
workflow**. Open DevTools, debug live with a thinking partner,
identify the cause yourself, then write a surgical prompt for the
agent to apply a precise fix. The cost of three more rounds is
greater than 30 minutes of pair debugging.

### Failure mode 2 — Reviewer keeps approving, user keeps finding bugs

After 2+ rounds where the reviewer says APPROVE but the user
reports bugs after each merge, the workflow's automated phase is
exhausted. The next round is unlikely to close the gap. Switch to
pair debugging.

The `adversarial-reviewer` skill should include this as an
explicit instruction: when you see this pattern, recommend
human debugging instead of approving for the third time.

### Failure mode 3 — Endless sibling tasks on one component

Three or more sibling tasks (T7, T7b, T7c) on the same component
is a signal. Two possibilities:

- The architecture is wrong and a refactor is needed (a larger
  task with its own audit).
- The component is at the limit of what AI-assisted iteration can
  improve cleanly, and accepting current limitations as
  documented debt is the right move.

Both are legitimate. What is NOT legitimate is opening T7d, T7e,
T7f hoping each next round will finally resolve it. Stop and
decide.

### Failure mode 4 — Scope creep through "while I'm here" additions

The implementer agent finds adjacent broken code and "fixes" it,
expanding the diff beyond what the audit and plan covered. The
reviewer should reject this, but if it slips through, future tasks
inherit the unplanned changes.

Mitigation: the plan must explicitly list "files NOT to modify"
and the reviewer's checklist must verify them.

---

## 9. Submodules

If your repo uses git submodules, document the two-step commit
workflow in CLAUDE.md and audit prompts. The most common mistake:

1. Code change committed inside the submodule.
2. Parent repo's pointer NOT updated → next pull breaks because
   the parent's pointer references a commit that doesn't exist in
   the parent's view.

Convention: always two commits.

```bash
# Step 1: inside submodule
cd path/to/submodule
git status                   # verify NOT detached HEAD
git add ...
git commit -F /tmp/msg.txt
git push origin main

# Step 2: in parent repo
cd /path/to/parent
git add path/to/submodule
git commit -F /tmp/msg-root.txt
git push origin main

# Verify both clean
git status
```

Detached HEAD inside a submodule is a foot-gun: edits there become
orphaned commits when you next `git submodule update`. Always
verify "On branch main" before editing.

---

## 10. Skills

Two skills underpin this workflow. They live in
`.claude/skills/` and the AI loads them automatically when
relevant (Claude Code's skill system):

- **`critical-software-engineering`**: the mindset to apply when
  writing or reviewing code. Simplicity first, surgical changes,
  honesty over helpfulness, no abstractions for single-use code.

- **`adversarial-reviewer`**: the reviewer's posture. Look for what
  is missing or wrong, not what is good. Verdict: APPROVE only
  when there is nothing to fix. Tests that exercise interactions,
  not structural assertions, are required for behavioral bugs.

See `claude-workflow-kit/.claude/skills/` for ready-to-use copies.

---

## 11. What this method assumes

This method works best when:

- The agent has a coding-shell environment (file editing,
  command execution).
- The agent supports plan mode (Claude Code's `--permission-mode plan`
  or equivalent — the agent commits to thinking before doing).
- Tasks are non-trivial: more than a rename, less than a
  six-month rewrite. The overhead of three phases is excessive
  for trivial work.
- The human is willing to be the orchestrator. The method does
  not eliminate human judgment — it shapes it into a tractable
  loop.

For trivial tasks (one-line fix, copy edit), skip the workflow.
For exploratory research (figuring out what the project even is),
skip the workflow and chat freely. The three-phase loop is for
**production changes**.

---

## 12. Where to start

In a new project:

1. Copy `claude-workflow-kit/.claude/` to your project root.
2. Make `init-task.sh` executable and check it works.
3. Create a minimal CLAUDE.md with the project's stack and
   conventions (you can copy `CLAUDE.md.template` and fill
   in the blanks).
4. Open your AI coding assistant. Paste `ORCHESTRATOR_PROMPT.md`
   into a separate conversation if you have a thinking-partner LLM
   available.
5. For your first task: `./.claude/workflow/init-task.sh first-task`
   then open Phase 1 in your coding assistant.

The first task will feel verbose. By the third task, the rhythm
becomes natural. After ten, the workflow saves more time than it
costs.

---

*This document is the method, not the implementation. Adapt it
freely. If the workflow gets in your way more than it helps, you
are using it on the wrong kind of task.*
