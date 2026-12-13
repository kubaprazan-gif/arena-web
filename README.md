# Aréna Pardubice – frontend webové aplikace

Semestrální práce z předmětu **KIT/BWWW World Wide Web** (ZS 2026/2027), Univerzita Pardubice.
Autor: Jakub Pražan (st75591)

Web pro návštěvníky multifunkční arény v Pardubicích. Navazuje na databázový projekt z předmětu
Databázové systémy (stejné entity: události, sektory, sedadla, vstupenky, objednávky, stavy objednávek,
rezervace parkování a platby).

## Layouty

| Soubor | Obsah |
| --- | --- |
| `index.html` | úvod (hero), program akcí, služby, informace o aréně |
| `udalost.html` | detail události, plánek hlediště s volnými místy, ceník |
| `nakup.html` | objednávkový formulář: vstupenky, parkování, údaje, platba + souhrn |
| `ucet.html` | můj účet: objednávky a jejich stav, vstupenky, historie stavu, platby |

## Technické řešení

- čisté HTML5 a CSS3, bez frameworků a bez JavaScriptu (stránky jsou statické)
- sémantické značky: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `time`, `address`, `dl`, tabulky s `caption`, `thead`, `th scope`
- jeden společný soubor `styles/styles.css`, barvy a fonty v CSS proměnných
- přístup mobile-first, responzivita pomocí 3 breakpointů: **600 px** (tablet), **900 px** (notebook), **1200 px** (velký monitor)
- rozvržení pomocí CSS Grid a Flexbox, plánek hlediště přes `grid-template-areas`
- hamburger menu na mobilu bez JavaScriptu (skrytý checkbox + `label`)
- fonty Oswald a Roboto z Google Fonts
- animace `@keyframes` (šipka v úvodu) s ohledem na `prefers-reduced-motion`
- fotka arény jako `figure` + `figcaption`, `img` se `srcset` (menší verze pro mobil) a popisným `alt`
- fotka arény: vizualizace z webu HC Dynamo Pardubice (https://hcdynamo.esports.cz)
- výběr sedadla bez JavaScriptu: sektor na plánku je odkaz na `#sedadla-xx`, mapu sektoru zobrazí `:target`, sedadla jsou `input type="checkbox"` (jde vybrat víc míst) a `label` za nimi, zvýrazněná přes `:checked`, obsazená mají `disabled`; limit 10 míst přes `:has()` s řetězcem `:checked ~ :checked …`
