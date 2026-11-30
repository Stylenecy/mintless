# Proses bisnis: Mintless

Diperbarui 1 Des 2026. Mintless tidak punya pelanggan atau penjualan; "bisnis" di sini adalah aturan permainan ekonomi, aturan kontrak, dan cara juri memeriksa klaim.

## 1. Aktor

| Aktor | Tujuan | Pakai bagian mana |
|---|---|---|
| Pemain | Memperbaiki kapal (empat bagian) sebelum malam kesepuluh dengan memancing, menukar barang, dan membayar tukang kapal | `web/game.js`, `engine/island.js` |
| Pedagang (40 tokoh kota, lima peran, delapan per peran) | Mendapatkan barang yang mereka butuhkan dengan menukar apa yang mereka pegang | `engine/town.js`, `rules/town.js` |
| Tukang kapal | Menerima hanya barang yang paling diterima kota hari itu, lalu membakarnya | `engine/island.js` (`shopGood`), kontrak `build` |
| Mira (saingan) | Memperbaiki kapalnya di pantai jauh dengan aturan dan warga yang sama | `web/game.js` |
| Kontrak testnet | Menyimpan aturan yang terkunci, menjalankan kota, memegang token NEP-245 | `contract/src/lib.rs` |
| Pemeriksa (juri, penyaring AI, pembaca repo) | Memastikan klaim benar dengan satu perintah | `scripts/proof.js`, `scripts/verify-chain.js`, `CLAIMS.md` |
| Penguji tim | Mencoba build, melaporkan kebingungan dan perangkat | `docs/RIWAYAT.md` bagian 4 |

## 2. Alur utama

### Alur 1: satu putaran pemain

Mulai dari layar judul, berakhir dengan kapal berlayar atau malam kesepuluh habis.

```mermaid
flowchart TD
  A[Layar judul: Play] --> B[Pulau pertama: harga 60%, tanpa tenggat]
  B --> C[Pagi: baca papan apa yang diterima tukang kapal]
  C --> D[Pancing di dermaga]
  D --> E[Tukar dengan warga: goods ke goods]
  E --> F{Cukup barang yang diterima tukang kapal?}
  F -- ya --> G[Bayar bagian kapal, unit dibakar]
  F -- tidak --> H[Tidur: kota berjalan tiga hari]
  G --> I{Empat bagian terpasang?}
  I -- ya --> J[Berlayar: layar akhir]
  I -- tidak --> H
  H --> K{Pagi sesudah hari 6?}
  K -- ya, badai --> L[Tagihan pagi: uang berpindah barang, simpanan lama membusuk]
  K -- tidak --> C
  L --> C
```

### Alur 2: uang muncul dan berpindah

Mulai dari barter tanpa uang, berakhir dengan barang baru jadi uang sesudah aturan publik berubah.

```mermaid
flowchart TD
  A[Hari 0: barter murni, tidak ada yang cocok] --> B[Tiap hari empat pertemuan per pedagang]
  B --> C[Pedagang mencatat siapa mau menerima barang apa]
  C --> D{Nilai catatan dibagi biaya simpan lebih dari 140% barang yang dipegang?}
  D -- ya --> E[Pedagang menerima barang yang tidak ia butuhkan]
  D -- tidak --> B
  E --> F{Minimal 90% pedagang yang tidak butuh dan tidak membuatnya mau menerima?}
  F -- ya --> G[Barang itu terukur sebagai uang kota]
  G --> H[Hari 16: aturan publik berubah, barang uang membusuk 12 persen per hari]
  H --> I[Pedagang pindah ke barang yang tahan lama, uang baru terukur]
```

### Alur 3: pemeriksaan klaim oleh juri

Mulai dari clone repo, berakhir dengan tiga baris PASS dari chain.

```mermaid
sequenceDiagram
  participant J as Juri
  participant R as Repo (npm run judge)
  participant K as Kontrak testnet
  J->>R: git clone, npm run judge
  R->>R: npm test (70 pengecekan) dan npm run proof (500 kota)
  R->>K: baca 0 kunci akses, hash aturan, fingerprint
  K-->>R: nilai di chain
  R->>R: hitung hash aturan dan replay seed 1 sampai hari N secara lokal
  R-->>J: tiga PASS bila sama; SKIPPED bila RPC tidak terjangkau
```

## 3. Aturan bisnis

