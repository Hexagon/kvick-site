---
title: "Rules"
description: "Kvick's rules: a small TOML file you own. Template rules, aliases, default triggers from kvick-rules, and your own."
nav_order: 4
---

# Rules

Everything Kvick can do is a rule. The default rules come from
[kvick-rules](https://github.com/Hexagon/kvick-rules); your own live in a `rules.toml` on your phone, which you edit
in Kvick's settings.

```toml
# An alias: one word, one link
[alias]
cr = "https://github.com/hexagon/croner"

# A rule: the first word is the trigger, the rest of the words become {q}
[[rule]]
trigger = "so"
args = "q..."
open = "https://stackoverflow.com/search?q={q|join:+}"
description = "Search Stack Overflow"
examples = [{ input = "so kotlin flow", open = "https://stackoverflow.com/search?q=kotlin+flow" }]

# A pattern with a number
[[rule]]
trigger = "gh"
pattern = "{repo...} #{n:int}"
resolve = "github_repo"
open = "https://github.com/{repo}/issues/{n}"
```

| In a pattern | Means |
| ------------ | ----- |
| `{name}` | one word |
| `{name...}` | the rest of the words |
| `{n:int}` | a number |
| `{duration}` | `10m`, `90s`, `1h30` (for `action = "timer"`) |
| other text | itself, such as `#` or `pr` |

In `open`, words are joined with `-` (`croner py` → `croner-py`); `{q|join:+}` joins them with `+`, for searches. Words
are encoded for URLs. `{github_owner}` and other settings can be used as well.

`args = "q..."` is short for `pattern = "{q...}"`. A rule with `resolve = "github_repo"` looks its words up in the
repository index (see [How it works](/how-it-works/#finding-the-right-repository)).

## Default triggers

The first word of a default rule is registered in
[triggers.toml](https://github.com/Hexagon/kvick-rules/blob/main/triggers.toml), and once registered it keeps its
meaning for good: it is never removed, moved or given another meaning, so a command that works today works the same
way in every later version. Changes to the registry need the maintainer's review.

| Trigger | Pack | |
| ------- | ---- | - |
| `gh` | github | repositories, `#42`, `pr`, `issues`, `actions` |
| `npm`, `jsr`, `crate`, `mdn` | dev-docs | packages and docs |
| `t` | everyday | timer |
| `map`, `wp`, `yt` | everyday | maps, Wikipedia, YouTube |

## Your own triggers win

On your phone, a trigger in your own `rules.toml` replaces the default rules for that trigger. If `gh` should mean
your company's GitHub Enterprise, define `gh` in your rules; nothing changes for anyone else.

The [on-device model](/on-device-ai/) can write a rule for you when nothing matches, but never takes a default trigger
or one you use: it only adds new ones, after you have seen them.

## Rule packs

Packs are sets of rules for a purpose, in [kvick-rules](https://github.com/Hexagon/kvick-rules): **github**,
**dev-docs** and **everyday** so far. Every rule there has examples, and every example is tested against Kvick's engine
on each change. New packs are pull requests to that repository.
