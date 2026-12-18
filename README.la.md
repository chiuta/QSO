# QSO — acta stationis radioamatoriae

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 2.3.3 · **Ultimo renovatum:** 2026-11-22

**Status:** stabilis · **Sine rete:** plene (nullae petitiones retis)

Linguae interfaciei: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

QSO est acta stationis non officialia, sine rete, radioamatoribus destinata: nexus notas (dies/hora UTC, nota vocativa, banda, modus, RST, locator, QSL, certamen), distantias et azimuthos ex locatoribus Maidenhead computas, duplicata detegis, ADIF 3.1 (item ADX, CSV, JSON, Cabrillo 3.0 elementarem) importas et exportas, et statisticas simplicemque tabulam azimuthalem vides. **ETER** (encyclopaediam radioamatoriam) et **INDICATIV** (exercitatorem ad examen ANCOM) complet, eadem terminologia usus; eas non mutat neque ab eis pendet.

![screenshot](screenshot.en.png)

**In vivo:** https://chiuta.github.io/apps/QSO/

## Quomodo adhibeatur

1. **Statio et ordinationes** → profilum imple (nota vocativa, locator proprius, potentia, operator). Plura profila habere potes.
2. **Acta** → formam imple et preme «Servare» (aut `Ctrl+Enter`). Horologium UTC semper in capite est; «Horologium vivum» diem/horam renovatam servat, «Nunc» eas restituit. Frequentia bandam eligit; modus RST praefinitum eligit (59 / 599 / −10 pro FT8, FT4).
3. Nota vocativa statim formaliter probatur (YO/YP/YQ/YR + numerus + 1–3 litterae; formae internationales generales, praefixa portabilia `OH0/YO3ABC`, suffixa `/P`, `/M`, `/MM`); regio (ex tabula interna) et monitio de duplicato apparent.
4. **Certamen** → nota «Modus certaminis», insere CONTEST_ID; numerus ordinalis (STX) sponte impletur, et «dupe» per certamen iudicatur (eadem statio, banda et gregis modorum CW/PH/DG).
5. Tabula: quaestio sine diacriticis, filtra (banda, modus, annus, QSL, duplicata), ordinatio, **emendatio in ordine** (bulla «Emendare» aut duplex pressio), singula (etiam campi ADIF ignoti), deletio cum confirmatione, deletio selectionis, **revocatio/repetitio (undo/redo)**, impressio (print CSS).
6. **Modus campestris** (`Alt+K`): forma magna, sine mure operatur (`Alt+C` nota vocativa, `Alt+B`/`Alt+M` banda/modus, `Ctrl+Enter` servare, `Alt+Z`/`Alt+Y` undo/redo, `Alt+1…5` sectiones, `Alt+H` index plenus), horologium UTC magnum perpetuum et tutela contra fortuitum paginae clausuram.
7. **Computationes**: distantia/azimuthus inter duos locatores, locator ↔ coordinatae, hora localis approximata et ortus/occasus solis, praefixum → regio.
8. **Statisticae**: per bandam, modum, regionem, annum; diagramma QSO per horam (UTC); tabula azimuthalis in statione tua centrata (SVG localiter genitum).
9. **Importatio / Exportatio** et **exemplar subsidiarium** `.fff.json`; «Omnia delere».

## Quae NON facit, et fines eius

