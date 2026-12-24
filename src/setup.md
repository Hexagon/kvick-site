---
title: "Setup"
description: "Set up Kvick: the assistant gesture on Pixel and Samsung, a home screen search bar, Quick Settings, and a global shortcut (Ctrl+Alt+K) on Windows."
nav_order: 2
---

# Setup

On Android, pick **one** way to open Kvick; Kvick's settings have a button for each. On a PC, see
[Windows](#windows).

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
and drag *Kvick search bar* in. A tap opens Kvick with the keyboard up. The bar shows a greyed command, like the
placeholder in the input box, and picks another after you have used Kvick. To make it *the* search bar, remove the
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

Open them from the ⚙ next to the input box, or from Kvick's icon the first time. The main page shows what is set
(how Kvick opens, how many packs are on, the model's status) and, until you have picked a way to open Kvick, a card
to set one up. Each row opens a page:

| Page | What you do there |
| ---- | ----------------- |
| **Opening Kvick** | Pick one way in (see above): a button to the assistant settings, *Add the search bar to the home screen*, *Add the Quick Settings tile*, and *Try it*. |
| **Rule packs** | Every pack of default commands, with a page each: its settings, its commands, and a switch to turn it off. GitHub's user name and index are under *github*, the Wikipedia language under *everyday*. |
| **Your rules** | Your shortcuts and commands as lists, with *+ Add* on each heading (and search, once you have more than six). Tap one to change or delete it in a form. A command's form has the trigger, what it does (a link, a timer, an alarm or a settings page), the words after it, the link and commands to try it with: each shows its result as you type, and *Save* works only when they match. Paste the link of a search on the site and write the same search to try: one tap puts `{q}` in place of its words. *Default commands* lists the packs' triggers; *Take over* copies one to your rules so you can change it. *Advanced* is the `rules.toml` itself, for defaults such as `wikipedia_lang = "sv"` and anything the forms do not cover. The forms keep the file's comments and order. *Import and export* [moves your rules](#move-your-rules) between devices. |
| **On-device model** | Whether the phone has Gemini Nano and why not, *Download the model* with its progress, and *Use the on-device model* to turn it off. See [Edge AI](/on-device-ai/). |
| **Privacy** | *Clear history* forgets what Kvick has learned (your rules stay). |
| **About** | The version, what's new, and where to report a problem. |

The input box starts empty each time you open Kvick.

Things you can also do from the input box, without opening the settings:

- *Set up "gh"* appears when a command needs a setting you have not set yet, and opens it.
- `add juicessh as j` adds a shortcut to your rules ([shortcuts](/rules/#shortcuts-from-the-input-box)).
- *Make a rule for "…"*, when nothing matches, writes a rule with the on-device model, or opens your rules with a
  draft to fill in.

## Move your rules

Under *Your rules → Import and export*, on Android and on Windows (in the versions after 0.1.4):

- **Save to a file**, or **Share** (**Copy** on Windows), gives you your `rules.toml`: shortcuts, commands and
  defaults. The packs' settings, such as your GitHub user name, and the history are not in it.
- **Import a file**, or **Paste**, takes a `rules.toml` or a pack file from
  [kvick-rules](https://github.com/Hexagon/kvick-rules). Kvick first lists what is in it, with every link, and says what
  would replace a default command or something of yours. Pick what to add; what replaces your own is not picked for you.

Links to other apps, such as `spotify:`, are marked and not picked for you. Files and scripts cannot be imported.

On a new phone, where you have no rules yet, importing everything gives you the same file back, comments included.

## GitHub

In Kvick's settings, under *Rule packs → github*, enter your GitHub user name, so `gh croner` means *your-name/croner*. Kvick then fetches
your public repositories from the GitHub API once a day, and `gh cr p` finds `croner-py`. To index other owners too
(organizations you work in), list them all, yourself included, under *Owners to index*. Nothing but the owner names
is sent.

## Windows

Kvick for Windows is a preview ([download](/download/#windows-preview)). It lives in the tray, the notification
area next to the clock.

- **Open it:** press **Ctrl+Alt+K** anywhere. Type, use ↑↓ to choose, Enter to open, Esc to close. Clicking
  elsewhere closes it too. Starting Kvick again (the Start menu, `Kvick.exe`) also opens it.
- **Change the shortcut:** *Settings → General → Keyboard shortcut*: click it and press the new one. It needs Ctrl,
  Alt or Win plus a letter, a digit, Space or F1–F12. If another program has it, Kvick says so and keeps the old one.
  Win+K, Win+Space and Alt+Space are taken by Windows and other tools; Ctrl+Alt+K is free on most PCs.
- **Start with Windows:** a switch on the same page. Kvick then starts in the tray when you sign in.
- **What works as on Android:** every pack, your `rules.toml` (copy it between phone and PC), `add notepad as n`,
  installed apps by name, and ranking that learns. `s wifi`, `s bt`, `s display` and the other settings pages open
  Windows Settings.
- **What differs:** timers and alarms (`t 10m`, `a 7:30`) run in Kvick and come as notifications, so Kvick must be
  running. There is no on-device model on Windows yet; *Make a rule* opens your rules with a draft.
- **Files:** `%APPDATA%\Kvick` holds `settings.json`, `rules.toml` and the history. *Settings → General → Open the
  folder*.

