# QSO — dnevnik radioamaterske postaje

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.3.3 · **Zadnje ažuriranje:** 2026-11-22

**Status:** stabilna · **Izvan mreže:** potpuno (bez mrežnih zahtjeva)

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

QSO je neslužbeni dnevnik postaje za radioamatere koji radi izvan mreže: bilježite veze (datum/vrijeme u UTC-u, pozivni znak, pojas, vrsta rada, RST, lokator, QSL, natjecanje), izračunavate udaljenosti i azimute iz Maidenhead lokatora, otkrivate duplikate, uvozite i izvozite ADIF 3.1 (te ADX, CSV, JSON, osnovni Cabrillo 3.0) i pregledavate statistiku i jednostavnu azimutnu kartu. Dopunjuje **ETER** (enciklopediju radioamaterizma) i **INDICATIV** (vježbač za ispit ANCOM-a), koristeći istu terminologiju; ne mijenja ih i ne ovisi o njima.

![snimka zaslona](screenshot.en.png)

**Uživo:** https://chiuta.github.io/apps/QSO/

## Kako se koristi

1. **Postaja i postavke** → ispunite profil (pozivni znak, vlastiti lokator, snaga, operator). Možete imati više profila.
2. **Dnevnik** → ispunite obrazac i pritisnite „Spremi“ (ili `Ctrl+Enter`). UTC sat stalno je u zaglavlju; „Sat uživo“ drži datum/vrijeme ažurnima, „Sada“ ih ponovno postavlja. Frekvencija određuje pojas; vrsta rada određuje zadani RST (59 / 599 / −10 za FT8, FT4).
3. Pozivni znak formalno se provjerava odmah (YO/YP/YQ/YR + znamenka + 1–3 slova; opći međunarodni formati, prijenosni prefiksi `OH0/YO3ABC`, sufiksi `/P`, `/M`, `/MM`); prikazuju se država (iz unutarnje tablice) i upozorenje o duplikatu.
4. **Natjecanje** → označite „Način natjecanja“, unesite CONTEST_ID; redni broj (STX) popunjava se automatski, a „duplikat“ se prosuđuje po natjecanju (ista postaja, pojas i skupina vrsta rada CW/PH/DG).
5. Tablica: pretraživanje bez dijakritika, filtri (pojas, vrsta rada, godina, QSL, duplikati), sortiranje, **uređivanje u retku** (gumb „Uredi“ ili dvostruki klik), pojedinosti (uključujući nepoznata ADIF polja), brisanje uz potvrdu, brisanje odabranog, **poništi/ponovi**, ispis (CSS za ispis).
6. **Terenski način** (`Alt+K`): veliki obrazac, radi bez miša (`Alt+C` pozivni znak, `Alt+B`/`Alt+M` pojas/vrsta rada, `Ctrl+Enter` spremanje, `Alt+Z`/`Alt+Y` poništi/ponovi, `Alt+1…5` odjeljci, `Alt+H` cijeli popis), stalni veliki UTC sat i zaštita od slučajnog zatvaranja stranice.
7. **Izračuni**: udaljenost/azimut između dva lokatora, lokator ↔ koordinate, približno lokalno vrijeme i izlazak/zalazak Sunca, prefiks → država.
8. **Statistika**: po pojasu, vrsti rada, državi, godini; grafikon QSO-a po satu (UTC); azimutna karta usredotočena na vlastitu postaju (SVG generiran lokalno).
9. **Uvoz / Izvoz** i **sigurnosna kopija** `.fff.json`; „Izbriši sve“.

## Što NE radi i njegova ograničenja

