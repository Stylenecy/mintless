# Riwayat: Mintless

Diperbarui 1 Des 2026. Repo sudah di akun Stylenexy, jadi SHA pendek boleh dipakai. Dokumen publik lain yang tetap dipakai dan tidak diganti: [`CHANGELOG.md`](../CHANGELOG.md) (perubahan per hari), [`CLAIMS.md`](../CLAIMS.md) (klaim, cara cek, dan yang tidak diklaim), [`SECURITY.md`](../SECURITY.md) (kebijakan keamanan), [`LICENSE`](../LICENSE) (MIT).

## 1. Linimasa

Dari `git log` (39 commit, 3 sampai 15 Nov 2026) dan catatan kerja projek.

| Tanggal | Kejadian | Bukti |
|---|---|---|
| 3 Nov 2026 | Mesin kota (uang muncul dari barter, satu perubahan aturan memindahkannya), game browser pertama, kontrak NEAR dengan token NEP-245 tanpa cetak, README juri | commit `003dfd3`, `15c9937`, `de507a5`, `961844e` |
| 3 Nov 2026 | Uji keseruan pertama gagal di tingkat paham; game dibangun ulang dua kali di hari yang sama (pasar piksel, lalu kota samping) | `6c60720`, `1b270b4` |
| 3 Nov 2026 | Kontrak diuji di testnet: 10 PASS, kunci terakhir dihapus, orang asing memajukan kota ke hari 30 | `tools/chain-report.txt` |
| 5 Nov 2026 | Pulau 3D bergaya kartun menggantikan versi blok; tujuan tunggal memperbaiki kapal; tukang kapal pindah ke kontrak (`build`, belum dideploy); CI, `SECURITY.md`, `CLAIMS.md`, `CHANGELOG.md` | `e664743`, `7512b3a`, `aca3db9`, `5e57e75`, `a61de6e` |
| 7 sampai 9 Nov 2026 | Pelayaran pertama berharga 60% tanpa tenggat, pulau harian, satu tombol Play, pemandu menyuruh tidur bila tak ada yang mau barang | `0229751`, `4a95dd0`, `64f0068`, `f8258ee` |
| 10 Nov 2026 | Repo dibuka publik di Stylenexy dan tautan main live | `ccfe06c`; `mintless-island.vercel.app` menjawab 200 |
| 11 Nov 2026 | README menyebut RSVPay sebagai projek lain | `a397a96` |
| 14 Nov 2026 | Hitung mundur badai dari hari 1, barang di atas layar lebar, tautan video, harga dolar | `07c8bbf`, `472fa76`, `777e0d2` |
| 15 Nov 2026 01.03 WIB | Tersubmit ke NEAR Hackathon 2026, track Games With Real Economies | bukti di arsip pribadi pemilik |
| 15 Nov 2026 | Tiga penguji dikreditkan di README dengan kontribusi masing-masing; PR #1 digabung | `ee2e3e4`, `c938928`; CI hijau |
| 19 Nov 2026 | Dewan penilai internal (20 sampel track Games): 62 dari 80, peringkat 3 sampai 5 | catatan kerja projek |
| 28 Nov 2026 | Daftar finalis NEAR Hackathon terbit | lihat bagian 3 |

## 2. Keputusan penting

