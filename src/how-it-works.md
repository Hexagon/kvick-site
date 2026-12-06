---
title: "How it works"
nav_order: 1
---

# How it works

> [!NOTE]
> This describes the plan. Details will change as the app is built.

## Opening Kvick

Every entry point opens the same input box, with the keyboard already up.

| Entry point | Taps | |
| ----------- | ---- | - |
| Digital assistant | 1 gesture | Swipe from a bottom corner, or long-press home or power. Set Kvick as the default assistant app. |
| Quick Settings tile | 2 | Pull down, tap. Works on every phone. |
| Back tap (Quick Tap) | 1 | On phones that have it: double-tap the back of the phone. |
| Home screen widget | 1 | A search bar. |
| Selected text | 2 | Select text in any app, choose *Kvick*, and run it as a command. |
| Share | 2 | Share a link to Kvick to save it under a short name. |

## From keystrokes to a result

Kvick tries each step in order and stops at the first confident match. The first three run on every keystroke and
take a few milliseconds.

1. **Alias**: one word to one target, such as `cr` → `github.com/hexagon/croner`.
2. **Template rule**: `gh croner py` matches the `gh` rule and becomes `hexagon/croner-py`.
3. **Ranking**: fuzzy matching, ordered by how often and how recently you chose each result.
4. **Meaning**: small on-device embeddings match what you typed against your history and rule descriptions.
5. **Language model** (optional, after enter): free text such as *"remind me about the croner release on Friday"*
   becomes a structured action. The model can only answer with a fixed set of actions.
6. **Fallback**: a web search, or *"make a rule from this?"*

## Finding the right repository

For `gh`, Kvick keeps a small index of the repositories of the owners you choose (for example `hexagon`), refreshed
once a day from the GitHub API. `gh croner py` is matched against that index first, then tried as
`hexagon/croner-py`, and only then searched on GitHub.

## Local by default

Nothing you type leaves the phone, except the calls a rule exists to make (such as fetching the repository index
from GitHub). Language models run on the device: Gemini Nano where the phone has it, otherwise a small open model that
you choose to download.
