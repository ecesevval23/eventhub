# EventHub — Etkinlik ve Bilet Yönetim Sistemi

Frameworksüz, performans ve SEO odaklı çok sayfalı etkinlik keşif ve online biletleme arayüzü.

## Proje Kapsamı ve Sayfalar

Proje, hiçbir harici CSS/JS kütüphanesi veya framework (React, Bootstrap, Tailwind vb.) kullanılmadan, saf **HTML5**, sade **inline CSS** ve **inline JavaScript** ile geliştirilmiştir.

| Sayfa | Dosya | Öne Çıkan Özellikler |
| :--- | :--- | :--- |
| Ana Sayfa | `index.html` | Yaklaşan etkinlikler, hızlı kategori filtresi, favori ekleme, SSS (`FAQPage`, `Organization`, `Event`, `BreadcrumbList`, `Review`) |
| Etkinlikler | `etkinlikler.html` | Kategori sekmeleri (`?kategori=...`), şehir ve arama filtresi, sıralama, "Sadece Favorilerim" görünümü (`ItemList`, `Event`, `BreadcrumbList`) |
| Dinamik Etkinlik Detay | `etkinlik-detay.html` | URL parametresi (`?id=...`) ile dinamik içerik, bilet kategorisi & adet seçimi, PNR üretimli bilet simülasyonu, katılımcı yorumları, dinamik JSON-LD (`Event`, `Review`, `BreadcrumbList`) |
| Blog / Duyurular | `blog.html` | 5 ana başlıkta H1–H2–H3 hiyerarşisine sahip **8.000+ kelimelik** SEO uyumlu rehber içerik (`Article`, `BreadcrumbList`) |
| Hakkımızda | `hakkimizda.html` | Misyon, performans yaklaşımı ve kurumsal bilgiler (`Organization`, `BreadcrumbList`) |
| İletişim | `iletisim.html` | Doğrulamalı iletişim formu, ofis bilgileri (`Organization`, `FAQPage`, `BreadcrumbList`) |
| Gizlilik Politikası | `gizlilik-politikasi.html` | Çerez ve `localStorage` gizlilik ilkeleri (`Organization`, `BreadcrumbList`) |
| KVKK Aydınlatma Metni | `kvkk.html` | 6698 sayılı KVKK kapsamında aydınlatma metni (`Organization`, `BreadcrumbList`) |

## Performans ve SEO Kararları

- **Google PageSpeed 95+ Hedefi:** Harici render-blocking CSS/JS dosyası ve harici web fontu kullanılmamış; sistem font yığını, inline stil/script ve sıkıştırılmış `.webp` görseller tercih edilmiştir.
- **Lazy Loading ve CLS Önleme:** Tüm görsellerde açık `width` ve `height` nitelikleri tanımlanmış, ekran altı (below-the-fold) görsellere `loading="lazy"` uygulanmıştır.
- **Yapısal Veri (Schema.org):** `Event`, `Article`, `FAQPage`, `BreadcrumbList`, `Organization` ve `Review` şemalarının tamamı JSON-LD formatında entegre edilmiştir.
- **Meta Etiketleri:** Tüm sayfalarda benzersiz `<title>`, `meta description`, `canonical` URL ve OpenGraph (`og:*`) etiketleri yer alır.

## Yerel Çalıştırma

Herhangi bir derleme (build) adımı gerekmez. `index.html` dosyasını doğrudan tarayıcıda açabilir veya yerel bir statik sunucuyla başlatabilirsiniz:

```bash
python -m http.server 8000
```

Ardından `http://localhost:8000` adresini ziyaret edebilirsiniz.
