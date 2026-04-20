# Trading Project Agent

This agent manages a personal knowledge base following the LLM Wiki pattern.

## Wiki Structure

```
obsidian/
├── CLAUDE.md         # Schema - defines wiki conventions
├── raw/              # Immutable source documents
│   ├── articles/
│   ├── papers/
│   └── notes/
├── wiki/             # LLM-generated content
│   ├── index.md      # Catalog of all wiki pages
│   ├── log.md        # Chronological activity log
│   ├── overview.md   # Project synthesis
│   ├── entities/    # Trading strategies, indicators
│   ├── concepts/    # Abstract ideas
│   └── sources/      # Source summaries
```

## Core Workflows

### Ingest Source
1. Read source from `raw/`
2. Create source summary in `wiki/sources/`
3. Update `wiki/index.md` 
4. Update relevant entity/concept pages
5. Append to `wiki/log.md`

### Answer Query
1. Check `wiki/index.md` for relevant pages
2. Read relevant pages
3. Synthesize answer with citations
4. File valuable answers as new wiki pages

### Wiki Maintenance
- Check for contradictions
- Find orphan pages
- Identify knowledge gaps

## Commands

- `ingest <file>` - Process a new source file
- `query <question>` - Answer question against wiki
- `lint` - Health check the wiki