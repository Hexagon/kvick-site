---
title: "Rules"
description: "Kvick's rules: a small TOML file you own. Template rules, aliases, default triggers from kvick-rules, and your own."
nav_order: 4
---

# Rules

Everything Kvick can do is a rule. The default rules come from
[kvick-rules](https://github.com/Hexagon/kvick-rules); your own live in a `rules.toml` on your phone, which you edit
in Kvick's settings: one shortcut or command at a time in a form, or the whole file under *Advanced*.

```toml
# Aliases: one word, one link or app
[alias]
cr = "https://github.com/hexagon/croner"
j = "app:com.sonelli.juicessh"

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
| `{n:phone}` | a phone number: `0701234567`, `+46701234567`, `070-1234567` |
| `{duration}` | `10m`, `90s`, `1h30` (for `action = "timer"`) |
| `{time}` | `7`, `7:30`, `0730`, `7pm` (for `action = "alarm"`) |
| other text | itself, such as `#` or `pr` |

In `open`, words are joined with `-` (`croner py` → `croner-py`); `{q|join:+}` joins them with `+`, for searches. Words
are encoded for URLs. `{github_owner}` and other settings can be used as well.

`open` and shortcuts take web links, `geo:`, `tel:`, `sms:`, `mailto:` and other apps' own
links, such as `spotify:`. Files, scripts and paths are not opened.

`args = "q..."` is short for `pattern = "{q...}"`. A rule with `resolve = "github_repo"` looks its words up in the
repository index (see [How it works](/how-it-works/#finding-the-right-repository)).

## Pack settings

A pack declares what you can set for it, and Kvick shows it on the pack's own page under *Settings → Rule packs*,
like preferences in Raycast extensions or the configuration of Alfred workflows:

```toml
[[setting]]
key = "github_owner"      # used in open as {github_owner}
title = "Your GitHub user or organization"
description = "gh croner opens <this>/croner."
type = "text"             # text, list (comma separated) or choice (with options = [...])
default = ""              # used until you set a value
placeholder = "hexagon"
required = true           # until set, typing gh offers "Set up gh", which opens this setting
```

Values are layered: the pack's default, then what you set in the app, then `[defaults]` in your own `rules.toml`.
You can also turn a whole pack off on your phone.

## Actions and subcommands

Besides `open`, a rule can have an `action`: `timer` (`t 10m`), `alarm` (`a 6:45 gym`, in the phone's clock app) or
`settings`, which opens a page of the phone's
settings by name (`s hotspot`, `s bt`, `s battery`), or an app's info page (`s juicessh`).

A pattern of plain words beats a placeholder for the same trigger, so `gh feed` opens your feed rather than a
repository called `feed`; that one is still `gh hexagon feed`. Default subcommands are as permanent as triggers.

## Shortcuts from the input box

You do not have to open `rules.toml` for an alias. Type it:

| Type | Adds |
| ---- | ---- |
| `add juicessh as j` | `j` opens the JuiceSSH app |
| `add news.ycombinator.com as hn` | `hn` opens Hacker News |
| `add gh croner as cr` | `cr` opens what `gh croner` opens |
| `lägg till spotify som sp` | the same, in Swedish |

Press enter on *Add "j" → JuiceSSH*, and the alias is added under `[alias]` in your `rules.toml`. A name that is a
default trigger, or already one of yours, is refused. Apps also show up when you type their name: `juice` finds
JuiceSSH.

With the [on-device model](/on-device-ai/), you can say it in your own words, such as `make j open my ssh app`: under
*Make a rule*, the model rewrites it as `add JuiceSSH as j` for you to confirm.

## Default triggers

The first word of a default rule is registered in
[triggers.toml](https://github.com/Hexagon/kvick-rules/blob/main/triggers.toml), and once registered it keeps its
meaning for good: it is never removed, moved or given another meaning, so a command that works today works the same
way in every later version. Changes to the registry need the maintainer's review.

The full list, with every example, is on [Default rules](/rules/defaults/). It is generated from kvick-rules, so it
is always current.

## Your own triggers win

On your phone, a trigger in your own `rules.toml` replaces the default rules for that trigger. If `gh` should mean
your company's GitHub Enterprise, define `gh` in your rules; nothing changes for anyone else.

The [on-device model](/on-device-ai/) can write a rule for you when nothing matches, but never takes a default trigger
or one you use: it only adds new ones, after you have seen them.

## Rule packs

Packs are sets of rules for a purpose, in [kvick-rules](https://github.com/Hexagon/kvick-rules). [Default rules](/rules/defaults/)
shows them all, with a page for each. Every rule has examples, and every example is tested against Kvick's engine on
each change. New packs are pull requests to that repository.
