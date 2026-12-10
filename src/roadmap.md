---
title: "Roadmap"
description: "What is done and what is next for Kvick: the Android betas, the Windows preview, then Google Play, F-Droid, Linux and a browser extension."
nav_order: 8
---

# Roadmap

Android comes first, with Windows as a preview. Linux and a Chrome/Edge extension come later, from the same engine
and the same `rules.toml`. The full list is in [kvick/ROADMAP.md](https://github.com/Hexagon/kvick/blob/main/ROADMAP.md).

| | |
| - | - |
| **Done** | The rule engine and its tests; the Android app: assistant gesture, Quick Settings tile, selected text and share, the GitHub index, ranking that learns, suggestions from your history word by word (`g h c` → `gh hexagon croner`), a calculator and unit conversions in the list, on-device AI for close calls and suggested rules; installed apps as results, shortcuts with `add <app> as <name>`, a home screen search bar, alarms and phone settings; settings with a page per topic, and a rule editor with a form per shortcut and command; betas on GitHub; a Windows preview in the tray with a shortcut you can change |
| **Now** | Testing the betas on phones and PCs; Kvick's results in the phone's own search (Samsung Finder), as an experiment; then IzzyOnDroid |
| **Next** | Importing rules and rule packs; spaces instead of `/` (`gh cross-org image`); example commands as the placeholder in the box and the home screen search bar; Google Play (after a closed test) and F-Droid; calls and messages; an open model for the F-Droid build; a code-signed Windows build on winget |
| **Later** | Linux: the same app (tray, apps, a shortcut through the desktop environment; AppImage and Flatpak) and a command line tool (`kvick gh croner` opens the top result, for scripts and Walker or Rofi), an on-device model on Windows (Copilot+ PCs), a browser extension (`k gh croner` in the address bar) |
