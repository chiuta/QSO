# QSO — denník rádioamatérskej stanice

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.3.3 · **Posledná aktualizácia:** 22. novembra 2026

**Stav:** stabilná · **Offline:** úplne (bez sieťových požiadaviek)

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

QSO je neoficiálny offline denník stanice pre rádioamatérov: zaznamenávate spojenia (dátum/čas UTC, volačka, pásmo, druh prevádzky, RST, lokátor, QSL, súťaž), počítate vzdialenosti a smery z lokátorov Maidenhead, zisťujete duplikáty, importujete a exportujete ADIF 3.1 (ako aj ADX, CSV, JSON, základný Cabrillo 3.0) a prezeráte si štatistiky a jednoduchú azimutálnu mapu. Dopĺňa **ETER** (encyklopédiu rádioamatérstva) a **INDICATIV** (trenažér na skúšku ANCOM), používa rovnakú terminológiu; nemení ich a nie je od nich závislý.

![screenshot](screenshot.en.png)

**Naživo:** https://chiuta.github.io/apps/QSO/

## Ako sa používa

1. **Stanica a nastavenia** → vyplňte profil (volačka, vlastný lokátor, výkon, operátor). Môžete mať viac profilov.
2. **Denník** → vyplňte formulár a stlačte „Uložiť“ (alebo `Ctrl+Enter`). Hodiny UTC sú neustále v hlavičke; „Živé hodiny“ udržiavajú dátum/čas aktuálny, „Teraz“ ich obnoví. Frekvencia určuje pásmo; druh prevádzky určuje predvolené RST (59 / 599 / −10 pre FT8, FT4).
3. Volačka sa formálne overuje na mieste (YO/YP/YQ/YR + číslica + 1–3 písmená; všeobecné medzinárodné formáty, prenosné predpony `OH0/YO3ABC`, prípony `/P`, `/M`, `/MM`); zobrazí sa krajina (z internej tabuľky) a upozornenie na duplikát.
4. **Súťaž** → zaškrtnite „Súťažný režim“, zadajte CONTEST_ID; poradové číslo (STX) sa vyplní automaticky a „duplikát“ sa posudzuje pre každú súťaž zvlášť (rovnaká stanica, pásmo a skupina druhov prevádzky CW/PH/DG).
5. Tabuľka: vyhľadávanie bez diakritiky, filtre (pásmo, druh prevádzky, rok, QSL, duplikáty), triedenie, **úprava priamo v riadku** (tlačidlo „Upraviť“ alebo dvojklik), podrobnosti (vrátane neznámych polí ADIF), mazanie s potvrdením, mazanie výberu, **späť/znova**, tlač (CSS pre tlač).
6. **Terénny režim** (`Alt+K`): veľký formulár, funguje bez myši (`Alt+C` volačka, `Alt+B`/`Alt+M` pásmo/druh prevádzky, `Ctrl+Enter` uložiť, `Alt+Z`/`Alt+Y` späť/znova, `Alt+1…5` sekcie, `Alt+H` úplný zoznam), trvalé veľké hodiny UTC a ochrana pred náhodným zatvorením stránky.
7. **Výpočty**: vzdialenosť/smer medzi dvoma lokátormi, lokátor ↔ súradnice, približný miestny čas a východ/západ slnka, predpona → krajina.
8. **Štatistiky**: podľa pásma, druhu prevádzky, krajiny, roka; graf počtu QSO za hodinu (UTC); azimutálna mapa so stredom vo vašej stanici (SVG generované lokálne).
9. **Import / Export** a **záloha** `.fff.json`; „Zmazať všetko“.

## Čo NErobí a jej obmedzenia

