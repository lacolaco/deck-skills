# deck-skills

Opinionated [Claude Code](https://claude.com/claude-code) skills for managing presentation decks with the [k1LoW/deck](https://github.com/k1LoW/deck) CLI. Each skill is self-contained — no companion `CLAUDE.md` or repo-specific knowledge is required at the install site.

## Skills

| Skill | Scope |
|---|---|
| `deck-new` | Create a new deck from a Google Slides template (0→1) **or** add a new slide to an existing deck (n→n+1) with a freshly minted 4-hex `key`. |
| `deck-edit` | Edit existing slides — body rewrite, layout swap, freeze/skip/ignore toggle, reorder. The slide's `key` is preserved through every edit. |

## Install

This repository is consumed via [`skills`](https://www.npmjs.com/package/skills) (the open agent-skill installer by Vercel Labs):

```sh
# In your deck project (writes to ./.claude/skills/)
npx skills add lacolaco/deck-skills

# Or globally for your user (writes to ~/.claude/skills/)
npx skills add lacolaco/deck-skills -g
```

`skills` records the install in `skills-lock.json`. Commit that lockfile alongside your deck source so reproducible installs work for collaborators.

## Requirements

- [`deck` CLI](https://github.com/k1LoW/deck) **v1.24 or newer** — the skills depend on the `key` page-configuration field introduced in v1.24 (k1LoW/deck#527).
- `python3` — for the 4-hex `key` mint procedure used by `deck-new` (`python3 -c "import secrets; print(secrets.token_hex(2))"`).
- `pdftoppm` (from [`poppler`](https://poppler.freedesktop.org/)) — for the PDF render verification step.

## Opinionated choices

These skills are not neutral baselines; they encode the conventions the author uses in practice. If you prefer different choices, fork.

- **`key` format is 4-hex** (`a7b5`, `c9d2`), minted via `python3 secrets.token_hex(2)`. The deck CLI itself treats `key` as opaque, so any string would work; 4-hex is just what this skill set picks.
- **`breaks: true`** is assumed in every deck's frontmatter (line breaks render as `<br>`).
- **`deck-new` enforces a two-stage hard gate**: scaffolding (URL → `deck doctor` → `mkdir` → `deck new --base` → `ls-layouts`) finishes before any slide content is written; authoring (topic / real title / outline / smoke-test apply) is a separate gate that must pass before body content is added.
- **`deck-edit` treats the `key` as immutable** — the field is the stable identifier for commit messages and conversation, so renaming one is forbidden under every edit kind.
- **`deck apply` is run without user approval** (it is reversible via `deck.md` revert + re-apply). Exactly one `deck apply --watch` is kept running per session.

## License

[MIT](./LICENSE) © Suguru Inatomi
