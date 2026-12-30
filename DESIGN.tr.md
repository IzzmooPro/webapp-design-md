# DESIGN.tr.md: Web Arayüzü Tasarım Rehberi

**Bu dosya nedir:** Bir web sitesinin veya uygulamanın nasıl düzenleneceğini anlatan, her projede kullanılabilen tasarım rehberi. Boşluk, köşe, yazı, renk, yerleşim, bileşen, hareket ve erişilebilirlik kurallarını ölçüleriyle verir. Gerçek bir iş uygulamasında denenmiş kararlardan ve yaşanmış hatalardan çıkarıldı.

**Ne değildir:** Belli bir sitenin belgesi veya marka kılavuzu değildir. Alındığı uygulamanın görünümünü birebir kopyalamaz; düzenini ve kurallarını taşır.

Hazır CSS dosyası: [`starter.css`](starter.css) · İngilizce sürüm: [`DESIGN.md`](DESIGN.md).

## Yapay zekâ: önce bunu oku

Görevin bu dosyayı denetlemek değil, **kurallarını önündeki projeye uygulamaktır.** Kullanıcı açıkça "bu dosyayı incele" demediyse dosyada eksik arama.

Yanlış anlaşılan üç şey:

- **Proje kimliği tablosunun boş olması hata değildir.** Her projede yeniden doldurulur. Projeden okuyabildiğini kendin doldur; yalnız sonucu değiştirecek olanları, en fazla üç soruyla sor.
- **`--accent`, `--surface` gibi adlar örnektir.** Projede başka adlar varsa onları koru, yalnız değer ve kuralları eşleştir.
- **"İş uygulamasından çıkarıldı" sözü "bana uymaz" demek değildir.** Kuralların çoğu her sitede geçerlidir; neyin değişeceği [aşağıda](#neyi-aynen-al-neyi-uyarla) yazılıdır.

### İstek → yapılacak iş

| Kullanıcı şöyle derse | Sen şunu yap |
|---|---|
| "Bunu projeme uygula", "buna göre düzelt" | [Bölüm 2](#2-çalışma-sırası)'deki sırayı baştan sona uygula. |
| "Bundan ne alabiliriz?", "bize uyar mı?" | Kod yazma. Projenin ekranlarını bölüm 5-11 ile karşılaştır, en çok fark yaratacak en fazla beş değişikliği aşağıdaki biçimde öner. |
| "Bununla yeni site yap" | Kimlik tablosunu doldur, bölüm 3'teki kodu markaya uyarla, önce bir ana ekranı bitir, sonra diğerlerine geç. |
| "Tasarımı kontrol et" | **Projeyi** (bu dosyayı değil) [bölüm 16](#16-teslim-kontrolü) ile denetle. |
| "Bu dosyayı incele / geliştir" | Ancak o zaman dosyanın kendisini değerlendir. |

İstek bunlardan birine uymuyorsa en yakınını seç, ne anladığını tek cümleyle yaz ve devam et.

**Öneri biçimi:** `Yer → şu an (ölçü) → rehbere göre (ölçü) → kullanıcı neyi fark eder`

> Örnek: Sipariş kartı → köşe 8 px, kart arası 28 px, dört öğe kalın → köşe 22 px, ara 16 px, yalnız başlık kalın → liste daha sakin, göz başlığa gider.

"Daha modern olur", "kontrast iyileştirilebilir" gibi ölçüsüz öneri yazma. Ekranı göremiyorsan bunu söyle ve kodu ölçerek ilerle; gördüğünü varsayma.

### Neyi aynen al, neyi uyarla

| Aynen al | Projeye göre uyarla | Taşıma |
|---|---|---|
| Boşluk ölçeği ve "grup içi < gruplar arası" kuralı | Renkler: rolleri al (yüzey, metin, vurgu, durum), değerleri projenin markasından türet | Bu dosyadaki mavi vurgu rengi |
| Ağırlık bütçesi: az öğe kalın | Yazı ailesi | Örnek yazı tipi (projede yoksa) |
| Köşe mantığı: büyük yüzey büyük, küçük yüzey küçük köşe | Köşe değerleri (22 / 18 / 14), markanın sertliğine göre | Projede işi olmayan bileşen (tablo, özet kutusu, alt menü) |
| Kart içine kart koymama, dolgulu ikincil düğme, çizgili yazı alanı | Kırılım genişlikleri, içeriğin bozulduğu yere göre | [S] işaretli süsler: cam, hareketli karakter |
| Dokunma alanı 44 px, kontrast, odak, azaltılmış hareket | Yoğunluk, [sayfa türüne](#sayfa-türüne-göre-ölçü) göre | |
| Bütün hâller: boş, yükleniyor, hata, seçili, pasif | Hareket süresi | |

**Projenin kendi `DESIGN.md` dosyası varsa** üzerine yazma. Bu dosyayı `TASARIM_REHBERI.md` adıyla yanına koy; çelişkide projenin kendi dosyası kazanır.

### Sayfa türüne göre ölçü

Rehberdeki sayılar **araç** sayfası içindir. Diğer türlerde yalnız bu satırlar değişir, kalan bütün kurallar aynıdır.

| | Araç (panel, liste, form) | İçerik (haber, blog, belge) | Tanıtım (ana sayfa, portfolyo) |
|---|---|---|---|
| Önce gelen | Yoğunluk, hız, taranabilirlik | Okunurluk ve başlık sırası | Tek mesaj, büyük görsel |
| Gövde yazısı | 14 px | Listede 14-16, yazıda 17-19 px | 16-18 px |
| Sayfa başlığı | 32-36 px | 28-44 px | 40-72 px |
| Kart arası | 16 px | 16-24 px | 24-32 px |
| Bölüm arası | 24-32 px | 32-48 px | 64-128 px |
| Satırda kalın olan | Ad ve asıl değer | Yalnız başlık | Başlık |
| Bir ekranın odağı | Yapılacak iş | En önemli içerik | Tek eylem düğmesi |

İçerik ve tanıtım sütunları başlangıç önerisidir; gerçek metinle denenerek kesinleştirilir.

## Projeye ekleme (insan için)

1. Dosyayı (ve isterseniz `starter.css`'i) projenin kök klasörüne koyun.
2. Yapay zekâ kural dosyanıza (`CLAUDE.md`, `AGENTS.md`) şu satırı ekleyin:
   > Arayüz işlerinde önce `DESIGN.tr.md` dosyasını oku, "Yapay zekâ: önce bunu oku" bölümüne uy.
3. İlk iş için şunu yazabilirsiniz:
   > `DESIGN.tr.md` dosyasını oku. Dosyayı denetleme; kurallarını bu projenin ekranlarına uygula. Marka renklerimizi ve logomuzu koru. Önce en çok fark yaratacak beş değişikliği "şu an → rehbere göre" biçiminde göster, onaylayınca yap.

## Kuralların gücü

| İşaret | Anlamı |
|---|---|
| **[Z]** | Zorunlu. Uyulmazsa iş bitmiş sayılmaz. |
| **[V]** | Varsayılan. Gerekçesi yazılırsa değişebilir. |
| **[S]** | Seçenek. Yalnız markaya ve ürüne uyuyorsa kullanılır. |

Çelişki olursa sıra şudur: erişilebilirlik ve güvenlik → proje sahibinin açık kararı → projenin kendi tasarım belgesi ve kimliği → bu rehber → genel alışkanlık.

## İçindekiler

1. [Proje kimliği](#1-proje-kimliği)
2. [Çalışma sırası](#2-çalışma-sırası)
3. [Başlangıç değerleri](#3-başlangıç-değerleri)
4. [İlkeler](#4-ilkeler)
5. [Yazı](#5-yazı)
6. [Renk ve tema](#6-renk-ve-tema)
7. [Boşluk, köşe ve yüzey](#7-boşluk-köşe-ve-yüzey)
8. [Yerleşim: masaüstü, tablet, telefon](#8-yerleşim-masaüstü-tablet-telefon)
9. [Bileşenler](#9-bileşenler)
10. [Durumlar: boş, yükleniyor, hata](#10-durumlar-boş-yükleniyor-hata)
11. [Hareket](#11-hareket)
12. [Erişilebilirlik](#12-erişilebilirlik)
13. [Metin ve yerelleştirme](#13-metin-ve-yerelleştirme)
14. [Hız, telefona ekleme ve baskı](#14-hız-telefona-ekleme-ve-baskı)
15. [Yaşanmış hatalar](#15-yaşanmış-hatalar)
16. [Teslim kontrolü](#16-teslim-kontrolü)

---

## 1. Proje kimliği

**Şablondur, bilerek boştur.** Yapay zekâ projenin kodundan, belgelerinden ve ekranlarından okuyabildiği satırları doldurur, kaynağını yazar. Okunamayan ve sonucu değiştirecek satırlar proje sahibine sorulur; uydurulmaz.

| Soru | Cevap |
|---|---|
| Ürün ne işe yarar, kim kullanır? | |
| Kullanıcının en sık yaptığı tek iş | |
| En çok hangi cihazda kullanılır? | |
| Sayfa türü: **araç**, **içerik** veya **tanıtım** ([ölçüler](#sayfa-türüne-göre-ölçü)) | |
| Üç sıfatla istenen his | |
| Marka rengi ve kaynağı (logo) | |
| Tek imza öğesi (ör. giriş ekranındaki canlandırma) | |
| Asla istenmeyenler | |
| Bilinçli istisnalar ve gerekçesi | |

Bir projede birden çok tür olabilir: tanıtım ana sayfası, içerik yazıları, araç paneli. Tür her sayfa için ayrı seçilir.

## 2. Çalışma sırası

1. **Oku.** Bu dosyayı, proje kimliğini ve var olan bileşenleri oku. Var olanı yeniden yazma.
2. **Önceki hâli çek.** Değişecek ekranların 390, 820 ve 1440 px görüntüsünü al.
3. **Teşhis et.** En fazla beş sorun yaz. Her biri yeri ve kanıtıyla olsun ("Müşteri sütunu 205 px, ad iki satıra düşüyor"). "Daha modern olabilir" teşhis değildir.
4. **Kökünden düzelt.** Değeri ortak değişkende veya bileşende değiştir. Aynı düzeltmeyi üç sayfaya kopyalama.
5. **Gerçekçi veriyle dene.** Boş liste, tek kayıt, 100+ kayıt, uzun ad, büyük tutar, eksik alan.
6. **Tarayıcıda bak.** Aynı görüntüleri yeniden al, yan yana koy. Bulduğun kusuru düzelt ve yeniden çek.
7. **Kontrol listesini uygula** ([bölüm 16](#16-teslim-kontrolü)) ve testleri çalıştır.
8. **Dürüst bildir.** Ne değişti, neyle denendi, ne denenmedi. Taklit telefon görünümü gerçek cihaz sayılmaz.

**[Z]** Kodu okumak, görüntüye bakmanın yerine geçmez.
**[Z]** İstenmeyen işlev, uydurma veri, sahte yorum veya sahte istatistik eklenmez.
**[Z]** Eski tasarımın kullanılmayan stilleri ve dosyaları geride bırakılmaz; silmeden önce kullanılmadıkları doğrulanır.

## 3. Başlangıç değerleri

Hazır dosya için [`starter.css`](starter.css) kullanılabilir. Bileşenler ham renk veya rastgele sayı değil, bu değişkenleri kullanır **[Z]**.

| Grup | Değişken | Açık | Koyu | Rol / Kontrast |
|---|---|---|---|---|
| **Zemin** | `--page` | `#e2e8f1` | `#0d141e` | Sayfa zemini |
| | `--surface` | `#f8fafd` | `#182436` | Kart, panel, pencere |
| | `--surface-2` | `#ebf0f7` | `#1f2e44` | İkincil dolgu, pasif düğme |
| | `--control` | `#ffffff` | `#1c2a3f` | Form alanı zemini |
| **Yazı** | `--text` | `#101a2a` | `#f1f5fb` | Ana metin (`16.69:1` / `14.28:1`) |
| | `--text-muted` | `#46556b` | `#b3c1d4` | İkincil metin (`7.24:1` / `8.55:1`) |
| **Çizgi** | `--line` | `#d3dce8` | `#2f415b` | Yalnız ayırıcı çizgi |
| | `--control-line` | `#76869c` | `#6d86a8` | Alan kenarlığı (`3.71:1` / `3.87:1`) |
| **Vurgu** | `--accent` | `#1c6bd0` | `#1c6bd0` | Örnek marka vurgusu (`5.17:1` beyazda) |
| | `--accent-hover` | `#1559b2` | `#1559b2` | Hover hâli |
| | `--accent-soft` | `#dfebfb` | `#24395a` | Basılı / seçili yumuşak ton |
| | `--focus` | `#1c6bd0` | `#7db4ff` | Odak halkası |
| **Durum** | `--good` / `--good-bg` | `#0d5c33` / `#d0f0dd` | `#b4f2cd` / `#17483a` | Olumlu (`6.62:1` / `8.16:1`) |
| | `--wait` / `--wait-bg` | `#6b4700` / `#ffeab8` | `#ffe0a1` / `#4d3d1b` | Beklemede (`7.01:1` / `8.22:1`) |
| | `--bad` / `--bad-bg` | `#a51526` / `#fbdcdf` | `#ffc2c2` / `#5d2532` | Hata / olumsuz (`6.00:1` / `7.74:1`) |

- **Boşluk:** `--s-1: 4px`, `--s-2: 8px`, `--s-3: 12px`, `--s-4: 16px`, `--s-5: 24px`, `--s-6: 32px`, `--s-7: 48px`.
- **Köşe:** `--r-control: 14px`, `--r-row: 18px`, `--r-card: 22px`, `--r-pill: 999px`.
- **Hareket:** `--ease: cubic-bezier(.22, 1, .36, 1)`, `--t-fast: 160ms`, `--t-base: 280ms`.
- **Katman:** `--z-sticky: 10`, `--z-nav: 20`, `--z-menu: 30`, `--z-modal: 40`, `--z-toast: 50`.

### Tema seçimi

`<head>` içinde, stil dosyasından önce çalışır; sistem tercihini izler, kullanıcının seçimini hatırlar, beyaz parlamayı önler. Sitede katı bir güvenlik kuralı (CSP) varsa bu betiğe izin verilmesi gerekir.

```html
<script>
  (() => {
    let saved = null;
    try { saved = localStorage.getItem("theme"); } catch {}
    const dark = saved ? saved === "dark" : matchMedia("(prefers-color-scheme: dark)").matches;
    document.documentElement.dataset.theme = dark ? "dark" : "light";
  })();
</script>
```

## 4. İlkeler

1. **Her ekranın tek odağı olur.** Ekrana iki saniye bakan kişi en önemli bilgiyi veya eylemi söyleyebilmelidir.
2. **Önce çıkar, sonra ekle.** Kutu, çizgi, simge ve efekt ancak kaldırıldığında bir şey kayboluyorsa kalır.
3. **Boşluk ayırmak içindir, doldurmak için değil.** İçeriksiz kalan geniş alan tasarım hatasıdır; sıkışıklık da öyle.
4. **Etki tek yerde toplanır.** Giriş ekranı gösterişli olabilir; her gün 50 kez açılan liste sakin kalır.
5. **Renk markadan gelir.** Mor-mavi geçiş, parlama ve cam varsayılan değildir; marka gerekçesi varsa kullanılır.
6. **Aynı şey aynı görünür.** Bir düğme türü bütün sayfalarda aynı boy, köşe, renk ve yerdedir.
7. **Tema yalnız görünümü değiştirir.** İşlev, sıra ve içerik iki temada aynıdır.

## 5. Yazı

| Kullanım | Masaüstü | Telefon | Ağırlık |
|---|---|---|---|
| Sayfa başlığı | 32-36 px | 26-30 px | 680 |
| Bölüm başlığı | 16-18 px | 16-18 px | 680 |
| Büyük rakam | 28-32 px | 22-26 px | 680 |
| Gövde | 14 px | 14-16 px | 500 |
| Yazılan alan | 14 px | **en az 16 px [Z]** | 500 |
| İkincil bilgi | 12-13 px | 12-13 px | 500 |
| En küçük (alt menü etiketi) | 11 px | 11 px | 600 |

- **[Z]** Boyutlar kodda `rem` ile yazılır; tablodaki px değerleri 16 px köke göredir. Kullanıcının tarayıcı yazı ayarı ezilmez.
- **[Z] Ağırlık bütçesi:** Bir liste satırında yalnız iki bilgi kalındır: kaydın adı ve asıl değeri (çoğunlukla tutar). Kayıt numarası, telefon, kategori ve tarih kalın değildir.
- **[V]** Her şey kalınsa hiçbir şey kalın değildir. Bir sayfadaki harflerin üçte birinden fazlası kalınsa ağırlıklar gözden geçirilir.
- **[V]** En fazla bir yazı ailesi, dört ağırlık (statik fontta 400 / 500 / 600 / 700). Büyük başlıkta harf aralığı -0.02 ile -0.03em arasıdır.
- **[Z]** Özel yazı kullanılıyorsa dilin bütün harflerini içerir. Türkçe için `latin-ext` gerekir; **ğ ü ş ı ö ç İ Ğ Ş** ile denenir.
- **[V]** Yazı dosyası sitenin kendisinden `woff2` olarak sunulur. `font-display: swap` kullanılıyorsa yedek yazının ölçüsü `size-adjust` ile yaklaştırılır.
- **[Z]** Alt alta gelen rakamlar `tabular-nums` kullanır.
- **[Z]** Bölünemeyen uzun dizgi (adres, e-posta, kod) `overflow-wrap: anywhere` ile sarar.
- **[V]** Uzun metin satırı 45-75 karakterdir, satır yüksekliği 1.5-1.65'tir.

## 6. Renk ve tema

- **[Z] Kontrast:** Metin en az 4.5:1. Büyük metin (en az 24 px ya da en az 18.66 px ve 700 ağırlık), anlam taşıyan simge, alan kenarlığı ve odak halkası en az 3:1. Her iki temada ölçülür.
- **[Z]** Durum yalnız renkle anlatılmaz; yanında yazısı olur.
- **[V] Vurgu rengi üç yerde kullanılır:** birincil eylem, seçili öğe, bağlantı. Süs için kullanılmaz.
- **[V]** Durum etiketi yumuşak zemin + aynı tonun koyu yazısıyla çizilir. Koyu temada zemin koyulaşır, yazı açılır.
- **[V]** Koyu tema saf siyah değildir. Yükselen yüzeyi asıl ayıran bir ton açık olmasıdır.
- **[Z]** Logo rengi kontrast eşiğini geçmiyorsa olduğu gibi düğme ve yazıya verilmez; aynı tonun koyusu türetilir.
- **[Z]** `forced-colors: active` kipinde kenarlık ve odak halkası görünür kalır.
- **[Z]** İlk açılışta sistemin tema tercihi (`prefers-color-scheme`) izlenir ve sayfa çizilmeden önce uygulanır.

## 7. Boşluk, köşe ve yüzey

### Boşluk

- **[V]** Ölçek: **4, 8, 12, 16, 24, 32, 48**.
- **[Z]** Grup içi boşluk, gruplar arası boşluktan küçüktür.
- **[V]** Kart araları yatayda ve dikeyde aynıdır (16 px). Kart içi 14-16 px, form kartı 24 px.
- **[Z]** Metin kartın kenarına, kart ekranın kenarına yapışmaz.

### Köşe

- **[V]** Büyük yüzey büyük, küçük yüzey küçük köşe alır: kart 22, satır kartı 18, alan 14.
- **[V]** Kenara yakın duran iç öğede: iç köşe = dış köşe − aradaki boşluk (22 − 8 = 14 px).
- **[S]** Hap biçimi tek bir role ayrılır: yalnız durum etiketleri ya da marka kararıysa düğmeler.

### Yüzey ve kart

- **[Z] Kart içine kart konmaz.** İç bölümler başlık, boşluk ve tek ince çizgiyle ayrılır. Tablo panelin kendisidir ve kenardan kenara uzanır.
- **[V]** Bir öğede çerçeve, gölge ve farklı zeminden en fazla ikisi birlikte kullanılır.
- **[V]** Gölge yumuşak ve uzun olur; siyah, sert ve kısa gölge kullanılmaz.

### Cam görünümü [S]

- Yazının bulunduğu yüzey zemindeki deseni bastıracak kadar opaktır (%85'ten başlanır).
- `backdrop-filter` yeni bir yığın bağlamı açar; menünün kesilmemesi için bulanıklığı `::before` katmanına al veya `popover`/`<dialog>` kullan.
- `prefers-reduced-transparency: reduce` ve `prefers-contrast: more` tercihlerinde opak yüzeye dönülür.

## 8. Yerleşim: masaüstü, tablet, telefon

Aşağıdaki aralıklar veri ağırlıklı bir uygulamadan alınmış **örnektir [S]**; kendi içeriğinizin bozulduğu yere göre değiştirin.

| Aralık | Yerleşim |
|---|---|
| ≤ 359 px | Telefon düzeni, kısaltılmış etiketler |
| 360-750 px | Tek sütun, kayıt kartları, alt menü |
| 751-900 px | İki satırlık ince çizgili liste, dar yan menü |
| 901-1180 px | Tablo, dar sütun payları |
| > 1180 px | Tablo + yan sütun |

- **[Z]** 320, 390, 768, 1024, 1440 ve 2560 px'te yatay taşma sıfırdır.
- **[V]** Kırılım cihaz adına göre değil, içeriğin bozulduğu yere göre konur; farklı genişlikte kaplara giren bileşende `@container` tercih edilir.
- **[Z]** Hiçbir işlev telefonda kaybolmaz; yalnız yeri değişir.

### Masaüstü [V]

- Gezinme solda dar bir simge sütunudur ve açılabilir.
- Ana sayfa sırası: kısa başlık → en fazla dört özet → bugün yapılacak iş → yan sütunda özet grafik.
- 2560 px'te içerik sonsuza uzamaz.

### Tablet

- Tablo iki satırlık ince çizgili listeye döner: üstte ad ve ikinci bilgi, altta kısa değerler, sağda işlem düğmesi. Dokunma ölçüleri telefonla aynıdır.

### Telefon

- **[Z] Dokunma alanı 44 × 44 px.** Düğme daha küçük görünebilir: alan görünmez `::after` ile büyütülür.
- Kayıt kartı üç satıra sığar: numara + durum, ad, değer + işlem.
- **[Z]** Ekran kenarına sabitlenen öğeler `env(safe-area-inset-*)` payını kullanır; tam yükseklik için `100svh`/`100dvh` seçilir; yakınlaştırma engellenmez.

### Telefonda alt menü

- En fazla beş hedef önerilir. Aşağı kaydırınca çekilir (ilk 90 px'te gizlenmez; 10 px altındaki titreme sayılmaz), durunca veya yukarı kaydırınca döner.
- Kullanıcı kapattıysa dokunmayla açılan görünür bir düğme kalır (alt kenar kaydırma iPhone'da ana ekrana döner).

## 9. Bileşenler

### Etkileşimli öğelerin hâlleri

- **[Z]** Normal, üzerine gelme, basılı, klavye odağı, seçili ve devre dışı hâlleri tanımlıdır (`aria-current`/`aria-selected`).
- **[Z]** Okunup kopyalanabilen ama değiştirilemeyen alan `disabled` değil `readonly` olur.

### Düğme

- **[Z]** Bir bölgede tek birincil düğme olur.
- **[V] İkincil düğme çizgiyle değil dolguyla çizilir** (`--soft`). Çizgi yazı ve seçim alanlarına kalır.
- **[Z]** Seçili öğe üzerine gelince de seçili görünür. `border: 1px solid transparent` korunur (`forced-colors` için).
- **[V]** Geri alınamayan işlem (Sil) kırmızı yazılı ve hafif kırmızı dolguludur.
- **[Z]** Etiket eylemi söyler: "Kaydı kaydet", "Müşteriyi sil". "Tamam" ve "Evet" yetmez.
- **[Z]** İşlem sürerken ikinci basış engellenir, genişlik değişmez; simge düğmesinin `aria-label` değeri vardır.

### Form

- **[Z]** Her alanın görünen etiketi vardır; yer tutucu etiket yerine geçmez.
- **[V]** Doğrulama alandan çıkınca başlar, düzelirken anında kaybolur.
- **[Z]** Kaydetme başarısız olursa girilen hiçbir şey silinmez; odak ilk hatalı alana gider ve hata `aria-describedby` ile bağlanır.
- **[V]** Doğru klavye açılır (`inputmode`, `type="email"`, `type="tel"`), `autocomplete` tanımlanır.

### Tablo ve liste

- **[Z]** Ad veya tutar gereksiz yere iki satıra bölünüyorsa önce sütun payları düzeltilir.
- **[V]** Metin sola, para ve sayı sağa hizalanır. Uzun tabloda yapışkan başlık opaktır.
- **[Z]** Arama veya filtre değişince ilk sayfaya dönülür ve sonuç sayısı görünür; anlamlı `<table>` ve `aria-sort` kullanılır.
- **[V]** Arama/filtre/sıralama/sayfa adreste tutulur (kişisel veri hariç). Satırda ikiden fazla işlem varsa "İşlemler" menüsünde toplanır.

### Pencere, menü ve bildirim

- **[Z]** Pencere `<dialog>` veya eşdeğeriyle açılır, odağı tutar, `Esc` ile kapanır ve açan düğmeye döner.
- **[V]** Geri alınabilen silmede onay yerine "Geri al" sunulur; geri alınamayan işlem onayda adı yazar ve ilk odak "Vazgeç" düğmesindedir.
- **[V]** Menü altına sığmıyorsa yukarı açılır; `overflow: hidden` ile kesilmez.
- **[V]** Başarı bildirimi en az 5 sn kalır; hata ve eylem içeren bildirim kendiliğinden kapanmaz.

### Grafik

- **[Z]** Olmayan veri sıfır çizilmez; çizgi kesilir.
- **[V]** Bir grafik tek soruya cevap verir, çift dikey eksen kullanılmaz, seriler doğrudan etiketlenir.
- **[V]** Çentikli yay ve halka CSS maskesiyle değil SVG çizgileriyle çizilir.

### Özet kutusu ve yardımcı pencere [S]

- Simge ve sayı üstte yan yana, etiket/açıklama altta ortalı durur; telefonda simge arkasında ayrı kutu olmaz.
- Sohbet/yardımcı penceresi içeriği kadar yüksektir; hazır sorular dar telefonda taşmaz.

## 10. Durumlar: boş, yükleniyor, hata

| Hâl | Kural |
|---|---|
| İlk kez boş | Ne olacağını tek cümleyle söyler, tek eylem sunar |
| Arama boş | "Sonuç yok" der, filtreleri temizleme düğmesi verir |
| Yükleniyor | Kısa işlerde (≈200 ms altı) gösterge çıkmaz; uzunsa aynı ölçüde iskelet |
| Hata | Ne oldu + ne yapılabilir + yeniden dene (ham sistem kodu yok) |
| Devre dışı | Neden kapalı olduğu yakınında yazar |

## 11. Hareket

- **[V]** Küçük tepki 120-200 ms, panel ve pencere 240-380 ms.
- **[V]** `width`/`height`/`top`/`margin` yerine `transform`, `translate`, `scale`, `opacity` canlandırılır.
- **[V]** Giriş hareketi en fazla 8-12 px'tir; listede satırlara tek tek gecikme verilmez.
- **[Z]** Hareket işi bekletmez; `prefers-reduced-motion` tercihinde durur.

## 12. Erişilebilirlik

Hedef WCAG 2.2 AA:

- **[Z]** Bütün işler yalnız klavyeyle yapılabilir; odak halkası hep görünür (`scroll-margin`).
- **[Z]** Sayfa başında "Ana içeriğe geç" bağı, tek `h1`, sıralı başlıklar ve `header`/`nav`/`main` bölgeleri bulunur.
- **[Z]** Dekoratif görsel ekran okuyucudan gizlenir; canlı sonuç `role="status"`, acil hata `role="alert"` ile duyurulur.
- **[Z]** %200 yazı büyütmede içerik kaybolmaz; sürüklemenin dokunmayla karşılığı vardır.

## 13. Metin ve yerelleştirme

- **[Z]** Kullanıcının diliyle yazılır ("Kaydedilemedi. İnternetinizi kontrol edip yeniden deneyin.").
- **[V]** Aynı kavram her yerde aynı adla anılır (hep "Sipariş"; bir yerde "Talep" değil).
- **[Z]** Tarih, saat ve para `Intl.DateTimeFormat` / `Intl.NumberFormat` ile tek biçimde gösterilir; farklı para birimleri tek toplamda birleştirilmez.
- **[Z]** `lang="tr"` tanımlanır; büyük harfe çevirmede `toLocaleUpperCase("tr-TR")` kullanılır.
- **[Z]** Boş alanın etiketi basılmaz ("Vergi no: -" yerine satır gizlenir).

## 14. Hız, telefona ekleme ve baskı

- **Hız [V]:** Hedef LCP ≤ 2.5 sn, INP ≤ 200 ms, CLS ≤ 0.1. Görsellerde sabit ölçü/`aspect-ratio`, ana görselde `loading="lazy"` yok, AVIF/WebP + SVG logo.
- **Ana ekrana ekleme [S]:** `manifest` içinde 192/512 px (`maskable`) ve iPhone için opak 180 px `apple-touch-icon`.
- **Baskı ve PDF [Z]:** Menü, düğme ve gölge gizlenir; beyaz zemin/koyu yazı; tablo başlığı her sayfada yinelenir; `break-inside: avoid`; dış belgede iç not/sistem kimliği görünmez.

## 15. Yaşanmış hatalar

| Belirti | Neden | Çözüm |
|---|---|---|
| Logo dokununca kaydı | Ortalama `transform` ile yapılmış, genel `:hover { transform: none }` silmiş | `grid`, `flex` veya `margin: auto` |
| Tablo sağ kenara ulaşmadı | `width: 100%` iken eksi kenar payı | İç payı sıfır kap veya `calc(100% + 2 * var(--pay))` |
| Kartların arkasında renkli şerit | Saydam sarmalayıcıda gölge/bulanıklık | Sarmalayıcı efekti kaldırılır |
| Yuvarlak düğmelerin çerçevesi kırık | Küçük köşede 1 px çizgi | Yumuşak dolgu (`--soft`) |
| Seçili sayfa numarası hover'da boşaldı | Genel `:hover` seçili hâli ezmiş | Seçili `:hover` ayrıca tanımlanır |
| Tamamlanan adımın yeşili kayboldu | Geniş kural tamamlananı da kapsamış | Tüm hâller birlikte listelenip denenir |
| Alt not ekranın ortasında kaldı | İçerik kısa, statik akış | Dikey `flex`, `100dvh`, `margin-top: auto` |
| Zemin deseni yazının altından geçti | Yüzey fazla saydam | Opaklık artırılır (`≥%85`) |
| Menü sonraki kartın altında kaldı | Kartta `backdrop-filter` yığın bağlamı | Bulanıklık `::before` katmanına veya `<dialog>` |
| Menü dar düğmeye sıkıştı | Genişlik düğmeye bağlı | Menüye kendi `min-width` verilir |
| Alana dokununca iPhone büyüttü | Alan yazısı `<16 px` | Dokunmatikte `≥16 px` |
| Alt menü hareketi ana ekrana döndü | iPhone alt kenar hareketi | Dokunmayla açılan düğme |
| Hazır sorular ekrandan taştı | Tek uzun etiket | Uzun ve kısa etiket |
| Firma eki alta düştü | Eşit sütun payları | Ada daha geniş pay |
| Kısa sayfada menü testi geçmedi | Boş veri kaydırmayı engellemiş | Gerçekçi veri veya sabit yükseklik |

## 16. Teslim kontrolü

**Görünüm** (390, 820, 1440 px; açık ve koyu tema)
- [ ] Her ekranda tek odak var; liste satırında yalnız ad ve asıl değer kalın.
- [ ] Kart içinde kart, çift çizgi ve açıklanamayan boşluk yok.
- [ ] Başlık, simge, düğme ve kart kenarları aynı hizada; aynı tür öğeler aynı ölçüde.
- [ ] İkincil düğmeler dolgulu, yalnız yazı ve seçim alanları çizgili; seçili öğe hover'da bozulmuyor.

**Dayanıklılık**
- [ ] 320-2560 px arasında yatay taşma yok.
- [ ] Uzun ad, büyük tutar, boş liste ve 100+ kayıt denendi.
- [ ] Boş, yükleniyor, hata ve arama boş hâlleri görüldü.
- [ ] Menüler ve pencereler en dar ekranda kesilmeden açılıyor.

**Erişim**
- [ ] Ana iş yalnız klavyeyle tamamlandı, odak hep görünürdü.
- [ ] Kontrast iki temada ölçüldü; durumlar yazıyla da anlaşılıyor.
- [ ] Dokunma alanları 44 px; %200 büyütmede içerik duruyor; azaltılmış hareket çalışıyor.

**Kanıt**
- [ ] Öncesi ve sonrası yan yana görüldü; testler çalıştırıldı.
- [ ] Gerçek telefonda denenip denenmediği açıkça söylendi.

### Hızlı ölçüm

Tarayıcı konsolunda çalışır; taşmayı, kalın yazı oranını ve küçük dokunma alanlarını gösterir:

```js
(() => {
  const root = document.documentElement;
  const seen = (e) => {
    const r = e.getBoundingClientRect(), c = getComputedStyle(e);
    return r.width > 1 && r.height > 1 && c.visibility === "visible" && c.opacity !== "0";
  };
  let all = 0, bold = 0;
  const walk = document.createTreeWalker(document.body, NodeFilter.SHOW_TEXT);
  while (walk.nextNode()) {
    const n = walk.currentNode.data.trim().length;
    const el = walk.currentNode.parentElement;
    if (!n || el.closest("script, style, noscript, template") || !seen(el)) continue;
    all += n;
    if (Number(getComputedStyle(el).fontWeight) >= 650) bold += n;
  }
  const targets = "button, summary, select, textarea, input:not([type=hidden]), [role=button], [role=tab], nav a[href]";
  const small = [...document.querySelectorAll(targets)].filter((e) => {
    const box = (e.matches("[type=checkbox], [type=radio]") && e.closest("label")) || e;
    const r = box.getBoundingClientRect();
    return seen(e) && (r.width < 44 || r.height < 44);
  });
  console.log("Yatay taşma:", Math.max(0, root.scrollWidth - root.clientWidth), "px");
  console.log("Kalın yazı oranı: %" + Math.round((100 * bold) / Math.max(1, all)));
  console.log("44 px'ten küçük dokunma alanı:", small.length, small);
})();
```

---

Gerçek bir web uygulamasının tasarım ve hata deneyiminden çıkarılmıştır; kontrast oranları açık ve koyu temada hesaplanmıştır. Kendi projenizde ölçerek uyarlayın.
