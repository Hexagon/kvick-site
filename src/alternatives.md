---
title: "Raycast and Alfred for Android: Kvick compared"
nav_title: "Compared"
description: "Looking for Raycast or Alfred on Android? How Kvick, a keyboard quick launcher, compares with search launchers, Gemini, Tasker and browser shortcuts."
nav_order: 6
---

# Kvick compared

On the Mac, Alfred and Raycast made the keyboard launcher a habit: one shortcut, a few letters, and an app, a web
search or a command opens. Android has had good search launchers and voice assistants, but not quite that. Kvick is
an attempt at it: a fast command launcher you open with one gesture, that works next to the launcher you already
have.

Here is how it compares, fairly. Kvick is in beta and does less than some of these in other areas.

## At a glance

| | Kvick | Search launchers | Gemini, Assistant | Tasker and similar | Browser shortcuts |
| - | - | - | - | - | - |
| Opens with | assistant gesture, search bar, side key, tile | the home screen | assistant gesture, voice | events you set up | the browser |
| Replaces your home screen | no | yes | no | no | no |
| Typed commands like `gh croner #42` | yes, with rules you can edit | partly (web search keywords in some) | no, natural language | no | yes, in the browser |
| Opens apps, settings pages, alarms | yes | apps, some settings | yes | yes | no |
| Learns your shorthand | yes | some | no | no | no |
| Works offline, nothing sent | yes | mostly | mostly cloud | yes | no, it is the web |
| Open source | yes (GPL-3.0) | some (for example Kvaesitso) | no | no | depends |

## Search launchers

Home screen launchers with a search box, such as Kvaesitso, Niagara or the Pixel Launcher, find apps, contacts and
more, and some are excellent. They are your home screen, so you change launcher to get them, and their search starts
from the home screen.

Kvick is not a launcher replacement. It opens over whatever you are doing, takes a command, and closes. Keep the
launcher you like and use Kvick for the commands: `s hotspot`, `gh croner pr`, `a 6:45`.

## Gemini and Google Assistant

Gemini and Assistant are built for natural language and voice, and can do far more than Kvick: answer questions,
write, control smart home devices. Most requests go to Google's servers, and the answer takes a moment.

Kvick is for things you do often and want done instantly. Commands are rules you can read and change, the result is
always the same, and nothing leaves the phone. Where it uses AI, it is [edge AI](/on-device-ai/): Gemini Nano on the
phone, only for close calls and to write new rules. You can make Kvick your digital assistant and still open Gemini
from its app.

## Tasker and automation apps

Tasker, MacroDroid and Automate run tasks when something happens: a time, a place, a connected device. They are
powerful and take some setting up. Kvick runs when you ask, from a few typed letters, and a new command is one line
in a [rules file](/rules/).

## Browser shortcuts

Firefox keyword bookmarks and Chrome's site search do part of what Kvick does, inside the browser: `w aurora` for
Wikipedia. Kvick does it from anywhere on the phone, opens the app instead of the website when you have it (Spotify,
Instagram, X, GitHub), and reaches things a browser cannot: settings pages, alarms, timers and installed apps.

## When Kvick is not the right tool

- You want to replace your home screen: use a launcher.
- You want answers, not destinations: use an assistant or a search engine.
- You want things to happen on their own: use an automation app.
- You need iPhone or Mac: Kvick is for Android, with a Windows preview. Linux and a browser extension are on the
  [roadmap](/roadmap/). On Windows, PowerToys Command Palette is a good alternative; Kvick's difference is the same
  commands and `rules.toml` on your phone and your PC.

Want to try it? [Get Kvick](/download/), free, from GitHub.
