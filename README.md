# Dashboard Pribadi · Strategi & Evaluasi

Dashboard pribadi Officer Strategi & Evaluasi DIV GA, di-host di GitHub Pages. Datanya disimpan **terenkripsi** (`data/tracker.enc.json`), jadi meski repo dan situs ini publik, isinya hanya bisa dibaca dengan kata sandi. Status tugas, CR, CoC dan KPI berasal dari tracker privat di claude.ai; eviden bisa diunggah langsung dari dashboard dan agenda diambil dari Google Calendar.

## View (sidebar kiri; tautan `#view` bisa dipakai langsung)

| View | Isi |
|---|---|
| `#kinerja` | Skor minggu ini dan target harian/mingguan (rutin CoC & MoM weekly CR tepat waktu 100%, semua tugas ≥ 90%, prioritas tinggi selesai sebelum Jumat 16.00, tugas lewat tenggat 0, KPI 4b ≤ hari kerja ke-3); beban 10 hari kerja; tren tepat waktu; kepatuhan KPI 4b; CR aktual vs rencana |
| `#kalender` | Agenda 14 hari dari Google Calendar (rapat CR, tenggat MoM, milestone CR, rutin) dengan status tugas terkait; daftar tugas yang belum ada di kalender + tombol **+ Google Calendar** |
| `#eviden` | Unggah eviden (dienkripsi di browser, disimpan ke `eviden/`), arsip eviden (buka/unduh), koneksi GitHub, perbarui data dashboard dari file |
| `#ringkasan` | CR terlambat + narasi otomatis; 4 KPI (progres tugas minggu ini, tugas lewat tenggat, indeks kemajuan CoC, status KPI 4b bulan berjalan); grafik progres CR; agenda 14 hari; komposisi status komitmen CoC; item Reengineering per laporan KPI 4b |
| `#rutin` | Matriks rutin: Weekly CR Kamis (ESPPD Re-Engineering 09.00) & Jumat (Aplikasi Layanan GA 09.30), cukup ditandai ✓ Selesai tanpa unggah eviden + tren 4 minggu. Rutin MoM/Rekap CoC dihentikan sejak 28 Nov 2026 (rekap sejak 18 Nov) |
| `#cr` | Daftar CR: progres, milestone berikut, status jadwal, milestone, isu & sumber |
| `#coc` | Arsip kartu CoC Sen–Kam sampai 27 Nov 2026 + rincian komitmen, catatan evaluasi (rutin CoC dihentikan sejak 28 Nov 2026) |
| `#kpi` | Eviden KPI 4b: tepat waktu/terlambat/proses, Managed Service & Reengineering, catatan |
| `#tugas` | Daftar tugas: hari ini / minggu ini / terlambat / aktif / selesai |

## Isi repo

| File | Fungsi |
|---|---|
| `index.html` | Halaman + layar kunci (CSP `script-src 'self'`, `noindex`) |
| `assets/dashboard.css`, `assets/dashboard.js` | Tampilan, grafik, dekripsi WebCrypto; tanpa CDN |
| `data/tracker.enc.json` | Data terenkripsi (AES-256-GCM, kunci PBKDF2-SHA256 600.000 iterasi) |
| `tools/ekspor_tracker.py` | Dump database tracker → JSON polos (profil `lengkap`) |
| `tools/validasi-data.mjs` | Cek struktur JSON polos sebelum enkripsi, atau cek amplop terenkripsi |
| `tools/kalender_gcal.py` | Acara Google Calendar (list_events) → blok `kalender` di data |
| `data/eviden.enc.json` | Indeks eviden terenkripsi (daftar file, jenis, tanggal, tugas terkait) |
| `data/status.enc.json` | Status tugas dari tombol **✓ Selesai** / **Mulai** di dashboard (terenkripsi) |
| `eviden/YYYY/MM/*.bin` | File eviden terenkripsi (`DSE2` + iv + AES-256-GCM dengan kunci eviden; file lama `DSE1` memakai kata sandi) |
| `tools/sinkron-dashboard.mjs` | Ambil eviden & status dari repo, dekripsi dengan kunci eviden, untuk disalin ke tracker |
| `tools/enkripsi-data.mjs` | JSON polos → `tracker.enc.json` (dan `--buka` untuk uji dekripsi) |
| `.github/workflows/validasi.yml` | Cek otomatis: data tetap terenkripsi, tidak ada file polos/aset eksternal |

## Rencana progres CR

CR yang punya field `rencana` (daftar rentang `mulai`–`selesai` per sub-task, dibaca dari warna Gantt timeline) mendapat garis “rencana per hari ini” di grafik CR. Nilainya = rata-rata porsi jadwal tiap sub-task yang sudah lewat pada hari itu, sehingga bergerak otomatis setiap hari. Saat ini tersedia untuk ESPPD Lisdes (Timeline v2, Tahap 1) dan ESPPD Re-Engineering Ultimate; CR lain perlu jadwal sub-task dari vendor.

