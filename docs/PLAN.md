# Webbplatsplan (byggd med ombryt)

[ombryt](https://github.com/hexagon/ombryt) är en statisk sajtgenerator i en
enda binär, skriven i Rust. Den tar Markdown och Jinja-mallar (MiniJinja)
och har inbyggt docs-tema, sökindex, länkkontroll och flöden. Den har också
ett återanvändbart GitHub-arbetsflöde som publicerar till Pages.
Kvicks sajt blir därmed ett exempel på hur ombryt används ("dogfooding").

## Mål

1. Förklara Kvick på 5 sekunder.
2. Låta besökaren **prova regelmotorn i webbläsaren** (playground).
3. Leda till nedladdning via Obtainium, IzzyOnDroid, F-Droid eller Play.
4. Vara hem för dokumentationen och regelgalleriet.

## Struktur i repot

Sajten ligger i roten av det här repot (`Hexagon/kvick-site`):

```text
kvick-site/
├── ombryt.toml               [build] theme = "docs"
└── src/
    ├── _data.yaml            top_links (GitHub, Download), nav_links (Changelog)
    ├── _includes/
    │   ├── head.html         tema-script, og-bild
    │   └── landing.html      egen layout för startsidan (ärver base.html)
    ├── theme/docs.css        override: Kvick-färger + monospace-accent
    ├── index.jinja           landningssida (hero + demo + nedladdning), hide_title
    ├── try/index.md          playground, laddar /play/kvick-core.js
    ├── play/                 kvick-core.js + .wasm (genereras i CI, se nedan)
    ├── guide/                kom igång, ingångar (assistent/tile/widget), Samsung-tips
    ├── rules/                regelsyntax + galleri, genereras från Hexagon/kvick-rules/packs
    ├── privacy.md            integritetspolicy (krävs av Play)
    └── 404.md
```

`ombryt.toml`:

```toml
[site]
url = "https://kvick.56k.guru"
title = "Kvick"
description = "Snabbstarta allt på Android med några tecken. Lokalt, lärande."
language = "en"
author = { name = "Hexagon", url = "https://hexagon.56k.guru" }

[build]
src = "src"
out = "_site"
theme = "docs"
strict_links = true

[[feeds]]
query = "release"            # releaseposter → RSS/Atom, så att Obtainium-användare kan följa
atom = "/feed.atom"
```

## Varför ombryt passar

| Behov | ombryt |
|---|---|
| Dokumentation med navigering, sök och mörkt/ljust läge | Det inbyggda `docs`-temat ger allt detta |
| Regelgalleri med kategorier | Taxonomisidor per tagg (`tags: [github, dev]`) |
| Release-nyheter | Daterade filer (`2027-01-15_v0-2.md`) och flöden |
| Inga trasiga länkar mellan dokumentation och regler | `strict_links`, som kontrollerar länkarna vid varje bygge |
| Playground (JS + Wasm) | Statiska filer kopieras rakt av, och JS kan inlineas |
| Delning | Open Graph- och Twitter-taggar genereras automatiskt |

## Publicering

Publiceringen använder ombryts återanvändbara arbetsflöde, men först måste
`core` från [Hexagon/kvick](https://github.com/Hexagon/kvick) byggas till JS/Wasm
och regelpaketen hämtas från [Hexagon/kvick-rules](https://github.com/Hexagon/kvick-rules). Därför används **ett eget arbetsflöde** med
`Hexagon/ombryt`-actionen i stället för `docs.yml@v0`:

```yaml
name: site
on:
  push: { branches: [main] }
  repository_dispatch: { types: [kvick-release, rules-updated] }   # skickas från de andra repona
  pull_request:
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/checkout@v4
        with: { repository: Hexagon/kvick, path: _kvick }
      - uses: actions/checkout@v4
        with: { repository: Hexagon/kvick-rules, path: _rules }
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 21 }
      - run: cd _kvick && ./gradlew :core:jsBrowserProductionWebpack
      - run: mkdir -p src/play && cp _kvick/core/build/dist/js/productionExecutable/* src/play/
      - run: scripts/rules-to-pages.sh _rules/packs src/rules   # TOML → en .md per paket
      - uses: Hexagon/ombryt@v0
        with: { version: 0.1.2 }          # pinna före 1.0
      - run: ombryt build --strict
      - uses: actions/upload-pages-artifact@v3
        with: { path: _site }
  deploy:
    if: github.ref == 'refs/heads/main'
    needs: build
    runs-on: ubuntu-latest
    permissions: { pages: write, id-token: write }
    environment: github-pages
    steps:
      - uses: actions/deploy-pages@v4
```

**Tänk på (från ombryts ROADMAP):** Sajter som ligger under en sökväg,
som `hexagon.github.io/kvick`, fungerar inte i 0.1.x. Docs-temat skriver då
rotlänkar utan `| url`. Använd därför **en egen domän i roten**, till
exempel `kvick.56k.guru` med en CNAME-post till `hexagon.github.io`. Det
följer samma mönster som `ombryt.56k.guru`.

## Startsidan

`index.jinja` använder en egen layout som ärver `base.html`, så att
sidhuvud, sök och temaväxlare blir desamma som i dokumentationen:

```text
┌──────────────────────────────────────────────────────────┐
│  > gh croner py█                                         │
│    → github.com/hexagon/croner-py                        │
│                                                          │
│  En gest. Några tecken. Rätt sak händer.                 │
│  Lokalt på din Android. Lär sig av dig.                  │
│                                                          │
│  [ Obtainium ] [ IzzyOnDroid ] [ Play ]   [ Prova → ]    │
└──────────────────────────────────────────────────────────┘
  Tre kolumner: 1 gest · Regler du äger (rules.toml) · Lokal AI
  Telefonmockup (SVG) med animerad inmatningsruta
```

- Animationen är ren CSS eller några rader JS, utan ramverk.
- Utseendet bygger på `theme/docs.css` plus en accentfärg och
  monospace-typsnitt i inmatningsfälten, så att Kvicks kommandokänsla syns.

## Playground (`/try`)

- Vänster: en redigerbar `rules.toml` med exempelreglerna förifyllda.
- Höger: ett inmatningsfält som visar träfflistan live, med rankning och den URL som skulle öppnas.
- Allt körs i webbläsaren via `kvick-core` (Kotlin Multiplatform → JS/Wasm),
  alltså **samma motor som appen**. Det finns inget repo-index online, så
  `gh` använder i stället en exempellista med hexagon-repon som
  genereras vid bygget.
- Knappen "Skicka till telefonen" visar en QR-kod med `kvick://import?rules=…`.

## Bidrag tillbaka till ombryt

Arbetet med sajten ger naturliga förbättringar att skicka uppströms:

- en `landing`-layout eller hero-mall i docs-temat (många projekt behöver en),
- en mall för release-poster och flöden till docs-temat,
- `llms.txt` (står redan i ombryts ROADMAP för 0.3.0). Det är användbart för
  att AI-assistenter ska kunna läsa Kvicks regelsyntax.

## Tidpunkt

Sajten byggs **efter** att Android-appen har en första release (Fas 4 i
[kvick/ROADMAP.md](https://github.com/Hexagon/kvick/blob/main/ROADMAP.md)).
Fram till dess räcker den här planen. Om något behövs tidigare, ta en enkel
landningssida med en nedladdningslänk.

> Obs: `_kvick` och `_rules` börjar med `_`, så ombryt kopierar dem inte till
> utdata. Lägg dem ändå i `build.ignore` om de hamnar under `src/`.
