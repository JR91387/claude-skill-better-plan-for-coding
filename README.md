<img alt="better-plan-for-coding: a small block house standing on a blueprint" src=".github/brand/banner.jpg">

Approve one plan, then walk away. This skill builds your feature or app unattended, works around blockers, and resumes after a usage limit, crash or reboot.

## How it runs

```mermaid
flowchart LR
    A[Plan] --> B[You approve once] --> C[Builds phase by phase] --> D[Hand off]
```

## What you see

Every phase has a status and shows what it depends on.

```mermaid
flowchart LR
    N[⚪ Not started] --> P[🟡 In progress<br/>or at risk]
    P --> D[🟢 Done]
    P --> B[🔴 Blocked]
    B --> C[Run carries on with phases<br/>that don't depend on it]
```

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
