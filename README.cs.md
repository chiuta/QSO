# QSO — deník radioamatérské stanice

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.3.3 · **Naposledy aktualizováno:** 2026-11-22

**Stav:** stabilní · **Offline:** plně (žádné síťové požadavky)

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

QSO je neoficiální offline deník stanice pro radioamatéry: zapisujete spojení (datum/čas UTC, volací značka, pásmo, druh provozu, RST, lokátor, QSL, závod), počítáte vzdálenosti a azimuty z lokátorů Maidenhead, zjišťujete duplicity, importujete a exportujete ADIF 3.1 (a také ADX, CSV, JSON, základní Cabrillo 3.0) a prohlížíte si statistiky a jednoduchou azimutální mapu. Doplňuje **ETER** (encyklopedii radioamatérství) a **INDICATIV** (trenažér ke zkoušce ANCOM) a používá stejnou terminologii; nemění je a nezávisí na nich.

![snímek obrazovky](screenshot.en.png)

**Živě:** https://chiuta.github.io/apps/QSO/

## Jak se používá

1. **Stanice a nastavení** → vyplňte profil (volací značka, vlastní lokátor, výkon, operátor). Můžete mít několik profilů.
2. **Deník** → vyplňte formulář a stiskněte „Uložit“ (nebo `Ctrl+Enter`). Hodiny UTC jsou trvale v záhlaví; „Živé hodiny“ udržují datum/čas aktuální, „Nyní“ je znovu nastaví. Frekvence určuje pásmo; druh provozu určuje výchozí RST (59 / 599 / −10 pro FT8, FT4).
3. Volací značka se formálně ověřuje okamžitě (YO/YP/YQ/YR + číslice + 1–3 písmena; obecné mezinárodní formáty, přenosné prefixy `OH0/YO3ABC`, přípony `/P`, `/M`, `/MM`); zobrazí se země (z vnitřní tabulky) a upozornění na duplicitu.
4. **Závod** → zaškrtněte „Režim závodu“, zadejte CONTEST_ID; pořadové číslo (STX) se vyplní automaticky a „duplicita“ se posuzuje podle závodu (stejná stanice, pásmo a skupina druhů provozu CW/PH/DG).
5. Tabulka: vyhledávání bez diakritiky, filtry (pásmo, druh provozu, rok, QSL, duplicity), řazení, **úpravy přímo v řádku** (tlačítko „Upravit“ nebo dvojklik), podrobnosti (včetně neznámých polí ADIF), mazání s potvrzením, smazání výběru, **zpět/znovu**, tisk (tiskové CSS).
6. **Polní režim** (`Alt+K`): velký formulář, funguje bez myši (`Alt+C` volací značka, `Alt+B`/`Alt+M` pásmo/druh provozu, `Ctrl+Enter` uložení, `Alt+Z`/`Alt+Y` zpět/znovu, `Alt+1…5` sekce, `Alt+H` úplný seznam), trvalé velké hodiny UTC a ochrana před nechtěným zavřením stránky.
7. **Výpočty**: vzdálenost/azimut mezi dvěma lokátory, lokátor ↔ souřadnice, přibližný místní čas a východ/západ Slunce, prefix → země.
8. **Statistiky**: podle pásma, druhu provozu, země, roku; graf QSO za hodinu (UTC); azimutální mapa vystředěná na vlastní stanici (SVG generované lokálně).
9. **Import / Export** a **záloha** `.fff.json`; „Smazat vše“.

## Co NEDĚLÁ a jeho omezení

