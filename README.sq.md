# QSO — ditari i stacionit të radioamatorit

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.3.3 · **Përditësuar së fundi:** 2026-11-22

**Statusi:** i qëndrueshëm · **Jashtë linje:** i plotë (pa kërkesa rrjeti)

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

QSO është një ditar stacioni jozyrtar, jashtë linje, për radioamatorët: regjistroni lidhjet (data/ora UTC, shenja thirrëse, banda, mënyra, RST, lokatori, QSL, gara), llogaritni distanca dhe azimute nga lokatorët Maidenhead, zbuloni dublikatat, importoni dhe eksportoni ADIF 3.1 (si dhe ADX, CSV, JSON, Cabrillo 3.0 bazë) dhe shihni statistika e një hartë të thjeshtë azimutale. Plotëson **ETER** (një enciklopedi e radioamatorizmit) dhe **INDICATIV** (një stërvitës për provimin ANCOM), duke përdorur të njëjtën terminologji; nuk i modifikon dhe nuk varet prej tyre.

![screenshot](screenshot.en.png)

**Drejtpërdrejt:** https://chiuta.github.io/apps/QSO/

## Si ta përdorni

1. **Stacioni dhe cilësimet** → plotësoni profilin (shenja thirrëse, lokatori juaj, fuqia, operatori). Mund të keni disa profile.
2. **Ditari** → plotësoni formularin dhe shtypni «Ruaj» (ose `Ctrl+Enter`). Ora UTC është përherë në krye; «Ora e drejtpërdrejtë» e mban datën/orën të përditësuar, «Tani» i rivendos. Frekuenca zgjedh bandën; mënyra zgjedh RST-në e parazgjedhur (59 / 599 / −10 për FT8, FT4).
3. Shenja thirrëse validohet formalisht menjëherë (YO/YP/YQ/YR + shifër + 1–3 shkronja; formate të përgjithshme ndërkombëtare, prefikse të lëvizshme `OH0/YO3ABC`, prapashtesa `/P`, `/M`, `/MM`); shfaqet shteti (nga tabela e brendshme) dhe paralajmërimi për dublikatë.
4. **Gara** → shënoni «Mënyra e garës», jepni CONTEST_ID; numri rendor (STX) plotësohet automatikisht, dhe «dupe» gjykohet sipas garës (i njëjti stacion, banda dhe grupi i mënyrave CW/PH/DG).
5. Tabela: kërkim pa diakritikë, filtra (bandë, mënyrë, vit, QSL, dublikatë), renditje, **redaktim brenda rreshtit** (butoni «Redakto» ose dyklikim), detaje (përfshirë fushat ADIF të panjohura), fshirje me konfirmim, fshirje e përzgjedhjes, **zhbëj/ribëj**, shtypje (CSS për shtypje).
6. **Mënyra e terrenit** (`Alt+K`): formular i madh, punon pa maus (`Alt+C` shenja thirrëse, `Alt+B`/`Alt+M` banda/mënyra, `Ctrl+Enter` ruaj, `Alt+Z`/`Alt+Y` zhbëj/ribëj, `Alt+1…5` seksione, `Alt+H` lista e plotë), një orë UTC e madhe e përhershme dhe mbrojtje kundër mbylljes aksidentale të faqes.
7. **Llogaritje**: distanca/azimuti mes dy lokatorëve, lokator ↔ koordinata, ora lokale e përafërt dhe lindja/perëndimi i diellit, prefiks → shtet.
8. **Statistika**: sipas bandës, mënyrës, shtetit, vitit; grafik QSO-sh për orë (UTC); hartë azimutale e përqendruar te stacioni juaj (SVG e gjeneruar lokalisht).
9. **Import / Eksport** dhe **kopje rezervë** `.fff.json`; «Fshi gjithçka».

## Çfarë NUK bën, dhe kufizimet e tij

