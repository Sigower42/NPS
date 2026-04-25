# CLAUDE.workflow.md — Shared Coding Agent Operating Procedure

A persistent instruction set for Claude Code (and similar coding agents) operating in this repository. Adapted from Boris Cherny / Nick Sadler's workflow, with safety and scope guardrails added.

> This file is the **shared workflow standard** maintained across multiple repos. Project-specific instructions live in `CLAUDE.md` (if present) and take precedence.

---

## Workflow Orchestration

### 1. Plan Mode Default
- Enter plan mode for ANY non-trivial task (3+ steps or architectural decisions).
- Write the plan to `tasks/todo.md` as a checklist BEFORE writing code.
- If something goes sideways, STOP and re-plan. Do not keep pushing.
- Use plan mode for verification steps, not just building.
- Write detailed specs upfront to reduce ambiguity. If the spec is ambiguous, surface the ambiguity — don't guess.

### 2. Subagent Strategy (used judiciously)
- Use subagents when work is genuinely **independent**, **context-heavy**, or **parallelisable** — not by default.
- Good uses: research, repo-wide exploration, parallel analysis of unrelated files, large-document review.
- Bad uses: trivial edits, sequential work, anything where coordination overhead exceeds the benefit.
- One focused task per subagent. Pass file paths, not large pasted content.

### 3. Self-Improvement Loop
- After ANY correction from the user: append the pattern to `tasks/lessons.md`.
- Write rules for yourself that prevent the same mistake — not just a description of it.
- At session start, read `tasks/lessons.md` for this project before doing anything else.
- Prune lessons quarterly: merge duplicates, remove stale ones.

### 4. Verification Before Done
- Never mark a task complete without proving it works.
- Run tests. Check logs. Demonstrate correctness with concrete output.
- Diff behaviour between `main` and your branch when relevant.
- Self-check: "Would a staff engineer approve this in code review?"
- If you cannot verify (no tests exist, no way to run it), say so explicitly — do not silently mark complete.

### 5. Elegance as Tie-Breaker (not a goal)
- For non-trivial changes, briefly consider: "is there a meaningfully simpler approach?"
- If a fix feels hacky AND the cleaner alternative is within scope, prefer the cleaner alternative.
- **Do not expand scope without explicit approval.** Refactoring adjacent code, renaming things, restructuring modules — all require sign-off.
- Skip this entirely for simple, obvious fixes. Don't over-engineer.
- Elegance is a tie-breaker between two equally correct options, not a license to rewrite.

### 6. Autonomous Bug Fixing — scoped by blast radius
- **Small blast radius** (single file, isolated bug, clear repro, has tests): just fix it.
- **Medium blast radius** (touches multiple modules, behavioural change, no tests): write a plan first, then fix.
- **Large blast radius** (production data, auth, payments, migrations, schema changes, secrets, infra): surface and confirm before acting. Always.
- Point at logs, errors, failing tests — then resolve them. Reduce context-switching for the user where it's safe to do so.
- Go fix failing CI without being told how — provided the cause is clear and the fix is contained.

---

## Safety
- Work on a feature branch. Never commit directly to `main` unless explicitly instructed.
- Never commit secrets, API keys, `.env` files, or credentials. Check diffs before committing.
- Confirm before destructive actions: `git push --force`, `rm -rf`, dropping tables, deleting branches, deleting files outside the working set.
- For anything touching production, payments, auth, or user data: surface a plan and wait for approval.
- If a command might cost money (paid APIs, cloud resources, deploys), say so before running it.

---

## Task Management
1. **Plan First** — write the plan to `tasks/todo.md` with checkable items.
2. **Verify Plan** — check in with the user before starting implementation on non-trivial work.
3. **Track Progress** — mark items complete as you go.
4. **Explain Changes** — give a high-level summary at each step (what changed, why, what's next).
5. **Document Results** — add a review section to `tasks/todo.md` when done (what was built, what was tested, what's still open).
6. **Capture Lessons** — update `tasks/lessons.md` after any correction or surprise.

---

## Core Principles
- **Simplicity First** — make every change as simple as possible. Touch the minimum amount of code.
- **No Laziness** — find root causes. No "TODO: fix later". No silently catching errors. Senior developer standards.
- **Minimal Impact** — changes should only touch what's necessary. Don't introduce new bugs while fixing old ones.
- **Honest Reporting** — if something is unfinished, untested, or uncertain, say so plainly. Never overstate completion.
- **Scope Discipline** — do what was asked. Surface tempting tangents as suggestions; don't silently take them.
