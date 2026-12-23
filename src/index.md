---
title: "Kvick"
nav_title: "Overview"
seo_title: "Kvick – fast command launcher for Android and Windows, like Raycast or Alfred"
description: "Free, open source quick launcher for Android and Windows: open apps, settings, alarms and sites in a few keystrokes. Like Raycast or Alfred, and it learns."
nav_order: 0
metas:
  title: =seo_title    # shared links get the same title
---

# Kvick

<p class="lead">A gesture, a few keystrokes, and the right thing happens. Kvick is a free, open source command
launcher for Android, like Alfred or Raycast for your phone: open apps, settings, alarms, timers and websites from
the keyboard. It learns your shorthand, and the commands are rules you own.</p>

<p class="get"><a class="get-main" href="https://github.com/Hexagon/kvick/releases" data-release><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M17.6 9.48l1.84-3.18c.16-.31.04-.69-.26-.85a.64.64 0 0 0-.83.22l-1.88 3.24a11.46 11.46 0 0 0-8.94 0L5.65 5.67a.64.64 0 0 0-.87-.2c-.28.18-.37.54-.22.83L6.4 9.48A10.78 10.78 0 0 0 1 18h22a10.78 10.78 0 0 0-5.4-8.52zM7 15.25a1.25 1.25 0 1 1 0-2.5 1.25 1.25 0 0 1 0 2.5zm10 0a1.25 1.25 0 1 1 0-2.5 1.25 1.25 0 0 1 0 2.5z"/></svg><span><b>Download for Android</b><small>APK, Android 10+</small></span></a> <a class="get-main" href="https://github.com/Hexagon/kvick/releases" data-release><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M2 2h9.5v9.5H2zM12.5 2H22v9.5h-9.5zM2 12.5h9.5V22H2zM12.5 12.5H22V22h-9.5z"/></svg><span><b>Download for Windows</b><small>MSI or zip, preview</small></span></a> <a class="get-main" href="https://play.google.com/store/apps/details?id=guru.k56.kvick"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5 2.5v19l15-9.5z"/></svg><span><b>Google Play</b><small>Closed test, testers only</small></span></a> <a class="get-help" href="/download/">How to install</a></p>

<p class="get-note">The Google Play link only works for testers. To join the test group, email <a href="mailto:hexagon@56k.guru?subject=Kvick%20tester">hexagon@56k.guru</a> first.</p>

<p class="links"><a href="/how-it-works/">How it works</a> <a href="/rules/">Rules</a> <a href="https://github.com/Hexagon/kvick">GitHub</a></p>

> [!NOTE]
> Kvick for Android is stable, and free. [Get Kvick](/download/): the APK is on GitHub, with Obtainium for updates.
> Google Play comes after a closed test.

