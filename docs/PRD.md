# PRD: Mintless

Diperbarui 1 Des 2026. Sumber: kode repo (cabang main), README dan CLAIMS publik, catatan kerja projek, brief dan panduan lomba NEAR Hackathon 2026 (track Games With Real Economies).

## 1. Masalah

Pemain game online menabung dalam mata uang game, lalu nilainya jatuh karena pengelola atau bot mencetak lebih banyak. Contoh yang dipakai projek ini: satu Diamond Lock di Growtopia dijual sekitar Rp100.000 pada 2016 sampai awal 2017 dan sekitar Rp299 pada Juni 2026 (harga jual terendah di daftar penjual; deret titik harga dan sumbernya ada di README bagian "Growtopia price references"). Itu harga tawar historis, bukan indeks pasar, dan bukan bukti penyebab tunggal.

Pertanyaan yang diajukan Mintless: seperti apa ekonomi game kalau tidak ada yang bisa mencetak uang, dan uangnya adalah barang yang memang diterima pemain dan pedagang? Kesulitan kedua milik juri hackathon: klaim "uang muncul sendiri" mudah diucapkan dan sulit diperiksa. Projek ini menjawabnya dengan simulasi deterministik yang bisa diulang dan kontrak NEAR testnet yang aturannya terkunci.

Bukti angka pendukung (diulang 1 Des 2026): `npm run proof` mencetak garam jadi uang di 500 dari 500 kota. Bukti ukuran masalah di luar kutipan harga Growtopia: `? — tanya Dex`.

## 2. Pengguna

| Pengguna | Situasi | Yang dia butuhkan |
|---|---|---|
| Juri hackathon (manusia dan penyaring AI yang menjalankan README) | Menilai ratusan projek dalam waktu singkat | Satu perintah yang membuktikan klaim, tautan main, batas klaim yang jujur |
| Pemain baru di HP atau laptop | Membuka tautan tanpa akun, tanpa memasang apa pun | Satu tombol Play, tujuan yang jelas (memperbaiki kapal), alasan setiap penolakan tukar |
| Penguji tim (anggota tim yang mencoba dan memberi masukan) | Mencoba build dan melaporkan apa yang membingungkan | Pulau harian yang sama untuk semua, tautan demo, hasil yang bisa dilaporkan |
| Peneliti atau pembangun yang ingin memakai ulang | Ingin melihat aturan ekonomi yang bisa dibaca | Satu berkas aturan (`rules/town.js`), mesin murni, kontrak dengan hash aturan |

## 3. Tujuan dan ukuran berhasil

| Tujuan | Ukuran (angka atau kejadian yang bisa dicek) | Sumber angka |
|---|---|---|
| Uang muncul sendiri tanpa menamai barang | Garam jadi uang di 500 dari 500 kota, median hari 3, paling lambat hari 11 | `npm run proof`, 1 Des 2026 |
| Satu perubahan aturan memindahkan uang | Kain menggantikan garam di 500 dari 500 kota, median 3 hari, paling lambat 6 | `npm run proof`, 1 Des 2026 |
| Aturan kota di chain bisa diperiksa orang luar | `npm run verify:chain` mencetak tiga baris `PASS`: 0 kunci akses, hash aturan sama, fingerprint hari 30 sama | uji 1 Des 2026 |
| Pemain baru bisa sampai berlayar | Simulasi pemula: 20 dari 20 sampai berlayar dengan pelayaran pertama (harga lama: 0 dari 20) | `test/newcomer.test.js` |
| Terkirim ke lomba sebelum tenggat | Tersubmit 15 Nov 2026 01.03 WIB, tenggat 15 Nov 06.59 WIB | catatan kerja projek |
| Waktu sampai berlayar oleh manusia | Belum diukur | `CLAIMS.md` bagian "Not claimed" |

## 4. Lingkup MVP 1

Asal lingkup: syarat "Selesai artinya" di catatan kerja projek (Dex sudah memainkan loop dan bilang seru, kontrak testnet berjalan tanpa admin, README satu perintah hijau, penilaian juri bayangan LULUS) ditambah syarat keras lomba (STANDAR §8, urutan 1 dan 2).

