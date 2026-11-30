# Arsitektur: Mintless

Diperbarui 1 Des 2026, dari isi repo cabang main (HEAD `c938928`, 75 berkas terlacak).

## 1. Pohon folder

```text
.
├─ rules/town.js          satu-satunya berkas yang menentukan ekonomi (barang, peran, aturan pedagang, kalender, tabel kota misteri)
├─ engine/                mesin murni, bilangan bulat, deterministik (dipakai browser, tes, dan skrip)
│  ├─ town.js             kota: 40 pedagang, pertemuan harian, buku catatan, hash keadaan
│  ├─ visitor.js          pemain sebagai pedagang ke-41: tawaran dinilai dengan aturan yang sama
│  ├─ island.js           satu putaran game: kapal, galangan, tangkapan, malam
│  ├─ mystery.js          membangun aturan kota misteri dari seed
│  ├─ player.js           pembusukan tas dan harga (dipakai halaman lab)
│  ├─ homestead.js        hanya untuk arsip web/v4
│  └─ rng.js              generator acak mulberry32
├─ web/                   game di browser tanpa langkah build (modul ES)
│  ├─ index.html, game.js, game.css      layar, HUD, alur game (game.js 2.805 baris)
│  ├─ island3d.js, kit.js, people.js     pulau 3D, tampilan kartun, semua tokoh
│  ├─ audio.js, art.js, help.js, daily.js, chain-play.js
│  ├─ lab.html, lab.js, lab.css          halaman lab: aturan, saklar "bagaimana kalau", bukti chain
│  ├─ chain.json          alamat kontrak, RPC, seed kota yang dideploy
│  ├─ vendor/             Three.js r160 (disalin, bukan dari npm)
│  ├─ 2d/, v4/            versi lama yang disimpan
├─ contract/              kontrak NEAR (Rust)
│  ├─ src/lib.rs, engine.rs      kontrak dan port mesin kota
│  └─ tests/parity.json, rules.json   fixture yang ditulis mesin JS untuk uji paritas
├─ scripts/               proof.js, verify-chain.js, serve.js, bundle.js, mystery-table.js, parity-fixture.js
├─ test/                  11 berkas tes node:test (70 pengecekan)
├─ tools/                 chain.mjs (deploy testnet), wasm-check.mjs, signer-vector.mjs, chain-report.txt
├─ docs/                  demo.mp4, demo.gif, screenshot.jpg, dan Paket Lanjut (PRD, ARSITEKTUR, dst.)
├─ .github/workflows/ci.yml   CI: tes JS, proof, tes kontrak, build wasm, cek wasm
└─ README.md, CLAIMS.md, CHANGELOG.md, SECURITY.md, LICENSE, package.json
```

Folder `dist/` (hasil `npm run bundle`) dan `contract/target/` tidak dilacak git. Folder `.dex/` ada di laptop pemilik, diabaikan git (`.gitignore`), dan tidak ikut repo.

## 2. Teknologi

| Bagian | Teknologi | Versi (sumber) |
|---|---|---|
| Mesin, tes, skrip | JavaScript ES modules di Node.js, tanpa paket npm | `engines.node >=20` di `package.json`; CI dan uji 1 Des 2026 memakai Node 24 (v24.21.0) |
| Pelari tes | `node --test` bawaan Node | `package.json` skrip `test` |
| 3D di browser | Three.js | r160, `web/vendor/three.module.min.js` (lisensi di `web/vendor/three-LICENSE.txt`) |
| Suara | Web Audio disintesis dengan kode | `web/audio.js` |
| Kontrak | Rust, `near-sdk` | 5.30.0 (`contract/Cargo.toml`), target `wasm32-unknown-unknown` |
| Alat deploy | `near-api-js` | 7.4.0 (`tools/package.json`), hanya untuk `tools/chain.mjs` |
| Tanda tangan di browser | WebCrypto, tanpa pustaka | `web/chain-play.js` |
| RPC testnet | FastNEAR | `https://test.rpc.fastnear.com` (`web/chain.json`) |
| Hosting | Vercel (proyek `mintless-island`) | cara deploy tidak ada di repo, lihat WORKFLOW bagian 6 |
| Huruf | Google Fonts: Lilita One, Baloo 2 (game); Fraunces, Nunito, JetBrains Mono (lab) | `web/index.html`, `web/lab.html` |

