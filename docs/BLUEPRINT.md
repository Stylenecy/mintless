# Blueprint: Mintless

Diperbarui 1 Des 2026. Nomor `ITM`, `SPK`, `BUG` tidak pernah dipakai ulang; yang batal diberi status `BLOCKED` + alasan. Nomor, judul, dan status ITM dan SPK sama dengan catatan kerja privat pemilik (ITM-01 sampai ITM-09, SPK-01 sampai SPK-11; disamakan 1 Des 2026). Satu beda yang disengaja: judul SPK-08 di catatan privat menyebut nama alat AI penguji; di sini disamarkan. Semua perintah di bawah dijalankan dari akar repo di Git Bash.

## 1. Posisi sekarang

MVP 1: Belum (65%), dicek 1 Des 2026. 4 dari 6 fitur PASS = 66%, dibulatkan ke bawah ke kelipatan 5. G1 gagal di F-05 (Dex belum tercatat memainkan build akhir dan bilang seru) dan F-06 (juri bayangan terakhir REVISI 7,1 dari 10, belum 8,0); G2 lulus (situs 200 dan `npm run judge` hijau); G3 lulus (repo publik MIT, alat AI didaftar, README menyebut projek lain, tersubmit 15 Nov 2026).
Produk sudah tersubmit; fitur dibekukan sejak 9 Nov 2026 (mode serah), sesudahnya hanya perbaikan kecil, terakhir 14 Nov 2026. Yang tersisa bukan fitur baru, melainkan bukti manusia (keseruan, waktu berlayar), penilaian juri ulang, dan satu lompatan teknis (kontrak `build` di chain). Daftar finalis NEAR 28 Nov 2026 tidak memuat Mintless; hasil akhir `? — tanya Dex`.
ITM-06 selesai 1 Des 2026 (tidak mengubah hitungan fitur). Tidak ada ITM yang bisa dikerjakan AI sendirian: ITM-07 butuh izin pemilik; ITM-08 dan ITM-09 butuh manusia.

## 2. Jarak ke MVP 1

| Fitur (PRD) | Status | Bukti | Tutup lewat |
|---|---|---|---|
| F-01 Mesin uang yang muncul sendiri | PASS | `npm test` 1 Des 2026 dari salinan `git archive HEAD`: `pass 70`, `fail 0`; `npm run proof`: "salt became money in 500/500 towns, median day 3, latest day 11" dan "after the rain, cloth replaced it in 500/500 towns, median 3 days, slowest 6"; tes `the engine never names a good` ada di `test/town.test.js` | - |
| F-02 Game pulau di browser | PASS | Statis 1 Des 2026: `curl -s https://mintless-island.vercel.app/` memuat `id="play"`, `id="play-next"`, `id="play-storm"`, `id="play-daily"`; situs live byte-identik dengan `npm run bundle` HEAD (sha256 `ead8537721fc7dd8…`); `test/game-flow.test.js` dan `test/newcomer.test.js` hijau (pemula 20 dari 20 berlayar). Uji browser bertanggal 10 Nov 2026 (360 px tanpa geser samping, Play memulai game, 0 galat konsol) dan 14 Nov 2026 (360, 915x412, 1366 px). Uji browser belum diulang 1 Des 2026 | ITM-08 (ukur manusia) |
| F-03 Kontrak testnet tanpa cetak dan tanpa admin | PASS | `npm run verify:chain` 1 Des 2026: `PASS` 0 kunci, `PASS` hash aturan `fb68e3e54080e0b7…`, `PASS` hari 30 fingerprint `172d8ea0` uang kain; `grep -n '"mt_mint"' contract/src/lib.rs` hanya di `new` (baris 130) dan satu tes; tes Rust hijau di CI main (run `43627965388`), tidak bisa dijalankan lokal (BUG-01) | - |
| F-04 README juri dengan satu perintah | PASS | `npm run judge` dari salinan bersih `git archive HEAD` 1 Des 2026: kode keluar 0, 5,5 detik, `pass 70`, 500/500, tiga `PASS` | - |
| F-05 Uji keseruan oleh Dex | TODO | Tidak ada catatan Dex menjawab seru untuk build akhir. Catatan terakhir: v3 "paham tapi bosan sesudah hari 5" (4 Nov), v5 sembilan keluhan (5 Nov); penguji tim: seru 4 dari 5, tetapi sama-sama bilang ulang-ulang membosankan (12 sampai 13 Nov, `CLAIMS.md`) | ITM-09 |
| F-06 Penilaian juri bayangan LULUS | FAIL | `critic-juri` 14 Nov 2026: REVISI 7,1 dari 10 (video 65 detik), 6,4 (klip 17 detik); gerbang LULUS 8,0 (catatan privat ITM-03) | ITM-09 |

