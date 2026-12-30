# uzay-veri

"Samanyolu Yolcusu" adlı Android oyununun yüksek kaliteli doku paketleri. Oyun bu dosyaları kendi içinden indirir ve açar; elle indirmen gerekmez.

Bu depoda yalnızca doku ve yükseklik verisi vardır, oyun kodu yoktur.

`paketNN.uzp` biçimi: `UZP1` imzası, uint32 başlık boyu, JSON dosya listesi `[[ad, boy], …]`, ardından dosyalar arka arkaya. Her `.dok` dosyası `DOK1` imzası, uint32 başlık boyu, JSON başlık ve zstd ile sıkıştırılmış doku katmanlarından oluşur.

Kaynaklar ve lisanslar için [LISANSLAR.md](LISANSLAR.md) dosyasına bak.
