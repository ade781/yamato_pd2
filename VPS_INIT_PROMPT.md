# Prompt Inisialisasi & Jadwal Otomatis 12× Factory (`ade781/yamato_pd2`)

Dua prompt siap *copy-paste* untuk menjalankan **pabrik aset 3D PD2 skala 12× (50 aset/fase, 10 subagent paralel, tiap 30 menit)**.

---

## Prompt 1 — Inisialisasi dari Nol (Jalankan Sekali)

````text
Saya bekerja di lingkungan produksi aset **IJN Yamato PD2** menggunakan **Sculta (`sculta-3d` / `0.5.1` WASM atau `0.5.0` native)** mode **12× Factory**. Siapkan lingkungan kerja:

1. Pastikan `git` dan `node`/`npx` tersedia (atau binary `sculta` native). Tidak perlu install Godot.
2. Clone repo `https://github.com/ade781/yamato_pd2.git` dan pastikan kredensial `git push origin main` aktif.
3. Baca seluruh file panduan:
   - `README.md`
   - `AGENTS.md`
   - `ASSET_ROADMAP.md`
   - `ASSET_MANIFEST.md`
4. Verifikasi `npx -y sculta-3d --version` (atau `sculta --version`), hitung jumlah `.sculta`, dan cek fase `TODO` pertama.
````

---

## Prompt 2 — Jadwal Otomatis Tiap 30 Menit Mulai 12:00 WIB (`0,30 * * * *`)

````text
Jalankan **1 siklus produksi aset 12× Factory (50 aset, 10 subagent paralel × 5 aset)** di repo `yamato_pd2` mengikuti 100% aturan di `AGENTS.md`:

1. Jalankan `git pull --rebase origin main`.
2. Baca `AGENTS.md`, `ASSET_ROADMAP.md`, dan `ASSET_MANIFEST.md`.
3. Cek anti-tabrakan:
   - Jika ada fase `IN_PROGRESS` < 45 menit, berhenti rapi dan laporkan `"LOCK ACTIVE"`.
   - Jika `IN_PROGRESS` >= 45 menit (*stale*), lanjutkan aset yang belum selesai di fase tersebut.
   - Jika tidak ada `IN_PROGRESS`, ambil **1 fase pertama berstatus `TODO`**.
4. Jika semua fase (`1`, `1B`, `2`–`24`) sudah `DONE` / `DONE_WITH_SKIPS`, perbarui `MORNING_REPORT.md`, commit & push jika ada perubahan, hentikan cron, lalu berhenti rapi.
5. Kunci fase terpilih: `IN_PROGRESS (<UTC_ISO>)`.
6. Bagi **50 aset** pada fase tersebut ke **10 subagent paralel (5 aset/subagent)**. Tiap subagent wajib:
   - Memisahkan seluruh **node animasi standar** (`yaw_pivot`, `gun_yaw`, `gun_pitch`, `gun_barrel`, `radar_dish`, `propeller`, `rudder`, `hatch_lid`, `door_hinge`, `crane_boom`, `wheel_fl/fr/rl/rr`, dll.).
   - Compile: `npx -y sculta-3d eval <in.sculta> --scene --pivot origin --out <out.glb> --render <out>_preview.png --view quad --size 512`.
   - Wajib **100% `WT=ok NM=0 B=0`**, grounding `z=0.0` (kapal: lunas negatif jika waterline), `+Y` haluan depan.
   - Melakukan **2-pass visual review** pada `_preview.png`.
   - Batas **2× retry per aset** → jika tetap gagal, laporkan `SKIPPED` beserta alasan & lanjut.
   - Hapus **hanya `.glb` miliknya sendiri** (larangan wildcard `*.glb`).
7. Koordinator memverifikasi ringkasan seluruh 10 subagent, *spot-check* 2–4 `_preview.png`, hapus semua `.glb` lokal sementara.
8. Perbarui `ASSET_MANIFEST.md` (tambahkan path, parts, status WT, node animasi) dan `ASSET_ROADMAP.md` (status fase, checklist `[x]`/`[!]`, baris Log Eksekusi).
9. Commit & push langsung ke `main` (`assets(phase-NN): <ringkasan>`) dengan author lokal (`master arya ade wiguna <adabtasi.baru@Gmail.com>`).
````

---

## Tips Pemakaian
- Jadwal baru dimulai **`12:00 WIB` (`2026-12-27T12:00+07:00`)**, berulang setiap **30 menit** (`0,30 * * * *`) sampai seluruh **18 fase tersisa (Fase 7–24)** selesai.
- Total target akhir: **~1.201 aset `.sculta`** (`301` selesai + `18 × 50 = 900` baru).
