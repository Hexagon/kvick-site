# Webbplatsplan

Sajten byggs med [ombryt](https://github.com/Hexagon/ombryt) och dess `docs`-tema, efter samma mönster som
[croner-site](https://github.com/Hexagon/croner-site): Markdown i `src/`, allt committat, och den byggs från det här
repot ensamt. Adressen är **kvick.56k.guru**.

## Steg 1 – nu: kvick.56k.guru med planen (klar i första versionen)

- [x] `ombryt.toml`, `src/_data.yaml`, `head.html`, `footer.html`, `assets/kvick.css`, favicon, 404, robots.txt
- [x] Sidor: Overview, How it works, Rules, Roadmap
- [x] `.github/workflows/pages.yml`, samma som i croner-site
- [ ] GitHub: Settings → Pages → Source "GitHub Actions", custom domain `kvick.56k.guru`, Enforce HTTPS
- [ ] DNS: `kvick CNAME hexagon.github.io`
- [ ] Delningsbild (`[metas] image`, 1200×630) och `apple-touch-icon`, som i croner-site

## Steg 2 – när Android-appen finns (Fas 2 i kvick/ROADMAP.md)

- **Download**-sida med GitHub Releases, Obtainium och IzzyOnDroid, och senare Play och F-Droid
- **Guide**-sidor: sätta Kvick som assistent (Pixel, Samsung med flera), snabbinställningsruta, widget
- **Privacy**-sida, som Play kräver
- Releasenoteringar som daterade sidor (`2027-01-15_v0-1.md`) med `[[feeds]]` (Atom/RSS)

## Steg 3 – regelgalleri och playground

- **Regelgalleri:** en sida per paket i kvick-rules med taggsidor. Sidorna genereras av ett skript
  (`scripts/rules.sh`, TOML → Markdown) och committas, så att bygget fortfarande bara läser det här repot. Det
  motsvarar `scripts/upstream.sh` i croner-site.
- **Playground (`/try`):** `core` från kvick byggd till JS/Wasm och committad i `src/play/` vid varje
  kvick-release, med redigerbar `rules.toml`, ett inmatningsfält och träfflista. Samma motor som appen.
- QR-kod "Skicka till telefonen" med `kvick://import?rules=…`

## Sånt som kan föreslås uppströms i ombryt

- En startsidelayout (hero) i docs-temat
- Notis-/varningsstil för `> [!NOTE]` i temat. Både croner-site och kvick-site har egen CSS för det.
- `llms.txt` (redan i ombryts ROADMAP för 0.3.0)

## Att tänka på

- ombryt 0.1.x klarar inte sajter under en sökväg (`hexagon.github.io/kvick-site`). Den egna domänen i roten
  undviker problemet.
- Pinna ombryt-versionen (`version: 0.1.2`) om ett bygge inte får ändras av en ny 0.x-version.
