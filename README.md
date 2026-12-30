# rank5-content

The questions of [rank5](https://github.com/stuttgart-things/rank5): RankPrompts,
packs and personal-fact questions as reviewed YAML. Split out of the app repo
([ADR 0021](https://github.com/stuttgart-things/rank5/blob/main/docs/dev/adr/0021-content-repo-split.md)),
history included.

| Path | What |
|---|---|
| `prompts/<category>/<theme>.yaml` | RankPrompts, one file per theme (de + en, difficulty trio or a pool). Folder and file names are English; the `category` label inside keeps its key (some are German, e.g. `fahrzeuge` in `vehicles/`) until the keys are migrated |
| `prompts/packs/` | Packs: versioned selections of themes (ADR 0017/0018) |
| `prompts/schema.json`, `prompts/pack-schema.json` | The content contract the app's loader implements |
| `prompts/AUTHORING_PROMPT.md` | The authoring prompt used for generated drafts |
| `facts/` | Personal-fact questions (ADR 0004) |

## Standard mix

Every setup in the app starts with the **standard packs** ticked (ADR 0023,
[rank5#596](https://github.com/stuttgart-things/rank5/issues/596)). A pack joins
the standard mix with `spec.default: true`; `spec.defaultUntil: YYYY-MM-DD`
(optional, inclusive) lets a monthly pack drop out on its own. Only a
`status: stable` pack may be default.

```yaml
spec:
  status: stable
  default: true
  defaultUntil: 2027-01-31
```


### The basis pack

`prompts/packs/basis.yaml` is the core game: every theme that is fully
`stable` (all levels, German and English), except the special-interest
category IT & DevOps (`EXCLUDED_CATEGORIES` in the script). Those questions are
played by picking the `devops-nightly` pack. It is **generated** — after promoting questions to
`stable`, run

```sh
python3 scripts/basis-pack.py
```

and commit the result. CI fails when the file is stale. The validator also
requires the active standard packs together to offer at least **200** stable
themes, so a game started without adjusting anything always has plenty to
draw from. Add-ons (a monthly pack, `devops-nightly`) ride on top.
## Validate

CI runs the published rank5 image, the same validator the app uses:

```bash
docker run --rm -v "$PWD:/content:ro" ghcr.io/stuttgart-things/rank5:sha-41af9f5 validate /content/prompts
docker run --rm -v "$PWD:/content:ro" ghcr.io/stuttgart-things/rank5:sha-41af9f5 validate-facts /content/facts
```

`validate` checks the schema, pack semantics, pool playability (a pool must
play in more than one difficulty band), slugs (German bare, English `-en`) and
the topic blacklist.

## How content reaches the game

Today the app repo still ships its own copy of `prompts/` and `facts/`.
Next steps (rank5 milestone "Content-Repo-Split"):

1. ✅ every content merge on main releases `ghcr.io/stuttgart-things/rank5-content:sha-<7>`, one tar.gz layer with `prompts/` + `facts/` (stuttgart-things/rank5#557):
   ```bash
   oras pull ghcr.io/stuttgart-things/rank5-content:sha-<7> && tar -xzf rank5-content.tar.gz
   ```
2. the app pins `content.version` and pulls it at build time (stuttgart-things/rank5#558)
3. on apps-dev, Kargo promotes content on its own (stuttgart-things/rank5#559)
4. the app repo drops its copy (stuttgart-things/rank5#560)

Until step 4, content PRs still go to the app repo.