- **Tabulka prefixů** je vnitřní, částečná (~220 entit) a **NENÍ úplným seznamem DXCC** ani oficiálním nástrojem. Zóny CQ/ITU se zobrazují jen tam, kde jsou jisté pro celou entitu; tam, kde se v rámci země liší (USA, Kanada, Rusko, Austrálie, Čína atd.), se zobrazí „neznámá“. Vzácné/samostatné entity DXCC chybí; nepokrytá volací značka se zobrazí jako „neznámá země“.
- Nekontroluje licenci, skutečnou platnost volací značky ani platnost spojení pro diplomy nebo závody. Nepřipojuje se k QRZ, LoTW, eQSL, Club Log atd. (nemá síť).
- **Východ/západ Slunce**: jednoduchý vzorec (zjednodušený NOAA, refrakce 0,833°), typická chyba několik minut; místní čas je střední sluneční čas (délka/15), nikoli oficiální časové pásmo, a nezahrnuje letní čas.
- **Vzdálenosti**: koule R = 6371,0088 km, od středu čtverce lokátoru; se 4 znaky může chyba dosáhnout desítek až stovek km. Není to vzdálenost na elipsoidu.
- **Cabrillo** 3.0: pouze záhlaví + řádky QSO v obecné podobě (frekvence v kHz, druh provozu CW/PH/FM/RY/DG, výměna ze STX/SRX nebo STX_STRING/SRX_STRING). Formáty výměny se od závodu k závodu liší; zkontrolujte pravidla a opravte ručně. Od 2.0 se zobrazuje a zapisuje jako `CLAIMED-SCORE` nastavitelné skóre závodu v reálném čase (body za QSO/druh provozu/km, násobiče podle entity, prefixu WPX, čtverce lokátoru nebo přijaté výměny, bez duplicit, tempo); řídí se pravidly, která nastavíte, nikoli žádným oficiálním řádem závodu.
- **ADIF**: délky se čtou v bajtech UTF-8 (s návratem ke znakům, pokud je soubor nekonzistentní, což se uvede ve zprávě). Neznámá pole a `APP_*` se zachovají a znovu exportují; USERDEF v záhlaví se neinterpretují a ne všechny výčty se ověřují (např. DXCC, STATE). Pole `*_INTL` se nezpracovávají zvlášť. ADX: základní import/export.
- Žádná mapa s obrysy kontinentů (nenačítají se externí data): mapa ukazuje body QSO podle směru a vzdálenosti.
- Data jsou uložena v `localStorage`; vymazání dat webu v prohlížeči smaže deník. Pravidelně zálohujte (`.fff.json` nebo ADIF). U desítek tisíc QSO se může limit prohlížeče (~5 MB) stát problémem.

## Soukromí

Běží lokálně a nic neposílá po síti (CSP s `connect-src 'none'`; 0 externích požadavků, ověřeno v testech). Deník, profily a nastavení jsou uloženy pouze ve vašem prohlížeči pod klíči `fff.qso.*`.

## Podporované formáty

- Import: `.adi`/`.adif` (s hlavičkou i bez ní, `<EOH>`, `<EOR>`, značky malými písmeny, indikátor typu `<FREQ:9:N>`), `.adx`, `.csv` (záhlaví s názvy polí ADIF), `.json` (seznam záznamů) a `.fff.json` (záloha, `{"format":"fff-bundle","schema":1,"app":"qso",…}`).
- Export: `.adi` (ADIF 3.1.8, hlavička s `ADIF_VER`, `PROGRAMID`), `.adx`, `.csv` (UTF-8 s BOM), `.json`, Cabrillo 3.0, `.fff.json`.
- Zapisovaná pole ADIF: STATION_CALLSIGN, OPERATOR, CALL, QSO_DATE, TIME_ON, BAND, FREQ, MODE, SUBMODE, RST_SENT, RST_RCVD, TX_PWR, MY_GRIDSQUARE, GRIDSQUARE, NAME, QTH, COMMENT, QSL_SENT, QSL_RCVD, CONTEST_ID, STX, SRX, STX_STRING, SRX_STRING, plus jakékoli další importované pole.
- Pásma (ADIF 3.1): 2190m, 630m, 560m, 160m … 10m, 8m, 6m, 5m, 4m, 2m, 1.25m, 70cm, 33cm, 23cm, 13cm, 9cm, 6cm, 3cm, s mezemi z výčtu ADIF.

## Technické údaje

Jediný `index.html` (vložený HTML + CSS + JS, bez knihoven, bez externích písem), ~165 KB. CSP: `default-src 'none'; script-src 'sha256-…'; style-src 'unsafe-inline'; img-src data: blob:; …; connect-src 'none'; worker-src blob:` — `style-src 'unsafe-inline'` a `blob:` jsou potřeba pro vložené styly a pro stahování lokálně generovaných souborů (Blob). Žádné vložené obslužné rutiny, žádné `eval`. Záznamy jsou neměnné, což činí zpět/znovu levným (100 kroků). Tabulka je stránkovaná (100 řádků na stránku); vyhledávání používá mezipaměť normalizovaného textu; duplicity se porovnávají jen v rámci téže volací značky. Testy: `node tests/test.mjs` (Playwright, síť zablokována; axe-core se čte z lokální cesty vývojového prostředí): kladné/záporné volací značky, vzdálenosti oproti nezávislé implementaci (kosinová věta, samostatné dekódování lokátorů), obousměrné průchody ADIF/ADX/CSV/JSON/`.fff.json` s diakritikou a délkami v bajtech, 3000 QSO pro výkon, polní režim z klávesnice, 8 jazyků, axe 0 porušení při 360 px a 1280 px v obou motivech.

