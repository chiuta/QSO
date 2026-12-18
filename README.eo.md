# QSO — protokolo de radioamatora stacio

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.3.3 · **Laste ĝisdatigita:** 2026-11-22

**Stato:** stabila · **Senrete:** plene (neniuj retaj petoj)

Interfacaj lingvoj: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

QSO estas neoficiala, senreta stacia protokolo por radioamatoroj: vi registras kontaktojn (dato/horo UTC, voksigno, bando, reĝimo, RST, lokatoro, QSL, konkurso), kalkulas distancojn kaj azimutojn el lokatoroj Maidenhead, detektas duoblaĵojn, importas kaj eksportas ADIF 3.1 (kaj ADX, CSV, JSON, bazan Cabrillo 3.0) kaj vidas statistikojn kaj simplan azimutan mapon. Ĝi komplementas **ETER** (enciklopedio pri radioamatorismo) kaj **INDICATIV** (trejnilo por la ekzameno de ANCOM), uzante la saman terminologion; ĝi ilin ne modifas kaj ne dependas de ili.

![screenshot](screenshot.en.png)

**Rekte:** https://chiuta.github.io/apps/QSO/

## Kiel uzi ĝin

1. **Stacio kaj agordoj** → plenigu la profilon (voksigno, propra lokatoro, potenco, operatoro). Vi povas havi plurajn profilojn.
2. **Protokolo** → plenigu la formularon kaj premu «Konservi» (aŭ `Ctrl+Enter`). La horloĝo UTC estas konstante en la kapo; «Viva horloĝo» tenas la daton/horon ĝisdata, «Nun» restarigas ilin. La frekvenco elektas la bandon; la reĝimo elektas la implicitan RST (59 / 599 / −10 por FT8, FT4).
3. La voksigno estas formale validigata tuj (YO/YP/YQ/YR + cifero + 1–3 literoj; ĝeneralaj internaciaj formoj, porteblaj prefiksoj `OH0/YO3ABC`, sufiksoj `/P`, `/M`, `/MM`); aperas la lando (el la interna tabelo) kaj la averto pri duoblaĵo.
4. **Konkurso** → marku «Konkursa reĝimo», enigu CONTEST_ID; la seria numero (STX) pleniĝas aŭtomate, kaj «dupe» estas taksata laŭ konkurso (sama stacio, bando kaj reĝima grupo CW/PH/DG).
5. La tabelo: serĉo sen diakritaj signoj, filtriloj (bando, reĝimo, jaro, QSL, duoblaĵoj), ordigo, **redaktado en la vico** (butono «Redakti» aŭ duobla alklako), detaloj (inkluzive de nekonataj ADIF-kampoj), forigo kun konfirmo, forigo de la elekto, **malfari/refari (undo/redo)**, presado (print CSS).
6. **Kampa reĝimo** (`Alt+K`): granda formularo, funkcias sen muso (`Alt+C` voksigno, `Alt+B`/`Alt+M` bando/reĝimo, `Ctrl+Enter` konservi, `Alt+Z`/`Alt+Y` undo/redo, `Alt+1…5` sekcioj, `Alt+H` plena listo), konstanta granda horloĝo UTC kaj protekto kontraŭ hazarda fermo de la paĝo.
7. **Kalkuloj**: distanco/azimuto inter du lokatoroj, lokatoro ↔ koordinatoj, proksimuma loka horo kaj sunleviĝo/sunsubiro, prefikso → lando.
8. **Statistikoj**: laŭ bando, reĝimo, lando, jaro; diagramo de QSO-j po horo (UTC); azimuta mapo centrita ĉe via propra stacio (SVG generita loke).
9. **Importo / Eksporto** kaj **sekurkopio** `.fff.json`; «Forigi ĉion».

## Kion ĝi NE faras, kaj ĝiaj limoj

