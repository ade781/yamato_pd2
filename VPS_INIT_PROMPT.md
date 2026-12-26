# Prompt Inisialisasi & Jadwal Otomatis VPS (`ade781/yamato_pd2`)

Dua prompt siap *copy-paste* untuk menjalankan **pabrik aset 3D PD2 semalaman di VPS headless** (tanpa GPU & tanpa Godot).

---

## Prompt 1 — Inisialisasi VPS dari Nol (Jalankan Sekali)

````text
Saya bekerja di **VPS headless (tanpa GPU dan tanpa Godot)** khusus untuk **memproduksi aset 3D PD2 sebanyak-banyaknya** untuk proyek **IJN Yamato PD2** menggunakan **Sculta 0.5.0**. Tolong siapkan lingkungan kerja dari awal:

1. Pastikan `git` tersedia, lalu install **Sculta 0.5.0** (pilih yang paling cepat):
   - Native Rust (direkomendasikan, Rust 1.82+):
     `git clone https://github.com/wrong-nebula/sculta.git && cd sculta && cargo build --release`
     (tambahkan `target/release` ke `PATH`, atau catat path binary `sculta`).
   - Alternatif tanpa Rust (Node.js/WASM): `npx -y sculta-3d --version`.
   - **TIDAK PERLU install Godot** di VPS ini.

2. Clone repo aset Yamato:
   `git clone https://github.com/ade781/yamato_pd2.git`
   (Pastikan kredensial `git push` ke `origin main` sudah aktif agar commit otomatis bisa berjalan.)

3. Baca seluruh file panduan di dalam repo:
   - `README.md`
   - `AGENTS.md`
   - `ASSET_ROADMAP.md`

4. Verifikasi kesiapan:
   - Jalankan `sculta --version` (atau `npx -y sculta-3d --version`).
   - Hitung jumlah `.sculta` yang sudah ada (baseline awal: `57` file).
   - Cek status fase pertama di `ASSET_ROADMAP.md`.
   - Laporkan kesiapan lengkap tanpa memulai produksi dulu, atau tunggu instruksi saya untuk menjalankan jadwal tiap 1 jam.
````

---

## Prompt 2 — Jadwal Otomatis Tiap 1 Jam (`/schedule` atau Cron `0 * * * *`)

Tempelkan prompt ini ke fitur jadwal Antigravity di VPS dengan interval **setiap 1 jam (`0 * * * *`)**:

````text
Jalankan **1 siklus produksi aset otomatis** di repo `yamato_pd2` dengan mengikuti **100% aturan di `AGENTS.md`**:

1. Masuk ke folder repo `yamato_pd2` dan jalankan `git pull --rebase origin main`.
2. Baca `AGENTS.md` dan `ASSET_ROADMAP.md`.
3. Cek anti-tabrakan:
   - Jika ada fase berstatus `IN_PROGRESS` dengan timestamp UTC **< 90 menit yang lalu**, berhenti rapi dan laporkan `"LOCK ACTIVE — dilewati"`.
   - Jika `IN_PROGRESS` sudah **>= 90 menit** (stale), lanjutkan aset yang belum selesai pada fase tersebut.
   - Jika tidak ada `IN_PROGRESS`, ambil **1 fase pertama berstatus `TODO`**.
4. Jika semua 10 fase sudah selesai (`DONE` / `DONE_WITH_SKIPS`), buat/perbarui `MORNING_REPORT.md` (ringkasan total aset baru, upgraded, skipped, & daftar file), commit & push ke `main` jika ada perubahan, lalu **berhenti rapi**.
5. Tandai fase terpilih sebagai `IN_PROGRESS (<UTC_ISO>)`, lalu bangun aset pada fase itu **berurutan 1-per-1** menggunakan Sculta 0.5.0:
   - `sculta eval <in.sculta> --scene --pivot origin --out <out.glb> --render <out>_preview.png --view quad --aa --size 768`
   - Pastikan **100% part `WT=ok NM=0 B=0`**.
   - Lakukan **2-pass inspeksi visual** `<out>_preview.png` (grounding `z=0`, siluet, detail, bebas clipping/melayang).
   - Jika 1 aset gagal 2× perbaikan, tandai `SKIPPED` di log dan lanjut ke aset berikutnya (jangan macet).
6. Update status fase & checklist serta tambah baris di tabel **Log Eksekusi** pada `ASSET_ROADMAP.md`.
7. Commit & push langsung ke `main` (jangan commit `.glb`, ikuti `.gitignore`):
   `git add -A && git commit -m "assets(phase-NN): <ringkasan>" && git push origin main`
   (Jika ditolak, lakukan `git pull --rebase origin main && git push origin main`.)
8. Berikan laporan singkat: fase yang dikerjakan, aset `OK` / `SKIPPED`, dan hash commit yang ter-push.
````

---

## Tips Pemakaian
- Untuk memicu **10 fase semalaman**, cukup set jadwal `0 * * * *` (setiap 1 jam) dengan `MaxIterations = 12` (cadangan 2 tick jika ada retry).
- Pagi hari di PC Windows: cukup buka folder proyek Yamato dan jalankan **`git pull origin main`**, lalu baca **`MORNING_REPORT.md`** dan lihat semua `_preview.png` baru!
- Jika ingin langsung menghentikan otomatisasi dari jauh, cukup ubah status fase tersisa menjadi `PAUSED` atau hapus jadwalnya di VPS.