Gerbang: G1 fitur gagal (F-05, F-06) · G2 jalan lulus · G3 syarat keras lulus

## 3. Tugas bernomor

| ID | Judul | Bergantung pada | Status |
|---|---|---|---|
| ITM-01 | Kontrak testnet tanpa fungsi cetak | - | SELESAI (3 Nov 2026; kontrak `mintless-mvznw81o.testnet`, 10 PASS di `tools/chain-report.txt`) |
| ITM-02 | README juri satu perintah | ITM-01 | SELESAI (`npm run judge` hijau 1 Des 2026) |
| ITM-03 | Naskah demo dan gauntlet juri bayangan | ITM-02 | PARSIAL (video 65 detik jadi; verdict terakhir REVISI 7,1, belum LULUS) |
| ITM-04 | Repo publik di Stylenexy | ITM-02 | SELESAI (10 Nov 2026) |
| ITM-05 | Paket submit Mintless | ITM-03, ITM-04 | SELESAI (tersubmit 15 Nov 2026 01.03 WIB) |
| ITM-06 | Mode ketat untuk verify-chain | - | SELESAI (1 Des 2026; bukti di bagian ITM-06) |
| ITM-07 | Deploy kontrak dengan build dan satu pembayaran tamu on-chain | izin pemilik, helper akun testnet pulih, BUG-01 | TODO (butuh izin) |
| ITM-08 | Ukur waktu sampai berlayar oleh penguji manusia | tiga penguji | TODO (butuh manusia) |
| ITM-09 | Uji keseruan Dex dan juri bayangan LULUS | Dex bermain satu musim | TODO (butuh Dex) |

Urutan kerja: ITM-06 sudah selesai. ITM-09 menutup MVP 1 dan ITM-07 menaikkan nilai; keduanya menunggu pemilik.

### ITM-06: Mode ketat untuk verify-chain

- **Kenapa:** `npm run verify:chain` keluar kode 0 walau RPC mati dan hanya mencetak `SKIPPED` (README menyuruh juri menghitung baris `PASS` sendiri). Penyaring otomatis yang hanya melihat kode keluar bisa menganggap bukti chain lulus padahal tidak diuji. Mode ketat memberi jalan yang gagal dengan jelas tanpa mengubah perilaku bawaan.
- **Berkas yang disentuh:** `scripts/verify-chain.js` (baris 51) dan `README.md` (baris 41). Cari semua tempat yang terkena: `grep -rn "SKIPPED" README.md CLAIMS.md CHANGELOG.md SECURITY.md scripts web tools` menemukan hanya dua baris (`README.md:41` dan `scripts/verify-chain.js:50`, pesan di baris 50 tetap).
- **Data yang dibutuhkan:** teks lama dan teks baru persis di bawah. Tidak ada URL atau nilai lain.
  1. `scripts/verify-chain.js`, baris 51: ganti `  process.exit(0);` (di dalam blok `catch`) dengan `  process.exit(process.argv.includes("--strict") ? 1 : 0);`. Baris `process.exit(fails ? 1 : 0);` di akhir berkas tidak diubah.
  2. `README.md`, baris 41: tambahkan di akhir baris, sesudah `so inspect the output as well as the exit code.`, satu spasi lalu kalimat berikut persis (kutip belakang ada di berkas):

     ```text
     Add `--strict` (`npm run verify:chain -- --strict`) to exit with code 1 instead of `SKIPPED`.
     ```

     README ini dibaca juri: ubah hanya kalimat itu.