- **Tabuľka predpôn** je interná, čiastočná (~220 entít) a **NIE JE úplným zoznamom DXCC** ani oficiálnym nástrojom. Zóny CQ/ITU sa zobrazujú iba tam, kde sú pre celú entitu isté; kde sa v rámci krajiny líšia (USA, Kanada, Rusko, Austrália, Čína atď.), zobrazí sa „neznáme“. Chýbajú zriedkavé/osobitné entity DXCC; volačka, ktorú tabuľka nepokrýva, sa zobrazí ako „neznáma krajina“.
- Nekontroluje licenciu, skutočnú platnosť volačky ani platnosť spojenia pre diplomy alebo súťaže. Nepripája sa k QRZ, LoTW, eQSL, Club Log atď. (nemá sieť).
- **Východ/západ slnka**: jednoduchý vzorec (zjednodušený NOAA, refrakcia 0,833°), typická chyba niekoľko minút; miestny čas je stredný slnečný čas (dĺžka/15), nie oficiálne časové pásmo, a nezahŕňa letný čas.
- **Vzdialenosti**: guľa R = 6371,0088 km, od stredu štvorca lokátora; pri 4 znakoch môže chyba dosiahnuť desiatky až stovky km. Nejde o vzdialenosť na elipsoide.
- **Cabrillo** 3.0: iba hlavička + riadky QSO vo všeobecnej forme (frekvencia v kHz, druh prevádzky CW/PH/FM/RY/DG, výmena zo STX/SRX alebo STX_STRING/SRX_STRING). Formáty výmeny sa líšia súťaž od súťaže; skontrolujte pravidlá a opravte ručne. Od verzie 2.0 sa zobrazuje a zapisuje ako `CLAIMED-SCORE` konfigurovateľné súťažné skóre v reálnom čase (body za QSO/druh prevádzky/km, násobiče podľa entity, predpony WPX, štvorca lokátora alebo prijatej výmeny, duplikáty vylúčené, tempo); riadi sa pravidlami, ktoré nastavíte, nie žiadnymi oficiálnymi pravidlami súťaže.
- **ADIF**: dĺžky sa čítajú v bajtoch UTF-8 (s návratom na znaky, ak je súbor nekonzistentný, čo sa uvedie v správe). Neznáme polia a `APP_*` sa zachovajú a znova exportujú; USERDEF v hlavičke sa neinterpretujú a nie všetky enumerácie sa overujú (napr. DXCC, STATE). Polia `*_INTL` sa nespracúvajú osobitne. ADX: základný import/export.
- Žiadna mapa s obrysmi kontinentov (nenačítavajú sa externé údaje): mapa zobrazuje body QSO podľa smeru a vzdialenosti.
- Údaje sú uložené v `localStorage`; vymazanie údajov stránky v prehliadači zmaže denník. Robte pravidelné zálohy (`.fff.json` alebo ADIF). Pri desiatkach tisíc QSO môže byť problémom limit prehliadača (~5 MB).

## Súkromie

Beží lokálne a nič neposiela po sieti (CSP s `connect-src 'none'`; 0 externých požiadaviek, overené v testoch). Denník, profily a nastavenia sa uchovávajú iba vo vašom prehliadači, pod kľúčmi `fff.qso.*`.

## Podporované formáty

- Import: `.adi`/`.adif` (s hlavičkou alebo bez, `<EOH>`, `<EOR>`, značky malými písmenami, indikátor typu `<FREQ:9:N>`), `.adx`, `.csv` (hlavička s názvami polí ADIF), `.json` (zoznam záznamov) a `.fff.json` (záloha, `{"format":"fff-bundle","schema":1,"app":"qso",…}`).
- Export: `.adi` (ADIF 3.1.8, hlavička s `ADIF_VER`, `PROGRAMID`), `.adx`, `.csv` (UTF-8 s BOM), `.json`, Cabrillo 3.0, `.fff.json`.
- Zapisované polia ADIF: STATION_CALLSIGN, OPERATOR, CALL, QSO_DATE, TIME_ON, BAND, FREQ, MODE, SUBMODE, RST_SENT, RST_RCVD, TX_PWR, MY_GRIDSQUARE, GRIDSQUARE, NAME, QTH, COMMENT, QSL_SENT, QSL_RCVD, CONTEST_ID, STX, SRX, STX_STRING, SRX_STRING, plus každé ďalšie importované pole.
- Pásma (ADIF 3.1): 2190m, 630m, 560m, 160m … 10m, 8m, 6m, 5m, 4m, 2m, 1.25m, 70cm, 33cm, 23cm, 13cm, 9cm, 6cm, 3cm, s hranicami z enumerácie ADIF.

## Technické informácie

Jediný `index.html` (vložený HTML + CSS + JS, bez knižníc, bez externých písiem), ~165 KB. CSP: `default-src 'none'; script-src 'sha256-…'; style-src 'unsafe-inline'; img-src data: blob:; …; connect-src 'none'; worker-src blob:` — `style-src 'unsafe-inline'` a `blob:` sú potrebné pre vložené štýly a na sťahovanie lokálne vygenerovaných súborov (Blob). Žiadne vložené obsluhy udalostí, žiadne `eval`. Záznamy sú nemenné, vďaka čomu je späť/znova lacné (100 krokov). Tabuľka je stránkovaná (100 riadkov na stránku); vyhľadávanie používa vyrovnávaciu pamäť normalizovaného textu; duplikáty sa porovnávajú iba v rámci tej istej volačky. Testy: `node tests/test.mjs` (Playwright, sieť zablokovaná; axe-core sa číta z lokálnej cesty vývojového prostredia): kladné/záporné volačky, vzdialenosti oproti nezávislej implementácii (kosínusová veta, samostatné dekódovanie lokátorov), spiatočné cykly ADIF/ADX/CSV/JSON/`.fff.json` s diakritikou a dĺžkami v bajtoch, 3000 QSO pre výkon, terénny režim z klávesnice, 8 jazykov, axe 0 porušení pri 360 px a 1280 px v oboch témach.

