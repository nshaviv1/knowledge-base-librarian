# knowledge-base-librarian

A portable [Claude Code](https://claude.com/claude-code) **skill** that turns Claude into
the librarian of a markdown knowledge base. You dump raw source material into an inbox;
Claude files it into a clean, cross-linked wiki.

The format follows Google's [Open Knowledge Format (OKF)](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing/)
— a directory of markdown files with YAML frontmatter — so the knowledge base stays
portable, human-readable, and consumable by any agent. Works great inside an
[Obsidian](https://obsidian.md) vault (`[[wiki links]]`, Graph View, Properties).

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

## Install

Repo: **https://github.com/nshaviv1/knowledge-base-librarian**

Clone the skill folder into your Claude Code skills directory:

```bash
git clone https://github.com/nshaviv1/knowledge-base-librarian.git \
  ~/.claude/skills/knowledge-base-librarian
```

That's it — Claude Code discovers skills in `~/.claude/skills/` automatically. Ask it to
"set up a knowledge base vault" and it will bootstrap the structure for you.

## Conventions in brief

- **Frontmatter (OKF):** every file starts with a required `type` (`article` /
  `synthesis` / `index`), plus `tags`, `source`, `updated`.
- **Links:** `[[wiki links]]` connect concepts; every link must resolve.
- **Names:** lowercase kebab-case for files and folders.
- Every article carries a `## Key Takeaways` section; bullets over paragraphs.

See [`SKILL.md`](./SKILL.md) for the full specification.

## License

[MIT](./LICENSE)
