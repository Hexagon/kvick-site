---
title: "The website"
parent: Contributing
nav_order: 3
description: "How to contribute to kvick.56k.guru: Markdown pages in kvick-site, built with ombryt, and the rules for keeping the site in step with the app."
---

# Contributing to the website

This site is [kvick-site](https://github.com/Hexagon/kvick-site): Markdown pages in `src/`, built with
[ombryt](https://ombryt.56k.guru) and its docs theme. Every push to `main` is built and published to
kvick.56k.guru by GitHub Actions.

## Build it locally

Install ombryt (`cargo install ombryt --locked`, or a [release](https://github.com/Hexagon/ombryt/releases)), then:

```sh
ombryt serve                # rebuild on change, with live reload
ombryt build --strict       # to _site/, failing on broken links
```

Look at a change both wide and narrow, in light and dark mode, before you open the pull request.

## Guidelines

- The site describes the app as it is. Check a claim against [kvick](https://github.com/Hexagon/kvick) before
  writing it, and say what is a plan when it is one.
- `src/rules/defaults.md` and `src/rules/packs/` are generated from kvick-rules by `scripts/gen-rules.py`. Do not edit
  them; change the pack instead.
- Every page has a `title` and a `description` of 120–160 characters that says what someone would search for.
- Write plainly and concretely, in English, without superlatives.
- No tracking or third-party scripts beyond what [Privacy](/privacy/) lists.
- Something missing in ombryt itself is proposed upstream in [ombryt](https://github.com/Hexagon/ombryt).

The site is [MIT licensed](/contributing/licenses/).