| ID | Aturan | Asal |
|---|---|---|
| AB-01 | Lima peran, delapan pedagang per peran; tiap peran membuat satu barang dan butuh satu barang lain, membentuk cincin, sehingga barter murni tidak memberi makan siapa pun | `rules/town.js` (`roles`), tes `pure barter feeds nobody` |
| AB-02 | Pedagang memberikan pegangannya untuk barang yang tidak ia butuhkan hanya bila `ingatan penerimaan / (biaya dasar 6 + laju busuk)` melebihi 140% nilai pegangannya (`doubt` 40); barang yang ia butuhkan selalu diterima dan pegangan yang ia butuhkan tidak dilepas | `rules/town.js` (`trader`), `engine/town.js` (`worth`, `willTake`) |
| AB-03 | Ingatan penerimaan bergeser 1/8 (`memoryShift` 3) menuju apa yang dilihat tiap pertemuan; nilai awal 200 | `rules/town.js` (`trader`), `engine/town.js` (`learn`) |
| AB-04 | Tiap pedagang bertemu empat mitra acak per hari; itu satu-satunya keacakan, ditentukan seed kota | `rules/town.js` (`market.roundsPerDay`), `engine/rng.js` |
| AB-05 | Barang adalah uang kota bila minimal 90% pedagang yang tidak membutuhkannya mau menerimanya; tidak ada barang yang ditandai uang di kode | `rules/town.js` (`moneyThreshold` 900), tes `the engine never names a good` |
| AB-06 | Salt Town: hari 16 garam lembap (busuk 12% per hari). Kota misteri: laju busuk dari satu baris tabel publik 38 baris (seed modulo 38), dan hari 16 hujan merendam barang yang paling banyak dipegang pedagang pada hari 8 | `rules/town.js` (`events`, `MYSTERY`), `engine/mystery.js` |
| AB-07 | Pulau pertama memakai seed 7 supaya uang berpindah pada pagi hari ke-7; kota bukti di chain memakai seed 1; keduanya satu aturan, bukan satu simpanan | `web/game.js` (`SALT_SEED`), `web/chain.json`, README |
| AB-08 | Satu malam sama dengan tiga hari kota; musim 10 malam | `engine/island.js` (`DAYS`, `TOWN_DAYS_PER_NIGHT`) |
| AB-09 | Bagian kapal: Hull 4, Mast 6, Sail 8, Rudder 10 unit uang kota; pelayaran pertama membayar 60% dibulatkan ke atas dan tanpa tenggat; pulau lain harga penuh dan batas sepuluh malam | `engine/island.js` (`PARTS`, `partCost`), README |
| AB-10 | Tukang kapal hanya menerima barang yang paling diterima kota hari itu; membayar membakar unit | `engine/island.js` (`shopGood`, `pay`), kontrak `build` |
| AB-11 | Tukar pemain berlaku sampai senja; saat malam tiap pedagang kembali ke pegangan fajar, supaya jalur kota fungsi murni aturan dan seed | `engine/island.js` (`nightFall`), README "Honest limits" |
| AB-12 | Hasil tangkapan ditentukan keterampilan pemain, tanpa dadu; pulau harian memakai deret ikan yang diacak dari seed tanggal | README, `web/daily.js` |
| AB-13 | Pulau harian: seed dari tanggal UTC (YYYYMMDD), ganti pukul 07.00 WIB, harga penuh dan batas 10 malam sama untuk semua; 10 hasil teratas per tanggal disimpan di browser untuk 7 tanggal terakhir; urutan: sampai berlayar, bagian kapal terbanyak, tercepat | `web/daily.js`, `CHANGELOG.md` 7 Nov 2026 |
| AB-14 | Kontrak: suplai ditetapkan di `new` (satu peristiwa `mt_mint`), sesudahnya barang hanya berpindah atau busuk (dibakar); tidak ada fungsi cetak, pemilik, admin, atau pembaruan; satu-satunya kunci akses dihapus | `contract/src/lib.rs`, README bagian "On chain", `SECURITY.md` |
| AB-15 | Siapa pun boleh memanggil `tick(days)` (maksimal 10 hari per panggilan); kota dengan `day_seconds` lebih dari 0 tidak bisa lebih cepat dari jam | `contract/src/lib.rs` (`tick`) |
| AB-16 | Transfer token hanya ke akun yang sudah `join`; `join` mengambil tas pemula dari peti kota yang tidak diisi ulang | `contract/src/lib.rs`, README |
| AB-17 | Klaim publik hanya yang bisa diuji dengan perintah di `CLAIMS.md`; apa yang tidak diklaim tertulis di bagian "Not claimed" | `CLAIMS.md` |
| AB-18 | Tanpa taruhan, tanpa kolam, tanpa uang sungguhan, tanpa mainnet | README, `SECURITY.md`, keputusan Dex 3 Nov 2026 |

## 4. Siklus status

Objek yang berpindah status: kapal pemain dalam satu putaran.

```mermaid
stateDiagram-v2
  [*] --> TanpaBagian
  TanpaBagian --> Hull: bayar hull
  Hull --> Mast: bayar mast
  Mast --> Sail: bayar sail
  Sail --> Selesai: bayar rudder
  Selesai --> [*]: berlayar
  TanpaBagian --> Gagal: malam 10 habis (bukan pelayaran pertama)
  Hull --> Gagal: malam 10 habis
  Mast --> Gagal: malam 10 habis
  Sail --> Gagal: malam 10 habis
```

## 5. Pengecualian

| Kejadian | Yang terjadi | Asal |
|---|---|---|
| Tidak ada yang mau menerima barang yang dibawa pemain hari ini | Panduan menyuruh tidur (warga kembali berdagang saat fajar) | SPK-11, `CHANGELOG.md` 9 Nov 2026 |
| RPC testnet tidak terjangkau saat `verify:chain` | Mencetak `SKIPPED` dan keluar kode 0; hanya tiga baris `PASS` yang membuktikan chain | `scripts/verify-chain.js`, README |
| Helper akun testnet menolak (HTTP 429) | Game tetap lokal dan layar akhir menyebut alasannya | `web/chain-play.js` |
| Penyimpanan browser tidak tersedia | Skor harian hanya untuk sesi itu ("Session only") | `web/daily.js` |
| Pengguna belum pernah berlayar | Layar judul hanya menampilkan Play; pulau harian dan misteri muncul sesudah pelayaran pertama; "Jump to the storm" hanya lewat tautan `?demo` | `web/game.js`, `CHANGELOG.md` 9 Nov 2026 |
