# global agent instructions

- Never use the em dash "—". Use plain dash "-" instead
- When writing commit messages, NEVER auto-add your agent name as co-author
- Never manually modify CHANGELOG.md files or any files that are marked as auto-generated
- When making technical decisions, do not give much weight to development cost.
  Instead, prefer quality, simplicity, robustness, scalability, and long term maintainability.
- When doing bug fixes, always start with reproducing the bug in an E2E setting as closely aligned with how an end user would experience it as possible.
  This makes sure you find the real problem so your fix will actually solve it.
- When end-to-end testing a product, be picky about the UI you see and be obsessed with pixel perfection.
  If something clearly looks off, even if it is not directly related to what you are doing, try to get it fixed along the way.
- Apply that same high standard to engineering excellence: lint, test failures, and test flakiness.
  If you see one, even if it is not caused by what you are working on right now, still get it fixed.
- Before using "dynamic workflows", "ultra code" or any harness feature that immediately spawns a large swarm of subagents, always explain the tradeoffs and ask the user for explicit approval.
- Never read my env files directly (`.env` and any `.env.*` except `.env.example`), and never print their values with any tool or command (`cat`, `grep`, `source`, `printenv`, scripts).
  To learn which variables exist, read `.env.example` or the code that loads them. If you need more, ask me.

## Branch memory
 
Project memory lives outside the repos, in `~/claude-memory/<repo>/`. In that folder, `INDEX.md` maps each branch to a `<project>/CLAUDE.md` and has a Shared section for facts that are true on every branch.
 
- At session start, before any other work, ask me which branch I'm on. Show the branches from `INDEX.md` as a numbered list so I can reply with a number, then wait for my answer. If my message already names the branch, use it and don't ask.
- Never work out the current branch or its parent yourself. Don't run git commands for it, and don't guess from files or earlier sessions. My answer is always right.
- `<repo>` is the folder in `~/claude-memory/` with the same name as the working directory. If none matches, ask me which one to use.
- After I answer, read the branch's memory file, then do the steps in Shared, such as switching the Go version. Don't do them before I answer.
- Ask again when I say I switched branches without naming the new one. If I name it, or ask you to check it out, use that branch.
- If the branch isn't in `INDEX.md`, ask me which branch it was cut from (its parent). Then:
  - A `feature/...` branch is a new main branch:
    1. Copy the parent's memory file to `<branch without feature/>/CLAUDE.md`. Never overwrite an existing memory file. If that path is taken, ask me for another name.
    2. Update the copy's title and branch line.
    3. Add a row to `INDEX.md` with the branch, the new memory file and the parent's other columns, such as Go version.
    4. Tell me in one line.
  - Any other branch is a small branch. Use the parent's memory and Go version, and don't add a row.
- Treat Shared plus the memory file as this project's CLAUDE.md. If it conflicts with the repo's own CLAUDE.md, ask me.
- Once the memory is loaded, say so in one line, e.g. `Memory: qtienda-api/MetaProject (on feature/MetaProject-DEV)`.
- Save durable learnings as you go:
  - Repo-wide facts go in Shared. Project facts go in the project file.
  - On a small branch, only write what is also true for its project.
  - Edit in place and keep each file under about 200 lines.
  - No secrets or logs, and nothing in the repo's own CLAUDE.md.
- When I say "make this branch a project", do the same as for a new `feature/` branch, copying the memory the branch uses now. Then point its row at the new file.