# AGENTS.md: Mintless

Berkas ini untuk AI apa pun (Claude, Codex, OpenCode, Gemini, ChatGPT) dan orang yang melanjutkan projek. `CLAUDE.md` dan `GEMINI.md` hanya menunjuk ke sini. README.md berbahasa Inggris dan dibaca juri; jangan diganti.

## 1. Projek ini

Mintless adalah game kota kecil di NEAR testnet: 40 pedagang saling barter lima barang, satu barang jadi uang dengan sendirinya (bukan karena kode menamainya), lalu badai mengubah barang mana yang awet dan uang berpindah. Pemain terdampar di pulau, memancing, menukar, dan membayar tukang kapal dengan barang yang paling diterima kota. Aturan kota ada di satu berkas (`rules/town.js`), mesinnya deterministik, dan kontrak testnet `mintless-mvznw81o.testnet` tidak punya kunci akses, fungsi cetak, atau admin. Dibuat untuk NEAR Hackathon 2026 (track Games With Real Economies), tersubmit 15 Nov 2026. Tim: Dex Bennett, Rosa, Michelle, Esther.
Status: MVP 1: Belum (65%), dicek 1 Des 2026. 4 dari 6 fitur PASS; sisanya uji keseruan oleh Dex (F-05) dan juri bayangan LULUS (F-06). Rincian: `docs/BLUEPRINT.md`.

## 2. Urutan baca

1. `README.md` (versi juri, Inggris) dan bagian "For maintainers" di dasarnya
2. `docs/BLUEPRINT.md` bagian 1 sampai 3: posisi dan tugas berikutnya
3. `docs/PRD.md` bagian 4 dan 5: lingkup MVP 1 dan kriteria terima
4. `docs/ARSITEKTUR.md`: sebelum menyentuh kode
5. `docs/WORKFLOW.md`: sebelum menjalankan, menguji, commit
6. `docs/PROSES-BISNIS.md`, `docs/RIWAYAT.md`, `docs/KARYA.md`, `CLAIMS.md`: bila perlu konteks

**Tugas berikutnya:** tidak ada yang bisa dikerjakan AI sendirian. ITM-06 (`--strict` untuk verify-chain) selesai 1 Des 2026. ITM-07 sampai ITM-09 butuh izin pemilik atau manusia (`docs/BLUEPRINT.md` bagian 3).

## 3. Perintah persis

Semua dari akar repo. Tidak ada `npm install` untuk game, tes, dan skrip bukti.

| Untuk | Perintah | Folder | Status uji |
|---|---|---|---|
| Satu perintah juri | `npm run judge` | akar | teruji 1 Des 2026 (kode 0, 5,5 detik, `pass 70`, 500/500, tiga `PASS`) |
| Jalankan lokal | `npm start` (`PORT` mengubah port 5173) | akar | teruji 1 Des 2026 di port 5199, server dimatikan |
| Uji | `npm test` | akar | teruji 1 Des 2026 (`pass 70`, `fail 0`) |
| Bukti statistik | `npm run proof` | akar | teruji 1 Des 2026 (500/500) |
| Bukti chain, baca saja | `npm run verify:chain` | akar | teruji 1 Des 2026 (tiga `PASS`) |
| Build satu berkas | `npm run bundle` | akar | teruji 1 Des 2026 (989 KB, 51 KB) |
| Tes kontrak Rust | `npm run test:contract` | akar | gagal di laptop pemilik (BUG-01); diuji lewat CI |
| Build kontrak | `npm run build:contract` | akar | gagal di laptop pemilik (BUG-01); diuji lewat CI |
| Cek wasm | `npm run check:wasm` | akar | belum dijalankan lokal; diuji lewat CI |
| Deploy testnet | `npm --prefix tools install` lalu `npm run deploy:testnet` | akar | dari `package.json`, belum dijalankan; MENIMPA `web/chain.json` dan `tools/chain-report.txt`; hanya dengan izin pemilik |

Lint atau cek tipe: tidak ada.

## 4. Aturan kerja

