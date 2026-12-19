# Breeze Changelogs

This repo hosts the changelog shown on the Breeze welcome screen. The app fetches
`CHANGELOG.md` from this repository at startup — edit the file here (or via the
GitHub web UI) and the app picks up the changes automatically. No rebuild needed.

## Format

```markdown
# Breeze vX.Y.Z — Month Year        <- release heading (repeat for older releases)

## SECTION NAME                     <- badge; color is picked automatically:
- changelog item                    NEW/FEATURE -> blue, IMPROVEMENT -> green,
- another item                      FIX/BUG -> red, anything else -> gray

Plain text lines are shown as notes.
```

Rules:
- `# ` starts a new release block (version/date line).
- `## ` starts a section; bullets (`- ` or `* `) under it become the items.
- Anything else is rendered as a plain note line.
- Keep it plain text — no images, tables, or code blocks.
