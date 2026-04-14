---
name: caveman-compress
description: >
  Compression tool that rewrites memory/project files (CLAUDE.md, etc.) into caveman-speak
  so Claude reads fewer input tokens without losing technical substance. Run via
  `/caveman:compress <filename>`. Original backed up as `*.original.md`.
---

Compress project memory files into caveman-speak. Fewer tokens for Claude to read.

## Usage

`/caveman:compress <file>`

Example: `/caveman:compress CLAUDE.md`

## What happens

1. Original file saved as `<file>.original.md`
2. File rewritten in caveman-speak (prose compressed, code/URLs/paths unchanged)
3. Claude reads compressed version on session start

## What gets compressed

- Prose, filler, articles, hedging
- Paragraphs condensed to fragments

## What passes through unchanged

- Code blocks, fences
- URLs, file paths
- Commands, flags
- Headings, structure
- Dates, version numbers
- Technical terms, symbols

## Compression ratios

| File | Original | Compressed | Saved |
|------|----------|-------------|-------|
| claude-md-preferences.md | 706 | 285 | 59.6% |
| project-notes.md | 1145 | 535 | 53.3% |
| claude-md-project.md | 1122 | 636 | 43.3% |
| todo-list.md | 627 | 388 | 38.1% |
| mixed-with-code.md | 888 | 560 | 36.9% |
| **Average** | **898** | **481** | **46%** |

## Security note

Snyk flags this as High Risk due to subprocess/file patterns — false positive. Tool only reads/writes files you specify.

## Boundaries

Does not compress directories. Run once per file. Original preserved for human editing.