- **Tablica prefiksa** je unutarnja, djelomična (~220 entiteta) i **NIJE potpuni popis DXCC-a** niti službeni alat. CQ/ITU zone prikazuju se samo ondje gdje su sigurne za cijeli entitet; ondje gdje se unutar zemlje razlikuju (SAD, Kanada, Rusija, Australija, Kina itd.) prikazuje se „nepoznato“. Rijetki/zasebni DXCC entiteti nedostaju; nepokriveni pozivni znak prikazuje se kao „nepoznata država“.
- Ne provjerava dozvolu, stvarnu valjanost pozivnog znaka niti valjanost veze za diplome ili natjecanja. Ne povezuje se s QRZ-om, LoTW-om, eQSL-om, Club Logom itd. (nema mrežu).
- **Izlazak/zalazak Sunca**: jednostavna formula (pojednostavljeni NOAA, refrakcija 0,833°), tipična pogreška od nekoliko minuta; lokalno vrijeme je srednje sunčevo vrijeme (dužina/15), a ne službena vremenska zona, i ne uključuje ljetno računanje vremena.
- **Udaljenosti**: kugla R = 6371,0088 km, od središta kvadrata lokatora; s 4 znaka pogreška može doseći desetke do stotine km. Nije udaljenost na elipsoidu.
- **Cabrillo** 3.0: samo zaglavlje + QSO retci u općem obliku (frekvencija u kHz, vrsta rada CW/PH/FM/RY/DG, izmjena iz STX/SRX ili STX_STRING/SRX_STRING). Formati izmjene razlikuju se od natjecanja do natjecanja; provjerite pravila i ispravite ručno. Od 2.0 prikazuje se i zapisuje kao `CLAIMED-SCORE` podesivi rezultat natjecanja u stvarnom vremenu (bodovi po QSO-u/vrsti rada/km, množitelji po entitetu, WPX prefiksu, kvadratu lokatora ili primljenoj izmjeni, bez duplikata, tempo); slijedi pravila koja postavite, a ne bilo koji službeni pravilnik natjecanja.
- **ADIF**: duljine se čitaju u UTF-8 bajtovima (uz povratak na znakove ako je datoteka nedosljedna, što se navodi u izvješću). Nepoznata polja i `APP_*` zadržavaju se i ponovno izvoze; USERDEF-ovi u zaglavlju ne tumače se i ne provjeravaju se sve enumeracije (npr. DXCC, STATE). Polja `*_INTL` ne tretiraju se posebno. ADX: osnovni uvoz/izvoz.
- Nema karte s obrisima kontinenata (ne učitavaju se vanjski podaci): karta prikazuje točke QSO-a po smjeru i udaljenosti.
- Podaci se nalaze u `localStorage`; brisanje podataka web-mjesta u pregledniku briše dnevnik. Redovito izrađujte sigurnosne kopije (`.fff.json` ili ADIF). Za desetke tisuća QSO-a ograničenje preglednika (~5 MB) može postati problem.

## Privatnost

Radi lokalno i ništa ne šalje mrežom (CSP s `connect-src 'none'`; 0 vanjskih zahtjeva, provjereno u testovima). Dnevnik, profili i postavke čuvaju se samo u vašem pregledniku, pod ključevima `fff.qso.*`.

## Podržani formati

- Uvoz: `.adi`/`.adif` (sa zaglavljem ili bez njega, `<EOH>`, `<EOR>`, oznake malim slovima, pokazatelj vrste `<FREQ:9:N>`), `.adx`, `.csv` (zaglavlje s nazivima ADIF polja), `.json` (popis zapisa) i `.fff.json` (sigurnosna kopija, `{"format":"fff-bundle","schema":1,"app":"qso",…}`).
- Izvoz: `.adi` (ADIF 3.1.8, zaglavlje s `ADIF_VER`, `PROGRAMID`), `.adx`, `.csv` (UTF-8 s BOM-om), `.json`, Cabrillo 3.0, `.fff.json`.
- Zapisana ADIF polja: STATION_CALLSIGN, OPERATOR, CALL, QSO_DATE, TIME_ON, BAND, FREQ, MODE, SUBMODE, RST_SENT, RST_RCVD, TX_PWR, MY_GRIDSQUARE, GRIDSQUARE, NAME, QTH, COMMENT, QSL_SENT, QSL_RCVD, CONTEST_ID, STX, SRX, STX_STRING, SRX_STRING, plus svako drugo uvezeno polje.
- Pojasevi (ADIF 3.1): 2190m, 630m, 560m, 160m … 10m, 8m, 6m, 5m, 4m, 2m, 1.25m, 70cm, 33cm, 23cm, 13cm, 9cm, 6cm, 3cm, s granicama iz ADIF enumeracije.

## Tehnički podaci

Jedan `index.html` (ugrađeni HTML + CSS + JS, bez biblioteka, bez vanjskih fontova), ~165 KB. CSP: `default-src 'none'; script-src 'sha256-…'; style-src 'unsafe-inline'; img-src data: blob:; …; connect-src 'none'; worker-src blob:` — `style-src 'unsafe-inline'` i `blob:` potrebni su za ugrađene stilove i za preuzimanje lokalno generiranih datoteka (Blob). Bez ugrađenih rukovatelja, bez `eval`. Zapisi su nepromjenjivi, što poništavanje/ponavljanje čini jeftinim (100 koraka). Tablica je podijeljena na stranice (100 redaka po stranici); pretraživanje koristi predmemoriju normaliziranog teksta; duplikati se uspoređuju samo unutar istog pozivnog znaka. Testovi: `node tests/test.mjs` (Playwright, mreža blokirana; axe-core se čita s lokalne putanje razvojnog okruženja): pozitivni/negativni pozivni znakovi, udaljenosti u odnosu na neovisnu implementaciju (kosinusni poučak, zasebno dekodiranje lokatora), ADIF/ADX/CSV/JSON/`.fff.json` kružni prolazi s dijakriticima i duljinama u bajtovima, 3000 QSO-a za performanse, terenski način s tipkovnice, 8 jezika, axe 0 prekršaja pri 360 px i 1280 px u obje teme.

## Treće strane

Nema koda trećih strana.

