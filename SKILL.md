---
name: better-plan-for-coding
description: Plan and write code for a feature or app, without testing. Use when the session is for building, not testing.
---
Goal: working code that is small, clear and easy to change.

1. Read the existing code. Note what to reuse and which style to follow.
2. Ask all open questions at once.
3. Write a short plan: files in build order, with one purpose each. Wait for approval.
4. Write the code:
   - Build the complete, lasting solution with the least code. No stop-gaps. Choose obvious over clever.
   - Reuse first: this project, then the language, then installed packages. Ask before adding a new package.
   - Use names that explain themselves. Comment only on a why the code cannot show.
   - Keep functions and files small, with one job each, in logical order.
   - Focus on long-term maintainability within context windows, language standards and our goals.
5. Remove duplicates, dead code, and comments that mention tickets or this conversation.
6. Check once that it compiles or starts. Fix it if not.
7. Do not write or run tests. Hand off in one line: what was built and how to open it.

Do not invent project rules. If one seems needed, ask.
