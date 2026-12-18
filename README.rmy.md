# QSO — jurnalo e radioamatorikane stacijaqo

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versia:** 2.3.3 · **Ultimo nevipe:** 2026-11-22

**Statuso:** stabilo · **Offline:** sasto (bi rrețeaqre cerime)

Čhiba e interfejsosqi: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

QSO si jekh bi oficialo, offline jurnalo e stacijaqo vaš e radioamatorura: tu pisines e kontaktura (data/ora UTC, kolo-semno, banda, modo, RST, lokatoro, QSL, konkurso), kalkuliris e dur thaj e azimutura anglal e lokatorura Maidenhead, arakhes e dublura, importis thaj exportis ADIF 3.1 (thaj ADX, CSV, JSON, bazno Cabrillo 3.0), thaj dikhes e statistika thaj jekh sasti azimutalo harta. Voj ćera but e **ETER** (jekh enciklopedia e radioamatorismosqi) thaj e **INDICATIV** (jekh trenažero vaš o ispito ANCOM), phirel e leskero termenura; na paruvel len thaj na rodel len.

![screenshot](screenshot.en.png)

**Live:** https://chiuta.github.io/apps/QSO/

## Sar te lines les

1. **Stacija thaj setingurya** → ghare o profilo (kolo-semno, korkoro lokatoro, zor, operatoro). Šaj ames butar profilura.
2. **Jurnalo** → ghare o formularo thaj čhin "Pisin" (vaj `Ctrl+Enter`). O sato UTC si furmandar ando kapo; "Sato džido" mothol e data/ora nevi, "Akana" boldel len pale. I frekvenca alavol i banda; o modo alavol o RST pe jekhbuti (59 / 599 / −10 vaš FT8, FT4).
3. O kolo-semno si formalo kontrolime pe than (YO/YP/YQ/YR + cifra + 1–3 lila; sasti internacionale formurya, portabila prefikse `OH0/YO3ABC`, sufikse `/P`, `/M`, `/MM`); ikalel pe i phuv (andar i ando tabela) thaj o kerdipe pale o dublo.
4. **Konkurso** → lel o "Modo konkurso", ghare CONTEST_ID; o numero serialo (STX) ghardol korkoro, thaj o "dublo" si dikhlo vaš sakoneskero konkurso (jek stacija, banda thaj grupa e modosqi CW/PH/DG).
5. I tabela: rodipe bi diakritike, filtrura (banda, modo, berš, QSL, dubluri), rendujipe, **editujipe ando rendo** (buton "Edituj" vaj duplo klik), detalie (andre e nesikaditne ADIF poluri), čhinipe le kontrolosa, čhinipe e alavime, **undo/redo**, tiparipe (print CSS).
6. **Modo e phuvjakoro** (`Alt+K`): baro formularo, kerel buti bi mausosqo (`Alt+C` kolo-semno, `Alt+B`/`Alt+M` banda/modo, `Ctrl+Enter` pisinipe, `Alt+Z`/`Alt+Y` undo/redo, `Alt+1…5` sekciji, `Alt+H` sasti lista), jekh baro UTC sato furmandar thaj arakhipe maj te na phandel pe i kotor pa nasvalimos.
7. **Kalkuluri**: dur/azimuto maškar duj lokatora, lokatoro ↔ koordinate, aproksimativo lokalno vrijama thaj phabaripe/čhibaripe e kham, prefikso → phuv.
8. **Statistike**: pala banda, modo, phuv, berš; grafiko QSO-ura pe sato (UTC); azimutalo harta centrime pe i tiri stacija (SVG kerdo lokalo).
9. **Import / Export** thaj `.fff.json` **backup**; "Čhin sa".

## So NA kerel, thaj leskere limitura

