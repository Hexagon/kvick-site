---
title: "Privacy policy"
nav_title: "Privacy"
description: "Kvick's privacy policy: no account, no ads, no analytics of its own. What you type and what Kvick learns stays on your phone or PC."
nav_order: 7
---

# Privacy policy

This policy covers the Kvick app (`guru.k56.kvick` on Android, and Kvick for Windows), made by Hexagon.

Kvick has no account, no ads and no analytics of its own. It has no server, and sends the developer
nothing. Apart from your phone's own backup, two things can leave the phone, both described below: the GitHub names you
enter, and diagnostics from Google's ML Kit.

**On your phone only.** What you type, what you choose, your history and your rules are stored in Kvick's private
storage on the phone. They are included in your phone's own backup (Android backup), like other app data, unless you
turn that off.

**On Windows,** the same data is in your user folder, `%APPDATA%\Kvick`, and stays on the PC. Uninstalling
Kvick leaves that folder, so your rules survive a reinstall; delete it to remove everything.

**Exporting your rules.** *Save to a file* and *Share* under *Your rules* send your rules where you choose, and only when
you do it. The history and the packs' settings are never included.

**Your apps.** To open apps by name (`juice` → JuiceSSH) and to add shortcuts to them, Kvick reads the list of apps
that have a launcher icon (on Windows: the apps in the Start menu). Nothing else about your apps is read, and the list never leaves the phone; with the
on-device model, the app names may be part of the model's prompt, on the phone.

**Network.** Kvick itself connects to the internet in one case: if you enter your GitHub user name or list GitHub owners in
the settings of the *github* pack, it fetches their public repositories from `api.github.com` once a day, sending
only those names. With owners listed, only they are fetched; with none, your own user name. Links you open from Kvick are
opened by your browser or the app for the link, under their own privacy policies.

**Edge AI.** The model runs on the phone ([Edge AI](/on-device-ai/)). In the Google Play and GitHub builds it
is provided by Google's ML Kit, which may send Google diagnostics about the use of its own features: phone model and Android
version, app version, an ID for the installation, configured languages, performance and error codes. It does not send
your commands. See [what ML Kit collects](https://developers.google.com/ml-kit/android-data-disclosure) and
[ML Kit's terms](https://developers.google.com/ml-kit/terms). The F-Droid build contains no Google code.

**This website** counts visits with WebPulse Analytics. The app does not include it.

**Security.** All network traffic is encrypted (HTTPS), and Kvick's storage on the phone cannot be read by other apps.

**Keeping and deleting.** Kvick keeps its data on the device until you delete it. *Clear history* in Kvick's settings deletes what it has learned; on the phone, uninstalling Kvick deletes everything
there, and a copy in your phone's backup follows the backup's own settings. What GitHub and Google receive is kept
under their privacy policies ([GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement),
[Google](https://policies.google.com/privacy)).

**Contact.** Questions about privacy: Hexagon, [hexagon@56k.guru](mailto:hexagon@56k.guru), or [open an issue](https://github.com/Hexagon/kvick/issues).

Last changed 2026-12-23 (exporting your rules).
