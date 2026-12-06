---
title: "Overview"
nav_order: 0
---

# Kvick

<p class="lead">A gesture, a few keystrokes, and the right thing happens. A command launcher for Android that runs
locally and learns from you.</p>

<p class="links"><a href="/how-it-works/">How it works</a> <a href="/rules/">Rules</a> <a href="/roadmap/">Roadmap</a> <a href="https://github.com/Hexagon/kvick">GitHub</a></p>

> [!NOTE]
> Kvick is being planned. There is no app to download yet; follow
> [Hexagon/kvick](https://github.com/Hexagon/kvick) for the first release.

Swipe from the corner of the screen, type a few characters, press enter:

<div class="demo">
<div><kbd>gh croner</kbd><span>github.com/hexagon/croner</span></div>
<div><kbd>gh croner py</kbd><span>github.com/hexagon/croner-py</span></div>
<div><kbd>gh croner #42</kbd><span>issue 42 in hexagon/croner</span></div>
<div><kbd>npm croner</kbd><span>npmjs.com/package/croner</span></div>
<div><kbd>t 10m</kbd><span>a ten-minute timer</span></div>
</div>

Opening `github.com/hexagon/croner-py` the usual way takes five or six steps: open the app drawer, find the browser,
tap the address bar, type the full address. With Kvick it is one gesture and twelve characters.

## What makes it different

- **One gesture away.** Kvick can be the phone's digital assistant, so a swipe from the bottom corner (or a long press
  on the power button) opens it with the keyboard up. A Quick Settings tile and a home screen widget work too. It
  does not replace your launcher.
- **Rules you own.** Short commands are defined in a plain `rules.toml`, with templates such as
  `gh {repo...} → github.com/{repo}`. Export it, keep it in git, share it. See [Rules](/rules/).
- **It learns.** Results are ranked by how often and how recently you picked them, so `gh cr p` becomes enough.
  Kvick can suggest new rules from what you do often.
- **Local.** Matching runs on the phone. An on-device language model handles free text that no rule matches, and
  only after you press enter; it is never in the way while you type.
