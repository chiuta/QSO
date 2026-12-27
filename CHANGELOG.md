# Jurnal de modificări — QSO

## 2.4.2 — 2026-12-27

- Editarea unui QSO nu mai pierde date (concurs, stație, valori din afara listelor); două file nu se mai suprascriu
- fff-kit 1.8.5: bara de zoom nu mai acoperă controale; anularea importului și sincronizarea nu mai pierd date.

## 2.4.1 — 2026-12-27

- «Șterge datele aplicației» golește acum și istoricul (instantaneele locale): la ștergerea cu reîncărcare, datele șterse rămâneau în „mașina timpului” (fff-kit 1.8.4). Dacă ai șters datele înainte de această versiune, apasă butonul încă o dată.

## 2.4.0 — 2026-12-26

- Actualizare automată v2: bara „Este disponibilă o versiune nouă” apare în cele 8 limbi ale interfeței, versiunea nouă se caută la deschidere și la revenirea în filă, iar orice republicare a paginii (nu doar schimbarea numărului de versiune) e detectată; pagina se reîncarcă doar după „Actualizează”.
- fff-kit 1.8.3 (sursa din hub, reinjectată): modulul quality — dialogul „Calitate și securitate” se deschide și la #/calitate, fără să încurce routerul aplicației; modulul bundle — copiile de siguranță salvate sub un slug cu majuscule (18–23 decembrie 2026) sunt recunoscute și aduse la slugul curent, fără suprascriere; modulul history — istoricul (instantaneele) salvat sub un slug cu majuscule (18–23 decembrie 2026) e copiat în baza curentă, fără suprascriere.

## 2.3.5 — 2026-12-13

- Securitate: copia de siguranță (.fff.json) și datele din stocare se validează la încărcare (identificatorul înregistrării ajungea neescapat în tabel; o copie stricată putea bloca pornirea); importul ADIF cu lungimi greșite nu mai îngheață pagina.
- SEO: adresă canonică, Open Graph, JSON-LD, robots.txt și sitemap.xml; descrierea paginii scurtată la sub 160 de caractere.

## 2.3.4 — 2026-11-30

fff-kit 1.8.2 + fff-texturi 1.2.0: bara de distribuire strânsă implicit pe orice ecran; «Buy Me a Coffee» apare după câteva minute de utilizare activă, fără să acopere alte elemente; contrast garantat (WCAG) pentru textul de pe texturile fractale.

## 2.3.3 — 2026-11-20

- fff-kit 1.8.1: când `localStorage`/`sessionStorage` aruncă sau lipsesc (cookie-uri și date de site blocate, WebView fără stocare, `<iframe sandbox>`), kitul pune în loc o stocare în memorie, iar pagina pornește în loc să se oprească; datele nu se păstrează după închiderea paginii
- fff-kit 1.8.1: ghidajul care mărește controalele mici la 44 px măsoară acum și lățimea corpului paginii și a părintelui, deci un rând de butoane nu mai poate ieși din ecran (grupul rămâne neatins când mărirea l-ar depăși)

## 2.3.2 — 2026-11-17

- Compatibilitate cu browsere mai vechi (Chrome/Edge 55+, Firefox 52+, Safari 10.1+/iOS 10.3+): kitul 1.8.0 aduce stratul de compatibilitate (rezerve pentru API-urile care lipsesc în motoarele vechi), iar sintaxa JavaScript mai nouă decât ES2017 a fost înlocuită cu forme echivalente acolo unde exista; expresiile regulate noi și `import()` trec prin rezerve. Fără modificări de funcționalitate intenționate. Verificat cu parser ES2017 și într-un motor vechi simulat, nu pe dispozitive reale.

## 2.3.1 — 2026-11-15

- Nou: butoane de distribuire pe rețele sociale (vertical, pe marginea din stânga; fără scripturi externe, doar linkuri deschise la clic); bara de zoom cu lupă și „potrivire ecran” revine pe marginea din dreapta, centrată pe verticală; corectat afișarea suprapusă la zoom mare (panourile cu înălțimi în vh/vw nu mai ies din ecran).

## 2.3.0 — 2026-11-15

- Nou: accesibilitate pe toate ecranele — butonul „Aa” (mărimea textului, contrast ridicat, fără animații, text lizibil, linkuri subliniate, citire cu voce), săgeata „Înapoi sus” și „Sari la conținut”; fereastra se potrivește mereu ecranului; zoom-ul cu lupă și „potrivire ecran” stau acum pe marginea din stânga (fff-kit 1.6.0).

