# bidama-bunsho

bunsho (文書): document — Markdown as a first-class value: `.md` text parsed into one typed tree (CommonMark, GFM and mdast node kinds, `hon` blocks as `fact` nodes), rendered back in one canonical formatting, read by kind (`extract`), by section and node by node (`walk`, `map_nodes`), and moved between directories (`rebase`)

bunsho (文書): a blue bidama: document — Markdown as a first-class value

## Use

In a project's Bluefile:

```
source("bidama-bunsho", "github:pleme-io/bidama-bunsho", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("bunsho", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/bunsho/bunsho.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/bunsho` with its history.
