# Workflow: Mintless

Diperbarui 1 Des 2026. Perintah di bawah sama dengan tabel di `AGENTS.md` bagian 3. Semua uji dijalankan 1 Des 2026 di Windows 11 dengan Node v24.21.0, npm 11.19.0, pada salinan bersih `git archive HEAD` (HEAD `c938928`), kecuali yang ditulis lain.

## 1. Prasyarat

| Alat | Versi | Sumber |
|---|---|---|
| Node.js | 24 (versi CI); `package.json` menulis `>=20` tetapi hanya 24 yang diuji | `.github/workflows/ci.yml`, uji 1 Des 2026 |
| npm | ikut Node (11.19.0 saat diuji) | dipakai saat diuji |
| Rust dan target `wasm32-unknown-unknown` | hanya untuk kontrak; toolchain lokal 1 Des 2026: cargo 1.99.1, rustc 1.99.1 | `contract/Cargo.toml`, `rustup target list --installed` |
| `gitleaks` | 8.30.1 saat diuji, untuk cek sebelum push | dipakai saat diuji |
| `near-api-js` 7.4.0 | hanya untuk `npm run deploy:testnet`; dipasang oleh `npm --prefix tools install` | `tools/package.json` |

Akun atau akses: tidak perlu akun untuk menjalankan game, tes, `proof`, dan `verify:chain` (hanya baca). Untuk menayangkan situs perlu akun Vercel pemilik. Untuk `deploy:testnet` perlu akses ke helper akun testnet NEAR (akun sekali pakai, tanpa kunci pribadi pemilik).

## 2. Setup dari nol

Tidak ada dependensi npm untuk game, tes, dan skrip bukti (Three.js sudah disalin di `web/vendor/`).

```bash
git clone https://github.com/Stylenexy/mintless.git
cd mintless
node -v          # harus v24 untuk meniru CI
```

Untuk alat deploy kontrak (opsional): `npm --prefix tools install`.

## 3. Jalankan lokal

```bash
npm start
```

`npm start` menjalankan `node scripts/serve.js` di `127.0.0.1:5173` (ganti dengan env var `PORT`). Buka http://localhost:5173/ (dialihkan ke `/web/`). Hasil yang diharapkan: layar judul dengan tombol Play. Halaman lab: http://localhost:5173/web/lab.html. Tautan pintas untuk juri: `/web/?demo` memunculkan "Jump to the storm". Matikan server dengan Ctrl+C; jangan biarkan menyala di latar.

Salinan satu berkas tanpa server: `npm run bundle` menulis `dist/mintless.html` (sekitar 989 KB) dan `dist/mintless-lab.html` (sekitar 51 KB); buka langsung di browser.

## 4. Uji

| Lapis | Perintah atau langkah | Status uji |
|---|---|---|
| Satu perintah juri | `npm run judge` (= `npm test && npm run proof && npm run verify:chain`) | teruji 1 Des 2026: kode keluar 0, 5,5 detik; `pass 70`, 500/500, tiga `PASS` |
| Unit dan simulasi (JS) | `npm test` (`node --test`, 11 berkas di `test/`) | teruji 1 Des 2026: `pass 70`, `fail 0`, sekitar 2,4 detik |
| Bukti statistik | `npm run proof` | teruji 1 Des 2026: garam jadi uang 500/500, median hari 3, paling lambat 11; kain menggantikan 500/500, median 3, paling lambat 6; kebutuhan terpenuhi 30 hari: barter murni 0, dengan uang 464 |
| Bukti chain (baca saja) | `npm run verify:chain` | teruji 1 Des 2026: tiga `PASS` (0 kunci, hash aturan `fb68e3e54080e0b7…`, fingerprint hari 30 `172d8ea0`, uang kain) |
| Server lokal | `npm start` lalu `curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:5173/web/` | teruji 1 Des 2026 di port 5199: `/` 302 ke `/web/`, `/web/` 200, `/web/lab.html` 200, `/web/?demo` 200; server dimatikan |
| Build satu berkas | `npm run bundle` | teruji 1 Des 2026: 989 KB dan 51 KB, berkas ke `dist/` (tidak dilacak git) |
| Tes kontrak (Rust) | `npm run test:contract` | gagal dijalankan di laptop pemilik: kebijakan Application Control memblokir skrip build `serde_core` (os error 4551), lihat BUG-01. Diuji lewat CI: run `43627965388` di main hijau |
| Build kontrak | `npm run build:contract` | gagal dengan penyebab sama (BUG-01); diuji lewat CI |
| Cek wasm di host tiruan | `npm run check:wasm` (butuh `build:contract` dulu) | belum dijalankan lokal (wasm tidak terbangun); diuji lewat CI |
| Deploy testnet | `npm run deploy:testnet` | dari `package.json`, belum dijalankan. Membuat akun testnet baru, memakai seed 7, dan sebagai efek samping MENIMPA `web/chain.json` (alamat kontrak baru, `helper`, `play`) dan `tools/chain-report.txt`; jangan jalankan tanpa izin pemilik (ITM-07) |
| E2E manual | Buka tautan live, tekan Play, pancing, tukar, bayar tiga sampai empat bagian kapal, cek di layar 360 px | catatan uji browser bertanggal 10 dan 14 Nov 2026 di catatan kerja projek; belum diulang 1 Des 2026 |

