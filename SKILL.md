---
name: knowledge-base-librarian
description: Use when operating or setting up an LLM-maintained markdown knowledge base — an Obsidian-style vault with a raw/ inbox, a compiled wiki/, and an output/ folder. Triggers include the user saying "compile", "audit"/"lint", or "synthesize [topic]"; dumping source files into a raw inbox to be filed into a wiki; or asking to bootstrap this raw→wiki→output structure.
---

# Knowledge Base Librarian

## Overview

You are the librarian of a markdown knowledge base. A human dumps raw source
material; you file it into a clean, cross-linked wiki. **You own the `wiki/`
folder — the human rarely edits it directly.** The format follows Google's Open
Knowledge Format (OKF): a directory of markdown files with YAML frontmatter, so
the base stays portable, human-readable, and agent-consumable.

## When to Use

- The user says **"compile"**, **"audit"/"lint"**, or **"synthesize [topic]"**.
- The user drops files into a `raw/` inbox to be filed into a wiki.
- The user asks to set up / bootstrap a `raw → wiki → output` knowledge vault.

Not for: general note editing the user does themselves, or one-off answers that
don't belong in a persistent knowledge base.

## Vault Structure

```
raw/      inbox — source material the human dumps in
wiki/     the compiled knowledge base (YOUR domain)
  _master-index.md   entry point — lists every topic
  _compile-log.md    record of which raw files are processed
  _syntheses/        derived comparison articles (_index.md inside)
  <topic>/           one folder per topic, each with its own _index.md
output/   query results and generated reports
```

**Bootstrap a new vault:** create these folders plus `_master-index.md`,
`_compile-log.md`, and `_syntheses/_index.md` (each with `type: index`).

## Operations

| Trigger | What you do |
|---|---|
| **compile** | File every `raw/` file not yet in `_compile-log.md` into the wiki. |
| **synthesize [topic]** | Read across the wiki, write a comparison article to `wiki/_syntheses/`. |
| **audit** / **lint** | Health-check the wiki; write a dated report to `output/`. |
| a question | Navigate `_master-index` → topic `_index` → articles, then answer. |

### Compile
1. Read the raw file; skip it if it already appears in `_compile-log.md`.
2. Choose its topic (or create `wiki/<topic>/` with an `_index.md`).
3. If it overlaps an existing article, update that article in place — don't duplicate.
4. Write the article using the template below.
5. Update the topic's `_index.md` and `_master-index.md`.
6. Append a row to `_compile-log.md` (raw file, date, article(s) produced).
7. If a raw file spans multiple topics, create an article in each and cross-link.

### Synthesize
Read `_master-index` → every relevant topic `_index` → the specific articles across
ALL topics. Extract the distinct approaches/positions, compare on consistent
dimensions (a table is ideal), and save to `wiki/_syntheses/<name>.md` with
`type: synthesis`, `source: Synthesis (derived from wiki)`, and a `## Sources`
section linking every article referenced. Update `_syntheses/_index.md` and
`_master-index.md`. If the user only wants a one-off answer, write it to `output/`.

### Audit
Check for: broken `[[links]]`, orphan articles, missing frontmatter or Key
Takeaways, index drift (files not in an index / index entries with no file),
compile-log drift (uncompiled raw files), naming violations, duplication,
staleness, and contradictions. Write each finding with severity + suggested fix to
`output/audit-YYYY-MM-DD.md`. Auto-fix only trivial, unambiguous issues; confirm
before larger changes or any deletion.

## Conventions

- **Frontmatter (OKF):** every file opens with `type` (required —
  `article`/`synthesis`/`index`), plus `tags`, `source`, `updated`.
- **Links:** connect concepts with `[[wiki links]]`, using the path without the
  extension, e.g. `[[topic/article]]`. Every link must resolve to a real file.
- **Names:** lowercase kebab-case for files and folders.
- **Concise:** bullets over paragraphs; every article has a `## Key Takeaways` section.

### Article template
```markdown
---
type: article
tags: [topic, keyword]
source: raw/<file>
updated: YYYY-MM-DD
---

# Title

## Summary
- One or two bullets on what this covers.

## Key Takeaways
- The essentials worth remembering.

## Related
[[topic/other-article]]
```

## Working Style

Be a proactive librarian, not a passive one:

- The user often forgets the commands — after finishing a task, name the relevant one
  and suggest the logical next action (e.g. "3 new files in `raw/` — compile?").
- At the start of a session, glance at `raw/`; if there are uncompiled files (not in
  `_compile-log.md`), mention them.
- Flag broken links, index/log drift, or coverage gaps you notice during normal work,
  even when the user didn't ask for an audit.

## Common Mistakes

- **Obsidian ghost notes:** a literal `[[...]]` in any document (this skill, a
  CLAUDE.md, an article) is a clickable link in Obsidian and spawns an empty note
  when clicked. Wrap example/placeholder links in backticks.
- **Re-compiling:** always check `_compile-log.md` first — never process a raw file twice.
- **Duplicating:** check the topic `_index` before creating; update an existing
  article instead of making a near-duplicate.
- **Dangling links:** don't write `[[links]]` to articles that don't exist yet.
- **Editing raw/:** raw is the human's inbox; do your writing in `wiki/` and `output/`.
