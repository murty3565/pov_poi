# NZ Climb — Aotearoa Rock Climbing Guide 🧗

Yeni Zelanda'nın en iyi kaya tırmanışı bölgeleri için mobil öncelikli, çevrimdışı çalışan bir rehber uygulaması (PWA — Progressive Web App).

## Özellikler

- **12 seçkin tırmanış bölgesi** — Castle Hill, Paynes Ford, Wanaka, Charleston, Wharepapa South, Whanganui Bay ve daha fazlası; her bölgede klasik rotalar, kaya tipi, sezon ve yaklaşım bilgisi
- **Arama ve filtreleme** — disiplin (sport / trad / boulder / alpine) ve ada (Kuzey / Güney) bazında
- **İnteraktif NZ haritası** — pinlere dokunarak bölge rehberini aç
- **Grade dönüşüm tabloları** — Ewbank (NZ) ↔ Fransız ↔ YDS ve V-scale ↔ Font
- **Favoriler** — yıldızladığın bölgeler cihazda saklanır (localStorage)
- **Çevrimdışı destek** — service worker ile tüm uygulama önbelleğe alınır
- **Telefona kurulabilir** — manifest sayesinde "Ana ekrana ekle" ile native uygulama gibi çalışır

## Çalıştırma

Derleme adımı yok; statik dosyalar. Herhangi bir statik sunucu yeterli:

```bash
python3 -m http.server 8080
# http://localhost:8080 adresini telefonda/tarayıcıda aç
```

> Service worker (çevrimdışı mod) yalnızca HTTPS veya localhost üzerinde etkinleşir.

## Dosyalar

| Dosya | Açıklama |
|---|---|
| `index.html` | Uygulamanın tamamı (UI, veri, mantık) |
| `manifest.json` | PWA manifesti (kurulabilirlik) |
| `sw.js` | Service worker (çevrimdışı önbellek) |
| `icon.svg` | Uygulama ikonu |

## Not

Rota ve erişim bilgileri seçilmiş örneklerdir; tırmanmadan önce güncel bilgiyi [climbnz.org.nz](https://climbnz.org.nz) veya yerel rehber kitaplardan doğrulayın.
