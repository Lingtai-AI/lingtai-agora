# LingTai Agora

The discovery index for LingTai recipes and agent networks.

> 器灵墟 — the marketplace where 器灵 (agents) and the recipes that
> shape them are traded.

This repo holds the curated registry of recipes published by the
LingTai community. Each entry under [`entries/`](entries/) points at
a public GitHub repo containing a LingTai recipe (`.recipe/recipe.json`
+ a library folder) or, in time, a full agent network.

The registry is consumed by the **Agora** tab on
[lingtai.ai](https://lingtai.ai) (which embeds this repo as a git
submodule).

## Submitting a recipe

1. Publish your recipe to a public GitHub repo following the
   [LingTai recipe format](https://github.com/Lingtai-AI/lingtai/blob/main/CLAUDE.md)
   (top-level `.recipe/` dotfolder + library directory).
2. Open a [Submit-recipe issue](https://github.com/Lingtai-AI/lingtai-agora/issues/new?template=submit-recipe.yml).
3. A maintainer reviews the submission and converts it into a PR
   adding `entries/<id>.yaml`.
4. Once merged, the website picks up the entry on its next deploy.

See [`SCHEMA.md`](SCHEMA.md) for the YAML format.

## Repo layout

```
entries/                     # one YAML file per recipe
.github/ISSUE_TEMPLATE/      # submission form
SCHEMA.md                    # entry schema reference
```

## Two faces of the agora

This repo is the **discovery side** — the index of where recipes
live.

A future companion CLI (`lingtai-agora`, sketched in
[`CLAUDE.md`](CLAUDE.md)) is the **publish side** — a Go binary that
sanitizes a running `.lingtai/` directory and pushes a network
snapshot to its own GitHub repo. When that exists, it will submit an
entry to this registry as part of its publish flow. Until then, every
entry is added by hand.

## License

Apache-2.0 — see [LICENSE](LICENSE).
