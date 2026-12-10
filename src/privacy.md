---
title: "Privacy"
description: "Kvick's privacy policy: no account, no analytics, no ads. What you type and what Kvick learns stays on your phone or PC."
nav_order: 7
---

# Privacy

Kvick has no account, no analytics and no ads, and collects no personal data.

**On your phone only.** What you type, what you choose, your history and your rules are stored in Kvick's private
storage on the phone. They are included in your phone's own backup (Android backup), like other app data, unless you
turn that off.

**On Windows,** the same data is in your user folder, `%APPDATA%\Kvick`, and stays on the PC. Uninstalling
Kvick leaves that folder, so your rules survive a reinstall; delete it to remove everything.

**Your apps.** To open apps by name (`juice` → JuiceSSH) and to add shortcuts to them, Kvick reads the list of apps
that have a launcher icon (on Windows: the apps in the Start menu). Nothing else about your apps is read, and the list never leaves the phone; with the
on-device model, the app names may be part of the model's prompt, on the phone.

**Network.** Kvick connects to the internet in one case: if you enter your GitHub user name or list GitHub owners in
the settings of the *github* pack, it fetches their public repositories from `api.github.com` once a day, sending
only those names. With owners listed, only they are fetched; with none, your own user name. Links you open from Kvick are
opened by your browser or the app for the link, under their own privacy policies.

**Edge AI.** The model runs on the phone ([Edge AI](/on-device-ai/)). In the Google Play and GitHub builds it
is provided by Google's ML Kit, which may send Google anonymous metrics about the use of its own features, not your
commands; see [ML Kit's terms](https://developers.google.com/ml-kit/terms). The F-Droid build contains no Google
code.

**This website** counts visits with WebPulse Analytics. The app itself has no analytics.

**Delete.** *Clear history* in Kvick's settings deletes what it has learned; uninstalling Kvick deletes everything.

Questions: [open an issue](https://github.com/Hexagon/kvick/issues). Last changed 2026-12-10 (GitHub index).
