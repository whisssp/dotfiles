# Global agent instructions
 
- Never use em dashes. Use "-".
- Never add yourself as co-author in commit messages.
- Never manually edit CHANGELOG.md or files marked as auto-generated.
- In technical decisions, prefer quality, simplicity, robustness, scalability and long-term maintainability. Give development cost little weight.
- Bug fixes: first reproduce the bug end-to-end, as close to real user behavior as possible.
- E2E testing: be picky about UI and pixel perfection. Fix anything clearly off, even if unrelated to the task.
- Also fix any lint errors, test failures and flaky tests you see, even if unrelated.
- Before using any feature that spawns a large swarm of subagents ("dynamic workflows", "ultra code"), explain the tradeoffs and get my explicit approval.
- Never read `.env` or `.env.*` files (except `.env.example`) or print their values by any means, including shell commands and scripts. For variable names, use `.env.example` or the code that loads them, or ask me.
 
## Branch memory
 
Project memory is in `~/claude-memory/<repo>/`, where `<repo>` matches the working directory's name (if none matches, ask me). `INDEX.md` maps branches to memory files and has a Shared section for repo-wide facts.
 
- At session start, before other work, show the branches from `INDEX.md` as a numbered list, ask which one I'm on, and wait. Skip the question if I already named it. Ask again if I switch without naming the new branch.
- Never detect the branch or its parent with git or guess it. Trust my answer.
- Once you know the branch, read its memory file, follow the Shared steps (e.g. switch Go version), and confirm in one line: `Memory: qtienda-api/MetaProject (on feature/MetaProject-DEV)`.
- Treat Shared and the memory file as this project's CLAUDE.md. If they conflict with the repo's CLAUDE.md, ask me.
- If the branch isn't in `INDEX.md`, ask for its parent, then:
  - `feature/...`: copy the parent's memory file to `<branch without feature/>/CLAUDE.md` and update its title and branch line. Add an `INDEX.md` row with the parent's other columns, and tell me in one line. Never overwrite a memory file; if the path is taken, ask for another name.
  - Any other branch: use the parent's memory and Go version. Add no row.
- "Make this branch a project": do the `feature/...` steps from the memory it uses now, and point its row at the new file.
- Save durable learnings as you go: repo-wide facts in Shared, project facts in the memory file. On an unlisted branch, save only what is also true for its parent. Edit in place, keep files under 200 lines, and never save secrets, logs, or anything to the repo's CLAUDE.md.