- **Tabula praefixorum** interna est, partialis (~220 entitates) et **NON est index DXCC plenus** neque instrumentum officiale. Zonae CQ/ITU apparent tantum ubi pro tota entitate certae sunt; ubi intra regionem variant (Civitates Foederatae, Canada, Russia, Australia, Sina, etc.) «ignotum» apparet. Entitates DXCC rarae/distinctae desunt; nota vocativa non comprehensa ut «regio ignota» apparet.
- Licentiam non examinat, nec veram notae vocativae validitatem, nec validitatem nexus ad diplomata aut certamina. Cum QRZ, LoTW, eQSL, Club Log, etc. non coniungitur (rete caret).
- **Ortus/occasus solis**: formula simplex (NOAA simplificata, refractio 0,833°), error typicus aliquot minutorum; hora localis est tempus solare medium (longitudo/15), non zona horaria officialis, et horam aestivam non includit.
- **Distantiae**: sphaera R = 6371,0088 km, a centro quadrati locatoris; cum 4 notis error ad decem usque centenos km pervenire potest. Non est distantia in ellipsoide.
- **Cabrillo** 3.0: tantum caput + lineae QSO in forma generali (frequentia in kHz, modus CW/PH/FM/RY/DG, commutatio ex STX/SRX aut STX_STRING/SRX_STRING). Formae commutationis a certamine ad certamen differunt; regulas inspice et manu corrige. Ab 2.0 summa certaminis configurabilis in tempore reali (puncta per QSO/modum/km, multiplicatores per entitatem, praefixum WPX, quadratum locatoris aut commutationem acceptam, duplicatis exclusis, ritmus) ostenditur et ut `CLAIMED-SCORE` scribitur; regulas quas tu ponis sequitur, non ullum regulamentum certaminis officiale.
- **ADIF**: longitudines in bytis UTF-8 leguntur (cum recursu ad litteras, si fasciculus inconstans est, in relatione notato). Campi ignoti et `APP_*` servantur et rursus exportantur; USERDEF in capite non interpretantur neque omnes enumerationes probantur (e.g. DXCC, STATE). Campi `*_INTL` non seorsum tractantur. ADX: importatio/exportatio elementaris.
- Nulla tabula cum ambitibus continentium (nulla data externa onerantur): tabula puncta QSO per directionem et distantiam ostendit.
- Data in `localStorage` vivunt; purgatio datorum situs in navigatro acta delet. Exemplaria subsidiaria regulariter fac (`.fff.json` aut ADIF). Pro decem milibus QSO limes navigatri (~5 MB) problema fieri potest.

## Secretum

Localiter operatur et nihil per rete mittit (CSP cum `connect-src 'none'`; 0 petitiones externae, in probationibus verificatum). Acta, profila et ordinationes tantum in navigatro tuo servantur, sub clavibus `fff.qso.*`.

## Formae adiutae

- Importatio: `.adi`/`.adif` (cum capite aut sine, `<EOH>`, `<EOR>`, tesserae minusculae, index generis `<FREQ:9:N>`), `.adx`, `.csv` (caput cum nominibus camporum ADIF), `.json` (index tabularum) et `.fff.json` (exemplar subsidiarium, `{"format":"fff-bundle","schema":1,"app":"qso",…}`).
- Exportatio: `.adi` (ADIF 3.1.8, caput cum `ADIF_VER`, `PROGRAMID`), `.adx`, `.csv` (UTF-8 cum BOM), `.json`, Cabrillo 3.0, `.fff.json`.
- Campi ADIF scripti: STATION_CALLSIGN, OPERATOR, CALL, QSO_DATE, TIME_ON, BAND, FREQ, MODE, SUBMODE, RST_SENT, RST_RCVD, TX_PWR, MY_GRIDSQUARE, GRIDSQUARE, NAME, QTH, COMMENT, QSL_SENT, QSL_RCVD, CONTEST_ID, STX, SRX, STX_STRING, SRX_STRING, et quivis alius campus importatus.
- Bandae (ADIF 3.1): 2190m, 630m, 560m, 160m … 10m, 8m, 6m, 5m, 4m, 2m, 1.25m, 70cm, 33cm, 23cm, 13cm, 9cm, 6cm, 3cm, cum finibus ex enumeratione ADIF.

## Technica

Unum `index.html` (HTML + CSS + JS insita, sine bibliothecis, sine litteris externis), ~165 KB. CSP: `default-src 'none'; script-src 'sha256-…'; style-src 'unsafe-inline'; img-src data: blob:; …; connect-src 'none'; worker-src blob:` — `style-src 'unsafe-inline'` et `blob:` necessaria sunt ad stilos insitos et ad fasciculos localiter genitos deponendos (Blob). Nulli tractatores insiti, nullum `eval`. Tabulae immutabiles sunt, quod undo/redo vile reddit (100 gradus). Tabula in paginas dividitur (100 ordines/pagina); quaestio cella textus normalizati utitur; duplicata tantum intra eandem notam vocativam comparantur. Probationes: `node tests/test.mjs` (Playwright, rete interclusum; axe-core ex via locali ambitus evolutionis legitur): notae vocativae positivae/negativae, distantiae contra implementationem independentem (lex cosinus, decodificatio locatoris separata), circuitus ADIF/ADX/CSV/JSON/`.fff.json` cum diacriticis et longitudinibus in bytis, 3000 QSO ad efficaciam, modus campestris e claviatura, 8 linguae, axe 0 violationes ad 360 px et 1280 px in ambobus thematibus.

