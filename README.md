<p align="center"><img src="docs/banner.png" alt="Servis Ağı: Servisini bul, teklifler sana gelsin." width="100%"></p>

# Servis Ağı

İstanbul'da **okul, personel ve tek seferlik servis** arayanlarla servisçileri buluşturan teklif platformu.
Talebini yazarsın, bölgendeki servisçiler aylık fiyat teklifi verir; karşılaştırır, sana uyanı seçersin.

**[Android: Google Play'den indir](https://play.google.com/store/apps/details?id=com.servisagi.app)** ·
**[iPhone: App Store'dan indir](https://apps.apple.com/tr/app/servis-a%C4%9F%C4%B1/id6837964022)** ·
[Web'den kullan](https://panel.servisagi.app) ·
[Tanıtım sitesi](https://servisagi.app)

> Uygulama **Google Play**'de ve **App Store**'da (Türkiye). Bilgisayardan [web'den kullanabilirsin](https://panel.servisagi.app).

## Ekranlar

| Taleplerim | Gelen teklifler | Yeni talep | İşler (servisçi) | Araçlarım (servisçi) |
|:-:|:-:|:-:|:-:|:-:|
| <img src="docs/screens/1-taleplerim.webp" width="180" alt="Taleplerim: aktif ve geçmiş talepler, teklif sayısı ve en düşük fiyat"> | <img src="docs/screens/2-teklifler.webp" width="180" alt="Teklifler: servisçi profili, araç bilgisi ve aylık fiyat"> | <img src="docs/screens/3-yeni-talep.webp" width="180" alt="Yeni talep: okul, personel veya özel servis"> | <img src="docs/screens/4-isler.webp" width="180" alt="İşler: servisçinin bölgesindeki açık talepler"> | <img src="docs/screens/5-araclarim.webp" width="180" alt="Araçlarım: araç ve belge onayı"> |

_Ekranlar örnek verilerle hazırlanmıştır._

## Nasıl çalışır

**Servis arayan (veli, şirket, okul)**
1. Okul, personel veya tek seferlik servis talebi oluşturur; kişi sayısını, güzergahı ve saatleri yazar.
2. Bölgedeki servisçilerden **kapalı teklifler** gelir; servisçiler birbirinin fiyatını görmez.
3. Teklifleri araç bilgisi ve servisçi profiliyle karşılaştırır, birini seçer. Telefon numarası yalnızca seçilen servisçiyle paylaşılır.

**Servisçi (şoför, taşımacı)**
1. Çalıştığı ilçeleri ve araçlarını ekler; şoför ve araç belgelerini (şoför kartı, ehliyet, adli sicil kaydı, araç ruhsatı) yükler.
2. Belgeler incelenince araç teklif verebilir hale gelir, profilde **"Doğrulanmış"** rozeti görünür.
3. Bölgesindeki açık taleplere teklif verir; boş saatleri için ilan açabilir. Eşleşince karşı tarafla uygulama içinden yazışır.

Tek hesapla iki taraf da kullanılır: müşteri ve servisçi arayüzü arasında Hesabım'dan geçilir.

## Öne çıkanlar
- **Canlı güncelleme:** Yeni teklif ve talepler sayfa yenilemeden gelir.
- **Belge incelemesi:** Belgeler ekibimizce tek tek incelenir (en geç 24 saat); onaylı servisçiler "Doğrulanmış" rozeti alır.
- **Teklif karşılaştırma:** Fiyata, puana veya yeniliğe göre sıralama; "En uygun fiyat", "En yüksek puan" rozetleri.
- **Mesajlaşma ve değerlendirme:** Eşleşen taraflar yazışır, iş sonunda puan ve yorum bırakır; şikâyet ve engelleme var.
- **Gizlilik:** KVKK aydınlatma metni, açık rıza ve hesap silme. Kişisel belgeler yalnızca sahibi ve yönetici tarafından görülür.
- **Yönetim paneli:** Belge onayı, eşleşme oranı, ilçe bazında arz / talep açıkları.
- **Koyu tema:** Servisçi arayüzü koyu, müşteri arayüzü açık tema.

## Teknoloji

| Katman | Kullanılan |
|---|---|
| Mobil | Expo / React Native, Expo Router, React Query |
| Web paneli ve tanıtım sitesi | React, Vite, Tailwind CSS (Cloudflare Pages) |
| Arka uç | Supabase: PostgreSQL, satır düzeyi güvenlik (RLS), RPC fonksiyonları, Storage, Realtime |
| İş kuralları | Veritabanında: kısıtlar, trigger'lar ve atomik fonksiyonlar. Uygulamalar yalnızca bunları çağırır. |
| Test | Veritabanı kural testleri (Postgres), uçtan uca senaryo testleri, web (Vitest) ve mobil (Jest) testleri |
| CI / CD | GitHub Actions: her değişiklikte testler; birleşince web yayını ve veritabanı migration'ı otomatik; mağaza derlemeleri (Google Play paketi, EAS ile iOS) |

Kaynak kod herkese açık değildir.

## Eski Android test sürümleri
Bu depodaki [sürümler](https://github.com/suleyman-kara/servis-agi-app/releases) mağaza öncesi test APK'larıdır
(son: 1.0.0, 07.12.2026) ve artık güncellenmiyor. Android uygulaması Google Play'e geçti.

## Durum ve iletişim
İstanbul'da hizmet veriyor. Android uygulaması Google Play'de, iPhone uygulaması App Store'da.

Geri bildirim ve iletişim: **destek@servisagi.app** (uygulamada Hesabım → Geri bildirim gönder).

---
© 2026 Servis Ağı. Tüm hakları saklıdır.
