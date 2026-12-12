# Photobooth Online

Photobooth gratis di browser dengan 70 tema, plus dua alat edit foto.

Alamat: **https://maepmalop-photobooth.biz.id/**

Dashboard jualan ada di repo terpisah: [aefs257/dashboard-jualan](https://github.com/aefs257/dashboard-jualan) (alamat: https://app.maepmalop-photobooth.biz.id/).

| Halaman | Isi |
|---|---|
| `/pernikahan/` | 10 tema pernikahan |
| `/sahabat/` | 10 tema persahabatan |
| `/keluarga/` | 10 tema keluarga |
| `/ulang-tahun/` | 10 tema ulang tahun |
| `/anak/` | 10 tema kartun anak + maskot original + stiker sendiri |
| `/lari/` | 10 tema lari & car free day + logo acara/sponsor |
| `/umroh/` | 10 tema umroh & haji (Ka'bah, Nabawi, ihram, gurun, boarding pass) + logo Elharamain Wisata |
| `/ruang-gelap/` | Preset warna film untuk foto & video |
| `/wisuda/` | Edit foto & video wisuda |

Semua halaman adalah HTML statis tanpa build. Foto diproses di perangkat pengguna, tidak ada server.

## Publikasi dengan GitHub Pages

1. Buka **Settings → Pages** di repositori ini.
2. Di **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
3. Setelah 1–2 menit, situs tersedia di `https://<username>.github.io/<nama-repo>/`.

Domain sendiri: isi **Custom domain** di halaman yang sama, lalu tambahkan record DNS `CNAME` ke `<username>.github.io` di pengelola domain.

Kamera live butuh HTTPS (GitHub Pages sudah HTTPS) dan izin kamera dari browser.
