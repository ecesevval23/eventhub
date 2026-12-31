# EventHub — Teknik Açıklama Raporu

**Proje:** Etkinlik ve Bilet Yönetim Sistemi (EventHub)  
**Hazırlayan:** Ece  
**Tarih:** 31 Aralık 2026

---

## 1. Projenin Amacı ve Genel Yapısı

Bu çalışmada, görev dokümanında tanımlanan **EventHub (Etkinlik ve Bilet Yönetim Sistemi)** projesini saf HTML, CSS ve JavaScript kullanarak çok sayfalı, hızlı açılan ve arama motoru standartlarına uygun bir web sitesi olarak geliştirdim.

Görevde framework kullanılmaması (React, Bootstrap, Tailwind vb.) ve CSS ile JavaScript kodlarının olabildiğince sade ve inline tutulması istendiği için dışarıdan hiçbir kütüphane ya da hazır şablon eklemedim. Tasarım ve kullanıcı akışı tarafında ise Türkiye'de ve dünyada sık kullanılan biletleme sitelerinin (Biletinial, Bubilet, Eventbrite gibi) karmaşık olmayan, doğrudan sonuca giden sayfa düzenini referans aldım.

### Hazırlanan Sayfalar
- **Ana Sayfa (`index.html`):** Üst arama alanı, hızlı kategori kısayolları, kategoriye göre filtrelenebilen yaklaşan etkinlik kartları, favorilere ekleme, blog rehberine geçiş ve sıkça sorulan sorular.
- **Etkinlikler (`etkinlikler.html`):** Konser, Seminer, Festival ve Tiyatro sekmeleri, şehir seçimi, kelime arama, tarih/fiyat sıralaması ve "Sadece Favorilerim" görünümü. Üst menüdeki alt kategorilerden gelen `?kategori=...` parametresini doğrudan okuyarak ilgili kategoriyi açar.
- **Dinamik Etkinlik Detay (`etkinlik-detay.html`):** Kartlardan gelen `?id=...` parametresine göre ilgili etkinliğin başlığını, açıklamasını, mekanını, bilet seçeneklerini ve katılımcı yorumlarını tek bir şablon sayfa üzerinden dinamik olarak yükler. Ayrıca seçilen bilet tipi ve adede göre toplam tutarı (%5 hizmet bedeli dahil) hesaplayıp PNR kodlu bir bilet simülasyonu üretir.
- **Blog / Duyurular (`blog.html`):** Görevde istenen 5 ana başlıkta (Konser kültürü, Açık hava etkinlikleri, Kültür-sanat organizasyonları, Festival türleri, Online biletleme sistemleri) H1–H2–H3 başlık sırasıyla 8.000 kelimenin üzerinde SEO uyumlu rehber içeriği barındırır. Uzun sayfada okuma kolaylığı için sol tarafta sabit bir "İçindekiler" menüsü ekledim.
- **Kurumsal ve Yasal Sayfalar:** `hakkimizda.html` (hikâye, kullanıcı deneyimi yaklaşımı ve organizatör iş birliği), `iletisim.html`, `gizlilik-politikasi.html` ve `kvkk.html`.

Üst menüde (Header) görevde belirtilen tüm bağlantılar ve Etkinlikler altındaki 4 kategori yer alır. Alt bölümde (Footer) ise tüm menü tekrar edilmiş, telif hakkı ve yasal uyarı metni eklenmiştir.

---

## 2. Frontend Etkileşimleri ve Favori Yönetimi

Projede backend/veritabanı bulunmadığı için etkileşimli akışları tarayıcı tarafında yalın JavaScript ile simüle ettim:

