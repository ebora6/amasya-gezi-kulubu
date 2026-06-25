# Amasya Gezi Kulübü — Çok Yakında

Instagram bio'ya konacak basit "çok yakında" (coming soon) açılış sayfası.
Tek dosyalık statik site — `index.html`. Çerçeve/build yok, doğrudan açılır.

## Yapı
```
amasya-gezi-kulubu/
├─ index.html          → tüm sayfa (HTML + CSS + JS tek dosyada)
└─ assets/
   ├─ logo.png           → ekranda görünen logo
   ├─ og-image.png       → link paylaşılınca çıkan görsel
   ├─ favicon.png        → sekme ikonu
   └─ apple-touch-icon.png
```

## İçerik
Sayfa tamamen statik; metinler doğrudan `index.html` içinde:
- Başlık: **ÇOK YAKINDA**
- Çipler: **TUR · GEZİ · ETKİNLİK**
- Footer: **Amasya, Türkiye**

Değiştirmek istediğin yazıyı `index.html` içinde bulup düzenlemen yeterli.
Logoyu değiştireceksen `assets/logo.png` (ekranda görünen, şeffaf zeminli) dosyasını
yenisiyle değiştir.

## Yerelde önizleme
```
cd amasya-gezi-kulubu
python3 -m http.server 8000
# tarayıcıda:  http://localhost:8000
```

## Yayına alma (Vercel)
GitHub'a yüklendikten sonra Vercel'de **Add New → Project** ile bu repo seçilir.
Framework: **Other**, build komutu yok — Vercel `index.html`'i kökten servis eder.
Domain için Vercel → Project → Settings → Domains'e GoDaddy alan adı eklenir.
