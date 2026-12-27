# AGENTS.md — Aturan Otomatisasi Pabrik Aset 12× (`ade781/yamato_pd2`)

Panduan wajib bagi AI agent untuk memproduksi aset 3D **IJN Yamato PD2** secara massal menggunakan **Sculta (`sculta-3d` / `0.5.1` WASM atau `0.5.0` native)** dengan mode **12× Factory (10 subagent paralel × 5 aset = 50 aset per fase)**, berjalan **setiap 30 menit mulai `12:00 WIB`**.

---

## 1. Peran & Batasan Ketat
- **Fokus tunggal:** hanya memproduksi & meng-upgrade aset 3D `.sculta` + `_preview.png` sesuai antrian di [`ASSET_ROADMAP.md`](./ASSET_ROADMAP.md), serta memperbarui [`ASSET_MANIFEST.md`](./ASSET_MANIFEST.md).
- **Dilarang** menginstall atau menjalankan Godot di VPS/environment produksi ini.
- **Dilarang** membuat, mengubah, atau menghapus file `.gd`, `.tscn`, `.bat`, atau `project.godot`.
- **Dilarang** memaksa commit file `.glb` (sudah di-ignore oleh `.gitignore` agar repo tetap ringan).
- **Dilarang** menghapus file `.glb` milik subagent lain dengan wildcard `*.glb` — tiap subagent wajib menghapus **hanya `.glb` miliknya sendiri berdasarkan nama file persis**.
- **Dilarang** menghapus atau menimpa aset lama di luar fase yang sedang dikerjakan (upgrade aset lama hanya boleh pada Fase 9, 10, & 24).

## 2. Konvensi 3D & Node Animasi Wajib (Agar Plug-and-Play di Godot PC)
- **Sistem koordinat Sculta:** Z-up, **`+Y` = arah depan / haluan / hidung** (otomatis menjadi `-Z` di Godot).
- **Grounding:**
  - Bangunan / prop dek / pulau / kendaraan / karakter: alas tepat di **`z = 0.0`**.
  - Kapal waterline: waterline tepat di **`z = 0.0`** (lunas kapal negatif `-1.4..-4.2 m`).
  - Pesawat: CG dekat `(0,0,0)` dengan part baling-baling terpisah (`propeller`, `prop_left`, `prop_right`).
- **Node Animasi Terpisah (Wajib untuk Semua Aset Bergerak/Interaktif):**
  - Gunakan nama node konsisten: `yaw_pivot`, `gun_yaw`, `gun_pitch`, `gun_barrel`, `turret_yaw`, `director_yaw`, `radar_dish`, `drum_yaw`, `propeller`, `rudder`, `hatch_lid`, `door_hinge`, `door_hinge_l`, `door_hinge_r`, `crane_boom`, `crane_hook`, `winch_drum`, `ramp_hinge`, `wheel_fl`, `wheel_fr`, `wheel_rl`, `wheel_rr`, `wheel_rl2`, `wheel_rr2`, `flag_cloth`, `head_pivot`, `arm_left`, `arm_right`, `canopy_sway`, `bob_pivot`, `gate_hinge`, `boom_pivot`.
  - Seluruh node animasi tiap aset wajib dicatat di [`ASSET_MANIFEST.md`](./ASSET_MANIFEST.md) beserta path, jumlah part, dan status watertight.
- **Dialek Sculta Pipe:**
  - Selalu panggil macro material **dengan tanda kurung** (`| m_foo()`, bukan `| m_foo`).
  - Selalu panggil `rot()` di origin **sebelum** `move()`.
  - Untuk `torus()`, parameter cincin adalah `rings=`, bukan `tube_segs=`.
  - Gunakan nama material konsisten dengan palet Yamato PD2 (`kure_naval_grey`, `armor_belt_grey`, `teak_deck_wood`, `forecastle_steel`, `hull_oxide_red`, `boot_topping_dark`, `forged_anchor_iron`, `naval_brass`, `imperial_gold`, `bridge_glass_dark`, `blast_bag_canvas`, `olive_drab`, `concrete_grey`, `wood_timber`).

