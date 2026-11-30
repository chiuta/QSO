# QSO — dziennik stacji krótkofalarskiej

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.3.3 · **Ostatnia aktualizacja:** 2026-11-22

**Status:** stabilna · **Offline:** pełny (bez żądań sieciowych)

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

QSO to nieoficjalny, działający offline dziennik stacji dla krótkofalowców: rejestrujesz łączności (data/godzina UTC, znak wywoławczy, pasmo, rodzaj emisji, RST, lokator, QSL, zawody), obliczasz odległości i azymuty z lokatorów Maidenhead, wykrywasz duplikaty, importujesz i eksportujesz ADIF 3.1 (a także ADX, CSV, JSON, podstawowy Cabrillo 3.0) oraz przeglądasz statystyki i prostą mapę azymutalną. Uzupełnia **ETER** (encyklopedię krótkofalarstwa) i **INDICATIV** (trenażer do egzaminu ANCOM), używając tej samej terminologii; nie modyfikuje ich i nie zależy od nich.

![zrzut ekranu](screenshot.en.png)

**Na żywo:** https://chiuta.github.io/apps/QSO/

## Jak z tego korzystać

1. **Stacja i ustawienia** → wypełnij profil (znak wywoławczy, własny lokator, moc, operator). Możesz mieć kilka profili.
2. **Dziennik** → wypełnij formularz i naciśnij „Zapisz” (lub `Ctrl+Enter`). Zegar UTC jest stale widoczny w nagłówku; „Zegar na żywo” utrzymuje aktualną datę/godzinę, „Teraz” ustawia je ponownie. Częstotliwość wybiera pasmo; rodzaj emisji wybiera domyślny RST (59 / 599 / −10 dla FT8, FT4).
3. Znak wywoławczy jest od razu formalnie walidowany (YO/YP/YQ/YR + cyfra + 1–3 litery; ogólne formaty międzynarodowe, prefiksy przenośne `OH0/YO3ABC`, sufiksy `/P`, `/M`, `/MM`); pojawiają się kraj (z tabeli wewnętrznej) i ostrzeżenie o duplikacie.
4. **Zawody** → zaznacz „Tryb zawodów”, wpisz CONTEST_ID; numer kolejny (STX) wypełnia się automatycznie, a „duplikat” jest oceniany dla każdych zawodów (ta sama stacja, pasmo i grupa emisji CW/PH/DG).
5. Tabela: wyszukiwanie bez znaków diakrytycznych, filtry (pasmo, rodzaj emisji, rok, QSL, duplikaty), sortowanie, **edycja w wierszu** (przycisk „Edytuj” lub podwójne kliknięcie), szczegóły (w tym nieznane pola ADIF), usuwanie z potwierdzeniem, usuwanie zaznaczenia, **cofnij/ponów**, drukowanie (CSS do druku).
6. **Tryb polowy** (`Alt+K`): duży formularz, działa bez myszy (`Alt+C` znak wywoławczy, `Alt+B`/`Alt+M` pasmo/rodzaj emisji, `Ctrl+Enter` zapis, `Alt+Z`/`Alt+Y` cofnij/ponów, `Alt+1…5` sekcje, `Alt+H` pełna lista), stały duży zegar UTC oraz ochrona przed przypadkowym zamknięciem strony.
7. **Obliczenia**: odległość/azymut między dwoma lokatorami, lokator ↔ współrzędne, przybliżony czas lokalny oraz wschód/zachód Słońca, prefiks → kraj.
8. **Statystyki**: według pasma, rodzaju emisji, kraju, roku; wykres liczby QSO na godzinę (UTC); mapa azymutalna wyśrodkowana na własnej stacji (SVG generowany lokalnie).
9. **Import / Eksport** i **kopia zapasowa** `.fff.json`; „Usuń wszystko”.

## Czego NIE robi i jego ograniczenia

