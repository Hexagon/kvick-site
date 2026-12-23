# Contributing to kvick-site

This repository is [kvick.56k.guru](https://kvick.56k.guru). The full guide, for all three Kvick repositories, is
on the site: **[kvick.56k.guru/contributing](https://kvick.56k.guru/contributing/)**. This file is the part for
the website.

| You want to | Go to |
|---|---|
| Fix or improve a page | This repository: a pull request against `main` |
| Report a bug in the app, or suggest a feature | [kvick issues](https://github.com/Hexagon/kvick/issues) |
| Add or fix a default command | [kvick-rules](https://github.com/Hexagon/kvick-rules) |

## How

1. Pages are Markdown in `src/`. Build with [ombryt](https://ombryt.56k.guru) (`cargo install ombryt --locked`):

   ```sh
   ombryt serve                # rebuild on change, with live reload
   ombryt build --strict       # to _site/, failing on broken links
   ```

2. Look at the change wide and narrow, in light and dark mode.
3. Open a pull request: one change, with what it does and why. CI builds the site with `--strict`.

## Guidelines

- The site describes the app as it is. Check a claim against [kvick](https://github.com/Hexagon/kvick) first, and
  say what is a plan when it is one.
- `src/rules/defaults.md` and `src/rules/packs/` are generated from kvick-rules by `scripts/gen-rules.py`. Do not edit
  them; change the pack.
- Every page has a `title` and a `description` of 120–160 characters.
- English, plain and concrete, without superlatives.
- No tracking or third-party scripts beyond what [privacy](https://kvick.56k.guru/privacy/) lists.
- Something missing in ombryt itself is proposed upstream in [Hexagon/ombryt](https://github.com/Hexagon/ombryt).

## License

Contributions are licensed under [MIT](LICENSE), like the rest of the site. The name "Kvick" and its logo are not
covered by the license. See [Licenses](https://kvick.56k.guru/contributing/licenses/).