- **La prefiksa tabelo** estas interna, parta (~220 entoj) kaj **NE estas la plena listo DXCC** nek oficiala ilo. Zonoj CQ/ITU aperas nur kie ili estas certaj por la tuta ento; kie ili varias ene de lando (Usono, Kanado, Rusio, Aŭstralio, Ĉinio ktp.) aperas «nekonata». Mankas maloftaj/apartaj entoj DXCC; nekovrita voksigno aperas kiel «nekonata lando».
- Ĝi ne kontrolas la licencon, la realan validecon de voksigno, nek la validecon de kontakto por diplomoj aŭ konkursoj. Ĝi ne konektiĝas al QRZ, LoTW, eQSL, Club Log ktp. (ĝi ne havas reton).
- **Sunleviĝo/sunsubiro**: simpla formulo (simpligita NOAA, refrakto 0,833°), tipa eraro de kelkaj minutoj; la loka horo estas averaĝa suna tempo (longitudo/15), ne la oficiala horzono, kaj ne inkluzivas somertempon.
- **Distancoj**: sfero R = 6371,0088 km, de la centro de la lokatora kvadrato; kun 4 signoj la eraro povas atingi dekojn ĝis centojn da km. Ĝi ne estas distanco sur la elipsoido.
- **Cabrillo** 3.0: nur la kapo + la QSO-linioj en ĝenerala formo (frekvenco en kHz, reĝimo CW/PH/FM/RY/DG, interŝanĝo el STX/SRX aŭ STX_STRING/SRX_STRING). La interŝanĝaj formoj diferencas de konkurso al konkurso; kontrolu la regulojn kaj korektu permane. Ekde 2.0 agordebla konkursa poentaro en reala tempo (poentoj po QSO/reĝimo/km, obligantoj laŭ ento, prefikso WPX, lokatora kvadrato aŭ ricevita interŝanĝo, duoblaĵoj ekskluditaj, ritmo) estas montrata kaj skribata kiel `CLAIMED-SCORE`; ĝi sekvas la regulojn, kiujn vi agordas, ne ian oficialan konkursan regularon.
- **ADIF**: longoj estas legataj en bajtoj UTF-8 (kun rezerva legado en signoj, se la dosiero estas nekonsekvenca, signalita en la raporto). Nekonataj kampoj kaj `APP_*` estas konservataj kaj reeksportataj; la USERDEF en la kapo ne estas interpretataj kaj ne ĉiuj enumeroj estas validigataj (ekz. DXCC, STATE). Kampoj `*_INTL` ne estas traktataj aparte. ADX: baza importo/eksporto.
- Neniu mapo kun kontinentaj konturoj (neniuj eksteraj datenoj estas ŝargataj): la mapo montras la QSO-punktojn laŭ direkto kaj distanco.
- La datenoj loĝas en `localStorage`; forigo de la retejaj datenoj en la retumilo forigas la protokolon. Faru regulajn sekurkopiojn (`.fff.json` aŭ ADIF). Por dekoj de miloj da QSO-j la limo de la retumilo (~5 MB) povas fariĝi problemo.

## Privateco

Ĝi funkcias loke kaj nenion sendas tra la reto (CSP kun `connect-src 'none'`; 0 eksteraj petoj, kontrolite en la testoj). La protokolo, la profiloj kaj la agordoj estas konservataj nur en via retumilo, sub la ŝlosiloj `fff.qso.*`.

## Subtenataj formatoj

- Importo: `.adi`/`.adif` (kun aŭ sen kapo, `<EOH>`, `<EOR>`, minusklaj etikedoj, tipindikilo `<FREQ:9:N>`), `.adx`, `.csv` (kapo kun la nomoj de ADIF-kampoj), `.json` (listo de registroj) kaj `.fff.json` (sekurkopio, `{"format":"fff-bundle","schema":1,"app":"qso",…}`).
- Eksporto: `.adi` (ADIF 3.1.8, kapo kun `ADIF_VER`, `PROGRAMID`), `.adx`, `.csv` (UTF-8 kun BOM), `.json`, Cabrillo 3.0, `.fff.json`.
- Skribataj ADIF-kampoj: STATION_CALLSIGN, OPERATOR, CALL, QSO_DATE, TIME_ON, BAND, FREQ, MODE, SUBMODE, RST_SENT, RST_RCVD, TX_PWR, MY_GRIDSQUARE, GRIDSQUARE, NAME, QTH, COMMENT, QSL_SENT, QSL_RCVD, CONTEST_ID, STX, SRX, STX_STRING, SRX_STRING, kaj ĉiu alia importita kampo.
- Bandoj (ADIF 3.1): 2190m, 630m, 560m, 160m … 10m, 8m, 6m, 5m, 4m, 2m, 1.25m, 70cm, 33cm, 23cm, 13cm, 9cm, 6cm, 3cm, kun la limoj el la enumero de ADIF.

## Teknikaĵoj

Unu sola `index.html` (enigitaj HTML + CSS + JS, sen bibliotekoj, sen eksteraj tiparoj), ~165 KB. CSP: `default-src 'none'; script-src 'sha256-…'; style-src 'unsafe-inline'; img-src data: blob:; …; connect-src 'none'; worker-src blob:` — `style-src 'unsafe-inline'` kaj `blob:` necesas por la enigitaj stiloj kaj por elŝuto de loke generitaj dosieroj (Blob). Neniuj enigitaj traktiloj, neniu `eval`. La registroj estas neŝanĝeblaj, kio faras undo/redo malmultekosta (100 paŝoj). La tabelo estas paĝigita (100 vicoj/paĝo); la serĉo uzas kaŝmemoron de normaligita teksto; duoblaĵoj estas komparataj nur ene de sama voksigno. Testoj: `node tests/test.mjs` (Playwright, reto blokita; axe-core estas legata el loka vojo de la disvolva medio): pozitivaj/negativaj voksignoj, distancoj kontraŭ sendependa realigo (kosinusa leĝo, aparta malkodo de lokatoro), cikloj ADIF/ADX/CSV/JSON/`.fff.json` kun diakritaj signoj kaj bajtaj longoj, 3000 QSO-j por rendimento, kampa reĝimo per klavaro, 8 lingvoj, axe 0 malrespektoj ĉe 360 px kaj 1280 px en ambaŭ temoj.

