# Instruktioner för kodagenter

Det här repot är källan till [kvick.56k.guru](https://kvick.56k.guru). Sajten byggs med
[ombryt](https://ombryt.56k.guru) och dess `docs`-tema, på samma sätt som
[Hexagon/croner-site](https://github.com/Hexagon/croner-site). Titta där för fler exempel på hur ombryt används.
Alla sidor är committade i `src/`, och bygget läser ingenting från andra repon.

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
| `src/index.md` | `kvick/README.md`, `kvick/docs/plan/01-evaluation.md` |
| `src/how-it-works.md` | `kvick/docs/plan/02-android-integration.md`, `03-architecture.md` |
| `src/rules/index.md` | `kvick/docs/plan/04-rules.md`, och listan av paket i `kvick-rules/packs/` |
| `src/roadmap.md` | `kvick/ROADMAP.md` (en sammanfattning, länka till originalet för detaljer) |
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
- Saknas något i ombryt, föreslå det uppströms i Hexagon/ombryt i stället för att bygga runt det här.
- Ingen spårning eller analys från tredje part utan att fråga först.
- Planer för sajten finns i [docs/PLAN.md](docs/PLAN.md). Uppdatera den när en punkt är klar eller ändras.
