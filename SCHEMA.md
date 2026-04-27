# Entry schema

Every file under `entries/` is a YAML document describing one
recipe. The filename must match the entry's `id`
(`entries/<id>.yaml`).

## Required fields

| Field         | Type   | Notes |
|---------------|--------|-------|
| `id`          | string | Lowercase, alphanumeric + hyphens. Must match the recipe's `recipe.json` `id` and the YAML filename. |
| `repo`        | string | `<owner>/<name>` on GitHub. Public repo. |
| `name`        | string | Mirrors `recipe.json` `name`. Display title on the agora page. |
| `description` | string | Mirrors `recipe.json` `description`. 10–500 characters. Multi-line OK. |
| `author`      | string | Display name of the recipe's author. |
| `authorUrl`   | URL    | Link to the author (GitHub profile, personal site, etc.). |

## Optional fields

| Field      | Type        | Default  | Notes |
|------------|-------------|----------|-------|
| `ref`      | string      | `main`   | Branch or tag the install snippet clones. |
| `tags`     | string list | `[]`     | Free-form, lowercase, hyphenated. |
| `featured` | boolean     | `false`  | Featured entries sort first. |
| `addedAt`  | date        | —        | `YYYY-MM-DD` the entry was accepted. Used for sort order. |

## Example

```yaml
id: impersonate-meta
repo: huangzesen/impersonate-meta
name: Impersonation Methodology
description: |
  Reusable methodology for distilling any academic or public figure
  into a deep persona skill via an agent network. Distilled from the
  Marco Velli case.
author: Zesen Huang
authorUrl: https://github.com/huangzesen
tags: [methodology, persona]
featured: true
addedAt: 2026-04-27
```

## Why mirror metadata from `recipe.json`?

The recipe's own `recipe.json` is the source of truth for the recipe
itself. The agora YAML mirrors `name` and `description` so that the
website can render the index without making network calls during
build. The cost is that an entry can drift from upstream over time —
that is acceptable for an index that is curated by hand.

## Validation

The website validates entries against this schema (Zod) at build
time. Invalid entries fail the build, so reviewers should preview the
build locally or rely on CI before merging.