- **Langkah:** 1) ubah dua tempat di atas; 2) jalankan semua perintah PASS; 3) commit `ITM-06: verify-chain --strict`; 4) perbarui status ITM-06 di sini dan di catatan privat.
- **PASS bila** (semua benar):
  - `NEAR_RPC=http://127.0.0.1:9 node scripts/verify-chain.js; echo "kode=$?"` mencetak `SKIPPED` dan `kode=0`
  - `NEAR_RPC=http://127.0.0.1:9 node scripts/verify-chain.js --strict; echo "kode=$?"` mencetak `SKIPPED` dan `kode=1`
  - `node scripts/verify-chain.js --strict | grep -c '^PASS'` mencetak `3` (kode keluar 0, perlu jaringan)
  - `npm run verify:chain -- --strict | grep -c '^PASS'` mencetak `3`
  - `grep -c -- "--strict" scripts/verify-chain.js README.md` mencetak `scripts/verify-chain.js:1` dan `README.md:1`
  - `npm test` mencetak `pass 70` dan `fail 0`
- **FAIL bila:** perilaku bawaan tanpa `--strict` berubah (kode keluar bukan 0 saat RPC mati), atau `npm run judge` kini gagal saat offline.
- **Ukuran:** ±30 menit.
- **Dicoba sebelum ditulis (1 Des 2026):** kedua perubahan diterapkan di salinan sementara `git archive HEAD` di luar repo, dan semua perintah PASS di atas dijalankan: bawaan offline kode 0, `--strict` offline kode 1, `--strict` online tiga `PASS` kode 0, `npm test` `pass 70` `fail 0`. Tidak ada HTML hasil render yang dibaca, jadi tidak ada langkah build atau curl lokal. Tidak ada teks yang menggeser hitungan.
- **Bukti (1 Des 2026):** semua enam kriteria PASS. RPC mati tanpa `--strict`: `SKIPPED`, `kode=0`. RPC mati dengan `--strict`: `SKIPPED`, `kode=1`. `node scripts/verify-chain.js --strict | grep -c '^PASS'` = 3 (kode 0); `npm run verify:chain -- --strict | grep -c '^PASS'` = 3. `grep -c -- "--strict"`: `scripts/verify-chain.js:1`, `README.md:1`. `npm test`: `pass 70`, `fail 0`. Tambahan: `npm run judge` online kode 0 dengan tiga `PASS`; `NEAR_RPC=http://127.0.0.1:9 npm run judge` tetap kode 0; `npm run bundle` menulis 989 KB dan 51 KB.

### ITM-07: Deploy kontrak dengan build dan satu pembayaran tamu on-chain

- **Kenapa:** kontrak yang tayang tidak punya `build`, jadi satu-satunya kelemahan yang disebut semua penilai ("ekonomi yang dimainkan masih lokal") belum tertutup. Kontrak baru memutuskan apa yang dihitung uang pada pagi hari ke-7, bukan browser.
- **Berkas yang disentuh:** `.github/workflows/ci.yml` (unggah `contract/target/wasm32-unknown-unknown/release/mintless_town.wasm` sebagai artefak, karena `cargo` tidak bisa jalan di laptop pemilik, BUG-01), `tools/chain.mjs` (tidak diubah; menjalankannya menimpa `web/chain.json` dan `tools/chain-report.txt`), `web/chain.json`, `README.md` (baris 17, bagian "The shipwright on chain: built, not live yet" baris 152, tabel track baris 171), `CLAIMS.md` (baris 23 dan bagian "Built, proved only in a stand-in host"), `CHANGELOG.md` (entri baru).
- **Data yang dibutuhkan:** seed 7 (`SEED` di `tools/chain.mjs`), helper `https://helper.nearprotocol.com/account`, RPC `https://test.rpc.fastnear.com`, rantai `testnet`. Kontrak lama `mintless-mvznw81o.testnet` tetap hidup sebagai bukti.
- **Langkah:** 1) dapat izin pemilik; 2) bangun wasm di CI (atau mesin tanpa Application Control) dan unduh; 3) `npm --prefix tools install`; 4) `npm run deploy:testnet` (kunci terakhir dihapus otomatis); 5) mainkan satu pulau pertama di `npm start` dan buktikan satu bagian kapal terbayar lewat tamu; 6) ubah dokumen sesuai grep di bawah.
- **PASS bila:** `npm run verify:chain` untuk kontrak baru mencetak tiga `PASS`; panggilan baca `shipyard` hari 7 menjawab `cloth`; `build` dengan `salt` di hari 7 ditolak; satu akun tamu punya `boat_of` dengan bagian terbayar; `grep -rn "Implemented, not deployed\|not live yet\|not deployed yet" README.md CLAIMS.md CHANGELOG.md` kosong (per 1 Des 2026: README baris 17 dan 152, CLAIMS baris 23, CHANGELOG baris 25).
- **FAIL bila:** kontrak baru punya kunci akses, atau fungsi cetak muncul, atau klaim "live" ditulis sebelum satu pembayaran tamu nyata.
- **Ukuran:** lebih dari satu sesi (±4 jam), bukan ITM pertama. Belum dicoba di salinan.
- **Bukti (diisi saat selesai):** -

