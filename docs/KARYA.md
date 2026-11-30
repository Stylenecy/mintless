# Karya: Mintless

Diperbarui 1 Des 2026. Path relatif dari akar repo. Berkas diperiksa dengan `ls docs` dan `curl -sI` pada 1 Des 2026.

## 1. Versi final

| Berkas atau URL | Format | Ukuran atau durasi | Tanggal | Catatan |
|---|---|---|---|---|
| https://mintless-island.vercel.app | game web, satu berkas HTML (hasil `npm run bundle`) | 989 KB | 14 Nov 2026 (HEAD live identik dengan build `c938928`, dicek 1 Des 2026) | versi yang dibuka juri |
| https://mintless-island.vercel.app/mintless-demo.mp4 | MP4, 1280x720, AAC 48 kHz | 65,4 detik, 22.990.377 byte | 14 Nov 2026 | video demo yang dikirim ke panitia; hanya disajikan dari situs, tidak ada di git |
| `docs/demo.mp4` | MP4, 720x406 | 17,1 detik, 1,4 MB | 5 Nov 2026 (commit terakhir) | klip pendek di repo; dipakai sebagai bukti minimum |
| `docs/demo.gif` | GIF | 2,7 MB | 5 Nov 2026 (commit terakhir) | tampil di README: pagi tagihan saat uang berpindah, lalu enam detik bermain |
| `docs/screenshot.jpg` | JPEG, 800x729 | 62 KB | 5 Nov 2026 (commit terakhir) | tangkapan layar desa di README |

## 2. Versi lain yang disimpan

| Berkas | Bedanya dengan final |
|---|---|
| `web/2d/` | Game kota samping piksel (3 Nov 2026) |
| `web/v4/` | Pulau blok 3D (5 Nov 2026), sebelum pulau lembut yang jadi final |
| `web/lab.html` (live: `/lab.html`) | Halaman lab: aturan, saklar "bagaimana kalau", dan bukti chain; bukan game |

## 3. Aset sumber

| Aset | Letak | Asal dan hak pakai |
|---|---|---|
| Medan, tokoh 3D, barang, musik, suara | `web/island3d.js`, `web/people.js`, `web/kit.js`, `web/audio.js` | dibuat dengan kode oleh tim; `web/audio.js` didrafkan alat pengodean AI lalu ditinjau (disebut di README) |
| Kartu ikan dan dua potret | `web/art.js` (sumber gambar di luar repo) | dibuat dengan generator gambar dari prompt tim sendiri (disebut di README) |
| Three.js r160 | `web/vendor/three.module.min.js`, lisensi `web/vendor/three-LICENSE.txt` | pustaka pihak ketiga berlisensi MIT |
| Huruf | Google Fonts (Lilita One, Baloo 2, Fraunces, Nunito, JetBrains Mono) | dimuat dari layanan Google Fonts |
| Sumber video 65 detik (skrip perekam dan penyusun, musik dari kode) | di luar repo, di arsip pemilik | `? — tanya Dex`: dimasukkan ke repo atau tidak |
