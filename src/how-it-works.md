---
title: "How it works"
description: "How Kvick turns a few keystrokes into the right result: entry points, rules, ranking that learns, the GitHub index."
nav_order: 3
---

# How it works

## From keystrokes to a result

As you type, Kvick looks in five places and ranks what it finds, in a few milliseconds:

1. **Aliases**: one word to one link, such as `cr` → `github.com/hexagon/croner`.
2. **Rules**: the first word picks the rule (`gh`), the rest fills it in: `gh croner py` → `hexagon/croner-py`. The
   more specific rule wins, so `gh croner #42` is the issue, not a repository called `croner-#42`.
3. **History**: what you ran before, found again from what you typed then, word by word: after `gh hexagon croner`,
   `gh h c` finds it, and so does `g h c`. The closest match comes first, then the one you use most.
4. **Answers**: arithmetic and units are worked out right in the list: `23*1.25`, `15% of 80`, `200 + 10%`, `72f c`,
   `5 km to mi`, `100 kmh mph`. A number with a unit alone (`38 c`) shows its usual counterpart. Enter copies the
   answer. No currencies: their rates would need the internet.
5. **The web**: a web search is always the last result.

Enter runs the first result. The list is ordered with the best result nearest the input, where your thumb is.

## It learns

Every time you run something, Kvick remembers what you typed and what you chose. Results you chose often and
recently rank higher (frecency), and what you typed before for a result finds it again even when shortened. If you
pick the third result for `gh cro` a few times, it becomes the first.

When two results are still too close to call, an [on-device model](/on-device-ai/) can pick one, on phones that have
it.

## Finding the right repository

For `gh`, Kvick keeps an index of the public repositories of the GitHub owners you choose (or, with none chosen, of
your own GitHub user), refreshed once a day. Each word you type is matched as the start of a part of the name
(`cr p` → `croner-py`), or of the owner and the name (`h s` → `hexagon/spotweb`). Among repositories that match as
well, the ones you open most come first. Without an index, `gh croner` becomes *your-name*/croner, and `owner/name` typed in full is
taken as it is. A space works instead of the `/`: `gh cross-org image` gives cross-org/image and `gh denoland deno`
gives denoland/deno. Every way of splitting the words is in the list; an owner you index comes first, as does a
first word with a `-` or one that contains the name.

## Opening it

Every entry point opens the same box with the keyboard up, over whatever is on screen, and it closes when it is done.
See [Setup](/setup/).

| Entry point | |
| ----------- | - |
| Digital assistant | Swipe from a bottom corner, or long-press home or power |
| Quick Settings tile | Pull down, tap |
| Selected text | Select, choose *Kvick*, the text becomes the command |
| Share | Share text or a link to Kvick |
| The app icon | As any app |
