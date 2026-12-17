# Changelog

Tutte le modifiche rilevanti al design system. Formato basato su
[Keep a Changelog](https://keepachangelog.com/it/1.1.0/); versioni in [SemVer](https://semver.org/lang/it/).

Installazione di una versione fissa (consigliata nei progetti):

```bash
npm i github:AlessioGranella/openeconomics-design-system#v0.10.0
```

## [0.10.0] — 2026-12-17

Civiqa esce da questo design system: ora ha il suo, autonomo
([civiqa-design-system](https://alessiogranella.github.io/civiqa-design-system/), v1.0.0).
Questo DS è solo OpenEconomics.

### Removed (breaking per chi usava Civiqa)
- Tema `.theme-civiqa` e token `--cv-*` (`colors_and_type.css`): i token sono dichiarati solo su `:root`.
- Componenti Civiqa `.cv-chip`, `.cv-btn`, `.cv-nav`, `.cv-footer`, `.cv-icon` (`components.css`)
  e il componente React `CiviqaWordmark`; asset `public/civiqa/`.
- Sezione «Civiqa» della libreria e sezione **Immagini** con le 34 mappe a griglia stile Civiqa
  (`public/kit/assets/mappe/`, script `maps:zip`): spostate nel DS Civiqa.
- Domanda «OpenEconomics o Civiqa?» (REGOLA #1 in `CLAUDE.md`, `CASI-D-USO.md`, scheda Casi d'uso,
  `GUIDA-USO-CLAUDE-CODE.md`, `README.md`).

### Changed
- `CLAUDE.md`: eccezione «documenti A4» → skill **oe-impaginazione-long-form** senza domande sul caso d'uso.
- Motore grafici: con più di tre serie usa una rampa a una tinta (prima le serie oltre la terza
  restavano senza colore).

## [0.9.1] — 2026-10-28

### Changed
- **Domanda sul brand obbligatoria** (`CLAUDE.md` REGOLA #1, `CASI-D-USO.md`, scheda Casi d'uso):
  «OpenEconomics o Civiqa?» si chiede sempre, con una domanda a sé dopo il caso d'uso, anche se la
  richiesta nomina OE o OpenEconomics. Il brand non si deduce mai dal testo.

## [0.9.0] — 2026-10-28

### Added
- **Casi d'uso** (`CASI-D-USO.md` + scheda Inizio → Casi d'uso nella libreria): i sei tipi di asset
  web (analisi one-page, web report, presentazione a scroll, minisito verticale, dashboard,
  repository) con obiettivo, materiali, hero e segni particolari di ciascuno, i tratti comuni a
  tutti e l'ordine delle domande. Nuova **REGOLA #0** in `CLAUDE.md`: prima di tutto si chiede che
  cosa si deve fare tra questi casi.

## [0.8.0] — 2026-10-27

### Added
- **Icona «prezzi-ombra»** nel set (tre declinazioni: Bluette 900 + chiaro, Bluette + Lime, Lime + Bluette), tra le «Aggiunte di recente».
- **UI Block «Navigazione Analisi»** — testata obbligatoria delle landing di studio e analisi, con
  la stessa impostazione della barra della home Studies: pannello sospeso, fisso in alto sopra la
  hero, largo quanto il contenitore. `.oe-nav-analisi`: riquadro bianco uguale in tutte le pagine
  Studies, con logo OpenEconomics e le label «Metodologia» e «Studi pubblicati» a sinistra
  (`__links`, nascoste sotto i 900px), cerca e «Accedi» a destra (`__icons`). Niente etichetta
  «Studies» accanto al logo. `.oe-nav-sezioni`: riquadro grigio attaccato sotto, una voce-ancora per ogni
  sezione con il chip lime (stesso testo del chip, stesso ordine), allineate al logo; su desktop le
  voci vanno a capo, sotto i 768px si aprono dall'hamburger (`.oe-nav-sezioni__toggle`, mostra la
  sezione in vista). Filetto e ombra dopo 24px di scorrimento, come in Studies. Script
  `src/components/oe-nav-sezioni.js`: voce attiva, ombra, hamburger e misure del pannello (la hero
  gli lascia spazio, le ancore si fermano sotto). Scheda nella libreria (UI Blocks → Navigazione
  Analisi). Il check DS verifica barra, menu, corrispondenza voci/chip, ancore, ordine e script.
- **Logo = link al sito.** Il logo OpenEconomics porta sempre a https://www.openeconomics.eu
  (nuova classe `.oe-logo-link`, nuova scheda). Il componente `Footer` avvolge il wordmark nel link
  (`websiteUrl`); il check DS segnala ogni logo senza link.

## [0.7.1] — 2026-10-23

### Changed
- **Footer: link al sito a destra.** www.openeconomics.eu passa dal lato sinistro della riga di
  chiusura a destra, dopo Privacy e Cookie policy; a sinistra resta solo il copyright.

## [0.7.0] — 2026-10-23

### Changed
- **Footer: sede e link al sito.** Entrambe le varianti mostrano la sede (etichetta mono
  «Headquarter», Via Vitorchiano, 123 · 00189 Roma (RM) · +39 068414537, telefono cliccabile) e, in
  basso a sinistra, il link a www.openeconomics.eu prima del copyright. Nello standard la sede sta a
  destra del brand, nell'analisi sotto il payoff. Nuove props `headquarters` (`null` la nasconde) e
  `websiteUrl`; classi `.oe-footer__hq*` e `.oe-footer__site`. Aggiornati il blocco Footer Analisi
  (snippet HTML statico) e la scheda Footer.

## [0.6.1] — 2026-10-08

### Added
- **«Scopri di più» (`.oe-more`)** come componente in `components.css`: disclosure su `<details>` per
  i blocchi densi delle landing di studio. Riga di apertura a tutta larghezza (16px, area cliccabile
  ≥ 48px), segno + / – come l'accordion React, filetto sopra e sotto così da aperto si vede dove
  finisce il contenuto, comparsa morbida (spenta con `prefers-reduced-motion`). Prima esisteva solo
  come CSS di pagina, con il comando in mono 12px e nessun confine in basso.

- **UI Blocks → CTA Analisi**: la fascia di invito facoltativa che chiude una landing di studio prima
  del Footer Analisi (`.oe-cta` + bottone `inverse`): domanda sul caso di chi legge, una riga, un
  bottone. Nel template caso studio è dentro un `<template>`, da attivare solo se serve.

- **Componente Note**: nuovo componente React `<Note tone="evidente" | "neutra" lead>` e varianti
  semantiche `.oe-note--evidente` (fondo Lime) e `.oe-note--neutra` (fondo grigio); `--lime` e
  `--grey` restano come alias. Regola d'uso: la nota importante è evidente, quella non
  particolarmente importante è neutra, e si chiede sempre quale serve. Scheda propria nella
  libreria (Componenti → Note). Su fascia grigia o nota metodologica la neutra va su bianco.

### Changed
- **Corpo testo delle landing di studio a 18px** (paragrafi ed elenchi, interlinea 1,5), applicato
  nel template caso studio; il `p` del DS resta 22px per gli altri tipi di pagina.
- **Testo a due colonne mai sotto un grafico**: regola scritta in `colors_and_type.css`, `CLAUDE.md`
  e `DESIGN.md`; in `components.css` un `.oe-text-2col` che segue un `.oe-fig` nella stessa fascia
  torna a una colonna da solo.

## [0.6.0] — 2026-10-08

### Added
- **Componente Grafici** (`src/charts/oe-charts.js`, export `./charts`): motore grafici del
  design system, senza dipendenze, SVG a runtime, funziona anche da `file://`. Monta ogni
  `[data-oe-chart]` leggendo `window.OE_DATA`; da codice `OECharts.render(el, spec)` e
  `OECharts.mount(root, dati)`. **Undici tipi**: `hbars` (anche `mode:'grouped'`),
  `columns`, `line`, `compare`, `waterfall`, `donut`, `map`, `grid`, `treemap`, `sunburst`,
  `sankey`. Tooltip a mouse, tocco e tastiera, legenda attiva, controlli segmentati per
  cambiare vista (`views` + `data` + `controlLabel`), numeri in locale it-IT.
  - **Nuovi tipi**: `columns` (colonne verticali raggruppate o impilate, asse a valori tondi),
    `line` (linee o aree su categorie ordinate, guida verticale con tutte le serie),
    `sankey` (flussi origine → destinazione, voci minori raccolte in «Altri»),
    `sunburst` (ruota a due livelli con totale al centro, nata per il caso studio RFI 2025).
  - **Opzioni nate su RFI 2025**: `map.rankTop` (classifica limitata, es. 20 province su 107),
    `grid.parts` / `rowH` / `maxR` e intestazioni orizzontali quando le colonne sono larghe,
    `treemap` con viste, `donut.colors`; «Altro» riconosciuto e messo in grigio da solo.
- **Token dei grafici** `--oe-chart-*` in `colors_and_type.css` (rampa ordinale 1–3, scala
  sequenziale 1–7, accento, costo, altro, inchiostro, attenuato, filetto) e `chart` in
  `tokens.ts`. Il motore li legge sull'elemento del grafico: sotto `.theme-civiqa` i grafici
  diventano blu Civiqa senza modifiche.
- **Stili dei grafici** in `components.css`: riquadro `.oe-fig` (+ `__head`, `__title`,
  `__ctrl`), stati interattivi, mappa con classifica `.oe-map` / `.oe-rank`, tooltip `.oe-tip`,
  comportamento mobile (larghezza minima e scorrimento). `.fig` / `.fig__*` restano come alias
  per le pagine fatte prima.
- **Libreria → Componenti → Grafici**: scheda con anteprima dal vivo e snippet per ognuno
  degli undici tipi, su dati reali dei casi studio RFI, APA e Difesa e Aerospazio.
- **`src/charts/tools/geojson_to_paths.py`**: converte un GeoJSON nei `paths` del tipo `map`.

### Fixed
- **Tema Civiqa sul `<body>`**: i token semantici (`--oe-accent`, `--oe-link`, `--oe-bg-dark`…)
  erano risolti solo su `:root`, quindi con `.theme-civiqa` su un elemento interno restavano
  Bluette (es. il controllo segmentato). Il blocco dei token è ora dichiarato anche su
  `.theme-civiqa`.

## [0.5.0] — 2026-10-07

### Added
- **Componente Note** (`.oe-note`): richiamo di una nota a margine del testo, in due varianti —
  `--lime` (fondo Lime, filetto verticale **Bluette**) e `--grey` (fondo grigio, filetto Lime).
  Usa `--oe-pop` / `--oe-pop-rule`, quindi si tematizza da sola sotto `.theme-civiqa`.
- **Card KPI interattive**: `.oe-kpi` reagisce a mouse e tastiera andando **in negativo su
  Bluette 900** (`--oe-bg-dark`). Con `.oe-kpi--flip` la card ospita la propria spiegazione:
  al passaggio del mouse i dati sfumano e al loro posto compare `.oe-kpi__tip`, dentro la card
  e non in un tooltip esterno. Variante `.oe-kpi--titled` + `.oe-kpi__unit` per le card con
  etichetta su due righe.
- **`.oe-text-2col`**: utility per il testo corrente su due colonne (una sola sotto 768px),
  strumento della nuova *Full-Band Text Rule*.
- **UI Blocks → Executive Summary**: la fascia di sintesi che segue la hero in ogni landing di
  studio — chip lime, griglia `.oe-kpis` e card KPI che al passaggio del mouse scoprono la
  spiegazione. Nuova utility `.oe-kpis` (6 → 3 → 2 → 1 colonne).
- **UI Blocks → Nota metodologica**: la fascia su fondo bluette-050, con la regola fissa del
  colore, il testo su due colonne e il «Scopri di più» richiudibile. Nuove utility di fascia
  `.oe-band` (`--tight`, `--elev`, `--nota`, `--dark`).
- **UI Blocks → Footer Analisi**: la chiusura obbligata delle landing di studio, in React
  (`<Footer variant="analisi" />`) e in HTML statico per i casi studio esportati.
- **`SOCIAL.md`**: norma di stile per i post social codificata dai formati approvati.
  Censisce i **cinque formati in uso** (carosello 4:5 e 1:1, infografica singola, card
  editoriale, infografica animata) con tela, export, estensione e regole di consegna;
  convenzione di nome file `LKD_DDMMYY_Tema`; ordine compositivo lockup↘+chip → numero →
  corpo → dato → footer; gerarchia serif/sans/mono; modalità chiara e scura; elementi
  ricorrenti (lockup di sezione, card KPI, bande, confronto prima/dopo, catena gerarchica,
  cover, chiusura); tre trattamenti fotografici distinti; regole loghi e fonti; sequenza
  del carosello verticale e di quello quadrato.
- **UI Blocks → Hero Analisi**: nuovo blocco `.oe-hero-analisi` in `components.css`, con la
  propria scheda nella libreria. È la hero normata delle landing di studi e analisi: fascia
  full-bleed con immagine e doppio velo (costruito con `color-mix` sui token, quindi
  tematizzabile), riga alta con chip e logo del cliente, titolo, sottotitolo facoltativo,
  indicatori in griglia. Due punti di rottura (768 e 440px) e fallback `prefers-reduced-motion`
  inclusi. Il caso studio «Impatto Audiovisivo» e il template lo consumano al posto del CSS locale.
- **UI Blocks → Caso studio**: nuova scheda della libreria che documenta lo standard delle
  pagine caso studio (impianto delle fasce, anatomia della hero, sequenza delle dieci sezioni,
  figura, numeri, interazione). Template di partenza in `progetti/_template-caso-studio/`.
  La hero è normata: chip «Caso studio» o «Studio indipendente», logo del cliente in alto a
  destra, titolo, sottotitolo facoltativo e un set chiuso di cinque indicatori (tipo di analisi,
  modello / metodologia, fonti, anno di riferimento, ultimo aggiornamento).
- **Immagini**: nuova sezione della libreria (Brand → Immagini) con 34 mappe a griglia di
  quadratini in stile Civiqa (Europa, Italia, Piemonte, comune; aree evidenziate in blu Civiqa,
  blu scuro e lime), download SVG/PNG per ciascuna e zip completo.
- **Icone**: 4 nuove icone nel set (`programmazione`, `progettazione-documento`,
  `finanziamento`, `approfondimento`), stesso formato 524 · fondo Bluette 900.
- **Declinazioni colore** per le 4 nuove icone: `-bluette-lime` (fondo Bluette `#4400B3`,
  icona Lime) e `-lime` (fondo Lime `#B9FF69`, icona Bluette). `programmazione` (calendario con lente) e `finanziamento` usano il
  nuovo disegno (`finanziamento`: cerchio aperto con €).
- **Download icone** nella libreria: clic su un'icona scarica l'SVG; pulsante
  "Scarica tutte le icone (.zip)". Lo zip è generato da `npm run icons:zip`
  (eseguito in automatico prima di `dev` e `build`).

### Changed
- **Testo a fascia piena** (regola "The Full-Band Text Rule"): il testo corrente non si cappa
  più a una misura. Paragrafi, lead, note ed elenchi delle landing di analisi passano da
  `max-width: 70ch` (62/78 per lead e note) a `max-width: none` e occupano tutta la larghezza
  del contenitore; dove il passaggio è lungo si usa la nuova utility `.oe-text-2col`, che
  riporta la riga a una lunghezza leggibile dividendola in due colonne invece di restringere
  la colonna e lasciare mezza fascia vuota. Il testo dentro una colonna di griglia è già
  contenuto dalla colonna. Aggiornati `colors_and_type.css`, la scheda Tipografia della
  libreria, `DESIGN.md` e il mirror Impeccable.
- **Aria intorno ai grafici** (regola fissa dei casi studio): il riquadro di una figura ha
  sempre 32px di margine sopra e **40px sotto** (`--oe-space-l` / `--oe-space-xl`; 24/32 su
  mobile), così il testo che segue non tocca il bordo del riquadro. Un `h3` subito dopo una
  figura rientra a 32px. Documentata nella scheda «Caso studio» e nel template.
- **Nota metodologica su bluette-050**: regola fissa per le landing di analisi — ogni sezione
  di nota metodologica usa `--oe-bg-tint` (bluette-050) come fondo, fuori dall'alternanza
  bianco/grigio delle altre sezioni. Utility `.band--nota` nel template dei casi studio.
- **Niente corsivo nelle analisi** (regola "The No-Italics Rule"): in analisi, report e landing
  di studi il corsivo non si usa — testo, note, didascalie e disclaimer compresi. L'enfasi si fa
  con il peso, con l'accento o con un chip. Tolto l'unico corsivo rimasto nei componenti
  (`.oe-recap__note`).
- **Numerazione figure sull'accento**: `.oe-figure-label` (GRAFICO 1 · TABELLA 1 · MAPPA 1)
  passa da nero a `--oe-accent`, con la variante su fondo scuro che usa `--oe-on-dark-accent`.
  Si tematizza da sola sotto `.theme-civiqa`.
- **Contenitore unico di pagina** (regola "The Shared-Container Rule"): una sola larghezza per
  tutte le fasce. `--oe-max-width` passa da 1760 a **1440px** e `--oe-page-pad` da 80 a **32px**
  (16px sotto 768), quindi `.oe-container` cappa a 1440 con margine 32. Nuovo token
  `--oe-band-pad` per le fasce full-bleed senza wrapper interno: `.oe-header`, `.oe-stats`,
  `.oe-cta` e `.oe-footer` lo usano al posto dei 40px fissi e ora cadono sulla stessa colonna
  del contenuto. `--oe-grid-margin` passa da 12px a `--oe-page-pad`, e una `.oe-grid` dentro
  `.oe-container` non riapplica cap e padding. `--oe-canvas-width` (1760) resta come
  riferimento al canvas Figma. Aggiornati `colors_and_type.css`, `components.css`, `tokens.ts`,
  `DESIGN.md` e il mirror Impeccable.
- **Numeri display in Hedvig** (regola "The Display-Number Rule"): i numeri grandi —
  valori KPI, stat band, cifre in hero e le etichette di valore dentro i grafici — passano
  da Atkinson Next a **Hedvig Letters Serif**, peso 400, cifre tabulari. Nuova utility
  `.oe-num--display`; `.oe-kpi__value` e `.oe-stat__num` la incorporano. I numeri in linea,
  nelle tabelle e nei dati fitti restano in Atkinson Next tabulare (`.oe-num`); unità, tag e
  valute restano in Atkinson Mono. Hedvig ha un solo peso: non applicare `font-weight` > 400.
  Soglia indicativa: 28px. Restano in Atkinson le etichette di valore sulle barre, i tick
  degli assi, le classifiche e le tabelle — se un numero è a corpo di lettura è un dato, non
  un titolo. Aggiornati `colors_and_type.css`, `components.css`, `tokens.ts` (`numberFont`),
  `DESIGN.md` e il mirror Impeccable `.impeccable/design.json`.


## [0.4.0] — 2026-06-20

### Added
- **KpiCard**: props opzionali `icon` (icona sopra il valore) e `note` (descrizione sotto
  l'etichetta) — per le card di sintesi nei report. Additivo, retrocompatibile.

### Notes
- Emerso ricostruendo il progetto "Eni Analisi v2" sull'ultima versione del DS.

## [0.3.0] — 2026-06-20

Refactor architetturale dei token (Fase 2): nessun cambiamento visivo.

### Added
- **Layer di token semantici**: `--oe-accent-border`, `--oe-accent-on`, `--oe-pop-strong`,
  `--oe-pop-on`, `--oe-on-dark-accent`, `--oe-on-dark-muted`. I componenti ora usano SOLO
  token semantici (mai `--oe-bluette-*`/`--oe-lime-*` diretti).

### Changed
- **Tema `.theme-civiqa` rimappa solo token**: rimossi tutti gli override per-componente
  (i fix di contrasto sul lime). Aggiungere/cambiare un brand = solo un set di token.

### Notes
- Output visivo invariato in entrambi i brand (verificato). Cambiamento additivo e
  retrocompatibile sui token `--oe-*`.

## [0.2.0] — 2026-06-20

Prima versione versionata con API di consumo stabile.

### Added
- **API di consumo** (`exports`): `oe-design-system/tokens.css`, `…/components.css`,
  `…/tokens` (token JS), `…/components` (componenti React). `react`/`react-dom` come
  `peerDependencies`.
- **Secondo brand: Civiqa** — scala blu `--cv-blu-*` e tema **`.theme-civiqa`** che rimappa
  l'accento su tutti i componenti; pezzi specifici `.cv-*` (chip, button, nav, footer, icone).
- **Componenti** (classi `.oe-*` + componenti React): Card, Form & input (input/select/
  textarea/checkbox/radio/switch/search), Tabella, Tabs, Badge, Paginazione, Filtri,
  Header sito, Nav dashboard, Topbar, Footer (varianti `standard`/`analisi`), Slogan,
  Client strip, Wordmark/CiviqaWordmark, e le tabelle dashboard (CapEx, KPI editabile,
  Moltiplicatori, Recap).
- **UI Blocks** (stile Tailwind UI): Sito, Report, Dashboard.
- **Foundations**: Elevation & Radii.
- Utility griglia `.oe-grid`/`.oe-col-*` responsive + adattamento al contenitore (container query).
- `CLAUDE.md` nel repo + guida d'uso per Claude Code.

### Changed
- La libreria è ora **100% componenti reali con codice** (rimosso il catalogo ad anteprime
  Figma a iframe e i prototipi).
- Variante `Button` aggiuntiva: `inverse` (bianco su accento/scuro).

### Fixed
- Wordmark **bianco su sfondo scuro** (le props `style`/SVG ora vengono inoltrate).
- Card KPI con **sfondo bianco** (prima trasparenti sul grigio dashboard).
- Contrasto del tema Civiqa dove il lime non si replica (testo bianco su riempimenti,
  blu chiaro `--cv-blu-200` per gli accenti su fondo scuro).

### Brand rules
- Chip-kicker **sopra h1/h2 sempre lime**.
- Logo bianco su scuro / nero su chiaro, mai grayscale.

## [0.1.0] — 2026-06-17

- Foundations consolidate (colori, tipografia, spacing, **griglia** `.oe-grid` responsive +
  container query), token unificati (`--oe-*`), sidebar libreria chiara, marchio OE.

## [0.0.0] — 2026-06-17

- UI kit consultabile iniziale: prima versione della pagina-libreria + token e font di base,
  deploy su GitHub Pages.

[0.4.0]: https://github.com/AlessioGranella/openeconomics-design-system/releases/tag/v0.4.0
[0.3.0]: https://github.com/AlessioGranella/openeconomics-design-system/releases/tag/v0.3.0
[0.2.0]: https://github.com/AlessioGranella/openeconomics-design-system/releases/tag/v0.2.0
[0.1.0]: https://github.com/AlessioGranella/openeconomics-design-system/releases/tag/v0.1.0
[0.0.0]: https://github.com/AlessioGranella/openeconomics-design-system/releases/tag/v0.0.0
