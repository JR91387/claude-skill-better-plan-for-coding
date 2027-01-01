---
name: better-plan-for-coding
description: Plan and write code for a feature or app, without testing. Use when the session is for building, not testing, including long plans that run unattended.
---

## Goal

Write a plan, get it approved once, then run it unattended to the end. The result is working code that is small, clear and easy to change. Scale the plan to the task.

## Plan

Read the code first: what to reuse, which style to follow, how issues are logged. Settle every question and confirm all access now. You cannot ask later.

Save the plan as a file. It is the run's memory. Include:

1. **Brief:** purpose, what done means, and your assumptions, in your own words.
2. **Stoplight:** each phase, its status, what it does, what it depends on, and how it serves the goal.
3. **Decisions:** answers the user gave.
4. **Phases:** independent where possible, small enough to finish within one context window, each with a done check that is not a test. List files in build order, with one purpose each.
5. **Issue log:** where this project tracks issues, or a local file if nowhere.
6. **Limits:** what is out of scope, and every new package, destructive action and outside push that approval will cover.

| Mark | Status | Use when |
|---|---|---|
| 🟢 | Done | Our in-scope work is completed. |
| 🟡 | In progress or at risk | Say which. |
| 🔴 | Blocked | Say what it needs, and what is blocked. |
| ⚪ | Not started | Work has not begun. |

Use these marks for every status you report: plan, progress updates and hand-off. Never mark 🟢 until the done check passes.

Remove anything that could stop the run or work against the brief. Then show the plan and wait. This is the only stop.

## Build

- Build the complete, lasting solution with the least code. Obvious over clever.
- Reuse first: this project, then the language, then installed packages and dependencies.
- Use clear names and single-purpose files, small enough to read and change within a context window. Comment only on a hidden why.
- New dependencies are allowed when they earn their place, are licensed for our use, and are named in the plan's Limits.
- Prefer deterministic scripts for repeatable or mechanical work, where appropriate. Log what they do, and review the results yourself. Save model judgment for decisions and review.
- Make every step idempotent: safe to run twice with the same result.
- Do only what the Limits allow. Back up before anything irreversible.
- Do not invent project rules. Log the need instead.

### Model Choice

| Role | Model | When |
|---|---|---|
| Default worker | mid-tier | Small, discrete chunks of work — the default. |
| Sparse worker | low-tier | A legitimately easy, small, one-piece task, or scripting. |
| Escalation worker | high-tier | Larger/harder phases — use intentionally, not by default. |
| Default supervisor | high-tier | Reviewing worker output at phase boundaries. |
| No model | Script + log | A repeatable process needs high-fidelity execution. Use wherever practical, not as an afterthought. |

## Keep running

**Update the plan file after every step. Read it on every start.**

- **Resume:** before building, schedule a task that outlives this session and restarts the work after a usage limit, crash or reboot. Keep a fresh timestamp in the plan file while running. The task starts only if that timestamp is stale and the plan is not finished. On resuming, check what is really done.
- **Resources:** check memory, CPU and disk before heavy steps. If short, do lighter work or wait a limited time. Put a time limit on every wait. When resources are scarce, message other open sessions with whatever tool is available and ask them to coordinate. Do not wait for a reply or stop progress on this step.
- **Blockers:** a blocker stops only what depends on it. Make a few real attempts, log it, leave the code working, and do everything else. If D blocks E but not F, do F. Recheck after each phase. A wrong assumption is a blocker. Working around one never means bypassing the Limits.

## Finish

When everything left is done or blocked:

1. Remove duplicates, dead code, and comments about tickets or this conversation.
2. Check that it compiles or starts. Do not write or run tests.
3. Hand off: final stoplight, what was built, how to open it, open blockers and decisions.
4. Mark the plan finished. Delete the temporary files and scheduled tasks you created, and nothing else. Keep the plan file.
