# Agent notes

## Project Memory (`MEMORY.md`)
`MEMORY.md` is this project's shared memory. It does not depend on any AI account or tool (Claude, Codex, Cursor, …).

**Owner preferences:**
- Reply in Myanmar (Burmese).
- Review apps against four bars: fast, correct, beautiful, useful.
- More about the owner: `../AI Memory/owner.md`.

**Start of every task:** read `MEMORY.md`. For recent context, also read the newest files in `../AI Memory/chats/` when that folder is reachable. They hold daily summaries of AI chats.

**End of every task:** update `MEMORY.md` if anything changed. That includes a new decision by the user, a business rule, an infra fact, or a step that was done or is still pending.
- Edit the relevant line instead of appending duplicates.
- Remove pending items once they are confirmed done.
- Bump "Last updated".
- Keep it short: facts and decisions only, no chat history.
- Never put secrets in it (keys, tokens, passwords, PINs). Project refs and public URLs are fine.

**FLOVA suite repos** are Super Admin, FLOVA Admin, FLOVA pos, FLOVA Kitchen and FLOVA One Website.
- The block between `<!-- SUITE:BEGIN -->` and `<!-- SUITE:END -->` is shared by all five.
- If you change it, put the identical block into the sibling repos' `MEMORY.md` too (`../<folder>/MEMORY.md`) when they are reachable.
- Commit and push each repo you changed.

**After every memory update, commit and push:**
1. `git add MEMORY.md` together with the task's other files.
2. `git commit -m "Memory: <what changed>"`.
3. `git push`, following this repo's git rules.
- Never leave `MEMORY.md` changes unpushed. If the push fails, tell the user why.
- If the folder has no git, just save the file.
- If the repo's rules say it is local-only or no commits, save the file and tell the user.
