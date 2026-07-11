# knowledge-base-librarian

A portable [Claude Code](https://claude.com/claude-code) **skill** that turns Claude into
the librarian of a markdown knowledge base. You dump raw source material into an inbox;
Claude files it into a clean, cross-linked wiki.

The format follows Google's [Open Knowledge Format (OKF)](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing/)
— a directory of markdown files with YAML frontmatter — so the knowledge base stays
portable, human-readable, and consumable by any agent. It runs in **two modes** — a
standalone [Obsidian](https://obsidian.md) vault (`[[wiki links]]`, Graph View,
Properties), or the `docs/` folder of a **code repository** read on GitHub (standard
Markdown links). See [Two modes](#two-modes) below.

## Demo

![Example session: compile a raw note, synthesize a topic, and audit the wiki](./demo.svg)

<sub>Illustrative example of the documented workflow — not a live recording.</sub>

## What it does

The vault has three zones:

```
raw/      inbox — you dump source material here
wiki/     the compiled knowledge base (Claude's domain)
output/   query results and generated reports
```

You drive it with a few simple commands:

| Say | Claude does |
|-----|-------------|
| **compile** | Files every new `raw/` file into the wiki (topic articles, indexes, a compile log). |
| **synthesize [topic]** | Reads across the wiki and writes a comparison article. |
| **audit** / **lint** | Health-checks the wiki (broken links, drift, gaps) and reports to `output/`. |
| _any question_ | Navigates the indexes and answers from the wiki. |

## Two modes

Same workflow, same OKF structure — only the link syntax and location change:

| | Vault mode (default) | Repo mode |
|---|---|---|
| **Where** | standalone `raw/` → `wiki/` → `output/` | a code repo's `docs/` folder |
| **Read in** | Obsidian | GitHub / any editor |
| **Links** | `[[wiki links]]` | standard `[text](path.md)` |
| **Entry point** | the vault | `README.md` / `CLAUDE.md` stay put |

Repo mode is the one to point at an existing codebase's docs: it keeps links
GitHub-safe (wikilinks render as broken text on GitHub) and leaves your `README.md`
and `CLAUDE.md` as the front door.

## Install

Repo: **https://github.com/nshaviv1/knowledge-base-librarian**

Clone the skill folder into your Claude Code skills directory:

```bash
git clone https://github.com/nshaviv1/knowledge-base-librarian.git \
  ~/.claude/skills/knowledge-base-librarian
```

That's it — Claude Code discovers skills in `~/.claude/skills/` automatically. Ask it to
"set up a knowledge base vault" and it will bootstrap the structure for you.

## Usage example

Say you're researching note-taking methods. Drop a rough note into the inbox — no
formatting required:

```markdown
# raw/zettelkasten.md
messy notes: zettelkasten = "slip-box". atomic notes, one idea each, densely
linked by ID. invented by niklas luhmann. emergence over hierarchy — structure
grows from links, not folders. downside: overhead, can over-link.
```

Then just talk to Claude in that folder:

```
You:     compile

Claude:  Compiled raw/zettelkasten.md → wiki/note-taking/zettelkasten.md
         (new topic "note-taking"). Updated the topic index, the master
         index, and the compile log. 1 file processed.
```

Once you've compiled a few related notes, ask for a comparison:

```
You:     synthesize note-taking

Claude:  Wrote wiki/_syntheses/approaches-to-note-taking.md — a table comparing
         Zettelkasten, PARA, and the Cornell method across structure, overhead,
         and best-fit use, linking back to each source article.
```

And to keep the base healthy:

```
You:     audit

Claude:  Report saved to output/audit-2026-07-11.md — found 1 broken link and
         2 orphan articles; everything else is consistent.
```

You can also just ask questions — Claude navigates the indexes and answers from the
wiki, citing the articles it used.

## Conventions in brief

- **Frontmatter (OKF):** every file starts with a required `type` (`article` /
  `synthesis` / `index`), plus `tags`, `source`, `updated`.
- **Links:** `[[wiki links]]` (vault mode) or standard `[text](path.md)` (repo mode)
  connect concepts; every link must resolve.
- **Names:** lowercase kebab-case for files and folders.
- Every article carries a `## Key Takeaways` section; bullets over paragraphs.

See [`SKILL.md`](./SKILL.md) for the full specification.

## License

[MIT](./LICENSE)