## Prijevodi

Sučelje je dostupno na rumunjskom (zadano), engleskom, francuskom, talijanskom, španjolskom, portugalskom, mađarskom i njemačkom. Prijevodi fr/it/es/pt/hu/de **strojno su generirani i nisu provjereni od izvornih govornika**; tehnički pojmovi (ADIF, Cabrillo, QSO, RST, Maidenhead, DXCC) zadržavaju svoje nazive. Nazivi država u tablici prefiksa prikazuju se na rumunjskom.

## Licenca

MIT — pogledajte datoteku `LICENSE` u korijenu repozitorija.

## Slanje na LoTW / eQSL / Club Log i tablica DXCC (stanje na 2026-10-27)

- **Slanje** na LoTW, eQSL ili Club Log **ne obavlja se iz aplikacije** (aplikacija nema mrežu, `connect-src 'none'`). Izvezite ADIF (`.adi`) i ručno pošaljite datoteku na odgovarajuće web-mjesto. LoTW zahtijeva prethodno potpisivanje programom TQSL (vlastiti certifikat); eQSL i Club Log prihvaćaju ADIF putem svojih web-sučelja. Trenutačne zahtjeve treba **provjeriti na tim web-mjestima** — ovdje nisu potvrđeni. Napomena se pojavljuje i na kartici Uvoz/Izvoz.
- **Potpuna tablica DXCC (iz `cty.dat`): planirana, nije implementirana.** Unutarnja tablica ostaje djelomična (~220 entiteta). `cty.dat` (Country Files) nije se mogao preuzeti u okruženju ovog ažuriranja, a uvjeti licence/redistribucije **nisu se mogli provjeriti** („za provjeru“); nisu uključeni podaci rekonstruirani po sjećanju. Planirani koraci: provjera licence, parsiranje `cty.dat` (prefiksi, iznimke `=CALL`, CQ/ITU zone, nadjačavanja `(n)`/`[n]`), generiranje kompaktne ugrađene tablice.
- **Cabrillo (2.1.0)**: prošireno zaglavlje prema specifikaciji Cabrillo v3 (CATEGORY-ASSISTED/STATION/TIME/TRANSMITTER, LOCATION, CLUB, EMAIL, OPERATORS, ADDRESS, SOAPBOX; prazna polja se ne zapisuju) i **uvoz** datoteka `.log`/`.cbr` s upozorenjem: izmjena se razlikuje po natjecanju i dijeli se heuristički (prva riječ nalik pozivnom znaku nakon RST-a), PH se uvozi kao SSB, DG ne dobiva vrstu rada. Cabrillo specifičan za natjecanje (fiksni formati izmjene) i dalje treba ručnu provjeru; **slanje** na LoTW/eQSL zahtijeva račune/potpisivanje TQSL-om i ne obavlja se iz aplikacije.
- **DXCC / `cty.dat`: još nije implementirano** — 2026-10-27 `country-files.com` nije dostupan iz radnog okruženja (proxy 403), a tablica se ne rekonstruira po sjećanju.

## Povijest

- **1.0.0 — 2026-10-14:** prva verzija.
- **1.0.1 — 2026-10-19:** gumb „Vidi u TerRa“ u dijalogu Pojedinosti QSO-a (lokator dopisnika + vrijeme QSO-a, bez mrežnih zahtjeva).
- **1.0.2 — 2026-10-22:** poruka u podnožju i obavijest „Spremno za rad izvan mreže“ nakon što service worker unaprijed pohrani aplikaciju (prvo učitavanje); izvoz CSV-a neutralizira ćelije koje počinju s = + - @ (i tabulatorom/CR) protiv ubacivanja formula u proračunske tablice, a uvoz CSV-a ponovno uklanja taj apostrof; tekst od najmanje 12 px; ciljevi dodira od najmanje 24 px; tehnička oznaka navodi svih 8 jezika.
- **1.0.3 — 2026-10-22:** fff-kit 1.1.2: PBKDF2 sa 600 000 iteracija, zaštita od clickjackinga.
- **1.0.4 — 2026-10-22:** fff-kit 1.1.4: ciljevi dodira i najmanja veličina teksta u zajedničkom sučelju.
- **1.0.6 — 2026-10-23:** zamjenska poruka kad je JavaScript isključen (noscript).
- **2.0.1 — 2026-10-27 (prethodna: 2.0.0):** samo tekst: napomena o ručnom slanju na LoTW/eQSL/Club Log na kartici Uvoz/Izvoz; status i način rada izvan mreže u README-u; potpuna tablica DXCC ostaje planirana.
- **2.1.0 — 2026-10-27:** Cabrillo: dodatna polja zaglavlja i uvoz `.log`/`.cbr` (heuristički, s upozorenjem); testovi u `tests/cabrillo.test.mjs`. Potpuna tablica DXCC ostaje planirana (`cty.dat` nedostupan).
