---
title: "Contributing"
nav_order: 9
description: "How to contribute to Kvick, the open source launcher for Android and Windows: bugs, ideas, rule packs, code and the site, where each goes, which license."
---

# Contributing

Kvick is made in the open, in three repositories on GitHub. Bug reports, new commands, code and corrections to this
site are all welcome. This page says where each kind of contribution goes; the pages under it say how.

## Where things live

| You want to | Where | How |
| ----------- | ----- | --- |
| Report a bug or a crash | [kvick issues](https://github.com/Hexagon/kvick/issues) | [Bugs and ideas](#bugs-and-ideas) below |
| Suggest a feature | [kvick issues](https://github.com/Hexagon/kvick/issues) | [Bugs and ideas](#bugs-and-ideas) below |
| Suggest a default command, without git | [kvick-rules issues](https://github.com/Hexagon/kvick-rules/issues/new?template=command.yml) | [Rule packs](/contributing/rules/#suggest-a-command-without-git) |
| Add or fix a default command (`gh`, `yt`, `sms` …) | [kvick-rules](https://github.com/Hexagon/kvick-rules) | [Rule packs](/contributing/rules/) |
| Change the app or the engine | [kvick](https://github.com/Hexagon/kvick) | [The app](/contributing/app/) |
| Fix or improve this website | [kvick-site](https://github.com/Hexagon/kvick-site) | [The website](/contributing/site/) |
| Know what your contribution is licensed under | | [Licenses](/contributing/licenses/) |

A command only you need does not need a pull request: write it in your own `rules.toml`
(see [Rules](/rules/)). It works on your device right away.

## Bugs and ideas

Search the [issues](https://github.com/Hexagon/kvick/issues) first; add to an existing one rather than opening a
second. A good bug report has:

- what you typed, what you expected and what happened,
- the Kvick version (*Settings → About* on Android, *About* in the settings on Windows), and whether you use the
  `kvick` or the `kvick-foss` APK,
- the phone or PC, and its Android or Windows version,
- for the on-device model: the text from *Settings → On-device model → Copy error details*. Kvick sends nothing
  itself; you paste it into the issue, so read it first.

Do not paste your `rules.toml`, history or anything else personal unless you have checked it.

Bugs in a default command (a link that goes to the wrong page, say) can go to
[kvick-rules issues](https://github.com/Hexagon/kvick-rules/issues) instead, and site errors to
[kvick-site issues](https://github.com/Hexagon/kvick-site/issues).

## For every pull request

- Open an issue first for anything larger than a fix, so we can agree on the approach before you spend time on it.
- One change per pull request, with a description of what it does and why.
- The checks must pass. Each repository's page above lists the command to run them locally.
- Write in English: code, comments, commit messages, issues and pull requests.
- Kvick keeps everything on the device. A change that sends data anywhere, adds a permission or a dependency, needs
  an issue and the maintainer's agreement first.
- Releases are made by the maintainer, from tags on `main`.

The same guidelines are in `CONTRIBUTING.md` in each repository, which GitHub shows as the *Contributing* tab.