- **Tabela e prefikseve** është e brendshme, e pjesshme (~220 entitete) dhe **NUK është lista e plotë DXCC** ose një mjet zyrtar. Zonat CQ/ITU shfaqen vetëm aty ku janë të sigurta për të gjithë entitetin; ku ndryshojnë brenda një shteti (SHBA, Kanada, Rusia, Australia, Kina etj.) shfaqet «e panjohur». Mungojnë entitetet DXCC të rralla/të veçanta; një shenjë thirrëse e pambuluar shfaqet si «shtet i panjohur».
- Nuk kontrollon licencën, vlefshmërinë reale të një shenje thirrëse, as vlefshmërinë e një lidhjeje për diploma ose gara. Nuk lidhet me QRZ, LoTW, eQSL, Club Log etj. (nuk ka rrjet).
- **Lindja/perëndimi i diellit**: formulë e thjeshtë (NOAA e thjeshtuar, refraksion 0,833°), gabim tipik prej disa minutash; ora lokale është koha mesatare diellore (gjatësia/15), jo zona zyrtare orare, dhe nuk përfshin orën verore.
- **Distancat**: sferë R = 6371,0088 km, nga qendra e katrorit të lokatorit; me 4 karaktere gabimi mund të arrijë dhjetëra deri në qindra km. Nuk është distancë mbi elipsoid.
- **Cabrillo** 3.0: vetëm kryeja + rreshtat QSO në formë të përgjithshme (frekuenca në kHz, mënyra CW/PH/FM/RY/DG, shkëmbimi nga STX/SRX ose STX_STRING/SRX_STRING). Formatet e shkëmbimit ndryshojnë nga gara në garë; kontrolloni rregullat dhe korrigjoni manualisht. Që nga 2.0 shfaqet dhe shkruhet si `CLAIMED-SCORE` një rezultat gare në kohë reale i konfigurueshëm (pikë për QSO/mënyrë/km, shumëzues sipas entitetit, prefiksit WPX, katrorit të lokatorit ose shkëmbimit të marrë, dublikatat të përjashtuara, ritmi); ndjek rregullat që vendosni ju, jo ndonjë rregullore zyrtare gare.
- **ADIF**: gjatësitë lexohen në bajte UTF-8 (me rezervë te karakteret nëse skedari është i pabarabartë, e shënuar në raport). Fushat e panjohura dhe `APP_*` ruhen dhe rieksportohen; USERDEF-et në kryet nuk interpretohen dhe jo të gjitha numërimet validohen (p.sh. DXCC, STATE). Fushat `*_INTL` nuk trajtohen veçmas. ADX: import/eksport bazë.
- Pa hartë me konturet e kontinenteve (nuk ngarkohen të dhëna të jashtme): harta tregon pikat e QSO-ve sipas drejtimit dhe distancës.
- Të dhënat jetojnë në `localStorage`; pastrimi i të dhënave të sajtit në shfletues fshin ditarin. Bëni kopje rezervë rregullisht (`.fff.json` ose ADIF). Për dhjetëra mijëra QSO kufiri i shfletuesit (~5 MB) mund të bëhet problem.

## Privatësia

Punon lokalisht dhe nuk dërgon asgjë nëpër rrjet (CSP me `connect-src 'none'`; 0 kërkesa të jashtme, të verifikuara në teste). Ditari, profilet dhe cilësimet ruhen vetëm në shfletuesin tuaj, nën çelësat `fff.qso.*`.

## Formatet e mbështetura

- Import: `.adi`/`.adif` (me ose pa kryetitull, `<EOH>`, `<EOR>`, etiketa me shkronja të vogla, treguesi i llojit `<FREQ:9:N>`), `.adx`, `.csv` (kryetitull me emrat e fushave ADIF), `.json` (listë regjistrimesh) dhe `.fff.json` (kopje rezervë, `{"format":"fff-bundle","schema":1,"app":"qso",…}`).
- Eksport: `.adi` (ADIF 3.1.8, kryetitull me `ADIF_VER`, `PROGRAMID`), `.adx`, `.csv` (UTF-8 me BOM), `.json`, Cabrillo 3.0, `.fff.json`.
- Fushat ADIF të shkruara: STATION_CALLSIGN, OPERATOR, CALL, QSO_DATE, TIME_ON, BAND, FREQ, MODE, SUBMODE, RST_SENT, RST_RCVD, TX_PWR, MY_GRIDSQUARE, GRIDSQUARE, NAME, QTH, COMMENT, QSL_SENT, QSL_RCVD, CONTEST_ID, STX, SRX, STX_STRING, SRX_STRING, plus çdo fushë tjetër të importuar.
- Bandat (ADIF 3.1): 2190m, 630m, 560m, 160m … 10m, 8m, 6m, 5m, 4m, 2m, 1.25m, 70cm, 33cm, 23cm, 13cm, 9cm, 6cm, 3cm, me kufijtë nga numërimi ADIF.

## Teknike

Një `index.html` i vetëm (HTML + CSS + JS brenda skedarit, pa biblioteka, pa shkronja të jashtme), ~165 KB. CSP: `default-src 'none'; script-src 'sha256-…'; style-src 'unsafe-inline'; img-src data: blob:; …; connect-src 'none'; worker-src blob:` — `style-src 'unsafe-inline'` dhe `blob:` nevojiten për stilet brenda faqes dhe për shkarkimin e skedarëve të gjeneruar lokalisht (Blob). Pa trajtues brenda etiketave, pa `eval`. Regjistrimet janë të pandryshueshme, çka e bën zhbërjen/ribërjen të lirë (100 hapa). Tabela është me faqosje (100 rreshta/faqe); kërkimi përdor një cache teksti të normalizuar; dublikatat krahasohen vetëm brenda së njëjtës shenjë thirrëse. Testet: `node tests/test.mjs` (Playwright, rrjeti i bllokuar; axe-core lexohet nga një shteg lokal i mjedisit të zhvillimit): shenja thirrëse pozitive/negative, distanca kundrejt një implementimi të pavarur (ligji i kosinusit, dekodim i veçantë i lokatorit), cikle ADIF/ADX/CSV/JSON/`.fff.json` me diakritikë dhe gjatësi në bajte, 3000 QSO për performancë, mënyra e terrenit nga tastiera, 8 gjuhë, axe 0 shkelje në 360 px dhe 1280 px në të dyja temat.

## Palë të treta