## Keamanan

- Enkripsi dan dekripsi terjadi di browser/komputer; kata sandi tidak pernah dikirim ke server mana pun dan tidak disimpan di repo.
- "Ingat di perangkat ini" menyimpan kata sandi di `localStorage` browser itu saja. Tanpa centang, kata sandi hanya bertahan sampai tab ditutup. Tombol **Kunci dashboard** menghapusnya.
- Situs `joshfrans.github.io` memakai satu origin untuk semua repo Pages Anda, jadi jangan centang "Ingat" di komputer bersama.
- Riwayat commit menyimpan versi data lama yang terenkripsi dengan kata sandi yang sama. Jika kata sandi bocor, ganti kata sandi **dan** anggap data lama ikut terbaca.
- Token GitHub hanya berlaku untuk repo ini dengan izin Contents. Jika perangkat hilang, cabut token di github.com → Settings → Personal access tokens.
- CSP hanya mengizinkan koneksi ke situs sendiri dan `api.github.com`.
- `.gitignore` menolak `data/tracker.json` polos. Workflow juga gagal jika ada JSON polos di `data/`.

## Unggah eviden dari dashboard

1. Buat token GitHub sekali: github.com → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → *Generate new token*. Repository access: **Only select repositories → dashboard-pribadi**. Permissions → Repository → **Contents: Read and write**. Expiration 90 hari.
2. Di dashboard → **Unggah eviden** → **Koneksi GitHub** → tempel token → **Uji & simpan token**. Token disimpan di perangkat itu saja, terenkripsi dengan kata sandi dashboard.
3. Pilih jenis eviden, tanggal, keterangan, file → **Unggah eviden**. File dienkripsi di browser lalu disimpan ke `eviden/`; indeks `data/eviden.enc.json` diperbarui; tugas terkait (MoM/Rekap CoC, MoM weekly CR, KPI 4b) otomatis ditandai selesai.
4. Nama file asli, jenis dan keterangan hanya ada di indeks terenkripsi. Di repo publik yang terlihat hanya nama acak seperti `eviden/2026/10/20261007-xxxx.bin`.

Eviden MoM/Rekap CoC tampil di menu **Eviden CoC** pada tanggalnya, dengan tombol **⤓ MoM / ⤓ Rekap** untuk mengunduh file asli. Eviden lama dan hasil evaluasi yang ada di tracker diberi tautan **↗** ke tracker.

## Tombol aksi & sinkron otomatis

- Setiap tugas yang belum selesai punya tombol **✓ Selesai** (di Fokus hari ini dan Daftar tugas) dan **Mulai** (Daftar tugas). Status disimpan terenkripsi di `data/status.enc.json`; muncul notifikasi dengan tombol **Batalkan**.
- Status dari dashboard hanya bisa *menaikkan* status tracker (belum → proses → selesai), tidak pernah menurunkan.
- Tugas terjadwal **Sinkron Dashboard → Tracker** (hari kerja 06.31, 12.31, 17.31 WIB) menjalankan `tools/sinkron-dashboard.mjs`: eviden baru disalin ke tracker (MoM/Rekap CoC dikonversi ke PDF dan masuk koleksi `coc`, lalu dievaluasi otomatis 17.55) dan status tugas disalin ke koleksi `tasks`.
- Kunci eviden (32 byte acak) disimpan di database tracker privat (`sistem/kunci-eviden`) dan di dalam `tracker.enc.json` yang terenkripsi kata sandi. Kunci ini **tidak** pernah ada di repo dalam bentuk terbuka. Jika diganti, file `DSE2` lama perlu dienkripsi ulang.

## Google Calendar

Agenda di menu **Kalender** diambil Claude dari Google Calendar setiap kali data diperbarui (`tools/kalender_gcal.py`), lalu ikut dienkripsi. Setiap acara punya tombol **Buka** ke Google Calendar. Tugas yang belum ada di kalender punya tombol **+ Google Calendar** (membuka formulir acara yang sudah terisi).

## Memperbarui data

Minta Claude: **"perbarui dashboard pribadi"**. Claude mengekspor tracker dan agenda Google Calendar, memvalidasi, mengenkripsi, lalu mengirim `tracker.enc.json` baru.
Di dashboard → **Unggah eviden** → **Perbarui data dashboard** → pilih file itu → **Perbarui data**. (Cara lama tetap bisa: unggah ke folder `data/` di github.com.)

Manual:

```bash
python3 tools/kalender_gcal.py events.json kalender.json
python3 tools/ekspor_tracker.py <folder_dump> data/tracker.json --profil lengkap --kalender kalender.json
node tools/validasi-data.mjs data/tracker.json
DSE_SANDI='kata sandi' node tools/enkripsi-data.mjs data/tracker.json data/tracker.enc.json
rm data/tracker.json
```

Cache-busting `?v=YYYYMMDD-N` di `index.html` dinaikkan setiap kali `dashboard.css`/`dashboard.js` berubah.