## 3. Modul utama

| Modul | Tanggung jawab | Berkas kunci |
|---|---|---|
| Aturan | Barang, peran, aturan pedagang, ambang uang, kalender hujan, tabel 38 baris kota misteri | `rules/town.js` |
| Kota | 40 pedagang, empat pertemuan per hari, buku catatan, hitung penerimaan dan uang, `stateHash` | `engine/town.js` |
| Pemain | Pedagang ke-41, tawaran, jalur tukar terpendek, malam | `engine/visitor.js`, `engine/island.js` |
| Game | Tangkap ikan, tukar, bayar tukang kapal, badai, pulau harian, pulau misteri, HUD | `web/game.js`, `web/island3d.js`, `web/people.js`, `web/daily.js` |
| Kontrak | Kota di chain, token NEP-245, `tick`, `join`, `swap`, `build`, galangan | `contract/src/lib.rs`, `contract/src/engine.rs` |
| Bukti | Cetak tabel bukti, baca kontrak testnet read-only | `scripts/proof.js`, `scripts/verify-chain.js` |
| Pembayaran browser | Akun tamu testnet dan transaksi bertanda tangan tanpa dompet (belum dipakai produksi) | `web/chain-play.js` |
| Rilis | Satu berkas HTML tanpa server, server statis lokal | `scripts/bundle.js`, `scripts/serve.js` |

## 4. Model data

Tidak ada basis data. Keadaan kota hidup di memori (browser atau Node) dan, untuk satu kota, di state kontrak. Yang tersimpan di browser hanya `localStorage`. Bentuk data utama:

```mermaid
erDiagram
  TOWN ||--|{ TRADER : berisi
  TOWN ||--o{ EVENT : kalender
  CONTRACT ||--|| TOWN : menghitung_ulang
  CONTRACT ||--o{ BAG : menyimpan
  CONTRACT ||--o{ BOAT : menyimpan
  TOWN {
    int seed
    int day
    string rules_hash
  }
  TRADER {
    string role
    int holds
    array notebook
  }
  EVENT {
    int day
    int good
    int spoil
  }
  BAG {
    string account
    array goods
  }
  BOAT {
    string account
    int parts
  }
```

Letak data:

| Data | Letak |
|---|---|
| Aturan ekonomi | `rules/town.js` (objek `SALT_TOWN`, `MYSTERY`); hash sha256 dari objek itu terkunci di kontrak |
| Fixture uji paritas JS dan Rust | `contract/tests/parity.json`, `contract/tests/rules.json` (ditulis `scripts/parity-fixture.js`) |
| Alamat kontrak dan seed | `web/chain.json` (kontrak `mintless-mvznw81o.testnet`, seed 1) |
| Buku ikan dan mahkota | `localStorage`, kunci `mintless-book` dan `mintless-crown` |
| Skor pulau harian (10 teratas per tanggal) | `localStorage`, kunci `mintless-daily-v1` |
| Kunci akun tamu testnet | `localStorage`, kunci `mintless-guest` (hanya bila pembayaran chain aktif) |
| Laporan uji chain | `tools/chain-report.txt` |

## 5. Layanan luar dan env var

Env var dicari dengan `grep -rnoE "process\.env\.[A-Za-z0-9_]+|import\.meta\.env\.[A-Za-z0-9_]+" --include=*.js --include=*.mjs .` (1 Des 2026). Nilai tidak pernah ditulis.

