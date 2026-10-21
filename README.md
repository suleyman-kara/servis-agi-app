<p align="center"><img src="docs/banner.png" alt="Servis Ağı: Servisini bul, teklifler sana gelsin." width="100%"></p>

# Servis Ağı

İstanbul'da **okul, personel ve tek seferlik servis** arayanlarla servisçileri buluşturan teklif platformu.
Talebini yazarsın, bölgendeki servisçiler aylık fiyat teklifi verir; karşılaştırır, sana uyanı seçersin.

**[⬇ Android uygulamasını indir](https://github.com/suleyman-kara/servis-agi-app/releases/latest/download/servis-agi.apk)** ·
[Web'den kullan](https://servis-agi-panel.pages.dev) ·
[Tanıtım sitesi](https://servis-agi.pages.dev) ·
[Tüm sürümler](https://github.com/suleyman-kara/servis-agi-app/releases)

> Test sürümüdür; Google Play'de değildir. Kurulum adımları [aşağıda](#kurulum-android).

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
1. Çalıştığı ilçeleri ve araçlarını ekler; ruhsat ve sigorta belgelerini yükler.
2. Belgeler incelenince araç teklif verebilir hale gelir, profilde **"Doğrulanmış"** rozeti görünür.
3. Bölgesindeki açık taleplere teklif verir; boş saatleri için ilan açabilir.

Tek hesapla iki taraf da kullanılır: müşteri ve servisçi arayüzü arasında Hesabım'dan geçilir.

## Öne çıkanlar
- **Canlı güncelleme:** Yeni teklif ve talepler sayfa yenilemeden gelir.
- **Belge incelemesi:** Bitiş tarihi takibi; süresi geçen belge aracı otomatik olarak tekliften çıkarır.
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
| CI / CD | GitHub Actions: her değişiklikte testler; birleşince web yayını, veritabanı migration'ı ve APK derlemesi otomatik |

Kaynak kod herkese açık değildir.

## Kurulum (Android)
1. Telefonundan **[servis-agi.apk](https://github.com/suleyman-kara/servis-agi-app/releases/latest/download/servis-agi.apk)** dosyasını indir.
2. Dosyayı aç. İstenirse **"Bilinmeyen kaynaklardan yüklemeye izin ver"** seçeneğini aç.
3. **Yükle.** Play Protect uyarı verirse "Yine de yükle" seç.

Yeni sürümler eskisinin üzerine kurulur, verilerin silinmez.

> **0.8.0'dan önceki bir test sürümünü kurduysan:** Uygulama yeni bir imza anahtarıyla imzalanıyor. Eski uygulamayı bir kez **kaldırıp** yeni sürümü kur. Hesabın ve verilerin sunucuda olduğu için kaybolmaz.

## Durum ve iletişim
Proje test aşamasında, İstanbul'da hizmet veriyor.

Geri bildirim ve iletişim: **suleymankara600@gmail.com** (uygulamada Hesabım → Geri bildirim gönder).

---
© 2026 Servis Ağı. Tüm hakları saklıdır.
