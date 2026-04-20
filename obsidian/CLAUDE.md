# Trading Wiki Schema

This wiki tracks the trading project - scope definition, implementation, and ongoing learnings.

## Directory Structure

```
obsidian/
├── raw/                    # Immutable source documents
│   ├── articles/          # Web articles, blog posts
│   ├── papers/            # Research papers, whitepapers
│   └── notes/              # Personal notes, meeting records
├── wiki/                   # LLM-generated content
│   ├── index.md           # Catalog of all wiki pages
│   ├── log.md             # Chronological activity log
│   ├── overview.md        # High-level project synthesis
│   ├── entities/          # Specific items (strategies, indicators, assets)
│   ├── concepts/          # Abstract ideas and patterns
│   └── sources/           # Source summaries and citations
└── CLAUDE.md              # This schema
```

## Page Conventions

### Entity Pages (`wiki/entities/`)

- Individual trading strategies
- Technical indicators (RSI, MACD, etc.)
- Asset classes or specific instruments
- Format: YAML frontmatter + markdown body

### Concept Pages (`wiki/concepts/`)

- Abstract ideas: risk management, position sizing, market regimes
- Pattern analyses
- Comparison tables

### Source Pages (`wiki/sources/`)

- Summary of each ingested source
- Key takeaways
- Link to raw source

## Workflows

### Ingesting a Source

1. Read source from `raw/`
2. Create/update source page in `wiki/sources/`
3. Update `index.md` with new page entry
4. Update relevant entity/concept pages
5. Append entry to `log.md`

### Answering a Query

1. Check `index.md` for relevant pages
2. Read relevant pages
3. Synthesize answer with citations
4. If valuable, file as new wiki page

### Linting the Wiki

- Check for contradictions between pages
- Find orphan pages (no inbound links)
- Identify gaps needing new sources

## Index Format

Each `index.md` entry:
```
- [Page Name](wiki/path.md) — One-line summary | Source: N
```

## Log Format

Each `log.md` entry:
```
## [YYYY-MM-DD] type | Title

Brief description.
```

## Notes

- Always use YAML frontmatter with `tags`, `date`, `sources` on wiki pages
- Cross-reference with `[[wiki/page]]` Obsidian links
- Keep `index.md` sorted by category