| Masuk MVP 1 | Tidak masuk MVP 1 |
|---|---|
| F-01 Mesin uang yang muncul sendiri | Pembayaran bagian kapal dari browser ke chain (kontrak `build` sudah ditulis, belum dideploy) |
| F-02 Game pulau yang bisa dimainkan di browser | Login sosial atau akun tamu yang aktif di produksi (`web/chain-play.js` ada, belum dipakai) |
| F-03 Kontrak testnet tanpa cetak dan tanpa admin | Papan peringkat bersama, server, atau skor yang diverifikasi |
| F-04 README juri dengan satu perintah | Uang sungguhan, taruhan, mainnet |
| F-05 Uji keseruan oleh Dex | Kota kedua, barang di luar lima, lebih dari satu chain |
| F-06 Penilaian juri bayangan LULUS | Audit keamanan kontrak |

## 5. Fitur dan kriteria terima

Status sama dengan `docs/BLUEPRINT.md` bagian 2.

| ID | Fitur | Kriteria terima | MVP 1 |
|---|---|---|---|
| F-01 | Mesin uang yang muncul sendiri | `npm test` mencetak `pass 70` dan `fail 0`; `npm run proof` mencetak "salt became money in 500/500 towns" dan "cloth replaced it in 500/500 towns"; tes `the engine never names a good` hijau | ya |
| F-02 | Game pulau di browser | Pengunjung membuka URL live atau `npm start`, menekan Play tanpa akun atau instalasi, lalu bisa memancing, menukar barang, dan membayar empat bagian kapal sampai berlayar; layar 360 px tanpa geser samping | ya |
| F-03 | Kontrak testnet tanpa cetak dan tanpa admin | `npm run verify:chain` mencetak tiga `PASS` (0 kunci, hash aturan, fingerprint); di kode kontrak `mt_mint` hanya dipanggil di fungsi `new` | ya |
| F-04 | README juri dengan satu perintah | Dari salinan bersih repo (Node 24), `npm run judge` keluar dengan kode 0 dan mencetak `pass 70`, 500/500, dan tiga `PASS` | ya |
| F-05 | Uji keseruan oleh Dex | Dex memainkan build terakhir (browser, satu musim) dan menjawab seru, biasa, atau tidak dengan satu kalimat alasan | ya |
| F-06 | Penilaian juri bayangan LULUS | Subagen `critic-juri` instans baru memberi verdict LULUS (Skor Juara 8,0 atau lebih) atas repo publik, tautan main, dan video | ya |

Rincian kriteria F-01 sampai F-04 disusun dari README dan CLAIMS per 1 Des 2026; belum disetujui Dex. Lingkup F-05 dan F-06 berasal dari catatan kerja projek.

## 6. Kebutuhan non-fungsional

| Aspek | Kebutuhan | Cara cek |
|---|---|---|
| Perangkat | Layar 360 px tanpa geser samping; kontrol sentuh (tongkat dan tombol); tampil di laptop sampai layar lebar | Catatan uji browser bertanggal 10 dan 14 Nov 2026 (360, 915x412, 1366 px). Belum diulang 1 Des 2026 karena butuh browser |
| Kinerja | Render dibatasi 60 bingkai per detik; kualitas turun lebih cepat di mesin lambat; satu berkas `dist/mintless.html` sekitar 989 KB | `npm run bundle`, 1 Des 2026: 989 KB |
| Keamanan dan privasi | Tanpa rahasia di repo; kunci tamu hanya kunci testnet sekali pakai di `localStorage`; kontrak tanpa admin; tanpa dompet, seed phrase, atau kata sandi | `SECURITY.md`; `gitleaks git --redact=100 .` (1 Des 2026: satu temuan palsu, nama kunci `localStorage` di `web/daily.js`) |
| Aksesibilitas | Tombol Help minimal 64 x 44 px di layar kecil; teks HTML di atas kanvas | `test/help.test.js` (regresi CSS, bukan ukur browser) |
| Bahasa | Game, kode, README, CLAIMS dalam bahasa Inggris untuk juri global; dokumen Paket Lanjut dalam bahasa Indonesia | keputusan 3 Nov 2026 (catatan kerja projek) |
| Determinisme | Kota hanya fungsi dari aturan dan seed; bilangan bulat saja; tukar pemain berlaku sampai senja lalu kota kembali ke jalurnya | `test/chain-play.test.js` |

