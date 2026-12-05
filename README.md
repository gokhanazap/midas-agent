# Midas Web Platformu — Case Study Sunum & Prototip İskeleti

Bu klasör, Midas'ın resmi web tasarım dilini (`getmidas.com` `rebrand-min.css`) temel alan **statik (sıfır bağımlılıklı)** sunum şablonunu ve WebApp prototip iskeletini içerir. Doğrudan GitHub Pages, Vercel veya Cloudflare Pages üzerinden `gokhanazap.com` altında yayınlanabilir.

## Dosya Yapısı

- `midas-tokens.css` — Midas renk paleti, `Inter` tipografi, koyu/açık tema değişkenleri ve UI bileşen token'ları.
- `index.html` — Puanlama rubriğine birebir uyumlu, yalnızca başlık ve doldurulabilir çerçevelerden oluşan 7 slaytlık sunum şablonu.
- `prototype.html` — Koyu mod (`#101114` / `#16171C`) Midas Web Platformu split-screen prototip iskeleti.

## Midas Görsel Dili Özeti

- **Tipografi:** `Inter` (`400, 500, 600, 700, 800`) — Midas'ın `MidasInter` font ailesiyle uyumlu.
- **Marka Vurgusu:** `#4959EA` (Ana İndigo), `#6D7AEE` (Hover), `#90A0FF` (Soft), `#EAE8FF` (Açık Tint).
- **Koyu Mod (Web Trader):** `#101114` (Ana Arka Plan), `#16171C` (Yüzey), `#1E2028` (Yükseltilmiş Yüzey), `#2B2A35` (Kenarlık).
- **Açık Mod (Sunum):** `#FFFFFF` (Zemin), `#F0F3F7` (Kart Yüzeyi), `#D8DDE5` (Kenarlık), `#697180` (İkincil Metin).
- **Piyasa Renkleri:** `#00C875` (Yükseliş), `#EA3943` (Düşüş).

## Sunum Kısayolları (`index.html`)

- `→` / `Space`: Sonraki slayt
- `←`: Önceki slayt
- `T`: Açık / Koyu tema geçişi
- `F`: Tam ekran

## GitHub'a Push & Yayınlama

```bash
git init
git add .
git commit -m "Midas web case presentation and prototype skeleton"
git branch -M main
git remote add origin <REPO_URL>
git push -u origin main
```

Yayın tarafında kök dizini (`/`) işaret etmeniz yeterlidir; ek build adımı gerektirmez.
