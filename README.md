# Kaptan Pilot: harita verisi

"Kaptan Pilot" adlı Android oyununun harita verisi. Oyun bu dosyaları ilk açılışta kendisi indirir; elle indirmen gerekmez.

Bu dalda yalnızca harita ve görüntü verisi vardır, oyun kodu yoktur.

| Klasör | İçerik |
|---|---|
| `v1/ist` | İstanbul Havalimanı ve çevresi: uydu görüntüsü karoları, binalar, arazi yüksekliği |
| `v1/ayt` | Antalya Havalimanı ve çevresi |
| `v1/yol` | İki kent arasındaki uçuş yolu |

`kNN.pak` biçimi: `ISTP` imzası, sürüm, karo sayısı, başlık boyu, ardından `[anahtar u32, boy u32, konum u64]` dizini ve zstd ile sıkıştırılmış karolar.

Kaynaklar ve lisanslar için [LISANSLAR.md](LISANSLAR.md) dosyasına bak.