- **Tabela prefiksów** jest wewnętrzna, częściowa (~220 jednostek) i **NIE jest pełną listą DXCC** ani oficjalnym narzędziem. Strefy CQ/ITU pojawiają się tylko tam, gdzie są pewne dla całej jednostki; tam, gdzie różnią się w obrębie kraju (USA, Kanada, Rosja, Australia, Chiny itd.), pojawia się „nieznana”. Brakuje rzadkich/odrębnych jednostek DXCC; nieobjęty znak wywoławczy pojawia się jako „nieznany kraj”.
- Nie sprawdza licencji, rzeczywistej ważności znaku wywoławczego ani ważności łączności na potrzeby dyplomów czy zawodów. Nie łączy się z QRZ, LoTW, eQSL, Club Log itd. (nie ma sieci).
- **Wschód/zachód Słońca**: prosty wzór (uproszczony NOAA, refrakcja 0,833°), typowy błąd rzędu kilku minut; czas lokalny to średni czas słoneczny (długość/15), a nie oficjalna strefa czasowa, i nie uwzględnia czasu letniego.
- **Odległości**: kula R = 6371,0088 km, od środka kwadratu lokatora; przy 4 znakach błąd może sięgać od dziesiątek do setek km. Nie jest to odległość na elipsoidzie.
- **Cabrillo** 3.0: tylko nagłówek + wiersze QSO w postaci ogólnej (częstotliwość w kHz, rodzaj emisji CW/PH/FM/RY/DG, wymiana ze STX/SRX lub STX_STRING/SRX_STRING). Formaty wymiany różnią się w zależności od zawodów; sprawdź regulamin i popraw ręcznie. Od wersji 2.0 wyświetlany i zapisywany jako `CLAIMED-SCORE` jest konfigurowalny wynik zawodów w czasie rzeczywistym (punkty za QSO/rodzaj emisji/km, mnożniki według jednostki, prefiksu WPX, kwadratu lokatora lub otrzymanej wymiany, z wyłączeniem duplikatów, tempo); stosuje reguły, które ustawisz, a nie żaden oficjalny regulamin zawodów.
- **ADIF**: długości są odczytywane w bajtach UTF-8 (z powrotem do znaków, jeśli plik jest niespójny, co jest oznaczane w raporcie). Nieznane pola i `APP_*` są zachowywane i eksportowane ponownie; USERDEF w nagłówku nie są interpretowane i nie wszystkie wyliczenia są walidowane (np. DXCC, STATE). Pola `*_INTL` nie są traktowane w szczególny sposób. ADX: podstawowy import/eksport.
- Brak mapy z konturami kontynentów (nie są ładowane żadne dane zewnętrzne): mapa pokazuje punkty QSO według kierunku i odległości.
- Dane znajdują się w `localStorage`; wyczyszczenie danych witryny w przeglądarce usuwa dziennik. Regularnie twórz kopie zapasowe (`.fff.json` lub ADIF). Przy dziesiątkach tysięcy QSO limit przeglądarki (~5 MB) może stać się problemem.

## Prywatność

Działa lokalnie i niczego nie wysyła przez sieć (CSP z `connect-src 'none'`; 0 żądań zewnętrznych, zweryfikowane w testach). Dziennik, profile i ustawienia są przechowywane wyłącznie w Twojej przeglądarce, pod kluczami `fff.qso.*`.

## Obsługiwane formaty

- Import: `.adi`/`.adif` (z nagłówkiem lub bez, `<EOH>`, `<EOR>`, znaczniki małymi literami, wskaźnik typu `<FREQ:9:N>`), `.adx`, `.csv` (nagłówek z nazwami pól ADIF), `.json` (lista rekordów) i `.fff.json` (kopia zapasowa, `{"format":"fff-bundle","schema":1,"app":"qso",…}`).
- Eksport: `.adi` (ADIF 3.1.8, nagłówek z `ADIF_VER`, `PROGRAMID`), `.adx`, `.csv` (UTF-8 z BOM), `.json`, Cabrillo 3.0, `.fff.json`.
- Zapisywane pola ADIF: STATION_CALLSIGN, OPERATOR, CALL, QSO_DATE, TIME_ON, BAND, FREQ, MODE, SUBMODE, RST_SENT, RST_RCVD, TX_PWR, MY_GRIDSQUARE, GRIDSQUARE, NAME, QTH, COMMENT, QSL_SENT, QSL_RCVD, CONTEST_ID, STX, SRX, STX_STRING, SRX_STRING, a także każde inne zaimportowane pole.
- Pasma (ADIF 3.1): 2190m, 630m, 560m, 160m … 10m, 8m, 6m, 5m, 4m, 2m, 1.25m, 70cm, 33cm, 23cm, 13cm, 9cm, 6cm, 3cm, z granicami z wyliczenia ADIF.

## Dane techniczne

Pojedynczy `index.html` (wbudowany HTML + CSS + JS, bez bibliotek, bez zewnętrznych czcionek), ~165 KB. CSP: `default-src 'none'; script-src 'sha256-…'; style-src 'unsafe-inline'; img-src data: blob:; …; connect-src 'none'; worker-src blob:` — `style-src 'unsafe-inline'` i `blob:` są potrzebne dla wbudowanych stylów i do pobierania plików generowanych lokalnie (Blob). Bez wbudowanych procedur obsługi, bez `eval`. Rekordy są niezmienne, co sprawia, że cofanie/ponawianie jest tanie (100 kroków). Tabela jest stronicowana (100 wierszy na stronę); wyszukiwanie korzysta z pamięci podręcznej znormalizowanego tekstu; duplikaty są porównywane tylko w obrębie tego samego znaku wywoławczego. Testy: `node tests/test.mjs` (Playwright, sieć zablokowana; axe-core jest odczytywany z lokalnej ścieżki środowiska deweloperskiego): znaki wywoławcze poprawne/niepoprawne, odległości w porównaniu z niezależną implementacją (twierdzenie cosinusów, osobne dekodowanie lokatorów), cykle import/eksport ADIF/ADX/CSV/JSON/`.fff.json` ze znakami diakrytycznymi i długościami w bajtach, 3000 QSO dla wydajności, tryb polowy z klawiatury, 8 języków, axe 0 naruszeń przy 360 px i 1280 px w obu motywach.

