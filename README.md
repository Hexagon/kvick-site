# kvick-site

Source of [kvick.56k.guru](https://kvick.56k.guru), the site for [Kvick](https://github.com/Hexagon/kvick). Built
with [ombryt](https://ombryt.56k.guru) and its docs theme, the same way as
[croner-site](https://github.com/Hexagon/croner-site): Markdown in `src/`, static HTML out.

All pages are committed in `src/`, and the site is built from this repository alone. What it says about the app
and the rule packs follows [Hexagon/kvick](https://github.com/Hexagon/kvick) and
[Hexagon/kvick-rules](https://github.com/Hexagon/kvick-rules); [AGENTS.md](AGENTS.md) describes how. Plans for
the site are in [docs/PLAN.md](docs/PLAN.md).

## Building

Requires [ombryt](https://ombryt.56k.guru) (`cargo install ombryt --locked`, or a
[release](https://github.com/Hexagon/ombryt/releases)).

```sh
ombryt serve                # rebuild on change, with live reload
ombryt build --strict       # to _site/, failing on broken links
```

## Publishing

`.github/workflows/pages.yml` installs ombryt (`Hexagon/ombryt@v0`), builds the site on pull requests, and builds
and deploys it to GitHub Pages on pushes to `main`. The custom domain `kvick.56k.guru` is set under Settings →
Pages, with a DNS record `kvick CNAME hexagon.github.io`.

## License

[MIT](LICENSE). The name "Kvick" and its logo are not covered by the license.