## Tretie strany

Žiadny kód tretích strán.

## Preklady

Rozhranie je dostupné v rumunčine (predvolene), angličtine, francúzštine, taliančine, španielčine, portugalčine, maďarčine a nemčine. Preklady fr/it/es/pt/hu/de sú **strojovo generované a neoverené rodenými hovorcami**; technické pojmy (ADIF, Cabrillo, QSO, RST, Maidenhead, DXCC) si zachovávajú svoje názvy. Názvy krajín v tabuľke predpôn sa zobrazujú v rumunčine.

## Licencia

MIT — pozrite súbor `LICENSE` v koreňovom adresári repozitára.

## Nahrávanie do LoTW / eQSL / Club Log a tabuľka DXCC (stav k 2026-10-27)

- **Nahrávanie** do LoTW, eQSL alebo Club Log sa **nerobí z aplikácie** (aplikácia nemá sieť, `connect-src 'none'`). Exportujte ADIF (`.adi`) a nahrajte súbor ručne na príslušnej stránke. LoTW vyžaduje predchádzajúce podpísanie programom TQSL (váš vlastný certifikát); eQSL a Club Log prijímajú ADIF cez svoje webové rozhrania. Aktuálne požiadavky treba **skontrolovať na týchto stránkach** — tu nie sú overené. Poznámka sa zobrazuje aj na karte Import/Export.
- **Úplná tabuľka DXCC (z `cty.dat`): plánovaná, neimplementovaná.** Interná tabuľka zostáva čiastočná (~220 entít). `cty.dat` (Country Files) sa v prostredí tejto aktualizácie nepodarilo stiahnuť a jeho licenčné/redistribučné podmienky **sa nepodarilo overiť** („treba skontrolovať“); neboli zahrnuté žiadne údaje rekonštruované z pamäti. Plánované kroky: skontrolovať licenciu, spracovať `cty.dat` (predpony, výnimky `=CALL`, zóny CQ/ITU, prepisy `(n)`/`[n]`), vygenerovať kompaktnú vloženú tabuľku.
- **Cabrillo (2.1.0)**: rozšírená hlavička podľa špecifikácie Cabrillo v3 (CATEGORY-ASSISTED/STATION/TIME/TRANSMITTER, LOCATION, CLUB, EMAIL, OPERATORS, ADDRESS, SOAPBOX; prázdne polia sa nezapisujú) a **import** súborov `.log`/`.cbr` s upozornením: výmena sa líši podľa súťaže a delí sa heuristicky (prvé slovo podobné volačke po RST), PH sa importuje ako SSB, DG nedostane druh prevádzky. Cabrillo špecifické pre súťaž (pevné formáty výmeny) stále vyžaduje ručnú kontrolu; **nahrávanie** do LoTW/eQSL vyžaduje účty/podpísanie TQSL a aplikácia ho nerobí.
- **DXCC / `cty.dat`: stále neimplementované** — 2026-10-27 je `country-files.com` z pracovného prostredia nedostupné (proxy 403) a tabuľka nie je rekonštruovaná z pamäti.

## História

- **1.0.0 — 2026-10-14:** prvá verzia.
- **1.0.1 — 2026-10-19:** tlačidlo „Pozrieť v TerRa“ v dialógu Podrobnosti QSO (lokátor korešpondenta + čas QSO, bez sieťových požiadaviek).
- **1.0.2 — 2026-10-22:** správa v pätičke a oznámenie „Pripravené na offline použitie“ po tom, čo service worker vopred uloží aplikáciu do vyrovnávacej pamäte (prvé načítanie); export CSV neutralizuje bunky začínajúce na = + - @ (a tab/CR) proti vkladaniu vzorcov do tabuliek a import CSV tento apostrof opäť odstráni; text aspoň 12 px; dotykové plochy aspoň 24 px; technický štítok uvádza všetkých 8 jazykov.
- **1.0.3 — 2026-10-22:** fff-kit 1.1.2: PBKDF2 so 600 000 iteráciami, ochrana proti clickjackingu.
- **1.0.4 — 2026-10-22:** fff-kit 1.1.4: dotykové plochy a minimálna veľkosť textu v spoločnom rozhraní.
- **1.0.6 — 2026-10-23:** záložná správa, keď je JavaScript vypnutý (noscript).
- **2.0.1 — 2026-10-27 (predchádzajúca: 2.0.0):** iba text: poznámka o ručnom nahrávaní do LoTW/eQSL/Club Log na karte Import/Export; stav a offline režim v README; úplná tabuľka DXCC zostáva plánovaná.
- **2.1.0 — 2026-10-27:** Cabrillo: ďalšie polia hlavičky a import `.log`/`.cbr` (heuristický, s upozornením); testy v `tests/cabrillo.test.mjs`. Úplná tabuľka DXCC zostáva plánovaná (`cty.dat` nedostupný).