### ITM-08: Ukur waktu sampai berlayar oleh penguji manusia

- **Kenapa:** `CLAIMS.md` menulis "No time to first sail was measured" dan simulasi 20 dari 20 tidak membuktikan kegunaan oleh manusia.
- **Berkas yang disentuh:** `CLAIMS.md` (baris 36, butir penguji di bagian "Not claimed") dan `README.md` (baris 184, butir replay di "Honest limits"). Cari semua tempat: `grep -rni "time to first sail" README.md CLAIMS.md CHANGELOG.md` menemukan tepat dua baris itu (1 Des 2026).
- **Data yang dibutuhkan:** tiga penguji (anggota tim yang sudah dikreditkan boleh dua), tiap orang menjawab: perangkat dan menit dari menekan Play sampai layar "You sailed", dari tautan live.
- **Langkah:** 1) kirim tautan live dan dua pertanyaan; 2) catat jawaban di `CLAIMS.md` tanpa nama baru, satu baris per penguji berformat `- <perangkat>: <n> minutes to first sail`; 3) bila sembarang jawaban lebih dari 25 menit, tambahkan satu butir di Honest limits.
- **PASS bila:** `grep -c "minutes to first sail" CLAIMS.md` mencetak 3 (tiga pengukuran dengan perangkat); `grep -rn "No time to first sail\|has not been measured" README.md CLAIMS.md` kosong (per 1 Des 2026: dua baris).
- **FAIL bila:** angka dikarang atau dihitung dari simulasi.
- **Ukuran:** ±1 jam kerja AI, menunggu jawaban manusia.
- **Bukti (diisi saat selesai):** -

### ITM-09: Uji keseruan Dex dan juri bayangan LULUS

- **Kenapa:** menutup F-05 dan F-06 sehingga G1 lulus.
- **Berkas yang disentuh:** `docs/BLUEPRINT.md` bagian 1 dan 2, `README.md` bagian "For maintainers", `docs/RIWAYAT.md` bagian 3.
- **Data yang dibutuhkan:** tautan live `https://mintless-island.vercel.app`, `https://mintless-island.vercel.app/?demo`, repo `https://github.com/Stylenexy/mintless`, video `https://mintless-island.vercel.app/mintless-demo.mp4`.
- **Langkah:** 1) Dex memainkan satu musim di laptop (buka tautan live, tekan Play) dan menjawab seru, biasa, atau tidak plus satu momen deg-degan; 2) jalankan `critic-juri` dengan instans baru atas repo, tautan live, dan video; 3) catat skor dan tiga wajib-perbaiki; 4) perbarui status F-05 dan F-06.
- **PASS bila:** jawaban Dex tertulis dengan tanggal, dan verdict `critic-juri` tertulis dengan Skor Juara; MVP 1 menjadi `Tercapai` hanya bila jawaban Dex seru dan skor 8,0 atau lebih.
- **FAIL bila:** jawaban bukan dari Dex atau skor dikarang.
- **Ukuran:** ±20 menit Dex, ±30 menit AI.
- **Bukti (diisi saat selesai):** -

## 4. Spike