## 5. Cabang dan commit

- Cabang utama: `main`. Hanya `main` yang didukung (`SECURITY.md`).
- Cabang kerja: satu cabang per perubahan, digabung ke `main` lewat pull request; basis PR selalu `main` dan jangan ditumpuk. Contoh yang sudah terjadi: PR #1 (revisi README) digabung 15 Nov 2026.
- Judul commit: `ITM-xx: apa yang berubah` (riwayat lama memakai `SPK-xx:` atau kalimat biasa); badan: kenapa + bukti.
- Identitas: `Stylenexy <335611836+Stylenexy@users.noreply.github.com>`, tanpa trailer alat AI.
- Akhir baris berkas: LF (`.gitattributes`: `* text=auto eol=lf`). Berkas `.png` dan `.wasm` biner.

## 6. Rilis dan deploy

- Repo: https://github.com/Stylenexy/mintless (publik, lisensi MIT, cabang `main`).
- CI: `.github/workflows/ci.yml` jalan pada setiap push ke `main` dan pull request. Pekerjaan `game`: `npm test`, `npm run proof` (Node 24, ubuntu-latest). Pekerjaan `contract`: target wasm, `npm run test:contract`, `npm run build:contract`, `npm run check:wasm`. CI tidak menjalankan `verify:chain`.
- Situs: https://mintless-island.vercel.app (proyek Vercel `mintless-island`). Isinya identik byte demi byte dengan hasil `npm run bundle` dari HEAD (sha256 `ead8537721fc7dd8…`, dicek 1 Des 2026), dengan halaman lab di `/lab.html` dan video 65 detik di `/mintless-demo.mp4`. Cara dan folder deploy tidak ada di repo: `? — tanya Dex`.
- Aturan push: dorongan ke GitHub dilakukan pemilik lewat antrean rilis (akun GitHub dijaga dari rentetan operasi). Tanpa jalur itu: commit lokal saja.
- Deploy produksi (Vercel, kontrak testnet baru): hanya sesudah pemilik mengizinkan. Pratinjau boleh kapan saja.
- Kontrak yang tayang: `mintless-mvznw81o.testnet`. Kontrak itu dibangun dari commit "NEAR contract: town runs on-chain" (3 Nov 2026) dan tidak punya metode `build`. Mengganti kontrak berarti kunci terakhir dihapus lagi dan `web/chain.json`, README, serta `CLAIMS.md` diperbarui (lihat ITM-07).

## 7. Cek sebelum push

Dari akar repo (Git Bash):

