---
name: file
description: Capture something the user points at in the current conversation as a page in this second brain, after they approve a preview. Use when the user says "/file", "file this", or "file that decision in the brain". Not for outside sources (use ingest) or ordinary file operations.
---

# File knowledge from this conversation

All paths are relative to the repo root.

1. **Know what to capture.** Use exactly what the user pointed at. If they didn't say, ask "What should I capture?" and stop until they answer. Don't go through the rest of the conversation for more. If a needed fact is missing, ask or mark it unclear; never guess.

2. **Pick the type and folder.** The routing table in `CLAUDE.md` wins if it differs.
   - Decision (something the team chose) -> `decisions/YYYY-MM-DD-short-title.md`, using the decision date, or today's date if unknown (say which in the page)
   - Concept (a term, metric or idea) -> `concepts/`
   - Entity (a person, team, system or thing) -> `wiki/`

3. **Check for an existing page.** If there is one, plan an update instead of a duplicate. If the new information contradicts it, keep both claims and point out the conflict.

4. **Draft the page.** Match the style of the pages in that folder and keep it to a few lines.
   - Follow "Relationship types" in `CLAUDE.md` exactly: its labels only, in its frontmatter format, linking only to existing pages. If no label fits, ask.
   - Use `documented_in` only if a real source page exists. Otherwise end the page with `Captured from a conversation on YYYY-MM-DD.`
   - Leave out secrets and private personal details.

5. **Show it and wait.** Show the file path, whether it is new or an update, and the full page (for an update, also what changes). Include any links you'd add to other pages. Ask for approval, then stop. Write nothing until the user approves. If they ask for changes, show the revised version and wait again.

6. **Write only what was approved.** Check that the YAML parses and every link resolves, then report the path. Don't commit unless asked.
