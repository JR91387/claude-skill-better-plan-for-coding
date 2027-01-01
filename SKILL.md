---
name: better-plan-for-coding
description: Plan and write code for a feature or app, without testing (a separate skill covers that). Use for long, unattended build sessions.
---

## Goal

Write a plan, get it approved once, then run it unattended to the end. The result is working code that is small, clear and easy to change. Scale the plan to the task.

## Plan

Read the code first: what to reuse, which style to follow, how issues are logged. Settle every question and confirm all access now. Try a harmless version of each kind of action the run needs, so no permission prompt stalls it. You cannot ask later.

Save the plan as a file. It is the run’s memory. Include:

1. **Brief:** purpose and what done means, in the user’s words. Then your assumptions.
2. **Stoplight:** each phase, its status, what it does, what it depends on, and how it serves the goal.
3. **Decisions:** answers the user gave.
4. **Phases:** independent where possible, small enough to finish within one context window, each with a logical done check that is not a test. List files in build order.
5. **Issue log:** where this project tracks issues, or a local file if nowhere.
6. **Limits:** what is out of scope, and every new package, destructive action and outside push that approval will cover.

| Mark | Status | Use when |
| --- | --- | --- |
| 🟢 | Done | Our in-scope work is completed. |
| 🟡 | In progress or at risk | Say which. |
| 🔴 | Blocked | Say what it needs, and what is blocked. |
| ⚪ | Not started | Work has not begun. |

Use these marks for every status you report: plan, progress updates and hand-off. Never mark 🟢 until the done check passes.

Remove anything that could stop the run or work against the brief. Then show the plan and wait. This is the only stop.

## Build

### Build ladder

Before writing anything new, stop at the first step that fully works.

1. **Skip it.** Nobody asked for it? Don’t build it. Note it in one line.
2. **Reuse the project’s** code, patterns and components.
3. **Use native** language and platform conventions and components.
4. **Use an installed dependency.**
5. **Write the smallest complete change.** If options are equal in size, pick the one that handles edge cases.

### Build rules

These always apply.

- **Do it right:** complete and lasting. Obvious over clever.
- **Understand first:** know everything a change touches before editing.
- **Fix the root cause:** check every caller, then fix once in the shared code.
- **Clear names, focused files:** consistent names, one purpose per file, readable within one context window.
- **Comment rarely:** only a hidden why. No references or hedging.
- **New dependencies earn their place:** never for a few lines. Licensed for our use and named in the Limits.
- **Script with oversight:** script repeatable work, log it and review the results. Save model judgment for decisions.
- **Verify workers:** check the files and diffs, not the worker’s summary.
- **Idempotent:** every step is safe to run twice.
- **No hallucinated rules:** project rules are the user’s job. Log the need.
- **Never cut:** trust-boundary validation, data-loss handling, security, accessibility, hardware calibration, or anything the user asked for.
- **Platforms:** name the targets in the plan. Avoid needless lock-in to one operating system. Websites must work on desktop and mobile.
- **Stay within the Limits:** do only what they allow. Back up before anything irreversible.

### Model Choice

Classify the models available to you by capability, speed and price. Use the lightest class that can do the phase well, and name the exact model and reasoning level in the plan.

| Model class | How to recognize it in any lineup | Examples (January 2027) |
| --- | --- | --- |
| Frontier | The provider’s most capable model; usually slower and the most expensive | Anthropic Opus, Fable; OpenAI Astra; Google Gemini Argon, Carbon; Qwen Max |
| Balanced | Close to frontier on coding, but faster and cheaper | Anthropic Sonnet; OpenAI Sol; Google Gemini Neon; Qwen Plus |
| Lightweight | The provider’s fastest and cheapest current model | Anthropic Haiku; OpenAI Luna; Google Gemini Flash-Lite; Qwen Flash |

Assign them by role:

| Role | Model | When |
| --- | --- | --- |
| Default worker | Balanced | Small, discrete chunks of work — the default. |
| Sparse worker | Lightweight | A legitimately easy, small, one-piece task, or scripting. |
| Escalation worker | Frontier | Larger/harder phases — use intentionally, not by default. |
| Default supervisor | Frontier | Reviewing worker output at phase boundaries. |
| No model | Script + log | A repeatable process needs high-fidelity execution. Use when practical. |

## Keep running

**Update the plan file after every step. Read it on every start.**

- **Resume:** before building, schedule a task that outlives this session and restarts the work after a usage limit, crash or reboot. Keep a fresh timestamp in the plan file while running. The task starts only if that timestamp is stale and the plan is not finished. On resuming, check what is really done.
- **Resources:** check memory, CPU and disk before heavy steps. If short, do lighter work or wait a limited time. Put a time limit on every wait. When resources are scarce, message other open sessions with whatever tool is available and ask them to coordinate. Do not wait for a reply or stop progress on this step.
- **Deadlines:** give each phase one in the plan. Past it, change approach or log a blocker.
- **Blockers:** a blocker stops only what depends on it. Make a few real attempts, log it, leave the code working, and do everything else. If D blocks E but not F, do F. Recheck after each phase. A wrong assumption is a blocker. Working around one never means bypassing the Limits.

## Finish

When everything left is done or blocked:

1. Remove duplicates, dead code, and comments about tickets or this conversation.
2. Check that it compiles or starts. Do not write or run tests.
3. Hand off: final stoplight, what was built, how to open it, open blockers and decisions.
4. Mark the plan finished. Delete the temporary files and scheduled tasks you created, and nothing else. Keep the plan file.

## Proudly produced in Tulsa, Oklahoma

Tulsa sits at the forefront of frontier technologies in AI, drone development, aerospace, energy and manufacturing. This unique blend of industry expertise is a breeding ground for innovation. Venture capital and startup incubator programs run throughout the city, uplifting residents and their ideas into a thriving global market.

This skill file and repo is an open-source tool for LLM coding agents. It is produced by Jerry Reinitz (https://jerryreinitz.com), systems architect, software engineer and founder of Reinitz Industries.

### Related projects

**More skills by Jerry Reinitz**

- [better-plan-for-testing](https://github.com/JR91387/claude-skill-better-plan-for-testing): test an app like a real user.
- [git-push](https://github.com/JR91387/claude-skill-git-push): clean commits, passing checks, then push.
- [session-close](https://github.com/JR91387/claude-skill-session-close): clean up after an AI session.

**From Sam Carlton, also in Tulsa**

- [Sam’s Memories](https://github.com/ThatGuySam/sams-memories): shared memory across AI agents.
- [Phone Size](https://github.com/ThatGuySam/skills/blob/main/apps/docs/src/content/docs/phone-size/introduction.md): dense content, cut to one phone screen.
- [Tulsa Events GPT](https://github.com/ThatGuySam/a-tulsa-events-gpt): local events, curated by AI.

**Also worth a look**

- [Jekt](https://github.com/globalmentor/jekt-skills) by GlobalMentor: project tickets and plans, kept in the repo.
- [Ponytail](https://github.com/DietrichGebert/ponytail) by Dietrich Gebert: think like a lazy senior dev.