| Layanan | Untuk apa | Env var | Diatur di |
|---|---|---|---|
| Server statis lokal | Menyajikan `web/`, `engine/`, `rules/`, `dist/`, `docs/` di 127.0.0.1 | `PORT` (bawaan 5173), dibaca `scripts/serve.js` | shell saat menjalankan |
| NEAR RPC testnet (FastNEAR) | Membaca kontrak dan mengirim transaksi | `NEAR_RPC` (bawaan alamat di `web/chain.json`), dibaca `scripts/verify-chain.js` dan `tools/chain.mjs` | shell saat menjalankan |
| Helper akun testnet NEAR | Membuat akun tamu (browser) atau akun sekali pakai (`tools/chain.mjs`) | tidak ada. Browser membaca alamatnya dari kunci `helper` dan `play` di `web/chain.json`; kedua kunci itu belum ada di berkas tersebut, jadi pembayaran chain mati. `tools/chain.mjs` menulis alamatnya di kode | `web/chain.json` |
| Vercel | Menayangkan `mintless-island.vercel.app` | tidak ada di repo | akun Vercel pemilik |
| Google Fonts | Huruf game dan lab | tidak ada | tidak ada |
| GitHub Actions | CI (`.github/workflows/ci.yml`) | tidak ada | tidak ada |
| Variabel build kontrak | `AWS_LC_SYS_PREBUILT_NASM=1` di Windows (disebut README, bukan dibaca kode) | `AWS_LC_SYS_PREBUILT_NASM` | shell saat build |

Tidak ada kunci API atau token di kode. Kunci deploy testnet ditulis ke `.keys/` (diabaikan git) dan hanya kunci sekali pakai.

## 6. Alur data

Alur inti: pemain menekan Play, mesin kota berjalan di browser, pembayaran ke tukang kapal dihitung dengan aturan yang sama dengan kontrak, dan pemeriksa membandingkan hasilnya dengan kontrak testnet.

```mermaid
flowchart LR
  R[rules/town.js] --> E[engine/town.js]
  E --> G[web/game.js di browser]
  G -->|tangkap, tukar, bayar| V[engine/visitor.js dan island.js]
  V --> E
  R -->|sha256 aturan| K[(Kontrak testnet mintless-mvznw81o)]
  E -->|replay seed 1 sampai hari N| C{verify-chain.js}
  K -->|town, fingerprint, kunci akses| C
  C --> P[tiga baris PASS]
```

Alur pembayaran kapal yang sudah ditulis tetapi belum dideploy:

```mermaid
sequenceDiagram
  participant B as Browser (chain-play.js)
  participant H as Helper akun testnet
  participant K as Kontrak (build)
  B->>H: buat akun tamu, simpan kunci di localStorage
  B->>K: build(part, town_day, good) ditandatangani WebCrypto
  K->>K: hitung ulang kota dari seed sampai pagi itu
  K-->>B: terima bila good = barang paling diterima, bakar harga
  K-->>B: tolak bila barang lain
```

## 7. Keputusan arsitektur

| Tanggal | Keputusan | Alasan |
|---|---|---|
| 3 Nov 2026 | Pedagang aturan deterministik (model pencarian Kiyotaki dan Wright dengan buku catatan), bukan LLM | Uang harus pasti muncul dan bisa diulang; eksperimen Strange Loop Canon (Des 2025) menemukan agen LLM tidak menemukan uang sendiri |
| 3 Nov 2026 | Bilangan bulat dan mulberry32 di mana-mana | Browser, tes, dan kontrak harus menghitung kota yang sama persis |
| 3 Nov 2026 | Kontrak memegang lima barang NEP-245 dalam satu kontrak, tanpa fungsi cetak, kunci terakhir dihapus | Syarat track dan klaim "tanpa admin" |
| 3 Nov 2026 | Kode, README, dan UI berbahasa Inggris | Juri global dan penyaring AI |
| 5 Nov 2026 | Tukar pemain berlaku sampai senja, lalu tiap pedagang kembali ke pegangan fajar | Jalur kota tetap fungsi murni dari aturan dan seed, jadi kontrak bisa menghitung ulang |
| 5 Nov 2026 | Tukang kapal dipindah ke kontrak (`build`) dan RPC FastNEAR | Aturan inti (apa yang dihitung uang hari ke-7) diputuskan kontrak, bukan browser; RPC 0,3 detik lawan 3,2 detik |
| 5 Nov 2026 | Pulau pertama memakai seed 7 | Uang berpindah pada pagi hari ke-7 |
| 5 Nov 2026 | Aset dibuat dengan kode (medan, tokoh, barang, musik, suara); hanya kartu ikan dan dua potret dari generator gambar | Tidak ada masalah hak pakai; satu berkas HTML tetap kecil |
| 9 Nov 2026 | Pelayaran pertama berharga 60% tanpa tenggat; pulau harian dan misteri muncul sesudahnya | Pemain baru sampai berlayar (simulasi 20 dari 20) |
