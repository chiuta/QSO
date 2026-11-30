# QSO — amatör telsiz istasyon günlüğü

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.3.3 · **Son güncelleme:** 22 Kasım 2026

**Durum:** kararlı · **Çevrimdışı:** tam (ağ isteği yok)

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

QSO, radyo amatörleri için resmî olmayan, çevrimdışı bir istasyon günlüğüdür: bağlantıları kaydedersiniz (UTC tarih/saat, çağrı işareti, bant, mod, RST, lokatör, QSL, yarışma), Maidenhead lokatörlerinden mesafe ve yön hesaplarsınız, yinelenenleri tespit edersiniz, ADIF 3.1'i (ayrıca ADX, CSV, JSON, temel Cabrillo 3.0) içe ve dışa aktarırsınız, istatistikleri ve basit bir azimutal haritayı görürsünüz. **ETER** (bir amatör telsiz ansiklopedisi) ve **INDICATIV** (ANCOM sınavı için bir çalışma aracı) uygulamalarını tamamlar, aynı terminolojiyi kullanır; onları değiştirmez ve onlara bağlı değildir.

![screenshot](screenshot.en.png)

**Canlı:** https://chiuta.github.io/apps/QSO/

## Nasıl kullanılır

1. **İstasyon ve ayarlar** → profili doldurun (çağrı işareti, kendi lokatörünüz, güç, operatör). Birden fazla profiliniz olabilir.
2. **Günlük** → formu doldurun ve "Kaydet"e basın (veya `Ctrl+Enter`). UTC saati her zaman başlıktadır; "Canlı saat" tarih/saati güncel tutar, "Şimdi" onları sıfırlar. Frekans bandı seçer; mod varsayılan RST'yi seçer (59 / 599 / FT8, FT4 için −10).
3. Çağrı işareti anında biçimsel olarak doğrulanır (YO/YP/YQ/YR + rakam + 1–3 harf; genel uluslararası biçimler, taşınabilir önekler `OH0/YO3ABC`, sonekler `/P`, `/M`, `/MM`); ülke (dahili tablodan) ve yinelenme uyarısı görünür.
4. **Yarışma** → "Yarışma modu"nu işaretleyin, CONTEST_ID girin; sıra numarası (STX) otomatik doldurulur ve "dupe" yarışma başına değerlendirilir (aynı istasyon, bant ve CW/PH/DG mod grubu).
5. Tablo: aksan işaretleri olmadan arama, süzgeçler (bant, mod, yıl, QSL, yinelenenler), sıralama, **satır içi düzenleme** ("Düzenle" düğmesi veya çift tıklama), ayrıntılar (bilinmeyen ADIF alanları dahil), onaylı silme, seçimi silme, **geri al/yinele**, yazdırma (yazdırma CSS'i).
6. **Saha modu** (`Alt+K`): büyük form, fare olmadan çalışır (`Alt+C` çağrı işareti, `Alt+B`/`Alt+M` bant/mod, `Ctrl+Enter` kaydet, `Alt+Z`/`Alt+Y` geri al/yinele, `Alt+1…5` bölümler, `Alt+H` tam liste), sürekli görünen büyük bir UTC saati ve sayfanın yanlışlıkla kapatılmasına karşı koruma.
7. **Hesaplamalar**: iki lokatör arasındaki mesafe/yön, lokatör ↔ koordinatlar, yaklaşık yerel saat ve gün doğumu/batımı, önek → ülke.
8. **İstatistikler**: banda, moda, ülkeye, yıla göre; saat başına QSO grafiği (UTC); kendi istasyonunuzu merkez alan azimutal harita (yerel olarak üretilen SVG).
9. **İçe / Dışa aktarma** ve `.fff.json` **yedekleme**; "Tümünü sil".

## Neleri YAPMAZ ve sınırları

- **Önek tablosu** dahilidir, kısmidir (~220 varlık) ve **tam DXCC listesi DEĞİLDİR**, resmî bir araç da değildir. CQ/ITU bölgeleri yalnızca tüm varlık için kesin oldukları yerde görünür; bir ülke içinde değiştikleri yerlerde (ABD, Kanada, Rusya, Avustralya, Çin vb.) "bilinmiyor" görünür. Nadir/ayrı DXCC varlıkları eksiktir; kapsanmayan bir çağrı işareti "bilinmeyen ülke" olarak görünür.
- Lisansı, bir çağrı işaretinin gerçek dünyadaki geçerliliğini veya bir bağlantının ödüller ya da yarışmalar için geçerliliğini denetlemez. QRZ, LoTW, eQSL, Club Log vb. hizmetlere bağlanmaz (ağı yoktur).
- **Gün doğumu/batımı**: basit bir formül (sadeleştirilmiş NOAA, kırılma 0,833°), tipik hata birkaç dakikadır; yerel saat ortalama güneş saatidir (boylam/15), resmî saat dilimi değildir ve yaz saati uygulamasını içermez.
- **Mesafeler**: küre R = 6371,0088 km, lokatör karesinin merkezinden; 4 karakterle hata onlarca ila yüzlerce km'ye ulaşabilir. Elipsoid üzerindeki mesafe değildir.
- **Cabrillo** 3.0: yalnızca başlık + genel biçimde QSO satırları (frekans kHz cinsinden, mod CW/PH/FM/RY/DG, STX/SRX veya STX_STRING/SRX_STRING'den değişim). Değişim biçimleri yarışmadan yarışmaya farklıdır; kuralları kontrol edin ve elle düzeltin. 2.0'dan beri yapılandırılabilir, gerçek zamanlı bir yarışma puanı (QSO/mod/km başına puan, varlığa, WPX önekine, lokatör karesine veya alınan değişime göre çarpanlar, yinelenenler hariç, hız) gösterilir ve `CLAIMED-SCORE` olarak yazılır; belirlediğiniz kuralları izler, herhangi bir resmî yarışma kural kitabını değil.
- **ADIF**: uzunluklar UTF-8 bayt olarak okunur (dosya tutarsızsa karakterlere geri dönüşle, raporda belirtilir). Bilinmeyen alanlar ve `APP_*` korunur ve yeniden dışa aktarılır; başlıktaki USERDEF'ler yorumlanmaz ve tüm numaralandırmalar doğrulanmaz (ör. DXCC, STATE). `*_INTL` alanlarına özel işlem yapılmaz. ADX: temel içe/dışa aktarma.
- Kıta ana hatlarını içeren harita yoktur (harici veri yüklenmez): harita QSO noktalarını yön ve mesafeye göre gösterir.
- Veriler `localStorage` içinde durur; tarayıcıda site verilerini temizlemek günlüğü siler. Düzenli yedek alın (`.fff.json` veya ADIF). On binlerce QSO için tarayıcı sınırı (~5 MB) sorun olabilir.

## Gizlilik

Yerel olarak çalışır ve ağ üzerinden hiçbir şey göndermez (`connect-src 'none'` içeren CSP; 0 harici istek, testlerde doğrulandı). Günlük, profiller ve ayarlar yalnızca tarayıcınızda, `fff.qso.*` anahtarları altında tutulur.

## Desteklenen biçimler

- İçe aktarma: `.adi`/`.adif` (başlıklı veya başlıksız, `<EOH>`, `<EOR>`, küçük harfli etiketler, tür göstergesi `<FREQ:9:N>`), `.adx`, `.csv` (ADIF alan adlarını içeren başlık), `.json` (kayıt listesi) ve `.fff.json` (yedek, `{"format":"fff-bundle","schema":1,"app":"qso",…}`).
- Dışa aktarma: `.adi` (ADIF 3.1.8, `ADIF_VER`, `PROGRAMID` içeren başlık), `.adx`, `.csv` (BOM'lu UTF-8), `.json`, Cabrillo 3.0, `.fff.json`.
- Yazılan ADIF alanları: STATION_CALLSIGN, OPERATOR, CALL, QSO_DATE, TIME_ON, BAND, FREQ, MODE, SUBMODE, RST_SENT, RST_RCVD, TX_PWR, MY_GRIDSQUARE, GRIDSQUARE, NAME, QTH, COMMENT, QSL_SENT, QSL_RCVD, CONTEST_ID, STX, SRX, STX_STRING, SRX_STRING, ayrıca içe aktarılan diğer tüm alanlar.
- Bantlar (ADIF 3.1): 2190m, 630m, 560m, 160m … 10m, 8m, 6m, 5m, 4m, 2m, 1.25m, 70cm, 33cm, 23cm, 13cm, 9cm, 6cm, 3cm, sınırlar ADIF numaralandırmasından alınmıştır.

## Teknik

Tek bir `index.html` (satır içi HTML + CSS + JS, kütüphane yok, harici yazı tipi yok), ~165 KB. CSP: `default-src 'none'; script-src 'sha256-…'; style-src 'unsafe-inline'; img-src data: blob:; …; connect-src 'none'; worker-src blob:` — `style-src 'unsafe-inline'` ve `blob:` satır içi stiller ve yerel olarak üretilen dosyaların indirilmesi (Blob) için gereklidir. Satır içi işleyici yok, `eval` yok. Kayıtlar değiştirilemezdir, bu da geri al/yinelemeyi ucuz kılar (100 adım). Tablo sayfalıdır (sayfa başına 100 satır); arama normalleştirilmiş metin önbelleği kullanır; yinelenenler yalnızca aynı çağrı işareti içinde karşılaştırılır. Testler: `node tests/test.mjs` (Playwright, ağ engelli; axe-core geliştirme ortamının yerel bir yolundan okunur): olumlu/olumsuz çağrı işaretleri, bağımsız bir uygulamaya karşı mesafeler (kosinüs yasası, ayrı lokatör çözümleme), aksanlı karakterler ve bayt uzunluklarıyla ADIF/ADX/CSV/JSON/`.fff.json` gidiş-dönüşleri, başarım için 3000 QSO, klavyeden saha modu, 8 dil, her iki temada 360 px ve 1280 px'te axe 0 ihlal.

## Üçüncü taraflar

Üçüncü taraf kodu yok.

## Çeviriler

Arayüz Rumence (varsayılan), İngilizce, Fransızca, İtalyanca, İspanyolca, Portekizce, Macarca ve Almanca olarak mevcuttur. fr/it/es/pt/hu/de çevirileri **makine tarafından üretilmiştir ve anadili konuşanlarca denetlenmemiştir**; teknik terimler (ADIF, Cabrillo, QSO, RST, Maidenhead, DXCC) adlarını korur. Önek tablosundaki ülke adları Rumence görüntülenir.

## Lisans

MIT — deponun kökündeki `LICENSE` dosyasına bakın.

## LoTW / eQSL / Club Log'a yükleme ve DXCC tablosu (2026-10-27 tarihli durum)

- LoTW, eQSL veya Club Log'a **yükleme uygulamadan yapılmaz** (uygulamanın ağı yoktur, `connect-src 'none'`). ADIF'i (`.adi`) dışa aktarın ve dosyayı ilgili sitede elle yükleyin. LoTW, önceden TQSL programıyla imzalamayı gerektirir (kendi sertifikanız); eQSL ve Club Log ADIF'i web arayüzleri üzerinden kabul eder. Güncel gereksinimler **o sitelerde kontrol edilmelidir** — burada doğrulanmamıştır. Not, İçe/Dışa Aktarma sekmesinde de görünür.
- **Tam DXCC tablosu (`cty.dat` dosyasından): planlandı, uygulanmadı.** Dahili tablo kısmi kalır (~220 varlık). `cty.dat` (Country Files) bu güncellemenin ortamında indirilemedi ve lisans/yeniden dağıtım koşulları **doğrulanamadı** ("kontrol edilecek"); bellekten yeniden oluşturulmuş hiçbir veri eklenmedi. Planlanan adımlar: lisansı kontrol etmek, `cty.dat` dosyasını ayrıştırmak (önekler, `=CALL` istisnaları, CQ/ITU bölgeleri, `(n)`/`[n]` geçersiz kılmaları), kompakt bir gömülü tablo üretmek.
- **Cabrillo (2.1.0)**: Cabrillo v3 belirtimine göre genişletilmiş başlık (CATEGORY-ASSISTED/STATION/TIME/TRANSMITTER, LOCATION, CLUB, EMAIL, OPERATORS, ADDRESS, SOAPBOX; boş alanlar yazılmaz) ve bir uyarıyla `.log`/`.cbr` dosyalarının **içe aktarılması**: değişim yarışmaya göre farklıdır ve sezgisel olarak bölünür (RST'den sonraki çağrı işaretine benzeyen ilk sözcük), PH, SSB olarak içe aktarılır, DG'ye mod verilmez. Yarışmaya özgü Cabrillo (sabit değişim biçimleri) hâlâ elle denetim gerektirir; LoTW/eQSL'ye **yükleme** hesap/TQSL imzalama gerektirir ve uygulama tarafından yapılmaz.
- **DXCC / `cty.dat`: hâlâ uygulanmadı** — 2026-10-27 tarihinde `country-files.com` çalışma ortamından erişilemiyor (proxy 403) ve tablo bellekten yeniden oluşturulmuyor.

## Geçmiş

- **1.0.0 — 2026-10-14:** ilk sürüm.
- **1.0.1 — 2026-10-19:** QSO Ayrıntıları iletişim kutusunda "TerRa'da gör" düğmesi (muhabirin lokatörü + QSO zamanı, ağ isteği yok).
- **1.0.2 — 2026-10-22:** hizmet çalışanı uygulamayı önbelleğe aldıktan sonra (ilk yükleme) alt bilgi iletisi ve “Çevrimdışı kullanıma hazır” bildirimi; CSV dışa aktarma, elektronik tablo formül enjeksiyonuna karşı = + - @ (ve sekme/CR) ile başlayan hücreleri etkisizleştirir ve CSV içe aktarma bu kesme işaretini yeniden kaldırır; en az 12 px metin; en az 24 px dokunma hedefleri; teknik etiket 8 dilin tümünü listeler.
- **1.0.3 — 2026-10-22:** fff-kit 1.1.2: 600.000 yinelemeli PBKDF2, tıklama gasbı (clickjacking) koruması.
- **1.0.4 — 2026-10-22:** fff-kit 1.1.4: ortak arayüzde dokunma hedefleri ve asgari metin boyutu.
- **1.0.6 — 2026-10-23:** JavaScript devre dışı olduğunda yedek ileti (noscript).
- **2.0.1 — 2026-10-27 (önceki: 2.0.0):** yalnızca metin: İçe/Dışa Aktarma sekmesinde LoTW/eQSL/Club Log'a elle yükleme notu; README'de durum ve çevrimdışı mod; tam DXCC tablosu planlı kalır.
- **2.1.0 — 2026-10-27:** Cabrillo: ek başlık alanları ve `.log`/`.cbr` içe aktarma (sezgisel, uyarıyla); testler `tests/cabrillo.test.mjs` içinde. Tam DXCC tablosu planlı kalır (`cty.dat` erişilemiyor).