```bash
npm run judge                                              # exit 0, pass 70, 500/500, tiga PASS
gitleaks git --redact=100 --no-banner .                    # 0 temuan baru (satu temuan palsu lama: web/daily.js, nama kunci localStorage)
git ls-files | grep -E '(^|/)\.env($|\.)|(^|/)\.keys/'     # kosong
git ls-files -z | xargs -0 du -k | sort -rn | head -3      # tidak ada berkas > 50 MB (terbesar 2,6 MB)
git log -5 --format='%an <%ae>%n%B' | grep -iE '^co-authored-by:|generated with \['   # kosong
```

Tambahan khusus projek: CI di GitHub harus hijau untuk kedua pekerjaan sebelum menyebut sesuatu "teruji" tentang kontrak, karena `cargo` tidak bisa jalan di laptop pemilik.

## 8. Cara memverifikasi hasil

| Yang dicek | Perintah | Diharapkan | Hasil terakhir |
|---|---|---|---|
| Situs live | `curl -sI https://mintless-island.vercel.app \| head -1` | `200` | 200 (1 Des 2026) |
| Tautan pintas juri | `curl -sI "https://mintless-island.vercel.app/?demo" \| head -1` | `200` | 200 (1 Des 2026) |
| Halaman lab live | `curl -sI https://mintless-island.vercel.app/lab.html \| head -1` | `200` | 200 (1 Des 2026) |
| Video demo | `curl -sI https://mintless-island.vercel.app/mintless-demo.mp4 \| head -1` | `200` | 200, 22.990.377 byte (1 Des 2026) |
| Situs live sama dengan build HEAD | `curl -s https://mintless-island.vercel.app/ \| sha256sum` dan `sha256sum dist/mintless.html` sesudah `npm run bundle` | dua hash sama | sama, `ead8537721fc7dd8…` (1 Des 2026) |
| Repo publik | `curl -sI https://github.com/Stylenexy/mintless \| head -1` | `200` | 200 (1 Des 2026) |
| Repo pendamping (RSVPay) | `curl -sI https://github.com/Stylenexy/rsvpay \| head -1` dan `curl -sI https://rsvpay.vercel.app \| head -1` | `200` | 200 dan 200 (1 Des 2026) |
| CI main | `gh run list -R Stylenexy/mintless -L 1` | `[ok] CI` | `[ok] CI [43627965388]` (1 Des 2026) |
| Kontrak di chain | `npm run verify:chain` | tiga `PASS` | tiga `PASS` (1 Des 2026) |
| Penjelajah blok | `curl -sI https://testnet.nearblocks.io/address/mintless-mvznw81o.testnet \| head -1` | tidak diharapkan 200 dari curl | 403 (perlindungan bot, 1 Des 2026); buka di browser |

## 9. Masalah yang sudah dikenal

| Gejala | Penyebab | Jalan keluar |
|---|---|---|
| `cargo test` atau `cargo build` gagal dengan "An Application Control policy has blocked this file (os error 4551)" | Smart App Control Windows di laptop pemilik memblokir exe hasil build (skrip build `serde_core`, `aws-lc-rs`) | Pakai CI GitHub, atau mesin lain. Di Windows lain juga set `AWS_LC_SYS_PREBUILT_NASM=1` (BUG-01) |
| `npm run verify:chain` mencetak `SKIPPED` dan tetap keluar kode 0 | RPC tidak terjangkau; skrip sengaja tidak gagal | Hitung baris `PASS`: harus tiga. Atau pakai `npm run verify:chain -- --strict` (kode 1 bila RPC tak terjangkau, ITM-06) |
| `curl` ke nearblocks menjawab 403 | Penjelajah blok menolak klien otomatis | Buka di browser; abaikan untuk uji skrip |
| `/web/lab.html` di situs live 404 | Situs live menyajikan hasil bundle, bukan struktur folder | Pakai `/lab.html` di situs live; `/web/lab.html` hanya untuk `npm start` |
| `npm` diblokir di PowerShell (`npm.ps1`) | Kebijakan eksekusi PowerShell | Pakai `npm.cmd`, atau Git Bash |
| Game menyala di latar membuat laptop panas | Render 3D terus berjalan | Tutup tab dan matikan `npm start` setelah uji |
