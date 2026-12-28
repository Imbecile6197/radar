<p align="center"><img src="radar.svg" width="112" alt=""></p>
<h1 align="center">Radar</h1>
<p align="center">Aktuální hrozby ve střední a severní Evropě na jedné mapě<br><i>Current threats in Central and Northern Europe on one map</i></p>
<p align="center">
  <a href="https://github.com/Imbecile6197/radar/releases/latest"><img src="https://img.shields.io/github/v/release/Imbecile6197/radar?label=verze&color=0b7a5f" alt="Poslední verze"></a>
  <img src="https://img.shields.io/badge/Flatpak-x86__64-0b7a5f" alt="Flatpak pro x86_64">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-freeware-0b7a5f" alt="Licence freeware"></a>
</p>

![Mapa a seznam hrozeb podle závažnosti](screenshots/prehled.png)

Radar sleduje Česko, Polsko, Pobaltí, Finsko, Baltské moře a Ukrajinu. Hrozby řadí podle závažnosti a u každé vysvětlí, proč je zařazená právě tam. Běží jen na tvém počítači, bez účtu.

> [!IMPORTANT]
> Radar není varovný systém. Údaje mohou být neúplné, opožděné nebo chybné. Řiď se oficiálními výstrahami a pokyny úřadů.

## Instalace

```bash
flatpak install --user https://imbecile6197.github.io/radar/radar.flatpakref
```

Nebo otevři [stránku s instalací](https://imbecile6197.github.io/radar/) a klikni na tlačítko. Aktualizace pak přicházejí přes aplikaci Software nebo `flatpak update`. Samostatný soubor je ve [vydáních](https://github.com/Imbecile6197/radar/releases/latest).

Potřebuješ Flatpak a počítač s procesorem x86_64. Ikonu v liště zobrazí GNOME jen s rozšířením [AppIndicator](https://extensions.gnome.org/extension/615/appindicator-support/).

Odinstalace: `flatpak uninstall --delete-data eu.libormacak.Radar`

## Co umí

- **Události:** zprávy 16 médií a úřadů spojí do jednotlivých událostí a ukáže, kolik zdrojů je potvrzuje.
- **Vzduch:** vojenská letadla, nouzové kódy, rušení GPS, poplachy na Ukrajině a omezené prostory v Polsku.
- **Moře:** sankcionované lodě a pomalá plavidla u podmořských kabelů.
- **Další:** kybernetická varování, výpadky internetu, nebezpečné počasí, zemětřesení a radiace.
- **Mapa:** přehrání posledních 24 hodin nebo 7 dní, živý pohyb letadel a lodí, 3D pohled, let za letadlem, zrychlený záznam provozu, měření a výpis všeho v okolí bodu.
- **Upozornění:** podle závažnosti, země a okolí tvého místa, i se zavřeným oknem.

![3D pohled na letadla s kondenzačními čarami nad Českem](screenshots/3d.png)

![Detail události se zdroji v tmavém vzhledu](screenshots/detail.png)

## Stupně závažnosti

| Stupeň | Příklad |
|---|---|
| Kritické | Zásah ve vzduchu nebo na kabelu, o kterém píšou aspoň 3 zdroje; červená výstraha počasí |
| Závažné | Totéž ze 2 zdrojů; ruské vojenské letadlo mimo vlastní území; oranžová výstraha |
| Sledovat | Jediný zdroj, rušení GPS, sankcionované lodě, válka na Ukrajině |
| Pro informaci | Běžné vojenské lety, žluté výstrahy; zobrazí se až po zapnutí |

## Soukromí

Radar nemá server, účet ani měření používání. Data stahuje tvůj počítač přímo od poskytovatelů, takže ti vidí tvou IP adresu jako při návštěvě webu. Když mapu přiblížíš, posílá Radar službě ADSB.lol střed a poloměr výřezu, aby dostal čerstvé polohy letadel. Tvoje uložené místo a nastavení zůstávají v počítači.

Překlad cizojazyčných zpráv je volitelný a potřebuje vlastní klíč OpenAI nebo DeepL. Text zprávy se odešle vybrané službě, až když klikneš na překlad.

## Zdroje dat

| Oblast | Zdroj |
|---|---|
| Mapa | [OpenStreetMap](https://www.openstreetmap.org/copyright) (ODbL), [OpenFreeMap](https://openfreemap.org/), Natural Earth |
| Zprávy | ČT24, iROZHLAS, Novinky, iDNES, Seznam Zprávy, Ministerstvo obrany ČR, TVN24, RMF24, Polsat News, Notes from Poland, ERR News, LSM, LRT, Yle News, Estonian Defence Forces, Ukrinform |
| Letadla a GPS | [ADSB.lol](https://www.adsb.lol/) (ODbL) |
| Poplachy, prostory | Ubilling, PANSA |
| Moře | Fintraffic Digitraffic (CC BY 4.0), OpenSanctions (CC BY-NC), TeleGeography (CC BY-NC-SA), Sjöfartsverket |
| Kyber | NÚKIB, CERT Polska, CISA KEV, IODA |
| Příroda | MeteoAlarm (CC BY 4.0), EMSC, STUK a FMI (CC BY 4.0) |

OpenSanctions a TeleGeography dovolují jen nekomerční užití. Radar s poskytovateli dat není nijak spojený.

## English

Radar maps current threats in Czechia, Poland, the Baltic states, Finland, the Baltic Sea and Ukraine, and ranks them by severity: news merged into events, military aircraft, GPS interference, air raid alerts, ships near undersea cables, cyber warnings, severe weather and radiation. Every item says why it was ranked that way and links to its sources. It runs on your computer with no account and no tracking. **The interface is in Czech only.**

Install it with the command above; it needs Flatpak on x86_64. Radar is not a warning system, so follow official warnings.

## Podpora a licence

Chybu, špatně zařazenou hrozbu nebo nápad napiš do [Issues](https://github.com/Imbecile6197/radar/issues). Přehled verzí je v [CHANGELOG](CHANGELOG.md).

Radar je freeware, viz [LICENSE](LICENSE). Zdrojový kód není veřejný. © 2026 [Libor Macák](https://libormacak.eu)
