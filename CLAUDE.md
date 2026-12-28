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

## Relationship types

Links between notes are typed. This is a CLOSED vocabulary: use only these labels.
Read each one as "this note `<label>` the target".

| Label | Use when |
|---|---|
| `changes_metric` | This decision changes how the target metric is defined or calculated. |
| `decided_by` | The target person or group made this decision. |
| `documented_in` | The target is where this is written down: the source behind the note (in `archive/`) or a system that records it. |
| `supersedes` | This note replaces the target, which no longer applies. |
| `depends_on` | This note needs the target to be true, available or defined first. |
| `owns` | This person or team is accountable for the target. |
| `priced_after` | This item's price is set after, and based on, the target. |
| `mentions` | This note refers to the target and no stronger label applies. |

Every typed link MUST use this exact frontmatter format:

```yaml
---
decided_by:
  - "[[dana]]"
changes_metric:
  - "[[net_revenue]]"
---
```

- Each label is its OWN top-level property in the YAML frontmatter, at the very top of the file.
- Its value is always a LIST of `[[wikilinks]]`, even for one target, each in quotes so the YAML stays valid.
- Every target MUST be a real `[[wikilink]]` to an existing file, never a plain string. This is what lets
  Obsidian make it a clickable link and draw the edge in its graph.
- Do NOT nest the labels under a single `relations:` key (Obsidian renders that as raw JSON and draws no
  edges), and do NOT use a `type:`/`target:` structure.
- If no label fits a relationship, ask the user before inventing a new one. Do not hide it under `mentions`.
- Leave out labels that have no targets, and list each target once, under its strongest label.
- Every note wikilinked in the body also appears in the frontmatter. Inline `[[wikilinks]]` in the text are still fine.
- This applies to notes in `wiki/`, `decisions/` and `concepts/`. Leave `archive/` sources as they arrived.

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