## Třetí strany

Žádný kód třetích stran.

## Překlady

Rozhraní je dostupné v rumunštině (výchozí), angličtině, francouzštině, italštině, španělštině, portugalštině, maďarštině a němčině. Překlady fr/it/es/pt/hu/de jsou **strojově generované a nekontrolované rodilými mluvčími**; technické termíny (ADIF, Cabrillo, QSO, RST, Maidenhead, DXCC) si ponechávají své názvy. Názvy zemí v tabulce prefixů se zobrazují rumunsky.

## Licence

MIT — viz soubor `LICENSE` v kořeni repozitáře.

## Nahrávání do LoTW / eQSL / Club Log a tabulka DXCC (stav k 2026-10-27)

- **Nahrávání** do LoTW, eQSL nebo Club Log se **z aplikace neprovádí** (aplikace nemá síť, `connect-src 'none'`). Exportujte ADIF (`.adi`) a soubor nahrajte ručně na příslušný web. LoTW vyžaduje předchozí podepsání programem TQSL (vlastní certifikát); eQSL a Club Log přijímají ADIF prostřednictvím svých webových rozhraní. Aktuální požadavky je třeba **ověřit na těchto webech** — zde nejsou ověřeny. Poznámka se objevuje i na kartě Import/Export.
- **Úplná tabulka DXCC (z `cty.dat`): plánovaná, neimplementovaná.** Vnitřní tabulka zůstává částečná (~220 entit). `cty.dat` (Country Files) se v prostředí této aktualizace nepodařilo stáhnout a jeho licenční/redistribuční podmínky **nebylo možné ověřit** („k ověření“); nebyla zahrnuta žádná data rekonstruovaná z paměti. Plánované kroky: ověřit licenci, zpracovat `cty.dat` (prefixy, výjimky `=CALL`, zóny CQ/ITU, přepisy `(n)`/`[n]`), vygenerovat kompaktní vloženou tabulku.
- **Cabrillo (2.1.0)**: rozšířené záhlaví podle specifikace Cabrillo v3 (CATEGORY-ASSISTED/STATION/TIME/TRANSMITTER, LOCATION, CLUB, EMAIL, OPERATORS, ADDRESS, SOAPBOX; prázdná pole se nezapisují) a **import** souborů `.log`/`.cbr` s upozorněním: výměna se liší podle závodu a dělí se heuristicky (první slovo podobné volací značce za RST), PH se importuje jako SSB, DG nedostane druh provozu. Cabrillo specifické pro závod (pevné formáty výměny) stále vyžaduje ruční kontrolu; **nahrávání** do LoTW/eQSL vyžaduje účty/podpis TQSL a aplikace je neprovádí.
- **DXCC / `cty.dat`: stále neimplementováno** — 2026-10-27 je `country-files.com` z pracovního prostředí nedostupný (proxy 403) a tabulka se nerekonstruuje z paměti.

## Historie

- **1.0.0 — 2026-10-14:** první verze.
- **1.0.1 — 2026-10-19:** tlačítko „Zobrazit v TerRa“ v dialogu Podrobnosti QSO (lokátor protistanice + čas QSO, bez síťových požadavků).
- **1.0.2 — 2026-10-22:** zpráva v zápatí a oznámení „Připraveno pro offline použití“, jakmile service worker aplikaci předem uloží do mezipaměti (první načtení); export CSV neutralizuje buňky začínající = + - @ (a tabulátorem/CR) proti vkládání vzorců do tabulek a import CSV tento apostrof opět odstraní; text alespoň 12 px; dotykové cíle alespoň 24 px; technický štítek uvádí všech 8 jazyků.
- **1.0.3 — 2026-10-22:** fff-kit 1.1.2: PBKDF2 s 600 000 iteracemi, ochrana proti clickjackingu.
- **1.0.4 — 2026-10-22:** fff-kit 1.1.4: dotykové cíle a minimální velikost textu ve sdíleném rozhraní.
- **1.0.6 — 2026-10-23:** záložní zpráva při vypnutém JavaScriptu (noscript).
- **2.0.1 — 2026-10-27 (předchozí: 2.0.0):** pouze text: poznámka o ručním nahrávání do LoTW/eQSL/Club Log na kartě Import/Export; stav a offline režim v README; úplná tabulka DXCC zůstává plánovaná.
- **2.1.0 — 2026-10-27:** Cabrillo: další pole záhlaví a import `.log`/`.cbr` (heuristický, s upozorněním); testy v `tests/cabrillo.test.mjs`. Úplná tabulka DXCC zůstává plánovaná (`cty.dat` nedostupný).
