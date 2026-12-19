# CLAUDE.md — rank5-content

Content only: YAML, no code. The format, validator and game rules live in
[stuttgart-things/rank5](https://github.com/stuttgart-things/rank5) (see its
CLAUDE.md, "Content format"). Validate every change with the command in the
README before opening a PR.

## Authoring convention

- **One file per theme**, file and folder names in English
  (`movies/box-office.yaml`), documents separated by `---` at column 0.
  Repo docs (README, CLAUDE.md) are English too. `AUTHORING_PROMPT.md` is the
  LLM system prompt of `rank5 gen` and stays as it is.
- **Bilingual:** German is the bare slug, English the same slug with `-en`
  (`lang: en`); values identical. Never `-de`.
- **Difficulty trios:** a theme ships as leicht (1), mittel (2), schwer (3) in
  the same direction — wide spread + famous items = leicht, tight spread +
  obscure items = schwer. **Pools** (`pool: "true"`, 8–20 items) replace the
  trio: the game draws five and derives the difficulty.
- **Status:** new content lands as `status: testing`; promote to `stable` after
  a playtest. `volatile: "true"` marks values that drift (records, followers,
  populations) for periodic re-checks.
- **Values** are approximate unless sourced; say so in `source`.
- Store `value` + `order`, never a rank.
