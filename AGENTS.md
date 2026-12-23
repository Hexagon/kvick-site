# Instruktioner för kodagenter

Det här repot är källan till [kvick.56k.guru](https://kvick.56k.guru). Sajten byggs med
[ombryt](https://ombryt.56k.guru) och dess `docs`-tema, på samma sätt som
[Hexagon/croner-site](https://github.com/Hexagon/croner-site). Titta där för fler exempel på hur ombryt används.
Alla sidor är committade i `src/`. Undantaget är `src/rules/defaults.md`, som `scripts/gen-rules.py` genererar från
kvick-rules före varje bygge och dagligen (se `pages.yml`). Redigera den aldrig för hand.

## Kvick-repona

| Repo | Roll | Lokal sökväg (om utcheckat) |
|---|---|---|
| [Hexagon/kvick](https://github.com/Hexagon/kvick) | App + regelmotor (`core/`). Källan till sanningen om funktioner, syntax och roadmap. | `../kvick` |
| [Hexagon/kvick-rules](https://github.com/Hexagon/kvick-rules) | Regelpaket (`packs/*.toml`) | `../kvick-rules` |
| **Hexagon/kvick-site** | Webbplatsen (detta repo) | `../kvick-site` |
| [Hexagon/ombryt](https://github.com/Hexagon/ombryt) | Sajtgeneratorn | – |

## Var innehållet kommer ifrån

| Sida | Följer |
|---|---|
| `src/index.md` | `kvick/README.md`, appens funktioner (`android/`), standardtriggers |
| `src/download.md` | `kvick/docs/plan/07-publishing.md` (kanaler och status) |
| `src/setup.md` | `kvick/android/app/src/main/res/values/strings.xml` (texterna i inställningarna), manifestet |
| `src/how-it-works.md` | `kvick/core` (`Kvick.kt`, `Usage.kt`, `Resolver.kt`) |
| `src/rules/index.md` | `kvick/docs/plan/04-rules.md` (syntaxen) |
| `src/rules/defaults.md` | Genereras från `kvick-rules` (`python3 scripts/gen-rules.py ../kvick-rules`) |
| `src/on-device-ai.md` | `kvick/docs/local-inference.md` (engelsk version av samma sak) |
| `src/privacy.md` | Vad appen faktiskt gör med nätverk och data. Ändras appen, ändra här och datumet. |
| `src/alternatives.md` | Jämförelse med andra verktyg. Saklig, bara påståenden som går att kontrollera. |
| `src/roadmap.md` | `kvick/ROADMAP.md` (en sammanfattning, länka till originalet för detaljer) |
| `src/contributing/` | `CONTRIBUTING.md` i de tre repona (samma riktlinjer, kortare där). Ändra båda. |
| `src/_data.yaml` | `top_links` och `nav_links` |

Sajten är på engelska. Planen i kvick är på svenska.

## Regler

- Kontrollera ett påstående mot kvick-repot innan du skriver det här. Så länge appen inte finns ska sidorna säga
  att det är en plan.
- Bygg med `ombryt build --strict` och titta på resultatet (`ombryt serve`), både brett och smalt, ljust och mörkt,
  innan du säger att något är klart.
- Egen CSS och JS läggs i `src/assets/kvick.css` (och `kvick.js` om det behövs) och laddas från
  `src/_includes/head.html`. Övriga ändringar av temat gör du genom att lägga en fil med samma namn i
  projektet, som i croner-site.
- **SEO:** varje sida har `title` och en `description` (120–160 tecken, med det någon skulle söka på). Startsidan
  har `home_title`. FAQ-svaren på startsidan finns också som FAQPage i `head.html`: ändra båda. Delningsbilden är `src/assets/kvick-og.png`, och JSON-LD (SoftwareApplication) finns i
  `head.html`. Skriv sakligt och konkret, utan överdrifter.
- Sajten har ingen kopia av temats mallar eller CSS: `page.html`, `base.html` och `docs.css` kommer från den ombryt som
  bygger, så en ny version slår igenom av sig själv. Lägg inte in kopior. `src/_includes/home.html` (bara startsidan)
  använder temats mallar och byter `<title>` till `home_title`. Ändrar temat sin `<title>` slutar bytet gälla, så
  kontrollera startsidans titel när ombryt uppdateras. Ta bort filen om ombryt får stöd för det.
- Saknas något i ombryt, föreslå det uppströms i Hexagon/ombryt i stället för att bygga runt det här.
- Besöksstatistik: WebPulse Analytics (skriptet i `head.html`), tillagt på användarens begäran. Ingen annan
  spårning eller analys från tredje part utan att fråga först. Håll `src/privacy.md` i takt.
- Planer för sajten finns i [docs/PLAN.md](docs/PLAN.md). Uppdatera den när en punkt är klar eller ändras.
