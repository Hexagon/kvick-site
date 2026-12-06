---
title: "Rules"
nav_order: 2
---

# Rules

> [!NOTE]
> A draft. The syntax is defined in
> [kvick/docs/plan/04-rules.md](https://github.com/Hexagon/kvick/blob/main/docs/plan/04-rules.md) until the rule
> engine exists; then its tests are the definition.

Rules live in a TOML file:

```toml
[defaults]
github_owner = "hexagon"

# An alias: one word, one target
[alias]
cr = "https://github.com/hexagon/croner"

# A template rule: the rest of the words become {repo}
[[rule]]
trigger = "gh"
args    = "repo..."
resolve = "github_repo"     # look it up in the repository index, fuzzy
open    = "https://github.com/{repo}"

# A pattern with a typed value
[[rule]]
trigger = "gh"
pattern = "{repo...} #{n:int}"
open    = "https://github.com/{repo}/issues/{n}"

# An action instead of a link
[[rule]]
trigger = "t"
pattern = "{duration}"
action  = "timer"
```

- `{x...}` takes the rest of the words, joined with `-`; `{x...|join: }` joins them with spaces.
- A rule with `resolve` ranks its candidates by use; one without fills in the template as it is.
- Rules can be shared as a link or a QR code and imported in the app.

## Rule packs

Ready-made sets of rules are collected in [Hexagon/kvick-rules](https://github.com/Hexagon/kvick-rules), one TOML
file per pack, each rule with a description and examples. Packs so far: GitHub, developer docs (npm, JSR,
crates.io, MDN) and everyday actions (timer, map, Wikipedia). Contributions are pull requests to that repository.
