# Instruktioner för kodagenter

Det här repot innehåller webbplatsen för Kvick, byggd med ombryt. Relaterade repon:

| Repo | Roll | Lokal sökväg (om utcheckat) |
|---|---|---|
| [Hexagon/kvick](https://github.com/Hexagon/kvick) | App + `core/`. Playgrounden använder `core` byggd till JS/Wasm. | `../kvick` |
| [Hexagon/kvick-rules](https://github.com/Hexagon/kvick-rules) | `packs/*.toml`, som blir sidor i regelgalleriet | `../kvick-rules` |
| **Hexagon/kvick-site** | Webbplatsen (detta repo) | `../kvick-site` |
| [Hexagon/ombryt](https://github.com/Hexagon/ombryt) | Sajtgeneratorn. Dokumentation finns på ombryt.56k.guru. | – |

- Planen finns i [docs/PLAN.md](docs/PLAN.md). Följ den och uppdatera den när
  du avviker från den.
- Kopiera inte regelpaket eller `core`-kod hit för hand. De hämtas från
  sina repon vid bygget.
- Produkttext (funktioner, regelsyntax) ska stämma med kvick-repot. Kontrollera
  mot `kvick/docs/plan/` och `kvick/ROADMAP.md` innan du skriver.
- Bygg med `ombryt build --strict` och titta på resultatet med `ombryt serve`
  innan du säger att något är klart.
- Saknas något i ombryt (till exempel en layout eller hero-mall), föreslå det
  uppströms i Hexagon/ombryt i stället för att bygga runt det här.
- Ingen spårning eller analys från tredje part.
