# 518 km — Yağmur için 💫

İzmir (Ata) ile Zonguldak (Yağmur) arasındaki mesafeyi konu alan, yıldızlı gece temalı sürpriz site.
Tek dosya: `index.html` (harici bağımlılık yok, sadece Google Fonts).

## İçindekiler / akış
1. **Açılış** — İki şehir, isimler ve `518 km` sayaç animasyonu.
2. **Yolculuk** — Kaydırdıkça iki yıldız arasında ışık çizgisi çizilir (scroll'a bağlı).
3. **Fısıltı** — Kısa satırlar kelime kelime bulanıktan nete açılır.
4. **Birleşme** — İki ışık merkeze gelir, çarpışıp tek ışık olur.
5. **Final** — Işık parçacıkları bir kalbe dönüşür + isimlerle kapanış.

## Yerelde açmak
`index.html` dosyasına çift tıkla — tarayıcıda direkt açılır.

## Vercel'e yayınlamak

### Yol 1 — Sürükle-bırak (en kolay)
1. https://vercel.com adresine giriş yap.
2. **Add New → Project → Deploy** kısmında bu klasörü sürükle-bırak,
   ya da https://vercel.com/new sayfasına klasörü bırak.
3. Build ayarı sormazsa "Other / Static" seç, **Deploy**'a bas. Hazır.

### Yol 2 — Vercel CLI
```bash
npm i -g vercel        # ilk seferde
cd "bu klasör"
vercel                 # önizleme linki
vercel --prod          # canlı (production) link
```

> Not: Bu statik bir sitedir; build adımı veya framework gerektirmez.