## Triaj partioj

Neniu kodo de triaj partioj.

## Tradukoj

La interfaco disponeblas en la rumana (implicite), angla, franca, itala, hispana, portugala, hungara kaj germana. La tradukoj fr/it/es/pt/hu/de estas **maŝine generitaj kaj ne kontrolitaj de denaskaj parolantoj**; teknikaj terminoj (ADIF, Cabrillo, QSO, RST, Maidenhead, DXCC) konservas siajn nomojn. La landaj nomoj en la prefiksa tabelo estas montrataj en la rumana.

## Licenco

MIT — vidu la dosieron `LICENSE` en la radiko de la deponejo.

## Alŝuto al LoTW / eQSL / Club Log kaj la tabelo DXCC (stato je 2026-10-27)

- **Alŝuto** al LoTW, eQSL aŭ Club Log **ne okazas el la aplikaĵo** (la aplikaĵo ne havas reton, `connect-src 'none'`). Eksportu ADIF (`.adi`) kaj alŝutu la dosieron permane en la respektiva retejo. LoTW postulas antaŭan subskribon per la programo TQSL (propra atestilo); eQSL kaj Club Log akceptas ADIF per siaj retaj interfacoj. La aktualaj postuloj devas esti **kontrolitaj en tiuj retejoj** — ili ne estas validigitaj ĉi tie. La noto aperas ankaŭ en la langeto Importo/Eksporto.
- **Plena tabelo DXCC (el `cty.dat`): planita, ne realigita.** La interna tabelo restas parta (~220 entoj). `cty.dat` (Country Files) ne povis esti elŝutita en la medio de ĉi tiu ĝisdatigo kaj ĝiaj kondiĉoj de licenco/redistribuo **ne povis esti kontrolitaj** («kontrolenda»); neniuj datenoj rekonstruitaj el memoro estis inkluzivitaj. Planitaj paŝoj: kontroli la licencon, analizi `cty.dat` (prefiksoj, esceptoj `=CALL`, zonoj CQ/ITU, superskriboj `(n)`/`[n]`), generi kompaktan enigitan tabelon.
- **Cabrillo (2.1.0)**: vastigita kapo laŭ la specifo Cabrillo v3 (CATEGORY-ASSISTED/STATION/TIME/TRANSMITTER, LOCATION, CLUB, EMAIL, OPERATORS, ADDRESS, SOAPBOX; malplenaj kampoj ne estas skribataj) kaj **importo** de dosieroj `.log`/`.cbr` kun averto: la interŝanĝo diferencas laŭ konkurso kaj estas dividata heŭristike (la unua voksignosimila vorto post la RST), PH estas importata kiel SSB, DG ne ricevas reĝimon. Konkurs-specifa Cabrillo (fiksaj interŝanĝaj formoj) ankoraŭ bezonas permanan kontrolon; **alŝuto** al LoTW/eQSL bezonas kontojn/subskribon TQSL kaj ne estas farata de la aplikaĵo.
- **DXCC / `cty.dat`: ankoraŭ ne realigita** — je 2026-10-27 `country-files.com` ne estas atingebla el la labormedio (proxy 403), kaj la tabelo ne estas rekonstruata el memoro.

## Historio

- **1.0.0 — 2026-10-14:** unua versio.
- **1.0.1 — 2026-10-19:** butono «Vidi en TerRa» en la dialogo Detaloj de QSO (lokatoro de la korespondanto + horo de la QSO, neniuj retaj petoj).
- **1.0.2 — 2026-10-22:** mesaĝo en la piedo kaj sciigo «Preta por senreta uzo» post kiam la service worker antaŭkaŝis la aplikaĵon (unua ŝargo); la CSV-eksporto neŭtraligas ĉelojn komencatajn per = + - @ (kaj tab/CR) kontraŭ enŝovo de formuloj en kalkultabelojn, kaj la CSV-importo forigas tiun apostrofon denove; teksto de almenaŭ 12 px; tuŝceloj de almenaŭ 24 px; la teknika etikedo listigas ĉiujn 8 lingvojn.
- **1.0.3 — 2026-10-22:** fff-kit 1.1.2: PBKDF2 kun 600 000 iteracioj, protekto kontraŭ clickjacking.
- **1.0.4 — 2026-10-22:** fff-kit 1.1.4: tuŝceloj kaj minimuma teksta grandeco en la komuna interfaco.
- **1.0.6 — 2026-10-23:** rezerva mesaĝo kiam JavaScript estas malŝaltita (noscript).
- **2.0.1 — 2026-10-27 (antaŭa: 2.0.0):** nur teksto: noto pri permana alŝuto al LoTW/eQSL/Club Log en la langeto Importo/Eksporto; stato kaj senreta reĝimo en la README; la plena tabelo DXCC restas planita.
- **2.1.0 — 2026-10-27:** Cabrillo: pliaj kapaj kampoj kaj importo `.log`/`.cbr` (heŭristika, kun averto); testoj en `tests/cabrillo.test.mjs`. La plena tabelo DXCC restas planita (`cty.dat` neatingebla).