## 3. Standar Kualitas & Eksekusi 12× (10 Subagent Paralel × 5 Aset)
- **Arsitektur batch per fase:** **50 aset per fase**, dibagi rata ke **10 subagent paralel (5 aset per subagent)**.
- **Perintah compile wajib:**
  ```bash
  npx -y sculta-3d eval <in.sculta> --scene --pivot origin --out <out.glb> --render <out>_preview.png --view quad --size 512
  ```
  *(Jika binary native `sculta` terpasang, `sculta eval ...` juga valid. Flag `--aa` tidak tersedia di `sculta-3d` WASM.)*
- **Gerbang kualitas wajib tiap aset:**
  1. Seluruh part **100% `WT=ok NM=0 B=0`**, exit code `0`, nol error/warning.
  2. **2-Pass Visual Review** oleh masing-masing subagent pada `<out>_preview.png`: cek siluet, proporsi, grounding `z=0`, detail tajam, bebas bagian melayang/clipping. Pass 1 = audit bentuk & perbaiki cacat; Pass 2 = poles detail sekunder & verifikasi ulang `_preview.png`.
  3. **Audit koordinator:** sebelum commit & push, koordinator memverifikasi ringkasan seluruh 10 subagent dan melakukan *spot-check* minimal 2–4 `_preview.png`.
  4. **Batas retry:** jika 1 aset gagal kompilasi/watertight setelah **2× percobaan perbaikan**, **jangan macet** — catat sebagai `SKIPPED` di `ASSET_ROADMAP.md` beserta alasannya, hapus file temp rusak, lalu lanjut ke aset berikutnya.
  5. Hapus seluruh file `.glb` lokal sementara setelah validasi agar disk tetap bersih.

## 4. Loop Otomatisasi Per 30 Menit (Wajib Diikuti Setiap Trigger Cron)
Setiap kali jadwal 30 menit terpicu (mulai **12:00 WIB**, cron `0,30 * * * *`), jalankan langkah ini secara disiplin:
1. **Sinkronisasi awal:** `git pull --rebase origin main`.
2. **Cek anti-tabrakan (Lock `IN_PROGRESS` + timeout 45 menit):**
   - Baca [`ASSET_ROADMAP.md`](./ASSET_ROADMAP.md).
   - Jika ada fase berstatus `IN_PROGRESS` dengan timestamp UTC **kurang dari 45 menit yang lalu**, berhenti rapi tanpa menyentuh file apa pun dan laporkan `"LOCK ACTIVE"`.
   - Jika timestamp `IN_PROGRESS` **sudah >= 45 menit** (*stale*), lanjutkan aset yang belum selesai pada fase tersebut.
   - Jika tidak ada `IN_PROGRESS`, pilih **1 fase pertama berstatus `TODO`**.
3. **Jika SEMUA fase (`1`, `1B`, `2`–`24`) sudah `DONE` atau `DONE_WITH_SKIPS`:**
   - Buat/perbarui **`MORNING_REPORT.md`** berisi ringkasan total aset baru, aset `UPGRADED`, aset `SKIPPED`, jumlah node animasi, total ukuran repo, dan saran integrasi ke Godot di PC.
   - Commit & push `MORNING_REPORT.md` ke `main` (jika ada perubahan), hentikan cron, lalu **berhenti rapi**.
4. **Kunci fase:** ubah status fase terpilih menjadi `IN_PROGRESS (<YYYY-MM-DDTHH:MMZ>)`.
5. **Produksi 50 aset fase tersebut** dengan memecah ke **10 subagent paralel (5 aset/subagent)** sesuai Bagian 2 & 3.
6. **Perbarui `ASSET_MANIFEST.md`:** tambahkan baris untuk setiap aset `OK` (path, fase, part count, status `WT=ok`, daftar node animasi, catatan).
7. **Perbarui `ASSET_ROADMAP.md`:**
   - Ubah status fase menjadi `DONE` (atau `DONE_WITH_SKIPS`).
   - Centang tiap aset yang berhasil (`[x]`) atau tandai `[!] SKIPPED`.
   - Tambahkan 1 baris ringkasan ke tabel **Log Eksekusi** di bawah (timestamp UTC, fase, hasil `OK/SKIP`, catatan, commit).
8. **Commit & Push langsung ke `main`:**
   ```bash
   git add -A
   git commit -m "assets(phase-NN): <ringkasan singkat fase>"
   git -c http.postBuffer=524288000 push origin main
   ```
   *(Jika push ditolak karena update remote, jalankan `git pull --rebase origin main && git -c http.postBuffer=524288000 push origin main`.)*
9. Laporkan ringkasan singkat hasil fase ini.
