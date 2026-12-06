---
title: "Kvick"
nav_title: "Overview"
home_title: "Kvick – the command launcher for Android: a gesture and a few keystrokes"
description: "Kvick is a free, open source command launcher for Android. Swipe from the corner, type gh croner, and the repository opens. Rules you own, ranking that learns, on-device AI, and no tracking in the app."
nav_order: 0
---

# Kvick

<p class="lead">A gesture, a few keystrokes, and the right thing happens. Kvick is a free, open source command
launcher for Android, like Alfred or Raycast for your phone, without replacing your home screen.</p>

<p class="links"><a href="/download/">Get Kvick</a> <a href="/how-it-works/">How it works</a> <a href="/rules/">Rules</a> <a href="https://github.com/Hexagon/kvick">GitHub</a></p>

> [!NOTE]
> The first version is built and being tested; the first release is coming. [Get Kvick](/download/) shows where it
> will be and how to follow it.

Swipe up from a bottom corner, type a few characters, press enter:

<div class="demo">
<div><kbd>gh croner</kbd><span>github.com/hexagon/croner</span></div>
<div><kbd>gh croner py</kbd><span>github.com/hexagon/croner-py</span></div>
<div><kbd>gh h c</kbd><span>the same, once you have used it</span></div>
<div><kbd>gh croner #42</kbd><span>issue 42 in hexagon/croner</span></div>
<div><kbd>npm croner</kbd><span>npmjs.com/package/croner</span></div>
<div><kbd>t 10m</kbd><span>a ten-minute timer</span></div>
</div>

Opening `github.com/hexagon/croner-py` the usual way takes five or six steps: open the app drawer, find the browser,
tap the address bar, type the address. With Kvick it is one gesture and twelve characters, and after a few times,
six.

## Why Kvick

- **One gesture away.** Make Kvick your phone's digital assistant, and a swipe from a bottom corner opens it with
  the keyboard up. A Quick Settings tile, the text selection menu and the share menu work too. Your launcher stays.
- **It learns your shorthand.** Results are ranked by how often and how recently you chose them, and by what you typed
  before: after `gh hexagon croner` once, `gh h c` is enough.
- **Rules you own.** Every command is a rule in a plain `rules.toml` you can read, edit and keep in git. Add your
  own triggers; on your phone, yours win. [Rules](/rules/)
- **On-device AI, only when it helps.** When two results are too close to call, an on-device model picks one; when
  nothing matches, it can write a new rule, which Kvick tests and shows you before adding. It never sends anything
  anywhere. [On-device AI](/on-device-ai/)
- **Private by design.** No account, no analytics, no ads. Everything Kvick learns stays on the phone.
  [Privacy](/privacy/)
- **Free and open source** (GPL-3.0), with a build for F-Droid that contains no Google code.

## What you can do with it

| Type | To |
| ---- | -- |
| `gh croner`, `gh croner pr`, `gh croner #42` | open GitHub repositories, pull requests, issues, CI |
| `gh feed`, `gh notifications`, `gh stars` | your own pages on GitHub |
| `s hotspot`, `s bt`, `s juicessh` | open the phone's settings, or an app's info |
| `npm croner`, `jsr hexagon croner`, `crate ombryt`, `mdn array flat` | look up packages and docs |
| `t 10m`, `t 1h30` | start a timer |
| `map ica maxi`, `wp typesetting`, `yt kotlin compose` | search maps, Wikipedia, YouTube |
| `sp daft punk`, `imdb dune` | search Spotify, IMDb |
| `ig natgeo`, `x @nasa` | open a profile, in the Instagram or X app if you have it |
| `juice` | open an installed app by its name |
| `add juicessh as j` | make `j` open JuiceSSH from now on |
| anything else | search the web, or make a rule for it |

More rule packs come from the community in [kvick-rules](https://github.com/Hexagon/kvick-rules).

## Questions

**Is Kvick a launcher replacement?** No. It is a small input box that opens over whatever you are doing, and closes
when it has done its job. Keep the home screen you have.

**Does it need the internet?** No. Only the optional GitHub repository index is fetched from GitHub, for the owners
you list.

**Which phones?** Android 10 and later. The on-device model needs a phone with Gemini Nano (for example Pixel 9 and
later, recent Galaxy phones); everything else works on all phones.

**Is there a desktop version?** Windows, Linux and a browser extension are planned, sharing the same rules. Android
comes first. [Roadmap](/roadmap/)
