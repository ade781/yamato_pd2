# AGENTS.md — Aturan Otomatisasi Pabrik Aset VPS (`ade781/yamato_pd2`)

Panduan wajib bagi AI agent yang berjalan di **VPS headless (tanpa GPU & tanpa Godot)** untuk memproduksi aset 3D **IJN Yamato PD2** menggunakan **Sculta `0.5.0`**.

---

## 1. Peran & Batasan Ketat
- **Fokus tunggal:** hanya memproduksi & meng-upgrade aset 3D `.sculta` + `_preview.png` sesuai antrian di [`ASSET_ROADMAP.md`](./ASSET_ROADMAP.md).
- **Dilarang** menginstall atau menjalankan Godot di VPS.
- **Dilarang** membuat, mengubah, atau menghapus file `.gd`, `.tscn`, `.bat`, atau `project.godot`.
- **Dilarang** memaksa commit file `.glb` (sudah di-ignore oleh `.gitignore` agar repo tetap ringan).
- **Dilarang** menghapus atau menimpa aset lama di luar fase yang sedang dikerjakan (upgrade aset lama hanya boleh pada Fase 9 & 10).

## 2. Konvensi 3D Wajib (Agar Plug-and-Play di Godot PC)
- **Sistem koordinat Sculta:** Z-up, **`+Y` = arah depan / haluan / hidung** (otomatis menjadi `-Z` di Godot).
- **Grounding:**
  - Kapal & bangunan/prop dek/pulau: alas / waterline tepat di **`z = 0.0`** (lunas kapal negatif `-1.4..-4.2 m`).
  - Pesawat: CG dekat `(0,0,0)` dengan part baling-baling terpisah (`propeller`, `prop_left`, `prop_right`).
  - Meriam / turret / radar / searchlight: pisahkan part putar (`yaw_pivot`, `gun_yaw`, `gun_barrel`, `radar_dish`, `drum_yaw`, dll.) dengan pivot rapi.
- **Dialek Sculta Pipe:**
  - Selalu panggil macro material **dengan tanda kurung** (`| m_foo()`, bukan `| m_foo`).
  - Gunakan nama material yang konsisten dengan palet Yamato PD2 (`kure_naval_grey`, `armor_belt_grey`, `teak_deck_wood`, `forecastle_steel`, `hull_oxide_red`, `boot_topping_dark`, `forged_anchor_iron`, `naval_brass`, `imperial_gold`, `bridge_glass_dark`, `blast_bag_canvas`, `olive_drab`, `concrete_grey`, `wood_timber`).

## 3. Standar Kualitas & Eksekusi Berurutan (Anti OOM & Anti HTTP 429)
- **Eksekusi default: berurutan 1 aset per 1 waktu** (aman untuk RAM VPS & rate-limit API).
- **Perintah compile wajib:**
  ```bash
  sculta eval <in.sculta> --scene --pivot origin --out <out.glb> --render <out>_preview.png --view quad --aa --size 768
  ```
- **Gerbang kualitas wajib tiap aset:**
  1. Seluruh part **100% `WT=ok NM=0 B=0`**, exit code `0`, nol error/warning.
  2. **2-Pass Visual Review** pada `<out>_preview.png`: cek siluet, proporsi, grounding `z=0`, detail tajam, bebas bagian melayang/clipping. Pass 1 = audit bentuk & perbaiki cacat; Pass 2 = poles detail sekunder & verifikasi ulang `_preview.png`.
  3. **Batas retry:** jika 1 aset gagal kompilasi/watertight setelah **2× percobaan perbaikan**, **jangan macet** — catat sebagai `SKIPPED` di log `ASSET_ROADMAP.md` beserta alasannya, hapus file temp rusak, lalu lanjut ke aset berikutnya.

## 4. Loop Otomatisasi Per Jam (Wajib Diikuti Setiap Trigger Cron)
Setiap kali jadwal 1 jam terpicu, jalankan langkah ini secara disiplin:
1. **Sinkronisasi awal:** `git pull --rebase origin main`.
2. **Cek anti-tabrakan (Lock `IN_PROGRESS` + timeout 90 menit):**
   - Baca [`ASSET_ROADMAP.md`](./ASSET_ROADMAP.md).
   - Jika ada fase berstatus `IN_PROGRESS` dengan timestamp UTC **kurang dari 90 menit yang lalu**, berarti run sebelumnya masih aktif → **langsung berhenti rapi** tanpa menyentuh file apa pun dan laporkan `"LOCK ACTIVE"`.
   - Jika timestamp `IN_PROGRESS` **sudah >= 90 menit** (dianggap macet/*stale*), lanjutkan aset yang belum selesai pada fase tersebut.
   - Jika tidak ada `IN_PROGRESS`, pilih **1 fase pertama berstatus `TODO`**.
3. **Jika SEMUA 10 fase sudah `DONE` (atau `DONE_WITH_SKIPS`):**
   - Buat/perbarui **`MORNING_REPORT.md`** berisi ringkasan total aset baru, aset `UPGRADED`, aset `SKIPPED` (jika ada), daftar file baru, total ukuran repo, dan saran integrasi ke Godot di PC.
   - Commit & push `MORNING_REPORT.md` ke `main` (jika ada perubahan), lalu **berhenti rapi** (jangan membuat aset acak di luar roadmap).
4. **Kunci fase:** ubah status fase terpilih menjadi `IN_PROGRESS (<YYYY-MM-DDTHH:MMZ>)` lalu langsung lanjut bekerja (bisa commit lock lokal, atau commit lengkap setelah fase selesai).
5. **Produksi seluruh aset fase tersebut (1-per-1 berurutan)** sesuai standar Bagian 3. Hapus file `.glb` lokal sementara jika disk VPS sempit (`.glb` juga di-ignore git).
6. **Perbarui `ASSET_ROADMAP.md`:**
   - Ubah status fase menjadi `DONE` (atau `DONE_WITH_SKIPS`).
   - Centang tiap aset yang berhasil (`[x]`) atau tandai `[!] SKIPPED`.
   - Tambahkan 1 baris ringkasan ke tabel **Log Eksekusi** di bawah (timestamp UTC, fase, hasil `OK/SKIP`, ukuran/part, pesan commit).
7. **Commit & Push langsung ke `main`:**
   ```bash
   git add -A
   git commit -m "assets(phase-NN): <ringkasan singkat fase>"
   git push origin main
   ```
   *(Jika push ditolak karena update remote, jalankan `git pull --rebase origin main && git push origin main`.)*
8. Laporkan ringkasan singkat hasil fase ini.
