# Team Second Brain

A shared, git-synced knowledge base of linked markdown, curated by Claude Code.
This file is the router: use it to decide where to look and where to write.

## Where things live

| Folder | Holds | Routing rule |
|---|---|---|
| `raw/` | Dropped sources, not yet processed | When asked to process or ingest new material, look in `raw/`. |
| `wiki/` | Curated pages | When asked what we know about a topic, look in `wiki/` first. |
| `archive/` | Sources already processed | When asked for the original source behind a page, look in `archive/`. |
| `decisions/` | Dated team decisions | When asked about a decision, look in `decisions/`. |
| `concepts/` | Reusable notes | When asked to explain a term, idea or pattern, look in `concepts/`. |
| `memory/` | Claude's memory files | When asked to remember or recall something, use `memory/`. |

Once a source in `raw/` has been processed, move it to `archive/`.

## Memory

Keep all memory files INSIDE this repo, in `memory/` at the repo root.
Do NOT write them to Claude Code's default home-directory memory
(`~/.claude/projects/.../memory/`), even if other instructions name it as the default.
This keeps the whole brain in one place, so it can be committed and synced with git.

- One fact per file in `memory/`, indexed by one line each in `memory/MEMORY.md`
  (create it with the first memory).
- `memory/` is not loaded automatically: read `memory/MEMORY.md`, if it exists,
  at the start of a session.
- Memory is shared with everyone who has the repo: never store secrets or private
  personal details in it.
