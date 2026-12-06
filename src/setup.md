---
title: "Setup"
description: "Open Kvick with one gesture: make it the digital assistant on Pixel, Samsung and other Android phones, or add the Quick Settings tile."
nav_order: 2
---

# Setup

Pick **one** way to open Kvick; Kvick's settings have a button for each.

| | Way | Best when |
| - | --- | --------- |
| 1 | **The assistant gesture** (recommended) | You want Kvick everywhere, over any app, with one swipe or long press. |
| 2 | **A search bar on the home screen** | You mostly start from the home screen. Put it where the phone's search bar is. |
| 3 | **The side key** (Samsung) | You like a hardware button: double press opens Kvick. |

The Quick Settings tile, selected text and sharing work as extras, whichever you pick.

## 1. The assistant gesture

Kvick opens with one gesture once it is your phone's **digital assistant app**. It then appears whenever you would
otherwise get the assistant: a swipe up from a bottom corner, or a long press on the home button or power button,
depending on the phone.

### Make Kvick the digital assistant

Kvick's settings have a button that goes to the right screen. By hand:

| Phone | Where |
| ----- | ----- |
| Pixel and most phones | Settings → Apps → Default apps → Digital assistant app → Default digital assistant app → **Kvick** |
| Samsung Galaxy | Settings → Apps → Choose default apps → Digital assistant app → **Kvick**. To open it with the side key: Settings → Advanced features → Side key → Press and hold → **Digital assistant**. |
| OnePlus, Xiaomi and others | Search Settings for "assistant" and choose Kvick as the digital assistant app. |

The gesture is set under Settings → System → Gestures (or Navigation mode) on most phones: "swipe to invoke
assistant".

This replaces Google Gemini or Assistant as what the gesture opens. You can switch back the same way at any time.

## 2. A search bar on the home screen

In Kvick's settings, tap *Add the search bar to the home screen*, or long-press the home screen, choose **Widgets**
and drag *Kvick search bar* in. A tap opens Kvick with the keyboard up. To make it *the* search bar, remove the
phone's own (long-press it → Remove) if your home screen allows; Pixel's Google bar cannot be removed, so put
Kvick's just above the dock instead.

## 3. The side key (Samsung)

Settings → Advanced features → Side key → **Double press** → Open app → **Kvick**. Or set **Press and hold** to
*Digital assistant* after step 1.

## Extras

- **Quick Settings tile:** in Kvick's settings, *Add the Quick Settings tile*, or edit the tiles in Quick Settings and
  drag Kvick in. Pull down, tap.
- **Back tap:** on phones with Quick Tap (Pixel) or similar, set a double tap on the back of the phone to open Kvick.
- **Selected text:** select text in any app and choose *Kvick* in the menu to run it as a command.
- **Share:** share text or a link to Kvick.

## Kvick's settings

Open them from the ⚙ next to the input box, or from Kvick's icon the first time. Top to bottom:

| Section | What you do there |
| ------- | ----------------- |
| **Opening Kvick** | Pick one way in (see above): a button to the assistant settings, *Add the search bar to the home screen*, *Add the Quick Settings tile*, and *Try it*. |
| **Rule packs** | Every pack of default commands, with a page each: its settings, its commands, and a switch to turn it off. GitHub's user name and index are under *github*, the Wikipedia language under *everyday*. |
| **Your rules** | Your own `rules.toml`: aliases, rules, and defaults such as `wikipedia_lang = "sv"`. *Save* checks it first and shows any error. *Syntax* opens [Rules](/rules/); the default triggers are listed below the editor. |
| **On-device model** | Whether the phone has Gemini Nano, *Download the model* when it can, and *Use the on-device model* to turn it off. See [On-device AI](/on-device-ai/). |
| **Privacy** | *Clear history* forgets what Kvick has learned (your rules stay). |

Things you can also do from the input box, without opening the settings:

- *Set up "gh"* appears when a command needs a setting you have not set yet, and opens it.
- `add juicessh as j` adds a shortcut to your rules ([shortcuts](/rules/#shortcuts-from-the-input-box)).
- *Make a rule for "…"*, when nothing matches, writes a rule with the on-device model, or opens your rules with a
  draft to fill in.

## GitHub

In Kvick's settings, under *Rule packs → github*, enter your GitHub user name, so `gh croner` means *your-name/croner*. Add the owners to index
(yourself, organizations you work in): Kvick then fetches their public repositories from the GitHub API once a day,
and `gh cr p` finds `croner-py`. Nothing but the owner names is sent.
