---
title: "Roadmap"
description: "What is done and what is next for Kvick: stable Android releases, the Windows preview, then Google Play, F-Droid, Linux and a browser extension."
nav_order: 8
---

# Roadmap

Android comes first, with Windows as a preview. Linux and a Chrome/Edge extension come later, from the same engine
and the same `rules.toml`. The full list is in [kvick/ROADMAP.md](https://github.com/Hexagon/kvick/blob/main/ROADMAP.md).

| | |
| - | - |
| **Done** | The rule engine and its tests; the Android app: assistant gesture, Quick Settings tile, selected text and share, the GitHub index, ranking that learns, suggestions from your history word by word (`g h c` → `gh hexagon croner`), spaces instead of `/` (`gh cross-org image`), a calculator and unit conversions in the list, on-device AI for close calls and suggested rules; installed apps as results, shortcuts with `add <app> as <name>`, a home screen search bar, alarms, calls and messages, and phone settings; a different example command as the placeholder in the box and the home screen search bar; settings with a page per topic, and a rule editor with a form per shortcut and command; import and export of rules as a file or text; stable releases on GitHub (0.1.0 and later), with Obtainium for updates; a Windows preview in the tray with a shortcut you can change |
| **Now** | Testing on more phones and PCs; preparing the closed test on Google Play; Kvick's results in the phone's own search (Samsung Finder), as an experiment |
| **Next** | Fetching rule packs from inside the app, and rules shared as links; Google Play (after a closed test) and F-Droid; contacts for calls and messages; an open model for the F-Droid build; a code-signed Windows build on winget |
| **Later** | Linux: the same app (tray, apps, a shortcut through the desktop environment; AppImage and Flatpak) and a command line tool (`kvick gh croner` opens the top result, for scripts and Walker or Rofi), an on-device model on Windows (Copilot+ PCs), a browser extension (`k gh croner` in the address bar) |
