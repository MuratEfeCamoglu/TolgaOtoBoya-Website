<p align="center">
  <img src="icons/icon-192.png" width="120" alt="Tolga Oto Boya logosu">
</p>

<h1 align="center">Tolga Oto Boya — Kurumsal Web Sitesi</h1>

<p align="center">
  Aydın Efeler'deki Tolga Oto Boya atölyesinin modern, minimalist ve animasyonlu tek sayfalık web sitesi.<br>
  <b>3. Sanayi, Zeybek, 1518. Sk. No:15 — 09100 Efeler / Aydın</b>
</p>

<p align="center">
  <a href="https://tolga-oto-boya-website.vercel.app"><b>🌐 Canlı Siteyi Görüntüle → tolga-oto-boya-website.vercel.app</b></a>
</p>

<p align="center">
  <a href="https://tolga-oto-boya-website.vercel.app"><img src="https://img.shields.io/badge/Canl%C4%B1_Site-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Canlı Site"></a>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
</p>

![Tolga Oto Boya — Ana sayfa](docs/screenshots/01-hero.jpg)

---

## İçindekiler

- [Canlı Site](#canlı-site)
- [Önizleme](#önizleme)
- [Proje Hakkında](#proje-hakkında)
- [Tasarım Dili](#tasarım-dili)
- [Animasyonlar](#animasyonlar)
- [Sayfa Turu](#sayfa-turu)
- [Mobil Görünüm](#mobil-görünüm)
- [Teknolojiler](#teknolojiler)
- [Proje Yapısı](#proje-yapısı)
- [Kurulum](#kurulum)
- [Galeriye Yeni Fotoğraf Ekleme](#galeriye-yeni-fotoğraf-ekleme)
- [İletişim](#i̇letişim)
- [Geliştirici](#geliştirici)

---

## Canlı Site

Site Vercel üzerinde yayında: **[tolga-oto-boya-website.vercel.app](https://tolga-oto-boya-website.vercel.app)**

`main` dalına gönderilen her değişiklik Vercel tarafından otomatik olarak yeniden yayınlanır.

---

## Önizleme

Sitenin animasyonlarını görmek için aşağıdaki kayıtlara göz atın.

**Açılış:** Başlık yükselir, fırça darbesi çizilir, sayaçlar artar, logo kartı fareyle eğilir.

![Açılış animasyonu](docs/demo/giris.gif)

**Hizmet kartelası ve galeri filtresi:** Üzerine gelinen renk şeridi genişler; filtre değişince fotoğraflar yeni yerlerine kayar.

![Hizmet kartelası ve galeri filtresi](docs/demo/hizmetler-galeri.gif)

**Mobil:** Menü sağ üstten daire şeklinde açılır.

<p align="center"><img src="docs/demo/mobil.gif" width="300" alt="Mobil menü animasyonu"></p>

---

## Proje Hakkında

**Tolga Oto Boya**, 10 yılı aşkın deneyimiyle Aydın'da oto boya, pasta cila, boya koruma ve far temizleme hizmeti veren bir atölyedir. Bu site; hizmetleri, atölyede yapılmış gerçek işlerin fotoğraflarını, tanıtım videosunu ve iletişim kanallarını tek sayfada toplar.

- Framework veya build aracı **yoktur**: tamamı tek bir `index.html` dosyasında saf HTML, CSS ve JavaScript ile yazılmıştır.
- Telefon, tablet ve masaüstünde eksiksiz çalışır.
- Hareket azaltmayı tercih eden ziyaretçiler için (işletim sistemindeki *"hareketi azalt"* ayarı) tüm animasyonlar otomatik olarak kapanır.

---

## Tasarım Dili

Tasarım, bir boya atölyesinin kendi dünyasından ilham alır: **astar grisi** bir zemin, **şeker kırmızısı** marka rengi ve parlak vernik yüzeylerinde kayan ışık.

| Renk | Kod | Kullanıldığı yer |
|------|-----|------------------|
| Astar grisi | `#e9eaec` | Sayfa zemini |
| Açık panel | `#f7f7f8` | Hizmetler, Neden biz, kartlar |
| Grafit | `#15171a` | Metin, koyu butonlar |
| Şeker kırmızı | `#d7141f` | Marka rengi, vurgular, butonlar |
| Koyu lak | `#0e1013` | Video bölümü ve alt bilgi |
| Far ışığı | `#f2c14e` | Far temizleme kartı |

- **Yazı tipi:** [Archivo](https://fonts.google.com/specimen/Archivo) (değişken genişlik). Başlıklar genişletilmiş (%125) ve kalın, gövde metni normal genişlikte kullanılır. Tek yazı ailesi, iki farklı karakter.
- **Minimalizm:** Bol boşluk, az çizgi, büyük tipografi. Her bölümde tek bir öne çıkan öğe vardır.
- **Boya kartelası:** Hizmetler, bir boya renk kartelası gibi dört renkli şerit olarak gösterilir; seçilen şerit genişleyip ayrıntıları açar.

---

## Animasyonlar

| Animasyon | Nerede | Açıklama |
|-----------|--------|----------|
| 🖌️ **Fırça darbesi** | Giriş | Başlık satırları aşağıdan yükselir, altına kırmızı bir fırça darbesi kendini çizer |
| ✨ **Vernik parlaması** | Logo kartı, hizmet şeritleri, galeri | Boyalı yüzeyde kayan ışık efekti |
| 🧭 **3B eğim** | Logo kartı | Fare hareketine göre kart üç boyutlu olarak eğilir |
| 🔢 **Sayaçlar** | Giriş | 500+, 10+ ve %100 değerleri sıfırdan sayarak yükselir |
| 🟢 **Açık / kapalı rozeti** | Giriş | Türkiye saatine göre atölyenin o an açık olup olmadığını gösterir |
| 🎞️ **Kayan yazı bandı** | Girişin altı | Hizmet adları eğik kırmızı bantta sonsuz döngüde kayar (üzerine gelince durur) |
| 🎨 **Kartela akordeonu** | Hizmetler | Üzerine gelinen / dokunulan renk şeridi genişler, simgesi döner, ayrıntılar belirir |
| 📝 **Kelime kelime başlıklar** | Tüm bölüm başlıkları | Başlıklar kaydırınca kelime kelime aşağıdan yükselir |
| 🎭 **Maske açılışı** | Galeri, video, harita | Fotoğrafların üstündeki örtü bant gibi kalkar, fotoğraf hafifçe yakınlaşarak yerine oturur |
| 🔀 **FLIP filtre** | Galeri | Filtre değişince fotoğraflar yeni yerlerine kayarak geçer |
| 🔍 **Görüntüleyici** | Galeri | Fotoğraf büyüyerek açılır, geçişler yumuşak solma ile olur |
| ✍️ **Kendini çizen simgeler** | Neden biz, video | Çizgi simgeler ve tik işaretleri ekrana girince çizilir |
| ⭕ **İlerleme halkası** | Yukarı dön butonu | Butonun çevresindeki halka sayfanın ne kadarının okunduğunu gösterir |
| 📱 **Dairesel menü** | Mobil | Menü sağ üstten daire şeklinde açılır, bağlantılar sırayla belirir |
| 🔠 **Harf animasyonu** | Alt bilgi | Büyük "Tolga Oto Boya" yazısının harfleri üzerine gelince kırmızıya döner |

Animasyonların tamamı CSS ve tarayıcının kendi API'leri (IntersectionObserver, Web Animations) ile yazılmıştır; harici kütüphane kullanılmaz.

---

## Sayfa Turu

### 1. Giriş — `#hero`

Büyük **Tolga Oto Boya** başlığı, logo kartı, açık/kapalı rozeti ve iki eylem: **Hemen ara** (telefonda doğrudan arama başlatır) ve **Çalışmaları gör**. Altında sayaçlar ve kayan hizmet bandı yer alır.

### 2. Hizmetlerimiz — `#hizmetler`

Dört hizmet, renk kartelası şeritleri olarak gösterilir: **Oto boya** (kırmızı), **Boya koruma** (grafit), **Pasta cila** (metalik gümüş), **Far temizleme** (far ışığı sarısı). Masaüstünde üzerine gelinen şerit genişler; mobilde tüm şeritler alt alta açık durur. Klavyeyle ok tuşlarıyla gezilebilir.

![Hizmetler bölümü](docs/screenshots/03-hizmetler.jpg)

### 3. Atölyemizi tanıyın — `#video`

Atölyenin tanıtım videosu ve öne çıkan dört vaat.

![Video bölümü](docs/screenshots/02-video.jpg)

### 4. Çalışmalarımız — `#galeri`

Atölyede yapılmış gerçek işlerin fotoğrafları. Üstteki butonlarla **hizmet türüne göre filtrelenir**: Tümü, Oto boya, Pasta cila, Boya koruma, Far temizleme.

| Tüm çalışmalar | "Far temizleme" filtresi |
|:---:|:---:|
| ![Galeri](docs/screenshots/04-galeri.jpg) | ![Galeri — far temizleme](docs/screenshots/05-galeri-filtre.jpg) |

Bir fotoğrafa tıklanınca **tam ekran görüntüleyici** açılır:

- `←` / `→` butonları, klavye ok tuşları veya mobilde parmakla kaydırma ile fotoğraflar arasında geçilir (yalnızca seçili filtredekiler arasında),
- altta fotoğrafın açıklaması ve sırası (ör. `2 / 16`) görünür,
- `Esc`, `✕` butonu veya fotoğrafın dışına tıklama ile kapanır.

![Görüntüleyici](docs/screenshots/06-lightbox.jpg)

### 5. Neden Tolga Oto Boya? — `#neden-biz`

Atölyeyi öne çıkaran altı özellik: deneyim, profesyonel ekipman, renk garantisi, zamanında teslim, kaliteli malzeme ve kolay ulaşım.

![Neden biz bölümü](docs/screenshots/07-neden-biz.jpg)

### 6. Bize ulaşın — `#iletisim`

Dev boyutta, tıklanınca arama başlatan telefon numarası; adres (Google Maps yol tarifi), WhatsApp (hazır mesajla), Instagram ve çalışma saatleri. Yanında gömülü **Google Haritası** yer alır (üzerine gelince renklenir).

![İletişim bölümü](docs/screenshots/08-iletisim.jpg)

### 7. Alt bilgi

Büyük çizgisel "Tolga Oto Boya" yazısı, telif satırı (yıl otomatik güncellenir), geliştirici bağlantısı ve sosyal medya kısayolları. Sayfa kaydırıldığında sağ altta **Instagram** ve **WhatsApp**, sol altta ilerleme halkalı **Yukarı dön** butonu belirir.

![Alt bilgi](docs/screenshots/09-footer.jpg)

---

## Mobil Görünüm

Telefonda logo kartı başlığın üstüne geçer, menü tam ekran koyu bir panele dönüşür, hizmet şeritleri ve galeri tek sütuna iner.

| Giriş | Açık menü | Galeri |
|:---:|:---:|:---:|
| <img src="docs/screenshots/10-mobil-hero.jpg" width="240" alt="Mobil giriş"> | <img src="docs/screenshots/11-mobil-menu.jpg" width="240" alt="Mobil menü"> | <img src="docs/screenshots/12-mobil-galeri.jpg" width="240" alt="Mobil galeri"> |

---

## Teknolojiler

| Teknoloji | Kullanım |
|-----------|----------|
| **HTML5** | Anlamsal yapı (`header`, `main`, `section`, `figure`, `footer`), erişilebilirlik etiketleri |
| **CSS3** | Grid, Flexbox, değişkenler, `clip-path`, keyframe animasyonları, `prefers-reduced-motion` |
| **JavaScript (ES6+)** | Galeri filtresi, görüntüleyici, kartela, sayaçlar, menü |
| **IntersectionObserver** | Kaydırınca beliren öğeler, aktif menü bağlantısı |
| **Web Animations API** | Galeri filtresindeki FLIP geçişleri |
| **Google Fonts — Archivo** | Değişken genişlikli tek yazı ailesi |
| **Google Maps Embed** | Konum haritası |
| **Open Graph + Web Manifest** | Paylaşım önizlemesi, ana ekrana ekleme simgeleri |

---

## Proje Yapısı

```
TolgaOtoBoya-Website/
│
├── index.html              # Tüm site: HTML + CSS + JavaScript
├── favicon.ico             # Klasik tarayıcı simgesi (16/32/48 px)
├── site.webmanifest        # Ana ekrana ekleme bilgileri
│
├── icons/                  # Site simgeleri
│   ├── favicon.svg         # Vektörel sekme simgesi (menüdeki logo da bu)
│   ├── favicon-32x32.png
│   ├── apple-touch-icon.png   # iOS ana ekran simgesi (180 px)
│   ├── icon-192.png        # Android simgesi
│   └── icon-512.png        # Android büyük simge
│
├── images/                 # Fotoğraflar
│   ├── logo.jpg            # Giriş bölümündeki logo kartı
│   ├── og-image.jpg        # Sosyal medya paylaşım görseli (1200×630)
│   ├── video-kapak.jpg     # Video yüklenene kadar görünen kapak
│   └── galeri-*.jpeg       # Galeri fotoğrafları
│
├── videos/                 # Tanıtım videoları
│   ├── tanitim-video-2.mp4 # Ana kaynak
│   └── tanitim-video-1.mp4 # Yedek kaynak
│
├── docs/
│   ├── screenshots/        # README ekran görüntüleri
│   └── demo/               # README animasyon kayıtları (GIF)
└── tolga oto boya.txt      # İlk proje istek notları
```

---

## Kurulum

Kurulacak bağımlılık veya build adımı **yoktur**.

```bash
git clone https://github.com/MuratEfeCamoglu/TolgaOtoBoya-Website.git
```

```bash
cd TolgaOtoBoya-Website
```

Ardından `index.html` dosyasını tarayıcıda açın ya da VS Code **Live Server** eklentisiyle çalıştırın (ayarlarda port 5501). Yayındaki sürüm: **[tolga-oto-boya-website.vercel.app](https://tolga-oto-boya-website.vercel.app)**

---

## Galeriye Yeni Fotoğraf Ekleme

1. Fotoğrafı `images/` klasörüne kopyalayın (ör. `images/galeri-25.jpeg`).
2. `index.html` içinde `<div class="gallery-grid" id="gallery">` bloğuna şu kalıbı ekleyin:

```html
<figure class="gallery-item clip sheen" data-category="pasta-cila">
  <img src="images/galeri-25.jpeg" alt="Volkswagen Golf, pasta cila sonrası" loading="lazy">
  <figcaption><small>Pasta cila</small>Volkswagen Golf, pasta cila sonrası</figcaption>
</figure>
```

- `data-category`, fotoğrafın hangi filtrede görüneceğini belirler: `oto-boya`, `pasta-cila`, `boya-koruma` veya `far-temizleme`.
- `figcaption` içindeki metin fotoğrafın üzerinde ve görüntüleyicide açıklama olarak görünür; `alt` metni ekran okuyucular içindir.
- Kartı büyütmek için sınıfa `tall` (iki satır yüksek, dikey fotoğraflar için) veya `wide` (iki sütun geniş, yatay fotoğraflar için) ekleyebilirsiniz. Galeri boşlukları otomatik doldurur.

---

## İletişim

| Kanal | Bilgi |
|-------|-------|
| 🌐 **Web sitesi** | [tolga-oto-boya-website.vercel.app](https://tolga-oto-boya-website.vercel.app) |
| 📍 **Adres** | [3. Sanayi, Zeybek, 1518. Sk. No:15, 09100 Efeler / Aydın](https://maps.google.com/?q=3.+Sanayi+Zeybek+1518.+Sk.+No:15+Efeler+Aydin) |
| 📞 **Telefon** | [0505 968 85 09](tel:+905059688509) |
| 💬 **WhatsApp** | [Mesaj gönder](https://wa.me/905059688509?text=Merhaba%2C%20Tolga%20Oto%20Boya%20hakk%C4%B1nda%20bilgi%20almak%20istiyorum.) |
| 📸 **Instagram** | [@tolga.camoglu](https://www.instagram.com/tolga.camoglu) |
| 🕐 **Çalışma saatleri** | Pazartesi – Cumartesi 08:30 – 19:00 · Pazar kapalı |

---

## Geliştirici

Bu proje **[MuratEfeCamoglu](https://github.com/MuratEfeCamoglu)** tarafından geliştirilmiştir.

---

## Lisans

Bu proje özel kullanım amaçlıdır. Tüm hakları saklıdır © 2026 Tolga Oto Boya — Efeler / Aydın.