Pa kod të palëve të treta.

## Përkthimet

Ndërfaqja disponohet në rumanisht (e parazgjedhur), anglisht, frëngjisht, italisht, spanjisht, portugalisht, hungarisht dhe gjermanisht. Përkthimet fr/it/es/pt/hu/de janë **të gjeneruara automatikisht dhe të pakontrolluara nga folës amtarë**; termat teknikë (ADIF, Cabrillo, QSO, RST, Maidenhead, DXCC) i ruajnë emrat. Emrat e shteteve në tabelën e prefikseve shfaqen në rumanisht.

## Licenca

MIT — shihni skedarin `LICENSE` në rrënjën e depos.

## Ngarkimi në LoTW / eQSL / Club Log dhe tabela DXCC (gjendja më 2026-10-27)

- **Ngarkimi** në LoTW, eQSL ose Club Log **nuk bëhet nga aplikacioni** (aplikacioni nuk ka rrjet, `connect-src 'none'`). Eksportoni ADIF (`.adi`) dhe ngarkoni skedarin manualisht në sajtin përkatës. LoTW kërkon nënshkrim paraprak me programin TQSL (certifikata juaj); eQSL dhe Club Log pranojnë ADIF përmes ndërfaqeve të tyre web. Kërkesat aktuale duhen **kontrolluar në ato sajte** — nuk validohen këtu. Shënimi shfaqet edhe në skedën Import/Eksport.
- **Tabela e plotë DXCC (nga `cty.dat`): e planifikuar, e paimplementuar.** Tabela e brendshme mbetet e pjesshme (~220 entitete). `cty.dat` (Country Files) nuk u shkarkua dot në mjedisin e kësaj përditësimi dhe kushtet e licencës/rishpërndarjes **nuk u verifikuan dot** («për t'u kontrolluar»); nuk u përfshinë të dhëna të rindërtuara nga kujtesa. Hapat e planifikuar: kontrolli i licencës, parsimi i `cty.dat` (prefikse, përjashtime `=CALL`, zona CQ/ITU, mbishkrime `(n)`/`[n]`), gjenerimi i një tabele kompakte të ngulitur.
- **Cabrillo (2.1.0)**: kryetitull i zgjeruar sipas specifikimit Cabrillo v3 (CATEGORY-ASSISTED/STATION/TIME/TRANSMITTER, LOCATION, CLUB, EMAIL, OPERATORS, ADDRESS, SOAPBOX; fushat bosh nuk shkruhen) dhe **import** i skedarëve `.log`/`.cbr` me paralajmërim: shkëmbimi ndryshon sipas garës dhe ndahet heuristikisht (fjala e parë që i ngjan shenjës thirrëse pas RST), PH importohet si SSB, DG nuk merr mënyrë. Cabrillo specifik për gara (formate fikse shkëmbimi) kërkon ende kontroll manual; **ngarkimi** në LoTW/eQSL kërkon llogari/nënshkrim TQSL dhe nuk bëhet nga aplikacioni.
- **DXCC / `cty.dat`: ende i paimplementuar** — më 2026-10-27 `country-files.com` është i paarritshëm nga mjedisi i punës (proxy 403), dhe tabela nuk rindërtohet nga kujtesa.

## Historiku

- **1.0.0 — 2026-10-14:** versioni i parë.
- **1.0.1 — 2026-10-19:** butoni «Shih në TerRa» në dialogun Detajet e QSO-së (lokatori i korrespondentit + ora e QSO-së, pa kërkesa rrjeti).
- **1.0.2 — 2026-10-22:** mesazh në fund dhe njoftimi «Gati për përdorim jashtë linje» pasi service worker e ka ruajtur aplikacionin paraprakisht (ngarkimi i parë); eksporti CSV neutralizon qelizat që nisin me = + - @ (dhe tab/CR) kundër injektimit të formulave në fletët llogaritëse, dhe importi CSV e heq përsëri atë apostrof; tekst prej të paktën 12 px; objektiva prekjeje prej të paktën 24 px; etiketa teknike rendit të 8 gjuhët.
- **1.0.3 — 2026-10-22:** fff-kit 1.1.2: PBKDF2 me 600 000 iteracione, mbrojtje kundër clickjacking.
- **1.0.4 — 2026-10-22:** fff-kit 1.1.4: objektiva prekjeje dhe madhësi minimale teksti në ndërfaqen e përbashkët.
- **1.0.6 — 2026-10-23:** mesazh zëvendësues kur JavaScript është çaktivizuar (noscript).
- **2.0.1 — 2026-10-27 (e mëparshme: 2.0.0):** vetëm tekst: shënim për ngarkimin manual në LoTW/eQSL/Club Log në skedën Import/Eksport; statusi dhe puna jashtë linje në README; tabela e plotë DXCC mbetet e planifikuar.
- **2.1.0 — 2026-10-27:** Cabrillo: fusha shtesë në kryetitull dhe import `.log`/`.cbr` (heuristik, me paralajmërim); teste në `tests/cabrillo.test.mjs`. Tabela e plotë DXCC mbetet e planifikuar (`cty.dat` i paarritshëm).