## 7. Kriteria juri

Sumber rubrik: kriteria resmi panitia tidak dipublikasikan (catatan riset lomba, Nov 2026). Dipakai Skor Juara 10 butir bobot hackathon (skill `dex-juara`) ditambah permintaan track Games With Real Economies dari panduan panitia (tabel "Track checklist" di README).

| Kriteria (butir Skor Juara) | Bobot | Bagaimana produk ini menjawabnya |
|---|---|---|
| Paham 20 detik | 15 | "Kota kecil di NEAR yang uangnya muncul sendiri dari barter dan tidak bisa dicetak siapa pun", dibuka dengan harga Diamond Lock Rp100.000 jadi Rp299 |
| Jalan beneran | 15 | Tautan main live, `npm run judge` hijau, kontrak testnet yang dibaca langsung |
| Satu momen wow | 10 | Pagi sesudah badai: tagihan bilang tujuh garam berhenti jadi uang dan tukang kapal pindah minta kain |
| Sesuai kriteria dan syarat keras | 15 | Lima barang NEP-245 dalam satu kontrak, aturan di satu berkas, mode maju cepat (`tick`), repo publik MIT, alat AI didaftar di README |
| Orisinal dan milik sendiri | 10 | Mesin, game, kontrak, tes ditulis sejak 3 Nov 2026 (riwayat git); pedagang deterministik, bukan LLM |
| Pengguna dan dampak | 10 | Masukan tiga penguji tim di HP dan laptop; belum ada pengguna di luar tim yang tercatat |
| Demo dan pitch | 10 | Video 65 detik di situs, klip 17 detik di repo |
| Dokumen juri | 5 | README satu perintah, `CLAIMS.md`, bagian "Honest limits" |
| Desain dan rasa | 5 | Pulau lembut bergaris tinta, dibuat dengan kode |
| Kenapa kita diingat | 5 | Satu-satunya kota di track yang uangnya muncul sendiri dan berjalan di kontrak tanpa admin, dengan bukti 500 dari 500 kota |

- 30 detik pertama: Mintless adalah game kota yang uangnya muncul sendiri dari barter dan tidak bisa dicetak siapa pun, untuk siapa saja yang pernah kehilangan tabungan di mata uang game.
- Satu momen wow: tekan "Jump to the storm" (tautan `/?demo`), lihat hitung mundur lalu tagihan pagi hari.
- Kenapa kita diingat: uang yang berpindah barang karena aturan publik, bukan karena patch.
- Skor Juara terakhir: 7,1 dari 10, REVISI (juri bayangan `critic-juri`, video 65 detik, 14 Nov 2026; sumber catatan kerja projek). Sebelumnya 6,4 sampai 7,0 pada ronde 5 sampai 14 Nov. Dewan buta internal 19 Nov 2026 (20 sampel track Games): 62 dari 80, peringkat 3 sampai 5. Kelemahan yang disebut semua penilai: ekonomi yang dimainkan masih berjalan lokal di browser.

## 8. Asumsi dan di luar lingkup

- Hanya testnet. Tidak ada uang sungguhan, taruhan, atau mainnet (garis merah Dex, syarat S10 di catatan projek).
- Memancing dan tukar dengan warga tetap di browser. Chain hanya bisa membuktikan apa yang diterima dan dibakar tukang kapal, bukan bahwa pemain menangkap ikan (`CLAIMS.md`).
- Satu kota, lima barang, pedagang deterministik: lingkup dikunci sejak 3 Nov 2026.
- NEP-245 hanya sebagian yang dibutuhkan: transfer dan saldo, tanpa approval dan `*_transfer_call` (tertulis di README).
- Lingkup tambahan (pulau harian, pulau misteri, golden hour) sudah ada di kode dan tidak dihitung sebagai fitur MVP 1.

## 9. Pertanyaan terbuka

- Hasil akhir pemenang track Games di NEAR Hackathon 2026 sesudah daftar finalis 28 Nov 2026: `? — tanya Dex`.
- Apakah Dex sudah memainkan build terakhir dan bilang seru (F-05): `? — tanya Dex`.
- Ukuran masalah di luar harga Growtopia (jumlah pemain yang kehilangan tabungan): `? — tanya Dex`.