## Strony trzecie

Brak kodu stron trzecich.

## Tłumaczenia

Interfejs jest dostępny po rumuńsku (domyślnie), angielsku, francusku, włosku, hiszpańsku, portugalsku, węgiersku i niemiecku. Tłumaczenia fr/it/es/pt/hu/de są **generowane maszynowo i niesprawdzone przez rodzimych użytkowników języka**; terminy techniczne (ADIF, Cabrillo, QSO, RST, Maidenhead, DXCC) zachowują swoje nazwy. Nazwy krajów w tabeli prefiksów są wyświetlane po rumuńsku.

## Licencja

MIT — zob. plik `LICENSE` w katalogu głównym repozytorium.

## Wysyłanie do LoTW / eQSL / Club Log i tabela DXCC (stan na 2026-10-27)

- **Wysyłanie** do LoTW, eQSL lub Club Log **nie odbywa się z poziomu aplikacji** (aplikacja nie ma sieci, `connect-src 'none'`). Wyeksportuj ADIF (`.adi`) i wyślij plik ręcznie na odpowiednią stronę. LoTW wymaga wcześniejszego podpisania programem TQSL (własny certyfikat); eQSL i Club Log przyjmują ADIF przez swoje interfejsy WWW. Aktualne wymagania należy **sprawdzić na tych stronach** — nie są tu weryfikowane. Notatka pojawia się także na karcie Import/Eksport.
- **Pełna tabela DXCC (z `cty.dat`): planowana, niezaimplementowana.** Tabela wewnętrzna pozostaje częściowa (~220 jednostek). `cty.dat` (Country Files) nie udało się pobrać w środowisku tej aktualizacji, a jego warunków licencji/redystrybucji **nie udało się zweryfikować** („do sprawdzenia”); nie dołączono żadnych danych odtworzonych z pamięci. Planowane kroki: sprawdzić licencję, sparsować `cty.dat` (prefiksy, wyjątki `=CALL`, strefy CQ/ITU, nadpisania `(n)`/`[n]`), wygenerować kompaktową wbudowaną tabelę.
- **Cabrillo (2.1.0)**: rozszerzony nagłówek zgodny ze specyfikacją Cabrillo v3 (CATEGORY-ASSISTED/STATION/TIME/TRANSMITTER, LOCATION, CLUB, EMAIL, OPERATORS, ADDRESS, SOAPBOX; puste pola nie są zapisywane) oraz **import** plików `.log`/`.cbr` z ostrzeżeniem: wymiana różni się w zależności od zawodów i jest dzielona heurystycznie (pierwsze słowo przypominające znak wywoławczy po RST), PH jest importowane jako SSB, DG nie otrzymuje rodzaju emisji. Cabrillo specyficzny dla zawodów (stałe formaty wymiany) nadal wymaga ręcznej kontroli; **wysyłanie** do LoTW/eQSL wymaga kont/podpisu TQSL i nie jest wykonywane przez aplikację.
- **DXCC / `cty.dat`: nadal niezaimplementowane** — 2026-10-27 `country-files.com` jest nieosiągalny ze środowiska roboczego (proxy 403), a tabela nie jest odtwarzana z pamięci.

## Historia

- **1.0.0 — 2026-10-14:** pierwsza wersja.
- **1.0.1 — 2026-10-19:** przycisk „Zobacz w TerRa” w oknie Szczegóły QSO (lokator korespondenta + czas QSO, bez żądań sieciowych).
- **1.0.2 — 2026-10-22:** komunikat w stopce i powiadomienie „Gotowe do użycia offline” po wstępnym zapisaniu aplikacji w pamięci podręcznej przez service worker (pierwsze ładowanie); eksport CSV neutralizuje komórki zaczynające się od = + - @ (oraz tabulatora/CR) w ramach ochrony przed wstrzykiwaniem formuł do arkuszy kalkulacyjnych, a import CSV ponownie usuwa ten apostrof; tekst co najmniej 12 px; cele dotykowe co najmniej 24 px; etykieta techniczna wymienia wszystkie 8 języków.
- **1.0.3 — 2026-10-22:** fff-kit 1.1.2: PBKDF2 z 600 000 iteracji, ochrona przed clickjackingiem.
- **1.0.4 — 2026-10-22:** fff-kit 1.1.4: cele dotykowe i minimalny rozmiar tekstu we wspólnym interfejsie.
- **1.0.6 — 2026-10-23:** komunikat zastępczy przy wyłączonym JavaScript (noscript).
- **2.0.1 — 2026-10-27 (poprzednia: 2.0.0):** tylko tekst: uwaga o ręcznym wysyłaniu do LoTW/eQSL/Club Log na karcie Import/Eksport; status i tryb offline w README; pełna tabela DXCC pozostaje planowana.
- **2.1.0 — 2026-10-27:** Cabrillo: dodatkowe pola nagłówka i import `.log`/`.cbr` (heurystyczny, z ostrzeżeniem); testy w `tests/cabrillo.test.mjs`. Pełna tabela DXCC pozostaje planowana (`cty.dat` nieosiągalny).
