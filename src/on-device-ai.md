---
title: "Edge AI in Kvick: optional and on the phone"
nav_title: "Edge AI"
description: "Kvick works without AI. On phones with Gemini Nano, an optional on-device model settles close calls and turns plain words into commands. Your words stay there."
nav_order: 5
---

# Edge AI on your phone

Kvick is built to work without AI: your rules, aliases and what it has learned decide every result. The model is an
optional helper for a few things the rules cannot settle on their own, and it runs **on your phone**, not in a data
center: Gemini Nano, through Android's AICore. Your words never leave the device, it works offline and in flight mode,
it answers in a moment, and there is no account and no usage limit.

| | Edge AI in Kvick | A cloud assistant |
| - | ---------------- | ----------------- |
| Where it runs | On the phone | On someone else's servers |
| What is sent of what you type | Nothing | Everything you type |
| Offline | Works | Does not |
| Account, quota | None | Usually both |
| What it may do | Pick among Kvick's own results, or propose a command, shortcut or rule that Kvick checks and you confirm | Whatever it answers |

The rules always decide what can happen. On phones that have the model (Pixel 9 and later, Galaxy S25 and S26, and
others), Kvick uses it in exactly three places, and only after you press enter.

## 1. Picking among close results

When you press enter and the two best results are too close to call, Kvick asks the model which one you most likely
meant. The model sees your command and the numbered results, and may only answer with a number: it can change which
of Kvick's own results runs, never add a result of its own. If it does not answer clearly within three seconds, the
best result runs, as without a model.

It is not asked when the best result is an exact alias, or when you chose that result for the same command before.
And because Kvick learns from what you choose, the same command is rarely uncertain twice.

## 2. Plain words to a command

Type what you want in your own words, such as `wake me at half six` or `timer ten minutes`. No rule understands it, so
only the web search matches. When you press enter, Kvick first asks the model which of your commands you mean. It
sees your words and a short list of your commands, one example each (about 400 tokens, so it answers quickly), and
answers with one command, or "no".

Kvick only takes the answer if it is one of your commands and gives a real result. The command goes in the box
(`a 6:30`) with its result in the list, and enter runs it, so you see what the model meant and learn the command.
Kvick then remembers your words for that result: next time they find it at once, without the model. If the model has
no command, enter searches the web as it always did.

## 3. Making a shortcut or rule from your words

When nothing matches what you typed, Kvick offers *Make a rule for "…"*.

**A shortcut in your own words.** First, the model is asked whether your command asks for a shortcut, such as
`make j open my ssh app`. It sees your command and the names of your installed apps (on the phone, never sent), and may
answer with one line, `add JuiceSSH as j`, or `no`. That line is put in the input box, where Kvick reads it exactly as
if you had typed it ([shortcuts](/rules/#shortcuts-from-the-input-box)); you press enter to add it. The model can
only rephrase your command, not add anything itself.

**A rule.** Otherwise the model is asked for one thing only: the link that opens what you asked for, with `{q}` where
the rest of your command goes, such as `https://crates.io/crates/{q}` for `crates croner`. Kvick writes the rule from
it, with your first word as the trigger and your command as the example, and checks it before you see the button to
add it:

- it is one valid rule, and nothing else;
- its trigger is the first word of your command, and is neither a [default trigger](/rules/#default-triggers) nor
  one you already use;
- it only opens `https://` or map links;
- every example in it gives exactly the result it claims, when Kvick runs it;
- your command gives the rule's result.

You see the rule and where your command will lead, and you can select and copy it. Nothing is saved until you tap
*Add to my rules*; the rule is then added to the end of your `rules.toml`, where you can change or delete it. *Edit*
opens your rules with the suggestion at the end instead, also one that failed a check, and saves only when you tap
*Save*.

## Never while you type

The list of results as you type comes from your rules, aliases and history alone, in a few milliseconds. The model
only runs after enter, or when you ask for a rule.

## Which phones and builds have it

| Build | Model |
| ----- | ----- |
| Google Play and GitHub | Gemini Nano through Google's ML Kit, on phones that have it (for example Pixel 9 and later, recent Galaxy phones). It runs on the phone; your commands are not sent anywhere. ML Kit may send Google diagnostics about its own use ([Privacy](/privacy/)). |
| F-Droid | No model yet; a small open model you download yourself is planned. |

The [Windows preview](/download/) has no model yet; Windows AI APIs (Phi Silica) on Copilot+ PCs are planned.

Turn it off in Kvick's settings: *Use the on-device model*.

## Without a model: F-Droid and older phones

On phones without Gemini Nano, and in the F-Droid build, *Make a rule* still shows. It opens your rules with a draft
at the end: an alias for one word, or a rule with your first word as the trigger and a placeholder link. Change the
link and tap *Save*; nothing is saved before that. `add juicessh as j` works without a model, and the web search,
in your default browser, is always the last result.

The full description, with the code it refers to, is in
[docs/local-inference.md](https://github.com/Hexagon/kvick/blob/main/docs/local-inference.md).
