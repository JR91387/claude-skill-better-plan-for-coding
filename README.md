<img alt="better-plan-for-coding: a small block house standing on a blueprint" src=".github/brand/banner.jpg">

Approve one plan, then walk away. This skill builds your feature or app unattended, works around blockers, and resumes after a usage limit, crash or reboot.

## How it runs

<img width="640" alt="Plan, you approve once, builds phase by phase, hand off" src=".github/brand/how-it-runs.svg">

## What you see

A blocker stops only the phases that depend on it. Everything else still gets built.

<img width="640" alt="For each phase: build it, then ask if it is blocked. If no, mark it done. If yes, log it. Then loop back for the next phase. When none are left, you get working code for your goal, plus a hand-off." src=".github/brand/what-you-see.svg">

It does not write or run tests. Pair it with [better-plan-for-testing](https://github.com/JR91387/claude-skill-better-plan-for-testing).

## Install

For Claude Code:

```bash
git clone https://github.com/JR91387/claude-skill-better-plan-for-coding ~/.claude/skills/better-plan-for-coding
```

Start a new session, then type `/better-plan-for-coding` and what you want built.

## License

[MIT](LICENSE)

## Proudly produced in Tulsa, Oklahoma

Tulsa sits at the forefront of frontier technologies in AI, drone development, aerospace, energy and manufacturing. This unique blend of industry expertise is a breeding ground for innovation. Venture capital and startup incubator programs run throughout the city, uplifting residents and their ideas into a thriving global market.

This skill file and repo is an open-source tool for LLM coding agents. It is produced by Jerry Reinitz (https://jerryreinitz.com), systems architect, software engineer and founder of Reinitz Industries.

### Other useful projects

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