- Identitas commit: `Stylenexy <335611836+Stylenexy@users.noreply.github.com>`. Set per repo: `git config user.name Stylenexy` dan `git config user.email 335611836+Stylenexy@users.noreply.github.com`.
- Tanpa trailer atau branding alat AI di commit, PR, kode, dan dokumen (tidak ada "Co-Authored-By" AI, tidak ada "Generated with ...").
- Satu commit = satu perubahan yang bisa dijelaskan. Judul `ITM-xx: apa yang berubah`; badan berisi kenapa + bukti (tes, angka, URL).
- Cabang: `main` adalah satu-satunya cabang yang didukung. Kerja di cabang sendiri, digabung lewat pull request dengan basis `main`; jangan menumpuk PR.
- Push: dilakukan pemilik lewat antrean rilis (akun GitHub dijaga dari rentetan operasi); tanpa jalur itu, commit lokal saja.
- Deploy produksi (Vercel `mintless-island`, kontrak testnet baru): hanya sesudah pemilik mengizinkan. Pratinjau boleh kapan saja.
- Selesai satu ITM: perbarui `docs/BLUEPRINT.md` (status + bukti). Status MVP 1 berubah: perbarui README bagian "For maintainers" dan bagian 1 berkas ini.
- `rules/town.js` terkunci oleh hash di kontrak yang tayang: mengubah satu karakter di `SALT_TOWN` membuat `npm run verify:chain` gagal. Ubah hanya bersama kontrak baru (ITM-07).
- Klaim publik (README, CLAIMS) hanya yang bisa dibuktikan perintah; jangan menulis lebih kuat dari `CLAIMS.md`.
- Bahasa dokumen Paket Lanjut: Indonesia, kalimat pendek, tanpa tanda pisah panjang. README, CLAIMS, kode, UI game: Inggris.

## 5. Definisi selesai

- Satu ITM selesai bila semua kriteria `PASS`-nya terbukti dan buktinya ditulis di BLUEPRINT.
- Selalu: `npm run judge` hijau (kode 0, `pass 70`, tiga `PASS`; jumlah tes yang berubah diperbarui di README dan docs), cek sebelum push (`docs/WORKFLOW.md` bagian 7) bersih, CI GitHub hijau untuk dua pekerjaannya.
- Perubahan di game: situs live atau `npm start` menjawab 200 dan alur Play sampai layar akhir dicoba di layar 360 px.

## 6. Larangan

- Jangan menulis nilai rahasia (kunci, token, password, isi `.env`, isi `.keys/`) ke kode, dokumen, commit, atau chat. Nama env var boleh.
- Jangan memasukkan data pribadi orang lain (nomor HP, email, foto, isi chat).
- Jangan menghapus berkas atau data; pindahkan ke arsip dan catat.
- Jangan menulis ulang riwayat git, force push, atau mengubah cabang utama tanpa izin pemilik.
- Jangan deploy produksi atau mengubah layanan berbayar tanpa izin pemilik.
- Jangan menambah fungsi cetak, pemilik, admin, atau metode pembaruan ke kontrak; jangan mengubah klaim "0 kunci" tanpa menjalankan `npm run verify:chain`.
- Jangan menulis ulang teks README juri selain bagian "For maintainers" dan kalimat yang diminta ITM.
- Jangan menjalankan `npm run deploy:testnet` atau membuka akun testnet baru tanpa izin; jangan menaruh `dist/`, `contract/target/`, `.keys/`, atau `art-src/` ke git.
- Jangan membiarkan game, server `npm start`, atau tab pratinjau menyala sesudah uji.

## 7. Kalau ragu

Jangan menebak. Tulis pertanyaannya di `docs/BLUEPRINT.md` bagian 7 dengan penanda `? — tanya Dex`, kerjakan ITM lain yang tidak bergantung pada jawaban itu, lalu sebut pertanyaannya di laporan.

## 8. Di laptop Dex

**Di laptop Dex:** vault projek ada di `C:\AT Kuliah\All of Hackathon\NEAR-Hackathon\kota-tanpa-cetak-uang\.dex\` (baca `00-MULAI.md`, `20-TUGAS.md`, akhir `STATE.md`, dan `50-BANGUN\` karena bisa lebih baru dari paket ini); kartu projek: `near-hackathon-2026.md` di `20-PROJEK` Dex-Brain; folder `.dex/` di dalam repo ini hanya berisi log lokal dan diabaikan git.
