# ASSET_MANIFEST.md — Katalog Aset & Node Animasi (IJN Yamato PD2)

> Diperbarui otomatis setiap selesai 1 fase. Berisi path `.sculta`, status watertight, jumlah part, dan daftar **node animasi terpisah** untuk integrasi langsung ke Godot PC.

| Fase | File `.sculta` | Status | Parts | Node Animasi / Pivot | Catatan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Fase 1 | `assets/props/yamato_boats/motor_launch_15m.sculta` | `WT=ok NM=0 B=0` | 9 | `brass_trim` (propeller), `hull_lower` (rudder statis) | Sekoci motor 15 m, grounding `z=0.0` |
| Fase 1 | `assets/props/yamato_boats/admiral_barge_12m.sculta` | `WT=ok NM=0 B=0` | 11 | `brass_fittings` (propeller), `admiral_flag` | Perahu komando laksamana 12 m, grounding `z=0.0` |
| Fase 1 | `assets/props/yamato_boats/cutter_boat_9m.sculta` | `WT=ok NM=0 B=0` | 7 | `interior_wood` (rudder/tiller), `oars` | Sekoci dayung 9 m *clinker*, grounding `z=0.0` |
| Fase 1 | `assets/props/yamato_boats/inflatable_raft_pack.sculta` | `WT=ok NM=0 B=0` | 7 | *(statis — rak + 2 rakit kanvas + 2 drum apung)* | Grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/motor_launch_11m.sculta` | `WT=ok NM=0 B=0` | 11 | `propeller`, `rudder` | Sekoci motor 11 m, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/motor_launch_9m.sculta` | `WT=ok NM=0 B=0` | 10 | `propeller`, `rudder` | Sekoci motor 9 m, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/motor_boat_12m_open.sculta` | `WT=ok NM=0 B=0` | 10 | `propeller`, `rudder` | Motor boat terbuka 12 m, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/sampan_utility_7m.sculta` | `WT=ok NM=0 B=0` | 6 | `sculling_oar` | Sampan utilitas 7 m, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/cutter_boat_7m.sculta` | `WT=ok NM=0 B=0` | 8 | `rudder` | Sekoci dayung clinker 7 m, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/whaleboat_8m.sculta` | `WT=ok NM=0 B=0` | 8 | `rudder` | Whaleboat 8 m *double-ended*, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/dinghy_4m_wood.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Dinghy kayu 4 m, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/command_launch_14m.sculta` | `WT=ok NM=0 B=0` | 12 | `propeller`, `rudder`, `flag_cloth` | Command launch 14 m IJN, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/mail_boat_8m.sculta` | `WT=ok NM=0 B=0` | 10 | `propeller`, `rudder` | Kapal kurir pelabuhan 8 m, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/hydro_survey_boat_10m.sculta` | `WT=ok NM=0 B=0` | 12 | `crane_boom`, `propeller`, `rudder` | Kapal survei hidrografi 10 m, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/carley_float_large.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Rakit Carley besar 3.4×2.2 m, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/carley_float_medium.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Rakit Carley sedang 2.5×1.6 m, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/carley_float_small.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Rakit Carley kecil 1.8×1.2 m, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/balsa_raft_stacked.sculta` | `WT=ok NM=0 B=0` | 7 | *(statis)* | Tumpukan rakit balsa di skid baja, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/kapok_life_ring_single.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Pelampung kapok tunggal + stand dek, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/life_ring_rack_triple.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Rak baja 3 pelampung kapok, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/life_jacket_chest_open.sculta` | `WT=ok NM=0 B=0` | 7 | `hatch_lid` | Peti jaket pelampung terbuka (11 rompi), grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/life_jacket_chest_closed.sculta` | `WT=ok NM=0 B=0` | 6 | `hatch_lid` | Peti jaket pelampung tertutup, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/smoke_buoy_marker.sculta` | `WT=ok NM=0 B=0` | 7 | `release_lever`, `lever_handle` | Pelampung asap MOB di cradle miring, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/rescue_net_rolled.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Jaring penyelamat gulung di chock kayu, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/boat_davit_quad_a.sculta` | `WT=ok NM=0 B=0` | 5 | `crane_boom`, `winch_drum` | Davit kuadrantal gravitasi A truss baja, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/boat_davit_quad_b.sculta` | `WT=ok NM=0 B=0` | 5 | `crane_boom`, `winch_drum` | Davit kuadrantal rocker track B, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/boat_davit_radial_pair.sculta` | `WT=ok NM=0 B=0` | 6 | `yaw_pivot_left`, `yaw_pivot_right` | Sepasang davit radial leher angsa, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/boat_cradle_chock_large.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Cradle chock besar sekoci 15 m, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/boat_cradle_chock_med.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Cradle chock sedang barge 12 m, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/boat_cradle_chock_small.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Cradle chock kecil cutter 9 m, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/boat_slings_assembly.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Sling angkat sekoci + spreader bar, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/boat_gripes_turnbuckle.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Tali ikat sekoci kanvas + turnbuckle kuningan, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/boat_ladder_jacob.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Tangga tali Jacob di frame baja, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/accommodation_ladder_rig.sculta` | `WT=ok NM=0 B=0` | 6 | `crane_boom` | Tangga akomodasi lambung + pontoon & davit, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/oar_rack_12_slot.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Rak A-frame 12 dayung ash, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/boathook_rack_brass.sculta` | `WT=ok NM=0 B=0` | 3 | *(statis)* | Rak dek 6 boathook ujung kuningan, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/boat_compass_box.sculta` | `WT=ok NM=0 B=0` | 8 | `hatch_lid` | Kotak kompas sekoci mahoni & kuningan, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/boat_anchor_grapnel.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Jangkar grapnel 4-cakar + tali di palet, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/boat_lantern_brass.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Lentera minyak kuningan Fresnel + sangkar kawat, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/boat_bailing_bucket_set.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Set 3 ember timba ek & galvanis di keset, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/boat_water_cask_rack.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Rak 2 tong air tawar ek + keran kuningan, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/boat_canvas_cover_arch.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Rangka hoop baja + penutup kanvas sekoci, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/boat_fuel_drum_skid.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Skid kayu 2 drum bensin baja + pompa tangan, grounding `z=0.0` |
| Fase 1B | `assets/props/yamato_boats_ext/boat_signal_kit_box.sculta` | `WT=ok NM=0 B=0` | 5 | `hatch_lid` | Kotak sinyal & suar sekoci abu-abu, grounding `z=0.0` |
