# Oyunlar

101 Okey, Blöf, Penaltı ve Dama'ya link veren tek dosyalık menü (`index.html`). Arayüz Türkçe, build yok.
Canlı: https://oyunlar.canturkkemin.workers.dev

- Yeni oyun yayınlanınca buraya kart ekle.
- `git push` siteyi **güncellemez**; Worker `oyunlar` bilgisayardan, onayımla elle deploy edilir:
  `index.html` boş klasöre kopyalanır, `wrangler deploy --config /dev/null --name oyunlar --assets <klasör> --compatibility-date 2026-12-16`

## Çalışma şekli
- Benimle Türkçe konuş.
- Commit ve push'u yalnız ben isteyince yap.