- **I tabela e prefiksonqi** si andrutni, partialo (~220 entitetura) thaj **NA si i sasti lista DXCC** vaj oficialo instrumento. E zone CQ/ITU ikalen pe numa kaj si sigurne vaš i sasti entiteta; kaj paruven pe ande jekh phuv (SAD, Kanada, Rusia, Australia, Kina thaj aver) ikalel "nesikado". Rare/alag entitetura DXCC našti; jekh kolo-semno bi te avel ande tabela ikalel sar "nesikadi phuv".
- Na kontrolirel i licenca, i realo valjanost e kolo-semnosqi, vaj i valjanost e kontaktosqi vaš diplome vaj konkurse. Na phandel pe le QRZ, LoTW, eQSL, Club Log thaj aver (naj lake rrețea).
- **Phabaripe/čhibaripe e kham**: jekh sasti formula (simplifikime NOAA, refrakcija 0,833°), tipikalo greško vaj nekobor minute; o lokalno vrijama si o mediano slunčevo vrijama (longituda/15), na o oficialo orakeri zona, thaj na ikalel o letnjo vrijama.
- **Dura**: sfera R = 6371,0088 km, katar o centro e lokatoroskero kvadrato; le 4 karaktera o greško šaj te avel dešenge vaj šelenge km. Na si dur pe elipsoido.
- **Cabrillo** 3.0: numa o kapo + e rindura QSO ande jekh generiko forma (frekvenca ande kHz, modo CW/PH/FM/RY/DG, exchange katar STX/SRX vaj STX_STRING/SRX_STRING). E formurya e exchange-osqe si alag vaš sakoneskero konkurso; dikh e regule thaj thov pale vi korkoro. Katar 2.0 jekh konfigurabilo skoro e konkursosqo ande realo vrijama (punkturya pe QSO/modo/km, multiplikatora pala entiteta, prefikso WPX, kvadrato e lokatoroskero vaj o primime exchange, dublura ikalde, ritmo) sikavel pe thaj pisil pe sar `CLAIMED-SCORE`; phirel e regulenca save thosa, na calesko oficialo regulamento e konkursosqo.
- **ADIF**: e lungimata si genime ande bajturya UTF-8 (le fallback ande karakterura te si o fajlo nesigurno, sikado ando raporto). E nesikade poluri thaj `APP_*` ačhon thaj si pale exportime; e USERDEF ando kapo na si interpretime thaj na sa e enumeraciji si kontrolime (p.e. DXCC, STATE). E poluri `*_INTL` na si trade specialo. ADX: bazno import/export.
- Naj harta le konturenca e kontinentongo (naj uštavde avrutne datumura): i harta sikavel e punkturya QSO pala direkcija thaj dur.
- E datumura ačhon ande `localStorage`; te čhines e datumura e sajtosqe ando brauzero, čhinel pe o jurnalo. Ker regulare backup (`.fff.json` vaj ADIF). Vaš dešuvar ezera QSO-ura o limito e brauzeroskero (~5 MB) šaj te avel problema.

## Privatnost

Kerel buti lokalo thaj ni bičhalel khanči pe rrețea (CSP le `connect-src 'none'`; 0 avrutne cerimata, verifikime ando testura). O jurnalo, e profilura thaj e setingurya ačhon numa ando tiro brauzero, tela e kjeja `fff.qso.*`.

## Suportime formurya

- Import: `.adi`/`.adif` (le kapo vaj bi kapo, `<EOH>`, `<EOR>`, tagurya cikne lilenca, indikatoro e tiposkero `<FREQ:9:N>`), `.adx`, `.csv` (kapo le alavenca e ADIF polurenge), `.json` (jekh lista e zapisurenge) thaj `.fff.json` (backup, `{"format":"fff-bundle","schema":1,"app":"qso",…}`).
- Export: `.adi` (ADIF 3.1.8, kapo le `ADIF_VER`, `PROGRAMID`), `.adx`, `.csv` (UTF-8 le BOM), `.json`, Cabrillo 3.0, `.fff.json`.
- Pisime ADIF poluri: STATION_CALLSIGN, OPERATOR, CALL, QSO_DATE, TIME_ON, BAND, FREQ, MODE, SUBMODE, RST_SENT, RST_RCVD, TX_PWR, MY_GRIDSQUARE, GRIDSQUARE, NAME, QTH, COMMENT, QSL_SENT, QSL_RCVD, CONTEST_ID, STX, SRX, STX_STRING, SRX_STRING, thaj sa aver importime polo.
- Bandi (ADIF 3.1): 2190m, 630m, 560m, 160m … 10m, 8m, 6m, 5m, 4m, 2m, 1.25m, 70cm, 33cm, 23cm, 13cm, 9cm, 6cm, 3cm, le limiturenca andar i enumeracija ADIF.

## Tehniko

Jekh `index.html` (inline HTML + CSS + JS, bi biblioteke, bi avrutne fontura), ~165 KB. CSP: `default-src 'none'; script-src 'sha256-…'; style-src 'unsafe-inline'; img-src data: blob:; …; connect-src 'none'; worker-src blob:` — `style-src 'unsafe-inline'` thaj `blob:` trubun vaš e inline stilurya thaj vaš o uraviipe e lokalo kerde fajlurengo (Blob). Bi inline handlerura, bi `eval`. E zapisurya si neparuvdine, so kerel o undo/redo lokhes (100 pasuja). I tabela si pe strani (100 rindura/strana); o rodipe ushtyarel jekh keš e normalizime teksto; e dublura si dikhle numa maškar o isto kolo-semno. Testura: `node tests/test.mjs` (Playwright, rrețea phandli; axe-core genel pe katar jekh lokalo drom e razvojoskere ambijentosqo): pozitivo/negativo kolo-semnura, dura pale jekh nezavisno implementacija (zakono e kosinusongo, alag dekodiripe e lokatorongo), round trip ADIF/ADX/CSV/JSON/`.fff.json` le diakritikenca thaj bajt-lungimata, 3000 QSO vaš performansa, modo e phuvjakoro katar i tastatura, 8 čhiba, axe 0 violaciji pe 360 px thaj 1280 px ande duj temi.