- **Favorilere Ekleme (`localStorage`):** Kullanıcı herhangi bir etkinlik kartındaki veya detay sayfasındaki kalp simgesine tıkladığında o etkinliğin ID'si tarayıcının `localStorage` alanına (`eventhub_favorites`) kaydedilir. Sayfa yenilense ya da başka bir sayfaya geçilse de üst menüdeki favori sayacı ve seçili etkinlikler korunur.
- **URL Parametresiyle Dinamik Sayfa:** Etkinlik detay sayfası, `URLSearchParams` ile adres çubuğundaki `id` değerini okur. Geçersiz veya boş bir `id` ile girilirse sayfanın hata vermemesi için varsayılan ilk etkinlik gösterilir.
- **Üye Girişi Yerine Misafir Akışı:** Görev kapsamında ayrı bir kullanıcı profili veya üyelik/veritabanı sayfası istenmediği için, bilet simülasyonu ve favori takibi hesap oluşturma zorunluluğu olmadan doğrudan çalışacak şekilde kurgulandı.

---

## 3. SEO ve Yapısal Veri (Schema.org) Uygulamaları

Her sayfanın arama motorları ve sosyal medya paylaşımları tarafından doğru okunabilmesi için 8 sayfanın tamamına aşağıdaki etiketleri ayrı ayrı ekledim:
- Sayfaya özel `<title>` ve `<meta name="description">`
- Kopya URL sorununu önlemek için `<link rel="canonical">`
- Sosyal medya kartları için OpenGraph (`og:title`, `og:description`, `og:type`, `og:url`, `og:image`, `og:locale`, `og:site_name`)
- Ek olarak arama motoru tarayıcıları için `robots.txt` ve `sitemap.xml` dosyaları.

Görev tablosunda istenen 6 Schema.org türünün tamamını JSON-LD formatında ilgili sayfalara yerleştirdim:
- **`Event`:** Ana sayfa, Etkinlikler ve Etkinlik Detay sayfasında (detay sayfasında seçilen etkinliğe göre dinamik olarak güncellenir).
- **`Article`:** Blog sayfasındaki 5 ana makalenin her biri için ayrı ayrı tanımlandı.
- **`FAQPage`:** Ana sayfa ve İletişim sayfasındaki sıkça sorulan sorular için eklendi.
- **`BreadcrumbList`:** Tüm 8 sayfada sayfa hiyerarşisini göstermek için kullanıldı.
- **`Organization`:** Kurumsal ve yasal sayfalarda marka bilgilerini tanımlamak için eklendi.
- **`Review`:** Ana sayfa ve Etkinlik Detay sayfasındaki katılımcı değerlendirmeleri için eklendi.

---

## 4. Performans ve PageSpeed 95+ Yaklaşımı

Sayfaların hem masaüstünde hem mobilde hızlı açılması ve Google PageSpeed 95+ hedefini karşılaması için şu adımları uyguladım:

1. **Inline CSS ve JS:** Harici stil ve script dosyaları yerine sade inline `<style>` ve `<script>` blokları kullanarak tarayıcının sayfa çizimini bekleten ekstra ağ isteklerini kaldırdım.
2. **Sistem Fontları:** Harici font dosyası indirmek yerine cihazın kendi sistem fontlarını (`system-ui`) tercih ettim; böylece font yükleme gecikmesi yaşanmıyor.
3. **Görsel Optimizasyonu:** Etkinlik ve blog yazıları için birbirinden ayrı, içerikle uyumlu gerçek görseller `800×450` (16:9) oranında **WebP** formatına dönüştürülerek hafif boyutlarda (ortalama 50 KB) kaydedildi.
4. **Lazy Loading ve Kayma (CLS) Önleme:** İlk ekranda görünen ana görseller öncelikli (`fetchpriority="high"`), sayfanın alt kısımlarında kalan tüm görseller ise `loading="lazy"` ile yüklenecek şekilde ayarlandı. Tüm görsellere sabit `width` ve `height` değerleri verilerek yüklenme sırasında sayfa kayması engellendi.

---

## 5. Çalıştırma

Proje ek bir kurulum veya derleme adımı gerektirmez. `index.html` dosyasını doğrudan tarayıcıda açarak ya da klasör içinde basit bir yerel sunucu (`python -m http.server 8000`) başlatarak tüm sayfaları ve etkileşimleri test edebilirsiniz.
