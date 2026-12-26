# IJN Yamato PD2 — Sculta 3D Asset Repository

Repository ringan khusus **produksi aset 3D PD2** menggunakan **Sculta `0.5.0`** (tanpa GPU / tanpa Godot — cocok untuk VPS headless).
Seluruh file `.glb`, `.gd`, `.tscn`, dan launcher Godot disimpan di PC lokal (diabaikan oleh `.gitignore`).

## Setup Cepat di VPS
```bash
# Install Sculta 0.5.0 (Rust 1.82+)
git clone https://github.com/wrong-nebula/sculta.git
cd sculta && cargo build --release
# (alternatif tanpa compile Rust: npx -y sculta-3d)

# Clone repo aset ini
git clone https://github.com/ade781/yamato_pd2.git
```

## Compile & Validasi Aset
```bash
sculta eval <in.sculta> --scene --pivot origin --out <out.glb> --render <out>_preview.png --view quad --aa --size 768
```
- Wajib seluruh part **`WT=ok NM=0 B=0`**.
- **Inspeksi visual** `<out>_preview.png` (siluet, grounding `z=0`, bebas clipping/melayang).

## Konvensi Wajib
- **Koordinat Sculta:** Z-up, **`+Y` = depan / haluan / hidung** (jadi `-Z` di Godot).
  - Kapal & bangunan pulau: grounding / waterline **`z = 0.0`** (lunas kapal negatif).
  - Pesawat: CG dekat `(0,0,0)` dengan part baling-baling terpisah (`propeller`, `prop_left`, `prop_right`).
  - Meriam / turret / radar: pisahkan node putar (`yaw_pivot` / `gun_yaw` / `gun_barrel` / `radar_dish`).
- **Dialek Sculta Pipe:** panggil macro material dengan tanda kurung (`| m_foo()`, bukan `| m_foo`).
- **Struktur folder:** `models/01_yamato_46cm/`, `assets/ships/`, `assets/aircraft/`, `assets/props/`, `assets/yamato_full/`, `assets/island_airbase/`.