| Tanggal | Keputusan | Alasan |
|---|---|---|
| 3 Nov 2026 | Lingkup dikunci: satu kota, lima barang, pedagang aturan deterministik (bukan LLM), satu loop pemain, maju cepat, ubah satu aturan lalu uang berganti, kunci admin dihapus, tanpa taruhan | Jawaban jelas untuk track dan mudah diperiksa juri |
| 3 Nov 2026 | Mesin memakai model pencarian Kiyotaki dan Wright dengan pedagang berbuku catatan, bilangan bulat, `mulberry32` | Uang pasti muncul (500 dari 500) dan kontrak bisa menghitung hal yang sama |
| 3 Nov 2026 | Kode, README, UI dalam bahasa Inggris; cerita Growtopia jadi pembuka | Juri global dan penyaring AI |
| 3 Nov 2026 | Kota misteri (laju busuk dari tabel publik 38 baris) menjadi mode sesudah Salt Town | Juri menanyakan "uangnya ditulis di aturan"; kota misteri menunjukkan pemenang tak bisa dibaca dari tabel |
| 4 sampai 5 Nov 2026 | Game 3D orisinal; tidak meniru nama, item, UI, atau mekanik Growtopia | Menghindari klaim hak dan tetap memakai rasa genre |
| 5 Nov 2026 | Tujuan tunggal memperbaiki kapal empat bagian dalam 10 malam; bebek tunggang; saingan Mira | Pemain baru perlu sesuatu yang bisa hilang dan bisa dibeli |
| 5 Nov 2026 | Tukar berlaku sampai senja; seed pulau pertama 7; RPC FastNEAR | Jalur kota murni fungsi aturan dan seed; uang berpindah hari ke-7 |
| 5 Nov 2026 | Repo memakai akun GitHub Stylenexy | Basis kerja sementara |
| 9 Nov 2026 | Fitur dibekukan; nama tetap Mintless | Menyelesaikan paket submit tanpa menambah risiko |

## 3. Hasil dan prestasi

| Tanggal | Hasil | Bukti |
|---|---|---|
| 15 Nov 2026 | Mintless tersubmit ke NEAR Hackathon 2026 (track Games With Real Economies). Belum ada penghargaan | bukti di arsip pribadi pemilik (formulir "Submission received" dan posting publik) |
| 28 Nov 2026 | Mintless tidak masuk daftar finalis (shortlist) track Games yang diumumkan panitia; panitia membuka komentar untuk permohonan peninjauan | bukti di arsip pribadi pemilik (tangkapan layar pengumuman 28 Nov 2026) |
| sesudah 28 Nov 2026 | Hasil akhir pemenang: `? — tanya Dex` | `? — tanya Dex` |

## 4. Kredit tim

Empat mahasiswa Sistem Informasi, Universitas Kristen Duta Wacana, Yogyakarta. Ditulis setara sesuai bagian Team di README.

| Nama | Peran | Kontribusi |
|---|---|---|
| Dex Bennett | Arah projek dan rekayasa | Memimpin projek; membangun simulasi ekonomi, kontrak NEAR, pulau 3D, pemeriksaan bukti otomatis, dan video demo; mengubah ide desain dan temuan uji menjadi build berurutan |
| Rosa | Desain game dan masukan replay | Mengusulkan pulau harian (pulau sama untuk semua dengan 10 teratas lokal); gagasan memancing menurut waktu dan cuaca menjadi golden hour dan Lantern Puffer; meminta peringatan badai lebih awal dan menunjuk pengulangan sesudah pelayaran pertama |
| Michelle | Uji ponsel dan masukan game | Menguji di Oppo Reno 10 5G, menilai loop memancing, menemukan badai terlalu mudah terlewat sehingga lahir hitung mundur badai dari hari 1 dan penempatan tas yang lebih jelas; menandai layar potret sebagai temuan kegunaan |
| Esther | Pengalaman pemain baru dan uji | Menemukan jejak yang berbalik arah dan hambatan pelayaran pertama sehingga lahir pelayaran pertama murah, penanda tujuan, jarak warga lebih lebar, dan seret untuk memutar; menguji lagi di Samsung Galaxy A55 dan menyarankan ikon tas lebih terlihat |

## 5. Pelajaran

- Pemain baru tidak peduli pada ekonomi sebelum ada tujuan yang bisa hilang: empat bentuk game dibuang sebelum pulau dengan kapal yang harus diperbaiki.
- Klaim chain harus dibatasi pada apa yang dibuktikan perintah (`CLAIMS.md`): memancing dan tukar tetap di browser, pembayaran kapal belum dideploy.
- Simulasi pemula menunjukkan harga lama membuat 0 dari 20 pemain berlayar (macet di bagian ke-3) dan pelayaran pertama murah membuat 20 dari 20 berlayar; simulasi itu tidak menggantikan uji manusia.