## 2.2.9 — 2026-11-15

- Nou: texturi fractale hiper-detaliate (fff-texturi 1.1.2) — fundalul și suprafețele mari (carduri, panouri, antete, butoane; filele și dialogurile ascunse la încărcare, când se deschid) primesc un material generat local (WebGL2, fără rețea și fără imagini), care se repetă fără cusătură; culorile aplicației rămân ale ei. Se oprește din dialogul „Transparență” sau cu `?notex=1`.

## 2.2.2 — 2026-11-03

Destinații «Trimite către…» pentru pașaportul de învățare: adăugate FENARIUM și MENSURA (registrul de aplicații-țintă reinjectat din hub).

## 2.2.1 — 2026-11-03

Pașaport de învățare comun (FFF): „Notează în pașaport”, repetări eșalonate, export/import passport/fff și certificat tipărabil auto-declarat; local, fără server.

## 2.2.0 — 2026-11-02 (reîmprospătare kit)

- Nou (kit): **Sincronizare între dispozitive** (`FFF.sync`) — în dialogul «Transparență» (clic pe versiune → Copie de siguranță): conectezi două dispozitive direct (WebRTC, cod/QR, fără server și fără cont) și își schimbă datele aplicației; cea mai recentă valoare câștigă, secretele (chei API, parole) nu se trimit, ștergerile nu se propagă. Aplicarea trece prin importul kitului (confirmare, chei permise, rollback).
- Nou (kit): **Istoric local — «mașina timpului»** (`FFF.history`) — instantanee automate ale datelor (IndexedDB, fără secrete), diferență față de starea curentă și restaurare reversibilă; «Șterge datele aplicației» șterge și istoricul.
- Module adăugate: `qr`, `p2p`, `sync`, `history` (+~140 KB). Versiunea aplicației nu se schimbă.

## 2.2.0 — 2026-11-01

- Corectat: adaptorul «Trimite la…» nu mai aruncă eroare când kitul FFF lipsește (gardian pe fiecare bloc; găsit de testul «fără kit» din CI).

Nou: «Trimite la…» (fff-kit, modulul FFF.bridge) — după orice export de fișier (GPX, ICS, CSV, Markdown) apare butonul «Trimite la…» către aplicațiile compatibile, iar importul de fișiere al aplicației primește plicuri .fff.json trimise de ele, cu confirmare înainte de import. Fără rețea, fără telemetrie.

- Export ADIF: antetul declară acum ADIF 3.1.8 (versiunea curentă a specificației, adif.org); câmpurile înregistrărilor trec neschimbate prin aplicație.

## 2.1.0 — 2026-10-27 (anterior: 2.0.1)

- Cabrillo: antet extins conform specificației v3 (CATEGORY-ASSISTED / STATION / TIME / TRANSMITTER, LOCATION, CLUB, EMAIL, OPERATORS, ADDRESS, SOAPBOX); câmpurile goale nu se scriu; liniile multiple nu pot injecta etichete; CREATED-BY conține versiunea reală.
- Import Cabrillo (`.log`, `.cbr`): antet + linii QSO; schimbul se separă euristic și importul avertizează (PH -> SSB, DG fără mod, linii fără indicativ omise).
- Teste noi: `tests/cabrillo.test.mjs`; corectat testul de concurs care compara CREATED-BY cu o versiune fixă.
- Nu implementat: tabel DXCC din `cty.dat` — `country-files.com` inaccesibil (proxy 403), nu se reconstituie din memorie; încărcare LoTW/eQSL/Club Log — cere conturi și semnare TQSL, aplicația rămâne offline. Rămân „planificate”.

## 2.0.1 — 2026-10-27 (anterior: 2.0.0)

Doar texte, fără funcții noi.

- Notă în fila Import/Export (8 limbi): încărcarea către LoTW / eQSL / Club Log se face manual din ADIF, aplicația rămâne offline; cerințele se verifică pe site-urile lor.
- README: „Stare: stabil”, „Offline: complet”; secțiune despre ce nu este implementat.
- Nu implementat: tabel DXCC complet din `cty.dat` (descărcare imposibilă în mediul de lucru, licență neverificată) — planificat.