| ID | Asumsi yang diuji | Lulus bila | Status |
|---|---|---|---|
| SPK-01 | Uang muncul sendiri dari barter di simulasi | 500 dari 500 kota; satu perubahan aturan memindahkannya | PASS (3 Nov 2026) |
| SPK-02 | Loop pemain di browser membuat Dex bilang seru | Dex menjawab seru | FAIL (3 Nov 2026, versi lama; jawaban untuk build akhir diurus ITM-09) |
| SPK-03 | Main on-chain dari browser tanpa dompet | Satu musim ditandatangani di browser, diterima kontrak | PARSIAL (penanda tangan sama byte dengan `near-api-js`, kontrak `build` lulus di host tiruan; belum ada transaksi tamu nyata karena helper 429; lanjut di ITM-07) |
| SPK-04 | Tabungan yang bisa runtuh membuat game seru | Dex seru; telat pindah kehilangan 50% | BLOCKED (digantikan SPK-06; keseruan dipindah ke ITM-09) |
| SPK-05 | Kota blok 3D | Dex seru | BLOCKED (digantikan SPK-06; kode disimpan di `web/v4/`) |
| SPK-06 | Pulau lembut dengan tujuan kapal | Alur penuh jalan; Dex seru | PARSIAL (4 dari 6 kriteria PASS; sisa: seru dan uji GPU terintegrasi atau HP nyata) |
| SPK-07 | Bebek jadi uang (usulan) | Dex main 5 menit tanpa bantuan dan tahu tujuannya | BLOCKED (tidak dibangun; diparkir sejak gerbang 8 Nov 2026) |
| SPK-08 | Run on the Duck (usulan dewan AI) | Orang baru bereaksi dalam 2 menit | BLOCKED (tidak dibangun; bentrok dengan syarat tanpa cetak) |
| SPK-09 | Pemain baru bisa sampai berlayar | Simulasi 20 dari 20 dan uji manusia | PARSIAL (simulasi 20/20 pada 7 Nov 2026; manusia: laporan sendiri dua kali berlayar, tanpa pengukuran waktu) |
| SPK-10 | Bantuan jelas, pulau harian, satu tombol Play membuat pemain baru tidak bingung | Tes Node hijau; layar awal hanya Play | PARSIAL (tes hijau, commit 8 dan 9 Nov 2026; tanpa uji manusia baru) |
| SPK-11 | Pemandu menyuruh tidur saat tak ada yang mau barang pemain | Simulasi 180 hari: tidur membebaskan semua hari macet | PASS (9 Nov 2026, 22 dari 22 hari macet bebas; catatan kerja projek) |

## 5. Bug diketahui

| ID | Gejala | Langkah mengulang | Dugaan penyebab | Berkas |
|---|---|---|---|---|
| BUG-01 | `npm run test:contract` dan `npm run build:contract` gagal: "An Application Control policy has blocked this file. (os error 4551)" | Di laptop pemilik (Windows 11), jalankan `AWS_LC_SYS_PREBUILT_NASM=1 npm run build:contract` pada salinan bersih; gagal pada skrip build `serde_core` (dicoba 1 Des 2026) | Smart App Control memblokir exe hasil build yang tidak bertanda tangan | `contract/` (tidak ada cacat kode; CI GitHub menjalankan keduanya hijau) |

## 6. Ide diparkir

- Bebek jadi uang, usulan SPK-07 (dibahas 6 Nov 2026). Diparkir sejak gerbang 8 Nov 2026.
- Run on the Duck, usulan SPK-08 dari dewan AI (6 Nov 2026), dengan monumen bebek di pantai berplakat dari testnet. Bentrok dengan syarat tanpa cetak.
- Pulau harian bersama dengan catatan pulau di NEAR yang diwarisi pemain berikutnya, dan masuk cukup nama plus karakter tanpa dompet (usul gabungan 8 Nov 2026, disetujui Dex 9 Nov, lalu fitur dibekukan).
- Layar potret yang nyaman di HP (masukan penguji, 13 Nov 2026).
- Papan peringkat bersama dengan server dan skor terverifikasi (pulau harian usul Rosa; kini hanya 10 teratas lokal per tanggal).
- Pilih karakter dengan keterampilan, pilih pulau, koin di jalan dan pasar (masukan penguji pemain baru, 5 Nov 2026).

## 7. Pertanyaan terbuka

- Hasil akhir pemenang track Games di NEAR Hackathon 2026 sesudah daftar finalis 28 Nov 2026: `? — tanya Dex`.
- Apakah Dex sudah memainkan build terakhir dan bilang seru (F-05): `? — tanya Dex`.
- Cara dan folder deploy situs `mintless-island` di Vercel (tidak ada di repo): `? — tanya Dex`.
- Ada produk kripto lain bernama Mintless; ganti nama atau tetap: `? — tanya Dex`.
- Lanjut mengejar ITM-07 (kontrak `build`) atau bekukan projek: `? — tanya Dex`.
- Sumber video 65 detik ada di luar repo; dimasukkan ke repo atau tidak: `? — tanya Dex`.
- Ukuran masalah di luar harga Growtopia (PRD bagian 1): `? — tanya Dex`.
- Kriteria terima F-01 sampai F-04 disusun dari README dan CLAIMS; setujui atau ubah: `? — tanya Dex`.