## Tresto

Naj kod katar tresto.

## Prevodura

O interfejsi si ando Rumunikano (defaultosa), Englezikano, Frančezikano, Italijanikano, Spanjolikano, Portugalikano, Ungrikano thaj Nemcikano. E prevodura fr/it/es/pt/hu/de si **kerde mašinaha thaj na kontrolime katar manuša save si lengi čhib**; e tehnike alava (ADIF, Cabrillo, QSO, RST, Maidenhead, DXCC) ačhon pe lengere nava. E anava e phuvengere ande tabela e prefiksonqi sikavon pe ando Rumunikano.

## Licenca

MIT — dikh o fajlo `LICENSE` ando koren e repozitoriumosko.

## Uploading ando LoTW / eQSL / Club Log thaj i tabela DXCC (statuso pe 2026-10-27)

- **Uploading** ando LoTW, eQSL vaj Club Log **na kerel pe katar i aplikacija** (i aplikacija naj lake rrețea, `connect-src 'none'`). Exportis ADIF (`.adi`) thaj uploadis o fajlo vi korkoro pe o sajto. O LoTW rodel anglal te semnines le programosa TQSL (ko korkoro certifikato); eQSL thaj Club Log lel ADIF pal lengere veb interfejsurya. E akanutne rodimata si te **kontrolin pe kala sajtura** — na si kontrolime kathe. I nota ikalel pe vi ando tab Import/Export.
- **Sasti tabela DXCC (katar `cty.dat`): planuime, na kerdi.** I andrutni tabela ačhel partialo (~220 entitetura). `cty.dat` (Country Files) našti sas te telčhivel pe ando ambijento e akale nevimasqo thaj lakere licenca/redistribucija kondicije **našti sas te kontrolin pe** ("te kontrolin pe"); ni jekh datumo kerdo katar i godi na sas ande. Planuime pasuja: te dikhel i licenca, te parsil `cty.dat` (prefiksa, `=CALL` exceptiji, zone CQ/ITU, `(n)`/`[n]` overrides), te kerel jekh kompaktno embeded tabela.
- **Cabrillo (2.1.0)**: baredino kapo pala i specifikacija Cabrillo v3 (CATEGORY-ASSISTED/STATION/TIME/TRANSMITTER, LOCATION, CLUB, EMAIL, OPERATORS, ADDRESS, SOAPBOX; e zuvle poluri na pisin pe) thaj **import** e fajluren `.log`/`.cbr` le upozorenjesa: o exchange si alag vaš sakoneskero konkurso thaj si kotorime heuristikones (e kolo-semnoskoro pheno palal o RST), PH importil pe sar SSB, DG na lel modo. Cabrillo vaš specifikone konkursura (fiksne formurya e exchange) rodel te dikhel pe vi korkoro; **uploading** ando LoTW/eQSL rodel akaunturya/semnipe TQSL thaj na kerel pe katar i aplikacija.
- **DXCC / `cty.dat`: ova na kerdo** — pe 2026-10-27 `country-files.com` naj dostupno katar o ambijento e butjakoro (proxy 403), thaj i tabela na si kerdi katar i godi.

## Istorija

- **1.0.0 — 2026-10-14:** i ejkhti versia.
- **1.0.1 — 2026-10-19:** buton "Dikh ande TerRa" ando dialogo Detalia QSO (o lokatoro e korespondentosqo + o vrijama e QSO, bi rrețeaqre cerimata).
- **1.0.2 — 2026-10-22:** mesaji ando futer thaj notifikacija “Gata vaš offline” kana o service worker precachuisardas i aplikacija (ejkhto loado); o CSV export neutralizil e kleturya save počinjin le = + - @ (thaj tab/CR) pe formula injection ando spreadsheet, thaj o CSV import lel pale kodo apostrofo; teksto mashkar 12 px; touch ciljuri mashkar 24 px; o tehniko label lista sa e 8 čhiba.
- **1.0.3 — 2026-10-22:** fff-kit 1.1.2: PBKDF2 le 600.000 iteraciji, arakhipe katar clickjacking.
- **1.0.4 — 2026-10-22:** fff-kit 1.1.4: touch ciljuri thaj minimalno baripe e teksthosqo ande shared interfejsi.
- **1.0.6 — 2026-10-23:** fallback mesaji kana JavaScript si phandlo (noscript).
- **2.0.1 — 2026-10-27 (angluno: 2.0.0):** numa teksto: nota pe manualno uploading ando LoTW/eQSL/Club Log ando tab Import/Export; statuso thaj offline modo ando README; i sasti tabela DXCC ačhel planuime.
- **2.1.0 — 2026-10-27:** Cabrillo: aver poluri ando kapo thaj import `.log`/`.cbr` (heuristiko, le upozorenjesa); testura ande `tests/cabrillo.test.mjs`. I sasti tabela DXCC ačhel planuime (`cty.dat` nedostupno).
