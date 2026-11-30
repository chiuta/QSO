# QSO — radioamator istansiya jurnalı

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.3.3 · **Soñki yañartuv:** 2026 senesi noyabrniñ 22

**Vaziyet:** sabit · **Oflayn:** tam (ağ soravı yoq)

Interfeys tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

QSO — radioamatörler içün resmiy olmağan, oflayn istansiya jurnalıdır: bağlantılarnı yazasıñız (UTC tarih/saat, çağırış işaresi, diapazon, rejim, RST, lokator, QSL, musabaqa), Maidenhead lokatorlarından mesafelerni ve azimutlarnı esaplaysıñız, tekrarlarnı tapasıñız, ADIF 3.1'ni (ve ayrıca ADX, CSV, JSON, esasiy Cabrillo 3.0) kirsetesiñiz ve çıqarasıñız, statistikanı ve oñay azimutal haritanı köresiñiz. **ETER** (radioamatörlik ensiklopediyası) ve **INDICATIV** (ANCOM imtihanı içün trenajor) ilen birge işley, oşa terminologiyanı qullana; olarnı deñiştirmey ve olarğa bağlı degil.

![screenshot](screenshot.en.png)

**Canlı:** https://chiuta.github.io/apps/QSO/

## Nasıl qullanılır

1. **İstansiya ve sazlamalar** → profilni toldurıñız (çağırış işaresi, öz lokator, quvet, operator). Bir qaç profil ola bilir.
2. **Jurnal** → formanı toldurıñız ve "Saqla" basıñız (yaki `Ctrl+Enter`). UTC saatı daima başlıqta tura; "Canlı saat" tarih/saatnı yañı tutar, "Şimdi" olarnı sıfırlay. Çastota diapazonnı saylay; rejim kelişken RST'ni saylay (59 / 599 / FT8, FT4 içün −10).
3. Çağırış işaresi aynı yerde resmen teşkerile (YO/YP/YQ/YR + sayı + 1–3 arif; umumiy halqara şekiller, taşınır prefikslar `OH0/YO3ABC`, sufikslar `/P`, `/M`, `/MM`); memleket (içki cedvelden) ve tekrar haqqında ihtar körüne.
4. **Musabaqa** → "Musabaqa rejimi"ni işaretleñiz, CONTEST_ID kirsetiñiz; sıra numerası (STX) avtomatik toldurula, ve "dupe" her musabaqa içün çıqarıla (aynı istansiya, diapazon ve CW/PH/DG rejim gruppası).
5. Cedvel: diakritiksiz qıdıruv, süzgüçler (diapazon, rejim, yıl, QSL, tekrarlar), tizüv, **satır içinde tahrir** ("Tahrir et" düğmesi yaki çift basuv), tafsilât (belgisiz ADIF sahalarını da qoşıp), tasdıq ile silüv, saylanğannı silüv, **keri al/tekrarla**, basmağa çıqaruv (basma CSS'i).
6. **Saha rejimi** (`Alt+K`): büyük forma, sıçqansız çalışa (`Alt+C` çağırış işaresi, `Alt+B`/`Alt+M` diapazon/rejim, `Ctrl+Enter` saqla, `Alt+Z`/`Alt+Y` keri al/tekrarla, `Alt+1…5` bölümler, `Alt+H` tam tizim), daimiy büyük UTC saatı ve saifeniñ tesadüfen yapılmasından qorçalav.
7. **Esaplamalar**: eki lokator arasındaki mesafe/azimut, lokator ↔ koordinatalar, taxminiy yerli vaqıt ve künniñ doğuşı/batışı, prefiks → memleket.
8. **Statistika**: diapazon, rejim, memleket, yıl boyunca; saatke QSO diagramması (UTC); öz istansiyañız merkezde olğan azimutal harita (yerinde yaratılğan SVG).
9. **Kirsetüv / Çıqaruv** ve `.fff.json` **yedek nusha**; "Episini sil".

## Neni ETMEY ve onıñ çekleri

- **Prefiks cedveli** içki, qısmiy (~220 obyekt) ve tam DXCC tizimi **DEGİL** ya da resmiy alet degil. CQ/ITU zonaları pek ziyade bütün obyekt içün anıq olğan yerde körüne; memleket içinde farqlanğan yerde (ABŞ, Kanada, Rusiye, Avstraliya, Çin ve ilâh.) "belgisiz" körüne. Nadir/ayrı DXCC obyektleri yoq; qaplanmağan çağırış işaresi "belgisiz memleket" olaraq körüne.
- Ruhsetni, çağırış işaresiniñ real dünyadaki yaramlığını yaki bağlantınıñ mükâfatlar ya da musabaqalar içün yaramlığını teşkermey. QRZ, LoTW, eQSL, Club Log ve ilâh.ğa bağlanmay (onıñ ağı yoq).
- **Künniñ doğuşı/batışı**: oñay formula (oñaylaştırılğan NOAA, kırılma 0,833°), tipik hata bir qaç daqqa; yerli vaqıt orta küneş vaqtıdır (boylam/15), resmiy saat kemeri degil ve yaz vaqtını içine almay.
- **Mesafeler**: küre R = 6371,0088 km, lokator kvadratınıñ merkezinden; 4 işaret ile hata onlarca ilâ yüzlerce km'ge yetişe bile. Bu elipsoid üstündeki mesafe degil.
- **Cabrillo** 3.0: yalñız başlıq + umumiy şekilde QSO satırları (çastota kHz ile, rejim CW/PH/FM/RY/DG, STX/SRX yaki STX_STRING/SRX_STRING'den almaşuv). Almaşuv şekilleri musabaqadan musabaqağa farqlana; qaidelerni teşkeriñiz ve qolnen tüzetiñiz. 2.0'dan berli sazlana bilgen, real vaqıttaki musabaqa esabı (QSO/rejim/km başına balllar, obyekt, WPX prefiksi, lokator kvadratı yaki alınğan almaşuv boyunca köpaytqıçlar, tekrarlar çıqarılğan, temp) körsetile ve `CLAIMED-SCORE` olaraq yazıla; o sizniñ berğen qaidelerñizge kete, ne de olsa resmiy musabaqa qaidelerine degil.
- **ADIF**: uzunlıqlar UTF-8 baytlarında oquyla (fayl tutarsız olsa, arıflerge keri qaytuv ilen, hesabatta körsetile). Belgisiz sahalar ve `APP_*` saqlana ve tekrar çıqarıla; başlıqtaki USERDEF'ler tefsir etilmey ve bütün sanavlar teşkerilmey (meselâ DXCC, STATE). `*_INTL` sahaları ayrıca işlenmey. ADX: esasiy kirsetüv/çıqaruv.
- Qıtalarnıñ konturları olğan harita yoq (tış malümat yüklenmey): harita QSO noqtalarını istikamet ve mesafe boyunca köstere.
- Malümat `localStorage` içinde tura; brauzerde sayt malümatını temizlemek jurnalnı sile. Muntazam yedek nusha çıqarıñız (`.fff.json` yaki ADIF). On binlerce QSO içün brauzer çegi (~5 MB) mesele ola bile.

## Mahremiyet

Yerinde çalışa ve ağ boyunca hiç bir şey yibermey (`connect-src 'none'` ile CSP; 0 tış soravı, testlerde teşkerilgen). Jurnal, profiller ve sazlamalar yalñız brauzeriñizde, `fff.qso.*` açqıçları altında saqlana.

## Desteklengen şekiller

- Kirsetüv: `.adi`/`.adif` (başlıqlı yaki başlıqsız, `<EOH>`, `<EOR>`, küçük arifli teglar, tür köstergiçi `<FREQ:9:N>`), `.adx`, `.csv` (ADIF saha adları ile başlıq), `.json` (yazılar tizimi) ve `.fff.json` (yedek nusha, `{"format":"fff-bundle","schema":1,"app":"qso",…}`).
- Çıqaruv: `.adi` (ADIF 3.1.8, `ADIF_VER`, `PROGRAMID` ile başlıq), `.adx`, `.csv` (BOM ile UTF-8), `.json`, Cabrillo 3.0, `.fff.json`.
- Yazılğan ADIF sahaları: STATION_CALLSIGN, OPERATOR, CALL, QSO_DATE, TIME_ON, BAND, FREQ, MODE, SUBMODE, RST_SENT, RST_RCVD, TX_PWR, MY_GRIDSQUARE, GRIDSQUARE, NAME, QTH, COMMENT, QSL_SENT, QSL_RCVD, CONTEST_ID, STX, SRX, STX_STRING, SRX_STRING, ve ayrıca kirsetilgen başqa er bir saa.
- Diapazonlar (ADIF 3.1): 2190m, 630m, 560m, 160m … 10m, 8m, 6m, 5m, 4m, 2m, 1.25m, 70cm, 33cm, 23cm, 13cm, 9cm, 6cm, 3cm, ADIF sanavındaki çeklerinen.

## Texnik

Bir `index.html` (içki HTML + CSS + JS, kütüphanesiz, tış şriftsiz), ~165 KB. CSP: `default-src 'none'; script-src 'sha256-…'; style-src 'unsafe-inline'; img-src data: blob:; …; connect-src 'none'; worker-src blob:` — `style-src 'unsafe-inline'` ve `blob:` içki stiller içün ve yerinde yaratılğan fayllarnı yüklemek (Blob) içün kerek. İçki işleyiciler yoq, `eval` yoq. Yazılar deñiştirilmey, bu keri al/tekrarlanı ucuz yapa (100 adım). Cedvel saifelerge bölüngen (saifege 100 satır); qıdıruv normallaştırılğan metin keşini qullana; tekrarlar yalñız aynı çağırış işareti içinde qıyaslana. Testler: `node tests/test.mjs` (Playwright, ağ blokirlengen; axe-core inkişaf muhitiniñ yerli yolundan oquyla): müsbet/menfiy çağırış işaretleri, mustaqil implementatsiyağa qarşı mesafeler (kosinuslar teoremi, ayrı lokator deşifrovkası), diakritikler ve bayt uzunlıqları ilen ADIF/ADX/CSV/JSON/`.fff.json` tam devirler, performans içün 3000 QSO, klaviaturadan saha rejimi, 8 til, ekisi de temada 360 px ve 1280 px'te axe 0 buzuluv.

## Üçünci taraflar

Üçünci taraf kodu yoq.

## Tercimeler

Interfeys romence (kelişken), inglizce, fransuzca, italyanca, ispanca, portugalca, macarca ve almanca tillerinde mevcut. fr/it/es/pt/hu/de tercimeleri **maşina tarafından yaratılğan ve ana tilinde laf etkenler tarafından teşkerilmegen**; texnik terminler (ADIF, Cabrillo, QSO, RST, Maidenhead, DXCC) adlarını saqlay. Prefiks cedvelindeki memleket adları romence körüne.

## Lisenziya

MIT — deposıñ kökündeki `LICENSE` faylına baqıñız.

## LoTW / eQSL / Club Log'ğa yüklemek ve DXCC cedveli (2026-10-27 tarihine vaziyet)

- LoTW, eQSL yaki Club Log'ğa **yüklemek ilovadan yapılmay** (ilovanıñ ağı yoq, `connect-src 'none'`). ADIF'ni (`.adi`) çıqarıñız ve faylnı ilgili saytta qolnen yükleñiz. LoTW evel TQSL programması ilen imzalamanı talap ete (öz şahadetnameñiz); eQSL ve Club Log ADIF'ni öz veb interfeyslerinden qabul ete. Zamanbap talaplar **o saytlarda teşkerilmeli** — bu yerde tasdıqlanmağan. İhtar Kirsetüv/Çıqaruv sekmesinde de körüne.
- **Tam DXCC cedveli (`cty.dat`'tan): rejalaştırılğan, amelge aşırılmağan.** İçki cedvel qısmiy qala (~220 obyekt). `cty.dat` (Country Files) bu yañartuvnıñ muhitinde yüklenmedi ve onıñ lisenziyası/tarqatuv şartları **teşkerilmedi** ("teşkerilmeli"); hatırdan tiklengen malümat qoşulmadı. Rejalaştırılğan adımlar: lisenziyanı teşkerüv, `cty.dat`'nı tahlil etüv (prefikslar, `=CALL` istisnaları, CQ/ITU zonaları, `(n)`/`[n]` almaştırmaları), ıhçam içki cedvel yaratuv.
- **Cabrillo (2.1.0)**: Cabrillo v3 spesifikatsiyasına köre keñeytilgen başlıq (CATEGORY-ASSISTED/STATION/TIME/TRANSMITTER, LOCATION, CLUB, EMAIL, OPERATORS, ADDRESS, SOAPBOX; boş sahalar yazılmay) ve ihtar ilen `.log`/`.cbr` fayllarını **kirsetüv**: almaşuv musabaqağa köre farqlana ve evristik olaraq bölüne (RST'den soñ çağırış işaresine beñzegen ilk söz), PH SSB olaraq kirsetile, DG'ge rejim berilmey. Musabaqağa has Cabrillo (sabit almaşuv şekilleri) alâ da qolnen teşkerüvni talap ete; LoTW/eQSL'ge **yüklemek** esap yazuvlarını/TQSL imzalamanı talap ete ve ilova tarafından yapılmay.
- **DXCC / `cty.dat`: alâ da amelge aşırılmağan** — 2026-10-27 tarihinde `country-files.com` iş muhitinden irişilmey (proxy 403), ve cedvel hatırdan tiklenmey.

## Tarih

- **1.0.0 — 2026-10-14:** ilk versiya.
- **1.0.1 — 2026-10-19:** QSO Tafsilâtı diyaloğında "TerRa'da kör" düğmesi (muhbirniñ lokatori + QSO vaqtı, ağ soravları yoq).
- **1.0.2 — 2026-10-22:** service worker ilovanı evelden keşlegennen soñ (ilk yüklenüv) altlıq haberi ve “Oflayn qullanuv içün azır” haberlevi; CSV çıqaruvı elektron cedvel formula enjeksiyasına qarşı = + - @ (ve tab/CR) ile başlağan hücreleri zararsızlaştıra, CSV kirsetüvi o apostrofnı tekrar çıqara; en az 12 px metin; en az 24 px tuqunuv hedefleri; texnik etiket 8 tilniñ episini sayıa.
- **1.0.3 — 2026-10-22:** fff-kit 1.1.2: 600 000 iterasiyalı PBKDF2, clickjacking'ge qarşı qorçalav.
- **1.0.4 — 2026-10-22:** fff-kit 1.1.4: umumiy interfeysnde tuqunuv hedefleri ve eñ az metin ölçüsi.
- **1.0.6 — 2026-10-23:** JavaScript söndürilgende zapas haber (noscript).
- **2.0.1 — 2026-10-27 (evelki: 2.0.0):** yalñız metin: Kirsetüv/Çıqaruv sekmesinde LoTW/eQSL/Club Log'ğa qolnen yüklemek haqqında ihtar; README'de vaziyet ve oflayn rejim; tam DXCC cedveli rejalaştırılğan olaraq qala.
- **2.1.0 — 2026-10-27:** Cabrillo: qoşumça başlıq sahaları ve `.log`/`.cbr` kirsetüvi (evristik, ihtar ilen); testler `tests/cabrillo.test.mjs` içinde. Tam DXCC cedveli rejalaştırılğan olaraq qala (`cty.dat` irişilmey).
