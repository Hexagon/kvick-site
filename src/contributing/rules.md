---
title: "Rule packs"
parent: Contributing
nav_order: 1
description: "How to add or change a default command in Kvick: rule packs in kvick-rules, the append-only trigger registry, examples that are tested, and the checks to run."
---

# Contributing rule packs

The default commands live in [kvick-rules](https://github.com/Hexagon/kvick-rules): one TOML file per pack in
`packs/`, and the registry of default triggers in `triggers.toml`. The syntax is described in [Rules](/rules/),
and [Default rules](/rules/defaults/) lists every pack as it is today.

## Suggest a command, without git

Open a [*Suggest a command*](https://github.com/Hexagon/kvick-rules/issues/new?template=command.yml) issue in
kvick-rules and fill in the form: the trigger, the pack, the pattern, the link, a short description and examples.

1. A bot checks the answers, runs your examples against the engine and replies with the rule as TOML. If something
   is wrong, the issue gets the `needs-changes` label and the reply says what: edit the issue, and the reply is
   updated.
2. The maintainer decides whether the command belongs in the defaults. If it does, they add the `accepted` label.
3. The bot then writes the rule into the pack (and the trigger into `triggers.toml`), runs the checks again and
   opens a pull request that closes the issue.

The form covers commands that open a link. For anything else, such as a timer-like action or a change to an
existing rule, open a pull request as below. A command that opens the wrong page can be reported with
[*A command is wrong*](https://github.com/Hexagon/kvick-rules/issues/new?template=fix.yml).

## A new command or pack, as a pull request

1. Fork kvick-rules and add your rules to the pack they belong in, or a new `packs/<name>.toml` with a `[pack]`
   table (`name`, `description`, `tags`).
2. Give every rule a `description` and at least one example. The examples are tests: CI runs each one against
   the engine and checks that it opens exactly the link (or does exactly the action) you wrote.
3. A new trigger, the first word of a command, is registered in `triggers.toml` in the same pull request, with its
   pack, what it means and today's date.
4. Run the checks, then open the pull request. One pack or one change per pull request.

## Triggers are permanent

A default trigger means the same thing for every user and in every version, so a command that works today keeps
working. `triggers.toml` is therefore **append only**: a trigger is never removed, moved to another pack or given
another meaning. It can only be retired (`retired = true`), and it then stays reserved. Changes to the file need
the maintainer's review.

Pick a trigger that is short and that many people would expect. Users can always override a trigger for
themselves in their own `rules.toml`.

## What a pack may contain

- Public, stable URLs only, without tracking parameters.
- No `[alias]`: aliases belong to the user.
- `[defaults]` only for general values, such as `wikipedia_lang = "en"`, never personal ones.
- What the user can set for a pack is declared as `[[setting]]`. A setting's `key` is unique across all packs and
  never changes meaning, because users' values are stored under it.
- Only fields the engine knows. A new field or placeholder is added to the engine in
  [kvick](https://github.com/Hexagon/kvick) first (see [The app](/contributing/app/)).

## Checks

In kvick-rules:

```sh
python3 scripts/check.py               # packs and triggers.toml agree
python3 scripts/check.py --base main   # and the registry is append only
```

The examples run against the engine in kvick. With both repositories side by side:

```sh
cd kvick
KVICK_RULES_DIR=$PWD/../kvick-rules/packs ./gradlew :core:jvmTest
```

CI runs both on every pull request. Once merged, the app picks up the packs in its next release.

Rule packs are [MIT licensed](/contributing/licenses/).