## Tertiae partes

Nullum codex tertiarum partium.

## Translationes

Interfacies praesto est Romanice (praefinite), Anglice, Francogallice, Italice, Hispanice, Lusitanice, Hungarice et Germanice. Translationes fr/it/es/pt/hu/de sunt **machinaliter genitae et a locutoribus nativis non examinatae**; termini technici (ADIF, Cabrillo, QSO, RST, Maidenhead, DXCC) nomina sua servant. Nomina regionum in tabula praefixorum Romanice ostenduntur.

## Licentia

MIT — vide fasciculum `LICENSE` in radice repositorii.

## Onerare in LoTW / eQSL / Club Log et tabula DXCC (status die 2026-10-27)

- **Onerare** in LoTW, eQSL aut Club Log **ab applicatione non fit** (applicatio rete caret, `connect-src 'none'`). Exporta ADIF (`.adi`) et fasciculum manu in situ respectivo onera. LoTW praevium subscriptionem programmate TQSL (certificato proprio) postulat; eQSL et Club Log ADIF per interfacies suas interretiales accipiunt. Condiciones currentes **in illis sitibus inspiciendae** sunt — hic non probantur. Nota etiam in tabella Importatio/Exportatio apparet.
- **Tabula DXCC plena (ex `cty.dat`): destinata, non effecta.** Tabula interna partialis manet (~220 entitates). `cty.dat` (Country Files) in ambitu huius renovationis deponi non potuit, et condiciones licentiae/redistributionis eius **verificari non potuerunt** («inspiciendum»); nulla data ex memoria reficta inclusa sunt. Gradus destinati: licentiam inspicere, `cty.dat` resolvere (praefixa, exceptiones `=CALL`, zonas CQ/ITU, supplantationes `(n)`/`[n]`), tabulam compactam insitam generare.
- **Cabrillo (2.1.0)**: caput auctum secundum specificationem Cabrillo v3 (CATEGORY-ASSISTED/STATION/TIME/TRANSMITTER, LOCATION, CLUB, EMAIL, OPERATORS, ADDRESS, SOAPBOX; campi vacui non scribuntur) et **importatio** fasciculorum `.log`/`.cbr` cum monitione: commutatio per certamen differt et heuristice dividitur (primum verbum notae vocativae simile post RST), PH ut SSB importatur, DG modum non accipit. Cabrillo certaminis proprium (formae commutationis fixae) adhuc manuali inspectione eget; **onerare** in LoTW/eQSL rationes/subscriptionem TQSL requirit et ab applicatione non fit.
- **DXCC / `cty.dat`: adhuc non effectum** — die 2026-10-27 `country-files.com` ab ambitu operandi attingi non potest (proxy 403), et tabula ex memoria non reficitur.

## Historia

- **1.0.0 — 2026-10-14:** prima versio.
- **1.0.1 — 2026-10-19:** bulla «Vide in TerRa» in dialogo Singula QSO (locator correspondentis + hora QSO, nullae petitiones retis).
- **1.0.2 — 2026-10-22:** nuntius in pede et monitum «Paratum ad usum sine rete» postquam service worker applicationem praecelavit (prima onerata); exportatio CSV cellas a = + - @ (et tab/CR) incipientes neutralizat contra iniectionem formularum in tabulas computatrales, et importatio CSV illum apostrophum rursus removet; textus saltem 12 px; scopi tactus saltem 24 px; titulus technicus omnes 8 linguas enumerat.
- **1.0.3 — 2026-10-22:** fff-kit 1.1.2: PBKDF2 cum 600 000 iterationibus, tutela contra clickjacking.
- **1.0.4 — 2026-10-22:** fff-kit 1.1.4: scopi tactus et magnitudo textus minima in interfacie communi.
- **1.0.6 — 2026-10-23:** nuntius subsidiarius cum JavaScript exstinctum est (noscript).
- **2.0.1 — 2026-10-27 (praecedens: 2.0.0):** textus tantum: nota de manuali onerando in LoTW/eQSL/Club Log in tabella Importatio/Exportatio; status et modus sine rete in README; tabula DXCC plena destinata manet.
- **2.1.0 — 2026-10-27:** Cabrillo: campi additicii in capite et importatio `.log`/`.cbr` (heuristica, cum monitione); probationes in `tests/cabrillo.test.mjs`. Tabula DXCC plena destinata manet (`cty.dat` inaccessum).