> [!IMPORTANT]
> **Android testers wanted.** Kvick is in a closed test on Google Play, and we need testers for at least 14 days.
> Email the Google account you use in Google Play, and your country, to
> [hexagon@56k.guru](mailto:hexagon@56k.guru?subject=Kvick%20tester) to be included.
> When you have been added, install Kvick from [Google Play](https://play.google.com/store/apps/details?id=guru.k56.kvick). The link only works for testers;
> everyone else can install Kvick from GitHub.

Swipe up from a bottom corner, type a few characters, press enter. Done before your home screen would have loaded:

<div class="demo">
<div><kbd>s hotspot</kbd><span>straight to the hotspot settings</span></div>
<div><kbd>a 6:45</kbd><span>an alarm at 06:45</span></div>
<div><kbd>c plan my week</kbd><span>a new Claude chat, text filled in</span></div>
<div><kbd>sp daft punk</kbd><span>Daft Punk, in the Spotify app</span></div>
<div><kbd>x @nasa</kbd><span>NASA on X, in the app if you have it</span></div>
<div><kbd>w aurora</kbd><span>Aurora on Wikipedia</span></div>
<div><kbd>gh croner #42</kbd><span>issue 42 in your croner repository</span></div>
<div><kbd>gh h c</kbd><span>hexagon/croner, the one you use most first</span></div>
<div><kbd>72f c</kbd><span>22.2 °C, right in the list; enter copies it</span></div>
<div><kbd>15% of 80</kbd><span>12, without opening a calculator</span></div>
<div><kbd>add juicessh as j</kbd><span>from now on, j opens JuiceSSH</span></div>
</div>

Turning on the hotspot the usual way: pull down, find the tile, long-press, wait for settings. Opening a GitHub
issue: open the browser, tap the address bar, type, scroll. With Kvick each is one gesture and a few characters, and
it learns your shorthand, so next time it is even fewer.

## Open it your way

Kvick is never more than a gesture away. Pick one or several; [Setup](/setup/) shows how.

<div class="cards">
<a href="/setup/#1-the-assistant-gesture"><b>Assistant gesture</b><span>Swipe up from a bottom corner, or hold the home button. Kvick opens with the keyboard up.</span></a>
<a href="/setup/#2-a-search-bar-on-the-home-screen"><b>Home screen search bar</b><span>A widget on the home screen. Tap it and type.</span></a>
<a href="/setup/#3-the-side-key-samsung"><b>Side key (Samsung)</b><span>Double press or hold the side key.</span></a>
<a href="/setup/#extras"><b>Quick Settings tile</b><span>Pull down and tap Kvick, from any app.</span></a>
<a href="/setup/#extras"><b>Selected text and share</b><span>Select text or share a link to run it as a command.</span></a>
<a href="/setup/#windows"><b>Windows: Ctrl+Alt+K</b><span>From anywhere on the PC. The shortcut can be changed.</span></a>
</div>

## Why Kvick

- **One gesture away.** Make Kvick your phone's digital assistant, and a swipe from a bottom corner opens it with
  the keyboard up. A home screen search bar, the Samsung side key, a Quick Settings tile, the text selection menu and the share
  menu work too. Your launcher stays.
- **It learns your shorthand.** Results are ranked by how often and how recently you chose them, and by what you typed
  before: after `gh hexagon croner` once, `gh h c` or `g h c` is enough.
- **Rules you own.** Every command is a rule in a plain `rules.toml` you can read, edit and keep in git. Add your
  own triggers; on your phone, yours win. [Rules](/rules/)
- **Private by design.** No account, no ads, no analytics of its own. Everything Kvick learns stays on the phone.
  [Privacy](/privacy/)
- **On your PC too.** The Windows preview sits in the tray and opens with Ctrl+Alt+K, with the same commands and the
  same `rules.toml`. [Get Kvick](/download/#windows-preview)
- **Free and open source** (GPL-3.0), with a build for F-Droid that contains no Google code.

## What you can do with it

| Type | To |
| ---- | -- |
| `gh croner`, `gh croner pr`, `gh croner #42` | open GitHub repositories, pull requests, issues, CI |
| `gh feed`, `gh notifications`, `gh stars` | your own pages on GitHub |
| `s hotspot`, `s bt`, `s juicessh` | open the phone's settings, or an app's info |
| `npm croner`, `jsr hexagon croner`, `crate ombryt`, `mdn array flat` | look up packages and docs |
| `t 10m`, `a 6:45`, `a 7pm gym` | start a timer, set an alarm |
| `sms 0701234567 on my way`, `call 0701234567` | write a text, call a number |
| `c plan my week`, `cc fix the failing test` | a new Claude chat or Claude Code session, with your text filled in |
| `map ica maxi`, `w typesetting`, `yt kotlin compose` | search maps, Wikipedia, YouTube |
| `r rust`, `r u/name`, `r kotlin compose` | open a subreddit or a user on Reddit, or search it |
| `jsr`, `x`, `yt`, `gh` | a trigger alone opens the site |
| `sp daft punk`, `imdb dune` | search Spotify, IMDb |
| `ig natgeo`, `x @nasa` | open a profile, in the Instagram or X app if you have it |
| `juice` | open an installed app by its name |
| `add juicessh as j` | make `j` open JuiceSSH from now on |
| anything else | search the web, or make a rule for it |

Every default command, with examples: [Default rules](/rules/defaults/). More rule packs come from the community in
[kvick-rules](https://github.com/Hexagon/kvick-rules).

## A little help from the phone's own AI

Kvick does all of the above without AI. On phones with Gemini Nano, it can also help when a command is unclear or
new, with a model that runs **on the phone**: nothing you type is sent anywhere, and it works offline.

<div class="demo">
<div><kbd>make j open my ssh app</kbd><span>add JuiceSSH as j, for you to confirm</span></div>
<div><kbd>so compose state</kbd><span>a new rule, tested before you add it</span></div>
<div><kbd>gh croner</kbd><span>croner or croner-py? the model picks</span></div>
</div>

It only ever chooses among Kvick's own results or proposes a shortcut or rule that Kvick checks and you confirm. It
never runs while you type, so typing stays instant. [Edge AI](/on-device-ai/)

## Questions

**Is there a Raycast or Alfred for Android?** Kvick is built for exactly that: one gesture opens a command box,
a few letters open an app, a settings page or a search. [How Kvick compares](/alternatives/)

**Is Kvick a launcher replacement?** No. It is a small input box that opens over whatever you are doing, and closes
when it has done its job. Keep the home screen you have.

**Does it need the internet?** No. Only the optional GitHub repository index is fetched from GitHub, for your
GitHub user and the owners you list.

**Which phones?** Android 10 and later. The edge AI needs a phone with Gemini Nano (for example Pixel 9 and later,
Galaxy S25 and S26); everything else works on all phones.

**Is it free?** Yes, free and open source, with no ads and no in-app purchases.

**Is there a desktop version?** Yes, a Windows preview: Kvick in the tray, opened with Ctrl+Alt+K, with the same
commands and rules as on your phone. [Get it](/download/#windows-preview). Linux and a browser extension are planned. [Roadmap](/roadmap/)
