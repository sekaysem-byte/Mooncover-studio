# Mooncover AI Studio

Mooncover Trendyol mağazası için ürün inceleme ve satış analizi paneli. iPhone Safari'de **Paylaş → Ana Ekrana Ekle** ile uygulama gibi çalışır.

**Canlı:** https://sekaysem-byte.github.io/Mooncover-studio/

## Ne yapar
- 9 ürün için kanıt / varsayım / veri bekleniyor ayrımlı inceleme (kaynak: kamuya açık Trendyol sayfaları, 26.11.2026)
- 7 aksiyon kartı (durum + not)
- Rakip kıyası (kaynak linki ve tarih olmadan kıyas yapılmaz)
- Manuel satış analizi: dönüşüm, iade oranı, tahmini katkı, reklam getirisi; eksik/tutarsız veride hesap yapılmaz
- Haftalık trend ve ürün sıralaması (kazandıran, zarar ettiren, iadesi yükselen, dönüşümü düşen)
- JSON yedek al / geri yükle, çevrimdışı açılış

## Veri
Satış, rakip, görev ve notlar **yalnız kullanıcının tarayıcısında** (localStorage) tutulur. Sunucu, hesap, API bağlantısı yoktur; sayfa dışarı veri göndermez. Bu depoya müşteri verisi konmaz.

## Yapı
Bağımlılıksız statik dosyalar: `index.html`, `manifest.webmanifest`, `sw.js`, ikonlar. Derleme gerekmez.

Görev kaydı: sekaysem-byte/Radar_Fusion #120 · Geliştiren: Klod Baba (Claude)
