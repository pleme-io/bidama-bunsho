---
kind: reference
lists: bidamas/*/
checked: 2027-01-01
---

# The bidama name ledger

Every bidama and level in this repository has a row here, carried from pleme-io/blue's `bidamas/NAMES.md` when the bidama moved.

## The ledger

| name | kanji | gloss | swept | verdict | note |
|---|---|---|---|---|---|
| `bunsho` | 文書 | document — Markdown as a first-class value: `.md` text parsed into one typed tree (CommonMark, GFM and mdast node kinds, `hon` blocks as `fact` nodes), rendered back in one canonical formatting, read by kind (`extract`), by section and node by node (`walk`, `map_nodes`), and moved between directories (`rebase`) | 2026-10-30 | KEEP | Realized from the provisional verb space `bunsho?` (docs/verbs/names/N2.tsv: KEEP, "documents: markdown PDF office"). Swept again 2026-10-30 with `rg --no-ignore -w -i` over pleme-io, controls firing (`shikumi` 1,683 files, `caixa` 138 repo dirs): `bunsho`, `bunshou` and 文書 hit only blue's own verb tables and graph files; 0 repo dirs, 0 design docs, 0 `keywords.tlisp` rows. Near in the distribution: `bunpou?` (文法, grammar, provisional) shares 文 and `bun`; N1.tsv records them distinct. Adjacent sense: `maakuappu` is XML markup, a different format; `hon` is the book that renders pages and is bunsho's first consumer (M3 of docs/MARKDOWN.md). |
