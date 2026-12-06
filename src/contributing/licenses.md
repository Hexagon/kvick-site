---
title: "Licenses"
parent: Contributing
nav_order: 4
description: "Which license covers each part of Kvick: GPL-3.0 for the apps, MIT for rule packs and the site, what your contribution is under, and the name and logo."
---

# Licenses

| Part | Repository | License |
| ---- | ---------- | ------- |
| The Android app (`android/`) | [kvick](https://github.com/Hexagon/kvick) | [GPL-3.0-or-later](https://github.com/Hexagon/kvick/blob/main/android/LICENSE) |
| The Windows app (`desktop/`) | [kvick](https://github.com/Hexagon/kvick) | [GPL-3.0-or-later](https://github.com/Hexagon/kvick/blob/main/desktop/LICENSE) |
| The engine (`core/`) | [kvick](https://github.com/Hexagon/kvick) | Not decided yet. Built into the apps, it is distributed under their GPL. |
| Rule packs | [kvick-rules](https://github.com/Hexagon/kvick-rules) | [MIT](https://github.com/Hexagon/kvick-rules/blob/main/LICENSE) |
| This website | [kvick-site](https://github.com/Hexagon/kvick-site) | [MIT](https://github.com/Hexagon/kvick-site/blob/main/LICENSE) |

## Your contribution

What you contribute is licensed under the license of the part you change: a change to the Android app under
GPL-3.0-or-later, a rule pack under MIT. There is no contributor agreement to sign. By opening a pull request you
confirm that you wrote the change, or have the right to submit it under that license.

The engine in `core/` has no license of its own yet. The license chosen for it will cover earlier contributions
only with their authors' consent, so for a larger change to `core/`, open an issue first.

Code or assets copied from elsewhere must have a license that fits: compatible with GPL-3.0 in the apps, and with
MIT in rule packs and the site. Say where they come from in the pull request.

## The name and the logo

The name "Kvick" and the Kvick logo are not covered by these licenses. A copy or fork of Kvick may use the code
under its license, but not the name or the logo, so that no one can pass themselves off as Kvick.
