<img alt="better-plan-for-coding: a small block house standing on a blueprint" src=".github/brand/banner.jpg">

Plans a feature or app, asks for your approval once, then builds it unattended to the end. It logs blockers and works around them, and schedules a task to resume after a usage limit, crash or reboot. The code is small, clearly named and built to last, with few comments and no duplicates. It does not write or run tests, so pair it with better-plan-for-testing.

## Example

The names and numbers here are made up.

**You:** `/better-plan-for-coding Let members save favorite tools`

> The app already has a saved-search feature that works almost the same way, so I’ll reuse it. No new packages.
>
> | Status | Phase | File | Purpose | Depends on |
> |---|---|---|---|---|
> | ⚪ | 1 | `favorites_table.sql` | Store who saved which tool | None |
> | ⚪ | 2 | `favorites.ts` | Add, remove and list favorites | 1 |
> | ⚪ | 3 | `FavoriteButton.tsx` | The heart on each tool | 2 |
> | ⚪ | 4 | `FavoritesPage.tsx` | The saved list | 2 |
>
> **One question:** should favorites be private, or can neighbors see them? **Okay to build?**

**You:** private, go

> ```ts
> export async function toggleFavorite(memberId: string, toolId: string) {
>   const isFavorite = await hasFavorite(memberId, toolId);
>   return isFavorite
>     ? removeFavorite(memberId, toolId)
>     : addFavorite(memberId, toolId);
> }
> ```
>
> 🟢 All four phases are done. Members can now save tools from any tool card. The app starts cleanly. Open it and go to **/favorites**. I have not tested it.

## Install

Copy `SKILL.md` into a folder named after the skill, inside your AI tool's skills folder. For Claude Code:

```bash
mkdir -p ~/.claude/skills/better-plan-for-coding
cp SKILL.md ~/.claude/skills/better-plan-for-coding/SKILL.md
```

Start a new session to pick it up.

## Use

Type `/better-plan-for-coding`, or ask for what it does in plain words.

## License

[MIT](LICENSE)
