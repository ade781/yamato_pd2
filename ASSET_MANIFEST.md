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
| Fase 2 | `assets/props/yamato_machinery/anchor_capstan_twin.sculta` | `WT=ok NM=0 B=0` | 7 | `yaw_pivot_left`, `yaw_pivot_right` | Twin capstan jangkar + tutup kuningan, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/bower_anchor_heavy.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Jangkar haluan berat tipe Hall di rak baja, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/stern_anchor_light.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Jangkar buritan stockless ringan, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/anchor_chain_link_10m.sculta` | `WT=ok NM=0 B=0` | 3 | *(statis)* | Rantai jangkar stud-link 10 m (23 segmen), grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/chain_stopper_devils_claw.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Chain stopper devil's claw + turnbuckle, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/hawse_pipe_lip_heavy.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Bibir hawse pipe berlapis baja + flange paku keling, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/chain_pipe_bellmouth.sculta` | `WT=ok NM=0 B=0` | 5 | `hatch_lid` | Pipa rantai bellmouth + tutup engsel belah, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/anchor_bed_recess.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Dudukan billboard jangkar + strip jati, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/windlass_horizontal_drum.sculta` | `WT=ok NM=0 B=0` | 4 | `winch_drum` | Windlass jangkar horizontal + twin warping heads, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/anchor_release_lever.sculta` | `WT=ok NM=0 B=0` | 6 | `yaw_pivot` | Pedestal rem/pelepas jangkar + dial kuningan, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/deck_winch_electric.sculta` | `WT=ok NM=0 B=0` | 4 | `winch_drum` | Derek kabel dek listrik + motor bersirip, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/deck_winch_steam_twin.sculta` | `WT=ok NM=0 B=0` | 4 | `winch_drum` | Derek uap silinder kembar + katup kuningan, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/ammunition_hoist_derrick.sculta` | `WT=ok NM=0 B=0` | 3 | `crane_boom`, `crane_hook` | Derrick hoist amunisi dek, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/provision_derrick_post.sculta` | `WT=ok NM=0 B=0` | 3 | `crane_boom`, `winch_drum` | Kingpost derrick perbekalan + winch dek, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/boat_crane_yamato_boom.sculta` | `WT=ok NM=0 B=0` | 4 | `yaw_pivot`, `crane_boom`, `crane_hook` | Derek buritan lattice-truss Yamato, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/cargo_hook_block_heavy.sculta` | `WT=ok NM=0 B=0` | 6 | `swivel_hook` | Blok kait kargo berat 3 puli kuningan, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/cable_reel_steel_large.sculta` | `WT=ok NM=0 B=0` | 4 | `winch_drum` | Gulungan kawat baja besar di rangka A-frame, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/cable_reel_steel_small.sculta` | `WT=ok NM=0 B=0` | 4 | `winch_drum` | Gulungan kabel tambat kecil + ratchet, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/fairlead_sheave_twin.sculta` | `WT=ok NM=0 B=0` | 4 | `chain_roller_left`, `chain_roller_right` | Puli fairlead ganda horizontal, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/fairlead_roller_chock.sculta` | `WT=ok NM=0 B=0` | 5 | `chain_roller_1`, `chain_roller_2`, `chain_roller_3` | Chock fairlead terbuka 3 rol vertikal, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/paravane_otter_gear.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Paravane pemotong ranjau + rak dek, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/paravane_davit_pair.sculta` | `WT=ok NM=0 B=0` | 6 | `crane_boom_l`, `crane_boom_r`, `crane_hook_l`, `crane_hook_r` | Sepasang davit peluncur paravane, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/minesweep_cutter_float.sculta` | `WT=ok NM=0 B=0` | 7 | *(statis)* | Pelampung otter penyapu ranjau bergaris bahaya, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/double_bollard_heavy.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Bollard tambat ganda berat 16 baut, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/double_bollard_light.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Bollard tambat ganda ringan pelat oval, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/mooring_cleat_cruciform.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Cleat tambat cruciform cor baja, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/panama_chock_bow.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Chock towing Panama haluan oval tertutup, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/towing_arch_bridge.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Lengkungan pelindung kabel towing buritan, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/line_throwing_gun_box.sculta` | `WT=ok NM=0 B=0` | 8 | `hatch_lid` | Peti pelontar tali kuningan + tabung tali, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/heaving_line_coil_rack.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Rak A-frame 3 gulungan tali lempar, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/mushroom_vent_large.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Ventilator jamur dek besar + roda pengunci, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/mushroom_vent_small.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Ventilator jamur dek kecil ber-louver, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/cowl_ventilator_swivel.sculta` | `WT=ok NM=0 B=0` | 5 | `yaw_pivot` | Ventilator cowl lengkung putar + bibir merah, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/gooseneck_vent_pipe.sculta` | `WT=ok NM=0 B=0` | 3 | *(statis)* | Pipa ventilasi tangki gooseneck U-bend, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/engine_skylight_hatch.sculta` | `WT=ok NM=0 B=0` | 5 | `hatch_lid` | Palka skylight ruang mesin kaca gelap, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/armored_deck_hatch_round.sculta` | `WT=ok NM=0 B=0` | 4 | `hatch_lid` | Palka lapis baja bundar + roda pengunci, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/armored_deck_hatch_rect.sculta` | `WT=ok NM=0 B=0` | 4 | `hatch_lid` | Palka lapis baja persegi + engsel barel, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/fueling_trunk_manifold.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Manifold bahan bakar dek + katup kuningan, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/deck_sounding_cap_row.sculta` | `WT=ok NM=0 B=0` | 3 | *(statis)* | Deret 4 tutup sounding tangki kuningan, grounding `z=0.0` |
| Fase 2 | `assets/props/yamato_machinery/cofferdam_drain_box.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Kotak drainase cofferdam dek berjeruji, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/director_type98_15m.sculta` | `WT=ok NM=0 B=0` | 4 | `director_yaw` | Menara director Type 98 15 m + telinga optik kembar, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/director_type98_10m.sculta` | `WT=ok NM=0 B=0` | 4 | `director_yaw` | Menara director Type 98 10 m sekunder, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/director_type94_ha.sculta` | `WT=ok NM=0 B=0` | 4 | `director_yaw` | Kabin director AA Type 94 HA 4.5 m, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/director_type95_aa.sculta` | `WT=ok NM=0 B=0` | 4 | `director_yaw` | Director AA 25 mm Type 95 kompak, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/director_type91_aux.sculta` | `WT=ok NM=0 B=0` | 4 | `director_yaw` | Kubah director bantu Type 91, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/rangefinder_8m_secondary.sculta` | `WT=ok NM=0 B=0` | 6 | `director_yaw` | Rangefinder lapis baja 8 m baterai sekunder, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/rangefinder_6m_turret.sculta` | `WT=ok NM=0 B=0` | 6 | `director_yaw` | Rangefinder stereoskopik atap turret 6 m, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/rangefinder_4_5m_spotter.sculta` | `WT=ok NM=0 B=0` | 7 | `director_yaw` | Rangefinder pengintai AA 4.5 m terbuka, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/torpedo_director_sight.sculta` | `WT=ok NM=0 B=0` | 6 | `director_yaw` | Pedestal director torpedo + dial kuningan, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/target_designator_pedestal.sculta` | `WT=ok NM=0 B=0` | 6 | `yaw_pivot` | Kolom target designator anjungan, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/binocular_pedestal_12cm.sculta` | `WT=ok NM=0 B=0` | 8 | `yaw_pivot` | Teropong pengintai IJN 12 cm bezel kuningan, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/binocular_pedestal_18cm.sculta` | `WT=ok NM=0 B=0` | 10 | `yaw_pivot` | Teropong berat 18 cm + kursi pengintai, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/binocular_pedestal_8cm.sculta` | `WT=ok NM=0 B=0` | 8 | `yaw_pivot` | Teropong jaga dek 8 cm tripod, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/periscope_bridge_hood.sculta` | `WT=ok NM=0 B=0` | 6 | `yaw_pivot` | Periskop lapis baja anjungan + hood, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/azimuth_circle_repeater.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Repeater azimuth kompas + kubah kaca, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/pelorus_compass_stand.sculta` | `WT=ok NM=0 B=0` | 7 | `yaw_pivot` | Pedestal kompas pelorus + bola penyeimbang, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/alidade_bearing_sight.sculta` | `WT=ok NM=0 B=0` | 6 | `yaw_pivot` | Alidade pembidik bearing dek, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/optical_filter_cabinet.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge` | Kabinet filter optik & lensa anjungan, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/spotting_scope_tripod.sculta` | `WT=ok NM=0 B=0` | 7 | `yaw_pivot` | Teleskop spotting kuningan tripod jati, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/sun_screen_bridge_visor.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Visor peneduh silau jendela anjungan, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/radar_type21_array.sculta` | `WT=ok NM=0 B=0` | 3 | `radar_dish` | Antena radar laut Type 21 kisi baja 6×3 dipole, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/radar_type13_dipole.sculta` | `WT=ok NM=0 B=0` | 3 | `radar_dish` | Tiang radar udara Type 13 4-tingkat dipole, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/radar_type22_horn_pair.sculta` | `WT=ok NM=0 B=0` | 3 | `radar_dish` | Radar permukaan Type 22 tanduk kerucut ganda, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/radar_type22_mod4.sculta` | `WT=ok NM=0 B=0` | 3 | `radar_dish` | Radar Type 22 Mod 4 tanduk besar berflange, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/rdf_loop_antenna_ring.sculta` | `WT=ok NM=0 B=0` | 2 | `radar_dish` | Antena RDF cincin silang kuningan, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/vhf_whip_mast_array.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Array 3 tiang antena whip VHF + insulator keramik, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/comms_yardarm_spreader.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Spreader truss yardarm komunikasi + puli halyard, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/radio_insulator_bank.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Rak 6 insulator porselen tegangan tinggi + bus bar, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/signal_halyard_pulley_box.sculta` | `WT=ok NM=0 B=0` | 4 | `winch_drum` | Kotak winch & puli halyard sinyal dek, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/antenna_trunk_junction.sculta` | `WT=ok NM=0 B=0` | 5 | `hatch_lid` | Kotak junction kabel koaksial antena lapis baja, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/signal_lamp_aldis_stand.sculta` | `WT=ok NM=0 B=0` | 7 | `drum_yaw` | Lampu sinyal Morse Aldis pedestal anjungan, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/signal_flag_locker_port.sculta` | `WT=ok NM=0 B=0` | 8 | *(statis)* | Loker bendera sinyal kiri 4×3 slot jati, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/signal_flag_locker_stbd.sculta` | `WT=ok NM=0 B=0` | 9 | *(statis)* | Loker bendera sinyal kanan 3×4 + kanvas gulung, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/searchlight_110cm_tower.sculta` | `WT=ok NM=0 B=0` | 6 | `drum_yaw` | Lampu sorot 110 cm menara kisi baja 3-bay, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/searchlight_150cm_hooded.sculta` | `WT=ok NM=0 B=0` | 7 | `drum_yaw` | Lampu sorot berat Yamato 150 cm ber-hood, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/blinker_lamp_masthead.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Lampu kedip Morse puncak tiang sangkar kawat, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/nav_light_port_box.sculta` | `WT=ok NM=0 B=0` | 3 | *(statis)* | Lampu navigasi kiri merah Fresnel, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/nav_light_stbd_box.sculta` | `WT=ok NM=0 B=0` | 3 | *(statis)* | Lampu navigasi kanan hijau Fresnel, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/masthead_range_light.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Lampu putih steaming puncak tiang ber-visor, grounding `z=0.0` |
| Fase 3 | `assets/props/yamato_optics/steam_whistle_horn_twin.sculta` | `WT=ok NM=0 B=0` | 3 | `valve_lever` | Peluit uap kuningan kembar + tuas katup, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/aa_25mm_single_mount.sculta` | `WT=ok NM=0 B=0` | 4 | `yaw_mount`, `gun_cradle`, `gun_barrel` | Meriam AA 25 mm Type 96 laras tunggal, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/aa_25mm_twin_mount.sculta` | `WT=ok NM=0 B=0` | 5 | `yaw_mount`, `gun_cradle`, `gun_barrel_l`, `gun_barrel_r` | Meriam AA 25 mm Type 96 laras ganda, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/aa_25mm_triple_shielded.sculta` | `WT=ok NM=0 B=0` | 6 | `yaw_mount`, `gun_cradle`, `gun_barrel_l`, `gun_barrel_c`, `gun_barrel_r` | Meriam AA 25 mm Type 96 triple berperisai, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/mg_13mm_twin_mount.sculta` | `WT=ok NM=0 B=0` | 5 | `yaw_mount`, `gun_cradle`, `gun_barrel_l`, `gun_barrel_r` | Senapan mesin berat 13.2 mm Type 93 ganda, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/mg_13mm_single_pedestal.sculta` | `WT=ok NM=0 B=0` | 4 | `yaw_mount`, `gun_cradle`, `gun_barrel` | Senapan mesin 13.2 mm tunggal pedestal, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/aa_depth_charge_mortar.sculta` | `WT=ok NM=0 B=0` | 5 | `gun_yaw` | Mortir pelempar bom laut Y-gun, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/rocket_launcher_12cm_aa.sculta` | `WT=ok NM=0 B=0` | 4 | `yaw_mount`, `gun_cradle` | Peluncur roket AA 12 cm 28-tabung, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/aa_sight_ring_type95.sculta` | `WT=ok NM=0 B=0` | 3 | `yaw_mount` | Pembidik cincin jaring AA Type 95, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/aa_shell_loader_tray.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Baki pengisi klip 25 mm + 4 kotak klip, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/aa_spent_brass_bin.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Bak selongsong kuningan bekas AA, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/ready_locker_25mm.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge` | Loker siap pakai amunisi 25 mm, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/ready_locker_127mm.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge_l`, `door_hinge_r` | Loker amunisi 127 mm pintu ganda, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/ready_locker_155mm.sculta` | `WT=ok NM=0 B=0` | 5 | `door_hinge` | Kabinet peluru siap pakai 155 mm lapis baja, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/ready_locker_13mm.sculta` | `WT=ok NM=0 B=0` | 5 | `hatch_lid` | Peti amunisi 13.2 mm tahan percikan, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/ammo_crate_25mm_clip.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Tumpukan 2 peti klip AA 25 mm, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/ammo_crate_127mm_pair.sculta` | `WT=ok NM=0 B=0` | 8 | *(statis)* | Sepasang peti amunisi 127 mm di palet, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/ammo_drum_rack_twin.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Rak baja 6 drum magasin AA 2-tingkat, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/powder_canister_46cm.sculta` | `WT=ok NM=0 B=0` | 8 | *(statis)* | Sepasang tabung mesiu 46 cm di chock kayu, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/shell_cart_127mm_hand.sculta` | `WT=ok NM=0 B=0` | 11 | `wheel_fl`, `wheel_fr` | Troli tangan 2 peluru AA 127 mm, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/shell_cart_155mm_rail.sculta` | `WT=ok NM=0 B=0` | 13 | `wheel_fl`, `wheel_fr`, `wheel_rl`, `wheel_rr` | Troli rel 4-roda 2 peluru AP 155 mm, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/hose_reel_station.sculta` | `WT=ok NM=0 B=0` | 6 | `winch_drum` | Stasiun gulungan selang pemadam dek, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/hydrant_twin_valve.sculta` | `WT=ok NM=0 B=0` | 3 | *(statis)* | Hidran kebakaran dek merah katup kembar, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/foam_extinguisher_cart.sculta` | `WT=ok NM=0 B=0` | 6 | `wheel_fl`, `wheel_fr` | Troli tabung pemadam busa merah & kubah kuningan, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/fire_axe_locker.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge` | Loker kapak & alat pemadam kebakaran merah, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/sand_bucket_rack_4.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Rak dek 4 ember pasir pemadam merah, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/damage_control_timber_rack.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Rak balok kayu shoring damage control, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/canvas_patch_roll_box.sculta` | `WT=ok NM=0 B=0` | 6 | `hatch_lid` | Peti gulungan tambalan kanvas terbuka, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/emergency_pump_portable.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Pompa salvage darurat portabel ber-skid, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/smoke_generator_stern.sculta` | `WT=ok NM=0 B=0` | 7 | `valve_wheel` | Generator tabir asap buritan + nosel, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/lifeline_stanchion_section.sculta` | `WT=ok NM=0 B=0` | 3 | *(statis)* | Modul pagar lifeline dek 4 m (4 tiang), grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/aa_tub_circular_25mm.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Tub meriam AA 25 mm bundar berjeruji, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/aa_tub_octagonal_shield.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Tub meriam AA oktagonal lapis baja + tangga, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/splinter_shield_curved_4m.sculta` | `WT=ok NM=0 B=0` | 3 | *(statis)* | Dinding perisai serpihan lengkung 4 m, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/splinter_shield_straight_3m.sculta` | `WT=ok NM=0 B=0` | 3 | *(statis)* | Dinding perisai serpihan lurus 3 m berpaku, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/deck_stairs_inclined_4m.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Tangga companionway dek miring 4 m, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/deck_ladder_vertical_3m.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Tangga vertikal bulkhead 3 m + sangkar pengaman, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/catwalk_grating_module_4m.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Modul catwalk dek 4 m berjeruji + pagar, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/watertight_door_bulkhead.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge` | Pintu kedap air bulkhead lapis baja + roda, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/blast_screen_vented.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Layar pelindung ledak ber-louver 2.4 m, grounding `z=0.0` |
| Fase 4 | `assets/props/yamato_aa_fittings/deck_scupper_drain_pair.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Sepasang kotak scupper drainase tepi dek, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/breech_shell_cart_46cm.sculta` | `WT=ok NM=0 B=0` | 13 | `wheel_fl`, `wheel_fr`, `wheel_rl`, `wheel_rr` | Troli peluru 46 cm Type 91 AP 4-roda, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/turret_rammer_tray.sculta` | `WT=ok NM=0 B=0` | 5 | `rammer_head` | Baki rammer rantai 46 cm + silinder hidrolik, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/shell_hoist_cage_46cm.sculta` | `WT=ok NM=0 B=0` | 11 | `hoist_cage`, `hoist_sheave` | Menara hoist peluru 46 cm + peluru AP, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/powder_hoist_door.sculta` | `WT=ok NM=0 B=0` | 7 | `door_hinge` | Pintu kedap api hoist mesiu kuningan/baja, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/hydraulic_pump_unit.sculta` | `WT=ok NM=0 B=0` | 7 | *(statis)* | Unit pompa hidrolik turret + manifold kuningan, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/turret_gear_box_large.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Gearbox putar turret cor berat + pinion, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/turret_seat_gunner.sculta` | `WT=ok NM=0 B=0` | 4 | `yaw_pivot` | Kursi penembak turret putar + roda kuningan, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/turret_voice_pipe_bundle.sculta` | `WT=ok NM=0 B=0` | 3 | *(statis)* | Bundel 4 pipa suara kuningan turret, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/breech_tool_board.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Papan perkakas pemeliharaan breech turret, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/shell_inspection_gauge.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Stand kalibrasi cincin peluru 46 cm kuningan, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/engine_telegraph_chadburn.sculta` | `WT=ok NM=0 B=0` | 6 | `dial_lever` | Telegraf mesin Chadburn kuningan dial 2 sisi, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/compass_binnacle_brass.sculta` | `WT=ok NM=0 B=0` | 7 | *(statis)* | Binnacle kompas magnetik kuningan + bola Kelvin, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/ships_wheel_helm_stand.sculta` | `WT=ok NM=0 B=0` | 7 | `yaw_pivot` | Kemudi kapal anjungan 8-jari + pedestal jati, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/chart_table_drawer_unit.sculta` | `WT=ok NM=0 B=0` | 7 | *(statis)* | Meja peta jati 4 laci + lampu gooseneck, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/gyro_compass_repeater.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Repeater giro kompas sayap anjungan, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/rudder_angle_indicator.sculta` | `WT=ok NM=0 B=0` | 7 | `dial_lever` | Indikator sudut kemudi kuningan setengah lingkaran, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/inclinometer_wall_box.sculta` | `WT=ok NM=0 B=0` | 8 | `pendulum_needle` | Kotak klinometer kemiringan kapal mahoni, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/bridge_chair_swivel.sculta` | `WT=ok NM=0 B=0` | 5 | `yaw_pivot` | Kursi kapten putar tinggi anjungan, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/logbook_desk_sloped.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Meja buku log miring perwira anjungan, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/bridge_speaking_tube_rack.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Rak 6 pipa bicara kuningan berlabel, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/crew_bunk_frame.sculta` | `WT=ok NM=0 B=0` | 7 | *(statis)* | Ranjang susun 3 tingkat pelaut IJN + loker bawah, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/crew_locker_steel_double.sculta` | `WT=ok NM=0 B=0` | 5 | `door_hinge_l`, `door_hinge_r` | Loker pakaian baja ganda pelaut, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/mess_table_folding.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Meja makan lipat kayu ek ruang kru, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/mess_bench_wood.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Bangku panjang kayu ruang makan kru, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/hammock_netting_rack.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Rak penyimpanan 6 hammock gulung berjaring, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/officer_desk_cabinet.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Meja tulis perwira mahoni 7 laci, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/officer_chair_leather.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Kursi lengan kulit wardroom perwira, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/wardroom_sideboard.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge_l`, `door_hinge_r` | Lemari bufet mahoni wardroom perwira, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/galley_rice_boiler_vat.sculta` | `WT=ok NM=0 B=0` | 4 | `hatch_lid` | Kuali uap penanak nasi dapur kapal, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/galley_stove_coal_iron.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge_l`, `door_hinge_r` | Kompor besi cor dapur kapal + cerobong, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/boiler_gauge_panel.sculta` | `WT=ok NM=0 B=0` | 8 | *(statis)* | Panel 6 dial pengukur ketel ruang mesin, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/steam_valve_manifold_4.sculta` | `WT=ok NM=0 B=0` | 8 | `valve_wheel_1`..`valve_wheel_4` | Manifold pipa uap 4 cabang + 4 katup roda, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/electrical_switchboard_a.sculta` | `WT=ok NM=0 B=0` | 9 | *(statis)* | Panel distribusi listrik kapal + sakelar pisau, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/radio_transceiver_desk.sculta` | `WT=ok NM=0 B=0` | 8 | *(statis)* | Meja radio transceiver tabung PD2, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/morse_key_table_unit.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Meja kunci Morse + headphone + bangku, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/sickbay_cot_frame.sculta` | `WT=ok NM=0 B=0` | 7 | *(statis)* | Ranjang klinik kapal besi putih + selimut, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/medical_cabinet_steel.sculta` | `WT=ok NM=0 B=0` | 12 | `door_hinge` | Kabinet obat klinik + botol & palang merah, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/workshop_lathe_bench.sculta` | `WT=ok NM=0 B=0` | 7 | *(statis)* | Mesin bubut baja di meja kerja bengkel kapal, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/tool_chest_heavy_iron.sculta` | `WT=ok NM=0 B=0` | 6 | `hatch_lid` | Peti perkakas mekanik besi berpaku keling, grounding `z=0.0` |
| Fase 5 | `assets/props/yamato_interiors/emergency_lamp_cage.sculta` | `WT=ok NM=0 B=0` | 7 | *(statis)* | Lampu darurat baterai portabel sangkar kawat, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/truck_cargo_2ton.sculta` | `WT=ok NM=0 B=0` | 9 | `wheel_fl/fr/rl/rr/rl2/rr2` | Truk kargo militer 2,5 ton 6×6 rangka tenda, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/fuel_bowser_truck.sculta` | `WT=ok NM=0 B=0` | 11 | `wheel_fl/fr/rl/rr/rl2/rr2`, `winch_drum` | Truk tangki BBM pesawat bergaris bahaya, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/water_tanker_truck.sculta` | `WT=ok NM=0 B=0` | 10 | `wheel_fl/fr/rl/rr/rl2/rr2` | Truk tangki air pangkalan 6×6, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/truck_flatbed_ammo.sculta` | `WT=ok NM=0 B=0` | 10 | `wheel_fl/fr/rl/rr/rl2/rr2` | Truk flatbed peti amunisi & drum minyak, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/truck_radio_van.sculta` | `WT=ok NM=0 B=0` | 9 | `wheel_fl/fr/rl/rr`, `radar_dish` | Truk box komunikasi radio + antena DF, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/truck_workshop_box.sculta` | `WT=ok NM=0 B=0` | 15 | `wheel_fl/fr/rl/rr`, `door_hinge_l/r` | Truk bengkel lapangan box pintu ganda, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/truck_dump_engineering.sculta` | `WT=ok NM=0 B=0` | 14 | `wheel_fl/fr/rl/rr/rl2/rr2` | Truk dump zeni 6×6 bak hidrolik, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/truck_fire_crash_tender.sculta` | `WT=ok NM=0 B=0` | 16 | `wheel_fl/fr/rl/rr/rl2/rr2`, `yaw_pivot` | Truk pemadam darurat landasan merah, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/staff_sedan_ijn.sculta` | `WT=ok NM=0 B=0` | 12 | `wheel_fl/fr/rl/rr` | Sedan perwira IJN 1940-an, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/ambulance_van_field.sculta` | `WT=ok NM=0 B=0` | 14 | `wheel_fl/fr/rl/rr`, `door_hinge_l/r` | Mobil ambulans lapangan palang merah, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/jeep_scout_4x4.sculta` | `WT=ok NM=0 B=0` | 5 | `wheel_fl/fr/rl/rr` | Jeep intai ringan 4×4 + ban cadangan, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/tug_tractor_airfield.sculta` | `WT=ok NM=0 B=0` | 5 | `wheel_fl/fr/rl/rr` | Traktor penarik pesawat landasan pacu, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/crawler_tractor_tow.sculta` | `WT=ok NM=0 B=0` | 3 | *(statis — `track_left/right`)* | Traktor rantai penarik pesawat + kanopi, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/motorcycle_sidecar_ijn.sculta` | `WT=ok NM=0 B=0` | 4 | `wheel_fl`, `wheel_rl`, `wheel_rr` | Sepeda motor sespan militer IJN Type 97, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/forklift_dockyard_early.sculta` | `WT=ok NM=0 B=0` | 5 | `wheel_fl/fr/rl/rr` | Forklift galangan awal 1940-an, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/hand_cart_bomb_dolly.sculta` | `WT=ok NM=0 B=0` | 6 | `wheel_fl/fr/rl/rr` | Dolly bom pesawat 250 kg, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/torpedo_trolley_airfield.sculta` | `WT=ok NM=0 B=0` | 6 | `wheel_fl/fr/rl/rr` | Troli torpedo udara Type 91 propeler kuningan, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/fuel_pump_trailer.sculta` | `WT=ok NM=0 B=0` | 5 | `wheel_fl/fr` | Trailer pompa BBM pesawat 2 roda, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/generator_trailer_wheeled.sculta` | `WT=ok NM=0 B=0` | 6 | `wheel_fl/fr` | Trailer genset diesel pangkalan udara, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/searchlight_trailer_unit.sculta` | `WT=ok NM=0 B=0` | 5 | `wheel_fl/fr`, `drum_yaw` | Trailer lampu sorot pantai/landasan, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/tank_type95_ha_go.sculta` | `WT=ok NM=0 B=0` | 4 | `yaw_pivot`, `gun_barrel` | Tank ringan Type 95 Ha-Go meriam 37 mm, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/tank_type97_chi_ha.sculta` | `WT=ok NM=0 B=0` | 4 | `yaw_pivot`, `gun_barrel` | Tank sedang Type 97 Chi-Ha antena tapal kuda, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/armored_car_type93.sculta` | `WT=ok NM=0 B=0` | 9 | `yaw_pivot`, `gun_barrel`, `wheel_fl/fr/rl/rr/rl2/rr2` | Mobil lapis baja 6-roda Type 93, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/aa_gun_truck_20mm.sculta` | `WT=ok NM=0 B=0` | 9 | `yaw_pivot`, `gun_barrel`, `wheel_fl/fr/rl/rr/rl2/rr2` | Truk meriam AA 20 mm 6×6, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/tractor_prime_mover.sculta` | `WT=ok NM=0 B=0` | 2 | *(statis)* | Traktor rantai penarik artileri, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/ammo_trailer_tracked.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Trailer amunisi berantai lapis baja, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/bulldozer_airfield_clear.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Buldoser pembersih landasan pacu, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/road_roller_runway.sculta` | `WT=ok NM=0 B=0` | 6 | `front_drum`, `wheel_rl`, `wheel_rr` | Alat berat pemadat landasan pacu, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/crane_truck_mobile_6t.sculta` | `WT=ok NM=0 B=0` | 10 | `wheel_fl/fr/rl/rr/rl2/rr2`, `yaw_pivot`, `crane_boom` | Truk derek mobile 6 ton + boom kisi, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/rail_flatcar_narrow.sculta` | `WT=ok NM=0 B=0` | 8 | `wheel_fl/fr/rl/rr` | Gerbong datar rel sempit pangkalan, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/aircraft_chocks_pair.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Sepasang ganjal roda pesawat kuning-hitam, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/aircraft_tow_bar_steel.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Batang tarik pesawat baja kuning, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/engine_starter_cart.sculta` | `WT=ok NM=0 B=0` | 11 | `wheel_fl/fr` | Troli baterai starter mesin pesawat, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/wing_maintenance_stand.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Tangga perawatan sayap pesawat beroda, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/fuel_drum_hand_truck.sculta` | `WT=ok NM=0 B=0` | 7 | `wheel_fl/fr` | Troli tangan drum minyak 200 L, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/spare_wheel_rack_6.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Rak motor pool 6 ban cadangan truk, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/tire_stack_rubber.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Tumpukan 5 ban karet kendaraan militer, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/oil_barrel_pallet_4.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Palet kayu 4 drum minyak 200 L, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/cargo_crate_pallet_mix.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Palet 5 peti suplai militer campuran, grounding `z=0.0` |
| Fase 6 | `assets/island_vehicles/wooden_ramp_loading.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Ramp kayu miring bongkar-muat kendaraan, grounding `z=0.0` |
| Fase 7 | `assets/island_props/ammo_magazine_igloo.sculta` | `WT=ok NM=0 B=0` | 8 | `door_hinge_l`, `door_hinge_r` | Gudang amunisi igloo beton bertanah, grounding `z=0.0` |
| Fase 7 | `assets/island_props/fuel_pump_shed.sculta` | `WT=ok NM=0 B=0` | 7 | *(statis)* | Gudang pompa BBM seng pangkalan, grounding `z=0.0` |
| Fase 7 | `assets/island_props/generator_bunker_small.sculta` | `WT=ok NM=0 B=0` | 7 | `door_hinge` | Bunker genset beton kecil + knalpot, grounding `z=0.0` |
| Fase 7 | `assets/island_props/bomb_assembly_shed.sculta` | `WT=ok NM=0 B=0` | 7 | `crane_hook` | Hanggar kecil perakitan bom + hoist, grounding `z=0.0` |
| Fase 7 | `assets/island_props/storage_warehouse_tin.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge` | Gudang suplai baja bergelombang, grounding `z=0.0` |
| Fase 7 | `assets/island_props/revetment_aircraft_earth.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Tanggul pelindung pesawat U dari tanah, grounding `z=0.0` |
| Fase 7 | `assets/island_props/revetment_aircraft_concrete.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Tanggul pelindung pesawat U dari beton, grounding `z=0.0` |
| Fase 7 | `assets/island_props/shelter_air_raid_entry.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge` | Pintu masuk bunker perlindungan udara, grounding `z=0.0` |
| Fase 7 | `assets/island_props/torpedo_storage_house.sculta` | `WT=ok NM=0 B=0` | 8 | `door_hinge_l`, `door_hinge_r` | Gudang penyimpanan torpedo + rel hoist, grounding `z=0.0` |
| Fase 7 | `assets/island_props/repair_shop_timber.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Bengkel perbaikan kayu pangkalan, grounding `z=0.0` |
| Fase 7 | `assets/island_props/watchtower_wood.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Menara jaga pantai kayu 10.4 m, grounding `z=0.0` |
| Fase 7 | `assets/island_props/watchtower_concrete_tall.sculta` | `WT=ok NM=0 B=0` | 8 | `radar_dish` | Menara observasi beton oktagonal 14.6 m, grounding `z=0.0` |
| Fase 7 | `assets/island_props/observation_post_cliff.sculta` | `WT=ok NM=0 B=0` | 5 | `hatch_lid` | Pos pengamatan artileri tebing beton, grounding `z=0.0` |
| Fase 7 | `assets/island_props/windsock_mast_animated.sculta` | `WT=ok NM=0 B=0` | 3 | `windsock_pivot` | Tiang windsock landasan pacu 6.9 m, grounding `z=0.0` |
| Fase 7 | `assets/island_props/weather_station_box.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Stasiun cuaca Stevenson screen putih, grounding `z=0.0` |
| Fase 7 | `assets/island_props/flagpole_base_plinth.sculta` | `WT=ok NM=0 B=0` | 6 | `flag_cloth` | Tiang bendera plinth beton oktagonal, grounding `z=0.0` |
| Fase 7 | `assets/island_props/runway_beacon_light.sculta` | `WT=ok NM=0 B=0` | 4 | `drum_yaw` | Suar putar landasan pacu kisi baja, grounding `z=0.0` |
| Fase 7 | `assets/island_props/floodlight_pole_airfield.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Tiang lampu sorot 3-kepala landasan, grounding `z=0.0` |
| Fase 7 | `assets/island_props/megaphone_siren_pole.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Tiang sirine serangan udara & megafon, grounding `z=0.0` |
| Fase 7 | `assets/island_props/range_marker_board.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Papan penanda jarak tembak pantai, grounding `z=0.0` |
| Fase 7 | `assets/island_props/pier_dock_module.sculta` | `WT=ok NM=0 B=0` | 7 | *(statis)* | Modul dermaga kayu 8 m + peti & drum, grounding `z=0.0` |
| Fase 7 | `assets/island_props/pier_corner_l_module.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Modul sudut L dermaga kayu, grounding `z=0.0` |
| Fase 7 | `assets/island_props/pier_ramp_slipway.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Ramp slipway sekoci dermaga, grounding `z=0.0` |
| Fase 7 | `assets/island_props/mooring_dolphin_timber.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Tiang tambat dolphin 5-pancang berikat, grounding `z=0.0` |
| Fase 7 | `assets/island_props/dock_bollard_concrete.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Bollard besi ganda di plinth beton dermaga, grounding `z=0.0` |
| Fase 7 | `assets/island_props/cargo_shed_pier_edge.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Gudang transfer kargo tepi dermaga, grounding `z=0.0` |
| Fase 7 | `assets/island_props/seaplane_ramp_apron.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Apron ramp pendaratan pesawat amfibi, grounding `z=0.0` |
| Fase 7 | `assets/island_props/seaplane_winch_house.sculta` | `WT=ok NM=0 B=0` | 5 | `winch_drum` | Rumah derek penarik pesawat amfibi, grounding `z=0.0` |
| Fase 7 | `assets/island_props/boat_slip_shed.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Hanggar sekoci slipway kayu terbuka, grounding `z=0.0` |
| Fase 7 | `assets/island_props/tide_gauge_post.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Tiang pengukur pasang surut merah-putih, grounding `z=0.0` |
| Fase 7 | `assets/island_props/coastal_searchlight_pit.sculta` | `WT=ok NM=0 B=0` | 4 | `drum_yaw` | Lubang karung pasir lampu sorot 150 cm, grounding `z=0.0` |
| Fase 7 | `assets/island_props/sandbag_wall_straight.sculta` | `WT=ok NM=0 B=0` | 1 | *(statis)* | Dinding karung pasir lurus 4 m, grounding `z=0.0` |
| Fase 7 | `assets/island_props/sandbag_wall_corner.sculta` | `WT=ok NM=0 B=0` | 1 | *(statis)* | Sudut L dinding karung pasir 90°, grounding `z=0.0` |
| Fase 7 | `assets/island_props/sandbag_ring_small.sculta` | `WT=ok NM=0 B=0` | 1 | *(statis)* | Cincin sarang MG karung pasir 3 m, grounding `z=0.0` |
| Fase 7 | `assets/island_props/barbed_wire_knife_rest.sculta` | `WT=ok NM=0 B=0` | 1 | *(statis)* | Rintangan kawat berduri knife-rest kayu, grounding `z=0.0` |
| Fase 7 | `assets/island_props/barbed_wire_concertina_5m.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Kawat berduri gulung concertina 5 m, grounding `z=0.0` |
| Fase 7 | `assets/island_props/checkpoint_gate_barrier.sculta` | `WT=ok NM=0 B=0` | 5 | `boom_pivot` | Palang gerbang pos pemeriksaan merah-putih, grounding `z=0.0` |
| Fase 7 | `assets/island_props/guard_booth_wooden.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge` | Pos jaga kayu beratap seng, grounding `z=0.0` |
| Fase 7 | `assets/island_props/trench_revetment_timber.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Modul dinding parit pantai kayu 5 m, grounding `z=0.0` |
| Fase 7 | `assets/island_props/camouflage_net_canopy.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Kanopi jaring kamuflase 4 tiang, grounding `z=0.0` |
| Fase 7 | `assets/island_props/fire_station_shed_small.sculta` | `WT=ok NM=0 B=0` | 7 | `door_hinge_l`, `door_hinge_r` | Pos pemadam kebakaran pangkalan merah, grounding `z=0.0` |
| Fase 7 | `assets/island_props/airfield_map_kiosk.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Kios papan peta briefing landasan, grounding `z=0.0` |
| Fase 7 | `assets/island_props/water_well_pump_house.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Rumah pompa sumur air + tangki samping, grounding `z=0.0` |
| Fase 7 | `assets/island_props/latrine_hut_timber.sculta` | `WT=ok NM=0 B=0` | 5 | `door_hinge` | Gubuk utilitas latrine kayu militer, grounding `z=0.0` |
| Fase 7 | `assets/island_props/mess_hall_tent_large.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Tenda makan kanvas besar regu PD2, grounding `z=0.0` |
| Fase 7 | `assets/island_props/supply_tent_canvas_a.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Tenda suplai piramidal kanvas olive, grounding `z=0.0` |
| Fase 7 | `assets/island_props/supply_tent_canvas_b.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Tenda gudang A-frame kanvas khaki + peti, grounding `z=0.0` |
| Fase 7 | `assets/island_props/guard_tower_steel_lattice.sculta` | `WT=ok NM=0 B=0` | 6 | `yaw_pivot` | Menara jaga kisi baja 4-kaki 8.6 m, grounding `z=0.0` |
| Fase 7 | `assets/island_props/runway_number_marker_box.sculta` | `WT=ok NM=0 B=0` | 3 | *(statis)* | Panel penanda chevron tepi landasan, grounding `z=0.0` |
| Fase 7 | `assets/island_props/perimeter_fence_section_5m.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Modul pagar kawat berduri perimeter 5 m, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/coastal_gun_155mm_pit.sculta` | `WT=ok NM=0 B=0` | 10 | `gun_yaw`, `gun_barrel` | Baterai meriam pantai 155 mm di lubang beton, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/coastal_gun_200mm_casemate.sculta` | `WT=ok NM=0 B=0` | 7 | `gun_yaw`, `gun_barrel` | Casemate beton lapis baja meriam pantai 200 mm, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/coastal_gun_120mm_twin.sculta` | `WT=ok NM=0 B=0` | 5 | `turret_yaw`, `gun_barrel` | Meriam pantai kembar 120 mm di pit beton, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/coastal_gun_140mm_shielded.sculta` | `WT=ok NM=0 B=0` | 3 | `gun_yaw`, `gun_barrel` | Meriam pantai 140 mm berperisai pedestal, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/howitzer_240mm_mortar_pit.sculta` | `WT=ok NM=0 B=0` | 8 | `gun_yaw`, `gun_barrel` | Mortir pengepungan pantai 240 mm + derek, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/aa_heavy_127mm_pit.sculta` | `WT=ok NM=0 B=0` | 4 | `gun_yaw`, `gun_barrel_l/r` | Pit AA berat 127 mm kembar oktagonal, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/aa_heavy_88mm_pit.sculta` | `WT=ok NM=0 B=0` | 3 | `gun_yaw`, `gun_barrel` | Pit karung pasir meriam AA berat 88 mm, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/aa_quad_25mm_pit.sculta` | `WT=ok NM=0 B=0` | 6 | `gun_yaw`, `gun_barrel_1..4` | Pit bundar AA 25 mm laras 4, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/rangefinder_bunker_coastal.sculta` | `WT=ok NM=0 B=0` | 2 | `director_yaw` | Bunker pengukur jarak pantai 2-tingkat, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/coastal_battery_shell_niche.sculta` | `WT=ok NM=0 B=0` | 2 | *(statis)* | Ceruk lengkung beton peluru 155 mm, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/flak_tower_concrete.sculta` | `WT=ok NM=0 B=0` | 7 | `door_hinge` | Menara beton AA bertingkat 4 balkon, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/command_bunker_two_story.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge` | Bunker komando beton 2 lantai, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/pillbox_hex_concrete.sculta` | `WT=ok NM=0 B=0` | 5 | `door_hinge` | Pillbox MG beton heksagonal 3 celah, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/pillbox_mg_slit_low.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Pillbox MG pantai rendah bertanggul, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/tunnel_portal_reinforced.sculta` | `WT=ok NM=0 B=0` | 5 | `door_hinge_l`, `door_hinge_r` | Portal terowongan gunung beton lengkung, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/cliff_gallery_gunport.sculta` | `WT=ok NM=0 B=0` | 7 | *(statis)* | Galeri artileri tebing karang kembar, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/concrete_bastion_corner.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Sudut bastion benteng beton chevron, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/blast_wall_baffle_6m.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Dinding penahan ledak beton 6 m, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/underground_stair_shaft.sculta` | `WT=ok NM=0 B=0` | 6 | `hatch_lid` | Poros tangga bunker bawah tanah, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/armored_cupola_observation.sculta` | `WT=ok NM=0 B=0` | 3 | `turret_yaw` | Kubah baja pengamatan observasi, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/radio_bunker_antenna.sculta` | `WT=ok NM=0 B=0` | 4 | `door_hinge` | Bunker radio beton + 2 menara antena 18.7 m, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/airfield_water_tower.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Menara air baja kisi 4-kaki 16.4 m, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/radio_lattice_mast_20m.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Tiang kisi antena radio 20 m, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/radar_bunker_rotating.sculta` | `WT=ok NM=0 B=0` | 3 | `radar_dish` | Bunker radar pantai + antena mattress putar, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/power_substation_yard.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Gardu listrik pulau berpagar + 2 trafo, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/concrete_chimney_stack.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Cerobong beton pembangkit 18.7 m, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/fuel_silo_reinforced.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Silo BBM beton tahan bom + kubah, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/pump_station_cistern.sculta` | `WT=ok NM=0 B=0` | 5 | `door_hinge` | Rumah pompa pantai + tandon atap baja, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/cable_trench_junction.sculta` | `WT=ok NM=0 B=0` | 4 | `hatch_lid_l`, `hatch_lid_r` | Ruang sambung parit kabel bawah tanah, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/seawall_parapet_10m.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Tembok laut penahan ombak beton 10 m, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/drydock_caisson_gate.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Pintu caisson apung drydock baja 28.7 m, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/torpedo_tube_shore_twin.sculta` | `WT=ok NM=0 B=0` | 3 | `gun_yaw` | Peluncur torpedo pantai kembar di pit beton, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/harbor_boom_winch_house.sculta` | `WT=ok NM=0 B=0` | 3 | `winch_drum` | Rumah winch rantai penghalang pelabuhan, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/rail_turntable_coastal.sculta` | `WT=ok NM=0 B=0` | 2 | `yaw_pivot` | Turntable rel artileri pantai 18.8 m, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/gantry_crane_coastal_heavy.sculta` | `WT=ok NM=0 B=0` | 5 | `crane_boom`, `crane_hook` | Derek portal gantry berat pantai 17.9 m, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/concrete_bridge_span_12m.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Bentang jembatan beton lengkung 12 m, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/bridge_abutment_fortified.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Abutment jembatan beton berpintu MG, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/lighthouse_concrete_base.sculta` | `WT=ok NM=0 B=0` | 7 | `door_hinge` | Dasar mercusuar beton oktagonal, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/signal_station_ridge.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Bunker stasiun sinyal puncak bukit, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/ammo_lift_elevator_shaft.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge_l/r`, `winch_drum` | Poros lift elevator amunisi pantai, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/casemate_heavy_flank_a.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Casemate beton flank miring kiri, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/casemate_heavy_flank_b.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Casemate beton flank miring kanan, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/aa_director_concrete_pit.sculta` | `WT=ok NM=0 B=0` | 4 | `director_yaw` | Pit beton director kendali tembak AA, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/coastal_mine_control_hut.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge` | Pos kontrol peledakan ranjau laut beton, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/armored_blast_door_frame.sculta` | `WT=ok NM=0 B=0` | 4 | `door_hinge` | Kusen portal pintu blast door baja berat, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/concrete_magazine_vault.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge_l`, `door_hinge_r` | Bunker gudang mesiu bawah tanah beton, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/coastal_vent_shaft_hood.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Menara ventilasi bunker ber-hood baja, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/tank_ditch_revetment_6m.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Modul dinding parit anti-tank beton 6 m, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/reinforced_bridge_pier.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Pilar penyangga jembatan beton runcing, grounding `z=0.0` |
| Fase 8 | `assets/island_heavy/heavy_searchlight_casemate.sculta` | `WT=ok NM=0 B=0` | 4 | `drum_yaw` | Casemate lampu sorot pantai 150 cm, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_pack/coastal_bunker.sculta` | `WT=ok NM=0 B=0` | 13 | `coastal_guns` | **UPGRADED** — bunker pantai + eyebrow hoods, karung pasir, tangga, 3 vent |
| Fase 9 | `assets/props/coastal_pack/radar_tower_shore.sculta` | `WT=ok NM=0 B=0` | 8 | `radar_dish` | **UPGRADED** — menara radar kisi baja, kabin radio ber-louver, tangga |
| Fase 9 | `assets/props/coastal_pack/harbor_crane_kure.sculta` | `WT=ok NM=0 B=0` | 10 | `jib_boom`, `cable_hook`, `hoist_cables` | **UPGRADED** — derek Kure + rel bogie, tangga kabin, puli & gusset |
| Fase 9 | `assets/props/coastal_ext/harbor_bollard_row_4.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Deret 4 bollard tambat pelabuhan di curb beton, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/harbor_fender_timber.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Tiang fender kayu dermaga + rantai & tali baja, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/harbor_ladder_iron.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Tangga dinding dermaga besi 12 anak tangga, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/cargo_net_sling_loaded.sculta` | `WT=ok NM=0 B=0` | 7 | *(statis)* | Jaring sling kargo penuh peti & drum di palet, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/crate_cluster_naval_a.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Tumpukan 6 peti kayu suplai angkatan laut, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/crate_cluster_naval_b.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Tumpukan 5 peti kayu panjang + terpal olive, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/drum_cluster_fuel_12.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Tumpukan 12 drum BBM 200 L di palet, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/drum_cluster_oil_6.sculta` | `WT=ok NM=0 B=0` | 13 | *(statis)* | Skid kayu 6 drum oli + pompa tangan, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/anchor_spare_shore_rack.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Rak baja jangkar cadangan battleship darat, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/buoy_mooring_spherical.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Pelampung tambat bola baja paku keling, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/buoy_channel_conical.sculta` | `WT=ok NM=0 B=0` | 8 | `bob_pivot` | Pelampung alur kerucut merah + sangkar lampu, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/buoy_bell_navigation.sculta` | `WT=ok NM=0 B=0` | 9 | *(statis)* | Pelampung lonceng navigasi hijau menara kisi, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/quay_rail_section_6m.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Modul pagar pipa dermaga 6 m + rantai, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/quay_lamp_post_vintage.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Tiang lampu dermaga klasik 1940-an, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/quay_capstan_electric.sculta` | `WT=ok NM=0 B=0` | 5 | `yaw_pivot` | Capstan tambat listrik dermaga, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/timber_pile_cluster_5.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Tumpukan 5 tiang pancang kayu kreosot, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/coal_pile_bunker_bin.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Bak bunker beton gundukan batu bara + sekop, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/coal_cart_tipper.sculta` | `WT=ok NM=0 B=0` | 9 | `wheel_fl/fr/rl/rr` | Lori tipper batu bara rel sempit 4 roda, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/dock_bell_frame.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Rangka A-frame lonceng peringatan kuningan, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/dock_signal_semaphore.sculta` | `WT=ok NM=0 B=0` | 6 | `boom_pivot_l`, `boom_pivot_r` | Tiang sinyal semaphor lalu lintas pelabuhan, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/cargo_scale_platform.sculta` | `WT=ok NM=0 B=0` | 7 | *(statis)* | Timbangan platform kargo industri dermaga, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/rope_coil_dock_giant.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Gulungan besar tali hawser manila di palet, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/chain_pile_heavy_anchor.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Tumpukan gulungan rantai jangkar berat di mat kayu, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/wooden_pallet_stack_8.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Tumpukan 8 palet kargo kayu, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/tarpaulin_cargo_pile_a.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Tumpukan kargo bertenda olive + tali ikat, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/tarpaulin_cargo_pile_b.sculta` | `WT=ok NM=0 B=0` | 8 | *(statis)* | Tumpukan kargo rendah bertenda khaki + peti, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/sand_bag_pallet_reserve.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Palet cadangan 4 lapis karung pasir, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/concrete_tetrapod_single.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Tetrapod beton pemecah ombak tunggal, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/concrete_tetrapod_group.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Kelompok 3 tetrapod beton pemecah ombak, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/coastal_warning_sign_ijn.sculta` | `WT=ok NM=0 B=0` | 10 | *(statis)* | Papan peringatan zona terlarang IJN, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/harbor_notice_board.sculta` | `WT=ok NM=0 B=0` | 10 | *(statis)* | Papan pengumuman operasi pelabuhan beratap, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/life_ring_post_pier.sculta` | `WT=ok NM=0 B=0` | 8 | *(statis)* | Tiang pelampung kapok & kotak tali dermaga, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/dock_fire_hose_box.sculta` | `WT=ok NM=0 B=0` | 8 | `door_hinge` | Lemari selang pemadam kebakaran merah dermaga, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/dock_bench_timber.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Bangku kayu panjang tunggu dermaga, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/fuel_hose_standpipe.sculta` | `WT=ok NM=0 B=0` | 7 | *(statis)* | Pipa tegak BBM dermaga + selang hitam, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/dock_gauge_clock_post.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Tiang jam/pengukur pasang surut 2 sisi kuningan, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/dock_gangplank_wheeled.sculta` | `WT=ok NM=0 B=0` | 6 | `wheel_fl`, `wheel_fr` | Tangga gangplank naik kapal beroda, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/dock_winch_house_small.sculta` | `WT=ok NM=0 B=0` | 8 | `winch_drum` | Rumah derek listrik kecil dermaga, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/quay_cleat_heavy_pair.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Sepasang cleat tambat berat di blok beton, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/harbor_buoy_rack_shore.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Rak baja darat 2 pelampung cadangan, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/timber_crate_tall_machinery.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Peti mesin kayu tinggi ber-X brace, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/cargo_hook_rack_shore.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Rak A-frame rantai, shackle & kait kargo, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/port_captain_kiosk.sculta` | `WT=ok NM=0 B=0` | 10 | `door_hinge` | Kios pos syahbandar berkaca, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/pier_lantern_bracket_pair.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Sepasang tiang lentera dermaga kuningan, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/shore_oil_separator_tank.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Tangki pemisah oli-air dermaga + catwalk, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/dock_rain_drain_grate.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Jeruji drainase air hujan beton dermaga, grounding `z=0.0` |
| Fase 9 | `assets/props/coastal_ext/quay_step_landing_module.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Modul tangga batu turun ke air dermaga, grounding `z=0.0` |
| Fase 10 | `assets/ships/enemy_cruiser_pt/pt_boat.sculta` | `WT=ok NM=0 B=0` | 101 | *(groups: `hull`, `bridge`, `torpedoes`, `gun_tub_f/r`, `mast`, `transom`)* | **UPGRADED** — PT boat + spray rails, glazing, 4 torpedo, AA, DC racks |
| Fase 10 | `assets/ships/enemy_destroyer/landing_craft.sculta` | `WT=ok NM=0 B=0` | 7 | `bow_ramp` | **UPGRADED** — LCVP + engsel ramp, rusuk dek, perisai penembak, bollards |
| Fase 10 | `assets/ships/enemy_destroyer/supply_tanker.sculta` | `WT=ok NM=0 B=0` | 16 | *(statis)* | **UPGRADED** — tanker suplai + catwalk pipa, derrick, sekoci, porthole |
| Fase 10 | `assets/props/fleet_ext/torpedo_type93_long_lance.sculta` | `WT=ok NM=0 B=0` | 13 | `propeller` | Torpedo IJN Type 93 61 cm di chock kayu, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/torpedo_mk15_allied.sculta` | `WT=ok NM=0 B=0` | 13 | `propeller` | Torpedo Sekutu Mk 15 21 inci di chock kayu, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/torpedo_rack_deck_triple.sculta` | `WT=ok NM=0 B=0` | 7 | `turret_yaw` | Peluncur torpedo dek triple 61 cm berputar, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/depth_charge_barrel_mk6.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Sepasang drum depth charge Mk 6 di skid kayu, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/depth_charge_rack_stern.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Rak buritan 4 depth charge + tuas pelepas, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/naval_mine_horned_type93.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Ranjau laut tanduk Type 93 di cradle jangkar, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/paravane_towed_body.sculta` | `WT=ok NM=0 B=0` | 7 | *(statis)* | Paravane tarik penyapu ranjau di stand kayu, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/fleet_buoy_target_raft.sculta` | `WT=ok NM=0 B=0` | 8 | *(statis)* | Rakit sasaran tembak armada papan kotak-kotak, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/target_sleeve_towed.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Kantong sasaran tembak udara tarik di cradle, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_catapult_rail_base.sculta` | `WT=ok NM=0 B=0` | 5 | `yaw_pivot` | Rel ketapel pesawat kisi baja di turntable, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_funnel_cap_grille.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Tutup cerobong asap kapal berjeruji anti-bom, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_bridge_wing_alcove.sculta` | `WT=ok NM=0 B=0` | 8 | *(statis)* | Sponson anjungan sayap + lampu navigasi, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_anchor_hawse_unit.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Unit hawse pipe lapis baja + ujung jangkar, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_propeller_4blade_lg.sculta` | `WT=ok NM=0 B=0` | 4 | `propeller` | Baling-baling perunggu kapal besar di plinth, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_propeller_3blade_sm.sculta` | `WT=ok NM=0 B=0` | 3 | `propeller` | Baling-baling perunggu 3-bilah di cradle kayu, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_rudder_spade_large.sculta` | `WT=ok NM=0 B=0` | 2 | `rudder` | Daun kemudi spade baja kapal perang di stand, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_mast_tripod_small.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Tiang tripod baja 3-kaki kapal perusak, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_yardarm_signal_set.sculta` | `WT=ok NM=0 B=0` | 8 | *(statis)* | Set yardarm sinyal puncak tiang + 4 puli, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_radar_dome_cover.sculta` | `WT=ok NM=0 B=0` | 7 | `hatch_lid` | Kubah pelindung radome dielektrik di pedestal, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_lifeboat_davit_pair.sculta` | `WT=ok NM=0 B=0` | 5 | `crane_boom_l`, `crane_boom_r` | Sepasang davit sekoci kapal perang melengkung, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_skylight_armored.sculta` | `WT=ok NM=0 B=0` | 7 | `hatch_lid_l`, `hatch_lid_r` | Skylight dek lapis baja + flap badai, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_turret_barbette_ring.sculta` | `WT=ok NM=0 B=0` | 6 | `hatch_lid` | Cincin barbette turret bergigi 36-tooth, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_turret_127mm_shield.sculta` | `WT=ok NM=0 B=0` | 2 | `turret_yaw` | Rumah perisai turret AA 127 mm Type 89, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_director_tub_small.sculta` | `WT=ok NM=0 B=0` | 1 | *(statis)* | Tub platform director AA bundar + tangga, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_companionway_hood.sculta` | `WT=ok NM=0 B=0` | 3 | `door_hinge_l`, `door_hinge_r` | Tudung pintu tangga companionway lapis baja, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_watertight_bulkhead.sculta` | `WT=ok NM=0 B=0` | 2 | `door_hinge` | Sekat kedap air baja 4 m + pintu dogged, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_vent_trunk_intake.sculta` | `WT=ok NM=0 B=0` | 1 | *(statis)* | Trunk ventilasi intake superstruktur 3.7 m, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_fuel_hose_reel_atsea.sculta` | `WT=ok NM=0 B=0` | 5 | `winch_drum` | Gulungan selang pengisian BBM di laut, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_cargo_kingpost_pair.sculta` | `WT=ok NM=0 B=0` | 5 | `crane_boom_l`, `crane_boom_r` | Sepasang kingpost kargo kapal bantu, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_bow_chrysanthemum_crest.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Lencana krisan emas 16-kelopak haluan IJN, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_jackstaff_ensign_unit.sculta` | `WT=ok NM=0 B=0` | 5 | `flag_cloth` | Tiang jackstaff haluan kapal + panji, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_stern_ensign_unit.sculta` | `WT=ok NM=0 B=0` | 4 | `flag_cloth` | Tiang bendera buritan miring + ensign IJN, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_deck_bollards_pair.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Sepasang bollard dek ganda kapal perang, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_depth_charge_davit.sculta` | `WT=ok NM=0 B=0` | 3 | `crane_boom`, `crane_hook` | Davit pemuat depth charge buritan, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_smoke_funnel_pipe.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Cerobong asap kapal pengawal miring, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_searchlight_platform.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Sponson platform lampu sorot setengah lingkaran, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_accommodation_platform.sculta` | `WT=ok NM=0 B=0` | 4 | `ramp_hinge` | Platform lipat tangga akomodasi lambung, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_bilge_keel_module.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Modul lunas bilga kapal 6 m merah oksida, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_stern_skeg_cast.sculta` | `WT=ok NM=0 B=0` | 5 | *(statis)* | Casting skeg lunas buritan + bos poros, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_hawse_buckler_plate.sculta` | `WT=ok NM=0 B=0` | 7 | `door_hinge` | Penutup badai hawse pipe oval + flap, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_bow_fairlead_casting.sculta` | `WT=ok NM=0 B=0` | 4 | *(statis)* | Casting bullnose fairlead haluan baja, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_deck_coaming_hatch.sculta` | `WT=ok NM=0 B=0` | 6 | `hatch_lid` | Palka kargo/akses dek berbingkai paku, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_torpedo_warhead_rack.sculta` | `WT=ok NM=0 B=0` | 6 | *(statis)* | Rak 2 hulu ledak cadangan torpedo, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_minesweep_kites_pair.sculta` | `WT=ok NM=0 B=0` | 7 | *(statis)* | Sepasang otter kite penyapu ranjau baja, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_degaussing_coil_box.sculta` | `WT=ok NM=0 B=0` | 7 | *(statis)* | Kotak konduit kabel degaussing lambung, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_bridge_signal_bridge.sculta` | `WT=ok NM=0 B=0` | 9 | `yaw_pivot` | Galeri anjungan sinyal terbuka + pelorus, grounding `z=0.0` |
| Fase 10 | `assets/props/fleet_ext/ship_mast_crows_nest.sculta` | `WT=ok NM=0 B=0` | 8 | `hatch_lid`, `yaw_pivot` | Sarang pengintai crow's nest puncak tiang, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/admiral_standing.sculta` | `WT=ok NM=0 B=0` | 7 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right`, `prop_sword` | Laksamana berdiri dengan pedang upacara, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/admiral_saluting.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Laksamana hormat jas gelap & topi putih, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/captain_binoculars.sculta` | `WT=ok NM=0 B=0` | 7 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right`, `prop_binoculars` | Kapten memegang teropong anjungan, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/officer_pointing.sculta` | `WT=ok NM=0 B=0` | 7 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right`, `prop_satchel` | Perwira menunjuk sasaran dengan tas peta, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/officer_chart_reading.sculta` | `WT=ok NM=0 B=0` | 7 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right`, `prop_chart` | Perwira membaca peta laut, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/navigator_pelorus.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Navigator membidik pelorus anjungan, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/signal_officer_lamp.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Perwira sinyal mengoperasikan lampu isyarat, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/helmsman_wheel_pose.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Juru mudi pose memegang kemudi, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/radio_operator_seated.sculta` | `WT=ok NM=0 B=0` | 7 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right`, `stool` | Operator radio duduk dengan bangku, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/lookout_bridge_wing.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Pengintai sayap anjungan, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/aa_gunner_seated.sculta` | `WT=ok NM=0 B=0` | 7 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right`, `gunner_stool` | Penembak AA duduk dengan bangku, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/aa_loader_standing.sculta` | `WT=ok NM=0 B=0` | 7 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right`, `magazine_box` | Pengisi amunisi AA berdiri, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/aa_shell_carrier_25mm.sculta` | `WT=ok NM=0 B=0` | 7 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right`, `ammo_box_25mm` | Pembawa kotak amunisi 25mm, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/turret_crew_46cm_helmet.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Kru kubah meriam utama 46cm berhelm, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/powder_handler_running.sculta` | `WT=ok NM=0 B=0` | 7 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right`, `powder_charge_bag` | Kru pembawa kantong mesiu berlari, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/spotter_director_pose.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Pengintai pengarah tembakan, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/depth_charge_crew.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Kru pelempar bom dalam ASW, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/torpedo_tube_operator.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Operator tabung torpedo, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/rangefinder_operator.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Operator pengukur jarak optik, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/gun_captain_flag.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Komandan meriam membawa bendera sinyal, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/sailor_attention.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Pelaut sikap siap sempurna, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/sailor_saluting.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Pelaut hormat, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/sailor_walking.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Pelaut pose berjalan, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/sailor_signal_flags.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Pelaut sinyal bendera semafor, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/sailor_rope_pulling.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Pelaut menarik tali tambat, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/sailor_bucket_brigade.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Pelaut regu ember pemadam, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/sailor_hose_firefighter.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Pelaut pemadam selang dek, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/mechanic_wrench_kneel.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Mekanik berlutut memegang kunci pas, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/crane_signalman.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Pemandu isyarat derek dek, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/quartermaster_standing.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Juru logistik berdiri, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/pilot_zero_standing.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Pilot Zero berdiri berhelm kulit & syal, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/pilot_zero_flight_suit.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Pilot Zero seragam terbang lengkap, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/pilot_running_sortie.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Pilot berlari menuju pesawat sortie, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/ground_crew_marshaller.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Kru darat pemandu parkir pesawat, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/ground_crew_fueling.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Kru darat pengisi bahan bakar, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/ground_crew_armorer.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Kru darat teknisi persenjataan pesawat, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/medic_stretcher_bearer.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Petugas medis pembawa tandu, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/sentry_rifle_standing.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Penjaga berdiri membawa senapan, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/sentry_guard_crouch.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Penjaga posisi jongkok siaga (bahu agak kotak pada review visual), grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/engineer_clipboard.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Teknisi memegang papan catatan, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/cook_galley_apron.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Juru masak dapur kapal bercelemek, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/stoker_boiler_shovel.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Kru ketel uap dengan sekop batu bara, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/welder_dockyard_mask.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Tukang las galangan bertopeng pelindung, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/diver_helmet_suit.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Penyelam helm kuningan Mark V & sepatu timah, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/military_police_kempeitai.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Polisi militer Kempeitai berban lengan, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/radio_boy_headset.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Juru radio muda berheadset, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/boatswain_pipe_call.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Serang/boatswain meniup peluit aba-aba, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/ship_clerk_ledger.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Juru tulis kapal membawa buku besar, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/dock_worker_crate_carry.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Pekerja dermaga mengangkat peti kargo, grounding `z=0.0` |
| Fase 11 | `assets/characters/ijn_crew/naval_surgeon_coat.sculta` | `WT=ok NM=0 B=0` | 6 | `head_pivot`, `torso_pivot`, `arm_left`, `arm_right`, `leg_left`, `leg_right` | Dokter bedah angkatan laut berjas putih, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/hull_plate_bent_a.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Pelat lambung baja tertekuk & rusuk penguat, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/hull_plate_bent_b.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Pelat lambung melengkung tajam dengan robekan, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/hull_plate_punctured.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Pelat baja tebal berlubang tembus peluru, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/bulkhead_torn_section.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Sekat baja kapal robek dengan rangka I-beam, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/steel_girder_twisted_a.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Gelagar baja H-beam bengkok terpuntir, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/steel_girder_twisted_b.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Balok rangka truss baja runtuh terpuntir, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/broken_mast_section.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Potongan tiang kapal patah dengan tangga & antena, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/collapsed_radar_dish.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Piringan radar hancur penyok & penyangga patah, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/burnt_funnel_cap.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Penutup kisi cerobong asap gosong & miring, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/shattered_turret_hatch.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Palka baja kubah meriam pecah & miring, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/crushed_life_raft.sculta` | `WT=ok NM=0 B=0` | 8 | - (statis) | Rakit Carley penyok, lantai kayu patah & tali kendor, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/capsized_cutter_hull.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Lambung sekoci terbalik sebagian pecah, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/damaged_aa_25mm_mount.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Dudukan meriam AA 25mm rusak & laras bengkok, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/bent_gun_barrel_46cm.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Potongan laras 46cm bengkok berlubang rifled, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/charred_ammo_crate_pile.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Tumpukan peti amunisi kayu gosong & terbuka, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/burst_oil_drum_group.sculta` | `WT=ok NM=0 B=0` | 9 | - (statis) | Kelompok 3 drum minyak meledak, miring & bocor, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/tangled_anchor_chain.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Gumpalan kusut rantai jangkar baja berkarat, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/snapped_crane_boom.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Lengan derek truss patah dua dengan kabel & puli, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/burnt_truck_chassis.sculta` | `WT=ok NM=0 B=0` | 9 | - (statis) | Sasis truk militer gosong tanpa bak, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/wrecked_jeep_hulk.sculta` | `WT=ok NM=0 B=0` | 11 | - (statis) | Bangkai jip ringan terbakar, kap terbuka & kaca pecah, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/plane_wing_broken_a.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Potongan sayap pesawat Zero patah & rusuk spar, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/plane_wing_broken_b.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Ujung sayap pesawat bengkok dengan aileron lepas, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/plane_tail_fin_wreck.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Sirip ekor & stabilizer pesawat patah, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/plane_prop_bent_3blade.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Baling-baling 3 bilah pesawat bengkok, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/plane_radial_engine_wreck.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Mesin radial pesawat hangus terlepas, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/plane_fuselage_nose.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Hidung badan pesawat & cowling remuk, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/plane_canopy_frame_bent.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Rangka kanopi kokpit pesawat bengkok, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/plane_drop_tank_dented.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Tangki bahan bakar jatuh pesawat penyok, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/plane_wheel_strut_broken.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Kaki roda pendarat pesawat patah, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/plane_wreck_cluster.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Gugusan puing pesawat jatuh (sayap Hinomaru, roda, spar), grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/crater_runway_small.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Kawah ledakan kecil landasan beton, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/crater_runway_large.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Kawah bom besar landasan beton, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/crater_dirt_shellhole.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Lubang ledakan peluru di tanah, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/rubble_concrete_pile_a.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Tumpukan puing beton runtuh tipe A bertulangan, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/rubble_concrete_pile_b.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Tumpukan puing beton runtuh tipe B lebar, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/broken_wall_concrete_4m.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Dinding beton 4m jebol dengan rebar mencuat, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/charred_timber_heap.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Tumpukan balok kayu dermaga/bangunan hangus, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/debris_scatter_metal_a.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Sebaran serpihan pelat logam kapal tipe A, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/debris_scatter_metal_b.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Sebaran serpihan pipa, kisi & pelat tipe B, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/collapsed_sandbag_heap.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Tumpukan karung pasir runtuh (gundukan pasir agak silinder datar), grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/wrecked_tank_hull_a.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Bangkai lambung tank ringan terbakar & roda lepas, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/exploded_turret_ring.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Cincin barbette kubah meriam meledak & gosong, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/shattered_pier_deck.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Dek dermaga kayu/beton hancur dengan tiang patah, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/burnt_hangar_truss.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Rangka baja atap hanggar runtuh & hangus, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/twisted_rail_track_6m.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Potongan rel kereta/derek 6m terangkat & bengkok, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/cracked_fuel_tank_wall.sculta` | `WT=ok NM=0 B=0` | - | - (statis) | Dinding tangki bahan bakar retak/robek & pipa putus, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/sunken_buoy_crushed.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Pelampung navigasi penyok miring, lentera & rantai jangkar, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/split_shell_casing_46cm.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Selongsong peluru 46cm terbelah gosong & cincin kuningan, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/charred_palm_stump_pair.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Sepasang tunggul pohon palem patah hangus & batang rebah, grounding `z=0.0` |
| Fase 12 | `assets/props/damage_debris/oil_slick_debris_patch.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Bercak tumpahan minyak gelap mengkilap & drum penyok, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/palm_tree_tall_a.sculta` | `WT=ok NM=0 B=0` | 3 | `canopy_sway` | Palem kelapa tinggi lurus (~9.26m), akar banir & 13 pelepah, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/palm_tree_tall_b.sculta` | `WT=ok NM=0 B=0` | 3 | `canopy_sway` | Palem tinggi miring halus (~9.06m) dengan tandan kelapa, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/palm_tree_curved_a.sculta` | `WT=ok NM=0 B=0` | 3 | `canopy_sway` | Palem pantai melengkung tipe A (~8.02m), grounding `z=0.0` |
| Fase 13 | `assets/island_nature/palm_tree_curved_b.sculta` | `WT=ok NM=0 B=0` | 3 | `canopy_sway` | Palem pantai lengkung dramatis windswept (~7.00m), grounding `z=0.0` |
| Fase 13 | `assets/island_nature/palm_tree_young.sculta` | `WT=ok NM=0 B=0` | 2 | `canopy_sway` | Palem muda pendek rimbun (~3.06m), 16 pelepah, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/palm_cluster_3.sculta` | `WT=ok NM=0 B=0` | 3 | `canopy_sway` | Rumpun 3 palem beda tinggi (~4.9-9.2m), grounding `z=0.0` |
| Fase 13 | `assets/island_nature/palm_cluster_5.sculta` | `WT=ok NM=0 B=0` | 3 | `canopy_sway` | Rumpun pesisir rapat 5 palem (~4.3-10.3m), grounding `z=0.0` |
| Fase 13 | `assets/island_nature/palm_broken_stump.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Tunggul palem patah alami berakar & sabut (~2.48m), grounding `z=0.0` |
| Fase 13 | `assets/island_nature/palm_fallen_log.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Batang palem tumbang 14 segmen cincin (~5.6m), grounding `z=0.0` |
| Fase 13 | `assets/island_nature/coconut_pile_ground.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Tumpukan 18 kelapa & 2 belahan di atas sabut, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/tropical_tree_broad_a.sculta` | `WT=ok NM=0 B=0` | 3 | `canopy_sway` | Pohon tropis berdaun lebar (~9.5m) kanopi 3-tone, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/tropical_tree_broad_b.sculta` | `WT=ok NM=0 B=0` | 3 | `canopy_sway` | Pohon tropis asimetris dua tingkat, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/banyan_tree_wide.sculta` | `WT=ok NM=0 B=0` | 3 | `canopy_sway` | Beringin tropis lebar (~13.8m) berakar gantung, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/coastal_pine_windswept.sculta` | `WT=ok NM=0 B=0` | 3 | `canopy_sway` | Pinus pesisir condong di atas batu karang jangkar, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/jungle_bush_large_a.sculta` | `WT=ok NM=0 B=0` | 3 | `canopy_sway` | Semak rimba besar dengan pakis & hibiscus merah, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/jungle_bush_large_b.sculta` | `WT=ok NM=0 B=0` | 3 | `canopy_sway` | Semak rimba besar 3 lapis & kuncup koral, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/jungle_bush_small.sculta` | `WT=ok NM=0 B=0` | 3 | `canopy_sway` | Semak tropis kecil kompak dengan bunga kuning, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/fern_cluster_a.sculta` | `WT=ok NM=0 B=0` | 2 | `canopy_sway` | Rumpun pakis hutan tegak + fiddlehead, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/fern_cluster_b.sculta` | `WT=ok NM=0 B=0` | 2 | `canopy_sway` | Rumpun pakis lebar melengkung rendah 3 ring, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/cliff_rock_wall_8m.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Dinding tebing basalt modular 8m berlapis & lumut, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/cliff_rock_corner_a.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Sudut tebing vulkanik 90° berlapis & talus, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/cliff_rock_overhang.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Tebing overhang pantai menjorok ke `+Y`, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/boulder_volcanic_lg_a.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Bongkah batu vulkanik besar tipe A berfaset, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/boulder_volcanic_lg_b.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Bongkah batu vulkanik besar rendah lebar tipe B, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/boulder_cluster_med.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Gugusan batu vulkanik sedang berlumut, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/sea_stack_pillar.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Pilar karang laut sea stack (~10.1m), grounding `z=0.0` |
| Fase 13 | `assets/island_nature/coastal_reef_ledge.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Undakan batu karang pesisir 3 tingkat, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/rock_slope_ramp.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Tanjakan lereng batu modular, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/pebble_scatter_patch.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Sebaran kerikil basalt & karang pantai, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/beach_berm_sand_8m.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Gundukan pasir pantai modular tileable 8m, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/runway_strip_slab_10m.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Pelat landasan pacu beton 10m dengan marka garis, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/dirt_road_straight_8m.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Modul jalan tanah lurus 8m & bekas roda, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/dirt_road_curve_90.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Modul jalan tanah belokan 90° (`R=4m`), grounding `z=0.0` |
| Fase 13 | `assets/island_nature/hill_mound_small.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Bukit/gundukan tanah tropis berumput, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/crag_peak_silhouette.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Puncak tebing vulkanik siluet latar pulau (~29.1m), grounding `z=0.0` |
| Fase 13 | `assets/island_nature/coral_head_shallow_a.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Gundukan terumbu karang dangkal meja & otak, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/coral_head_shallow_b.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Terumbu karang bercabang tipe B, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/driftwood_log_beach.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Batang kayu apung pantai lapuk (~5.5m), grounding `z=0.0` |
| Fase 13 | `assets/island_nature/mangrove_root_cluster.sculta` | `WT=ok NM=0 B=0` | 2 | `canopy_sway` | Rumpun akar tunjang bakau & tajuk terpisah, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/bamboo_clump_tall.sculta` | `WT=ok NM=0 B=0` | 3 | `canopy_sway` | Rumpun bambu tinggi beruas (~8.5m), grounding `z=0.0` |
| Fase 13 | `assets/island_nature/bamboo_clump_short.sculta` | `WT=ok NM=0 B=0` | 3 | `canopy_sway` | Rumpun bambu pendek rimbun (~4.4m), grounding `z=0.0` |
| Fase 13 | `assets/island_nature/pandanus_coastal_tree.sculta` | `WT=ok NM=0 B=0` | 3 | `canopy_sway` | Pohon pandan pantai berakar tunjang (~5.3m), grounding `z=0.0` |
| Fase 13 | `assets/island_nature/vine_rock_drape.sculta` | `WT=ok NM=0 B=0` | 3 | - (statis) | Batu basalt berlumut & sulur merambat, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/volcanic_vent_ridge.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Punggungan batu vulkanik berventilasi fumarol, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/basalt_column_cluster.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Formasi kolom basalt heksagonal bertingkat, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/sand_dune_crest_6m.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Punggungan bukit pasir pantai ~6.5m berombak, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/tidal_pool_rock_ring.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Cincin batu karang kolam pasang surut biru-teal, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/jungle_floor_log_moss.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Batang kayu tumbang berlumut, jamur & pakis, grounding `z=0.0` |
| Fase 13 | `assets/island_nature/cliff_arch_natural.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Lengkungan batu tebing pantai alami (~9.8m), grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/czech_hedgehog_steel.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Rintangan baja I-beam Czech Hedgehog tunggal, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/czech_hedgehog_cluster_3.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Gugusan 3 Czech Hedgehog terhubung rantai, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/dragon_teeth_concrete_row.sculta` | `WT=ok NM=0 B=0` | 3 | - (statis) | Barisan 4 piramida beton anti-tank berfondasi, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/log_ramp_beach_obstacle.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Rintangan kayu miring pantai -30°, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/steel_rail_stake_post.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Pancang baja rel miring dengan blok beton, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/tetrahedron_beach_steel.sculta` | `WT=ok NM=0 B=0` | 3 | - (statis) | Rintangan tetrahedron baja las pantai, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/concrete_barricade_block.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Blok barikade beton berlubang angkat, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/anti_boat_boom_float.sculta` | `WT=ok NM=0 B=0` | 1 | `bob_pivot` | Pelampung boom anti-perahu twin pontoon, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/anti_sub_net_buoy_row.sculta` | `WT=ok NM=0 B=0` | 1 | `bob_pivot` | Deretan 3 pelampung jaring anti-kapal selam, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/anti_sub_net_section.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Seksi jaring baja anti-kapal selam berpelampung, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/sea_mine_moored_cable.sculta` | `WT=ok NM=0 B=0` | 6 | `bob_pivot` | Ranjau laut bertanduk Hertz dengan jangkar kabel, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/sea_mine_magnetic_bottom.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Ranjau laut magnetik silinder dasar laut, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/sea_mine_drifting_pair.sculta` | `WT=ok NM=0 B=0` | 5 | `bob_pivot` | Sepasang ranjau laut apung bertaut kabel, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/mine_depot_rack_4.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Rak depot kayu/baja 2×2 untuk 4 ranjau laut, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/mine_sweeper_float_red.sculta` | `WT=ok NM=0 B=0` | 6 | `bob_pivot` | Pelampung penyapu ranjau paravane merah, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/channel_marker_buoy_port.sculta` | `WT=ok NM=0 B=0` | 9 | `bob_pivot` | Pelampung alur pelayaran merah sisi kiri, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/channel_marker_buoy_stbd.sculta` | `WT=ok NM=0 B=0` | 8 | `bob_pivot` | Pelampung alur pelayaran hijau sisi kanan, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/navigation_beacon_lattice.sculta` | `WT=ok NM=0 B=0` | 7 | `radar_dish` | Menara suar navigasi kisi + radar berputar, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/anchorage_buoy_heavy.sculta` | `WT=ok NM=0 B=0` | 7 | `bob_pivot` | Pelampung tambat jangkar silinder baja besar, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/oil_boom_barrier_float.sculta` | `WT=ok NM=0 B=0` | 4 | `bob_pivot` | Pelampung penghalang tumpahan minyak 3 segmen, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/pontoon_barge_steel_a.sculta` | `WT=ok NM=0 B=0` | 6 | `bob_pivot` | Tongkang ponton baja datar tipe A, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/pontoon_barge_steel_b.sculta` | `WT=ok NM=0 B=0` | 6 | `bob_pivot` | Tongkang ponton baja tipe B dengan fender & pagar, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/pontoon_bridge_ramp.sculta` | `WT=ok NM=0 B=0` | 8 | `boom_pivot` | Ramp jembatan apung berengsel & ponton depan, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/floating_dock_timber_6m.sculta` | `WT=ok NM=0 B=0` | 5 | `bob_pivot` | Modul dermaga apung kayu 6m di atas 8 drum, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/floating_dock_cleat_unit.sculta` | `WT=ok NM=0 B=0` | 8 | - (statis) | Unit dermaga apung kecil ber-cleat & tangga, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/floating_fuel_barge_sm.sculta` | `WT=ok NM=0 B=0` | 1 | `bob_pivot` | Tongkang bahan bakar apung kecil 2 tangki, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/floating_crane_mini.sculta` | `WT=ok NM=0 B=0` | 5 | `boom_pivot` | Ponton derek apung mini lengan kisi kuning, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/catamaran_work_raft.sculta` | `WT=ok NM=0 B=0` | 1 | `bob_pivot` | Rakit kerja katamaran dua lambung, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/salvage_buoy_cylinder.sculta` | `WT=ok NM=0 B=0` | 1 | `bob_pivot` | Pelampung selam/salvage silinder berlampu, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/sea_wall_caisson_block.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Blok kaison beton penahan ombak dermaga, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/beach_landing_marker_flag.sculta` | `WT=ok NM=0 B=0` | 10 | `flag_cloth` | Tiang bendera penanda pendaratan pantai, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/beach_ammo_dump_tarp.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Tumpukan kotak amunisi pantai berterpal, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/beach_radio_tripod.sculta` | `WT=ok NM=0 B=0` | 6 | `yaw_pivot` | Radio lapangan pantai di atas tripod antena, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/beach_stretchers_pair.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Sepasang tandu medis pantai kayu & kanvas, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/beach_water_can_pile.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Tumpukan jerigen air pantai 2 lapis di palet, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/coastal_bell_tower_sm.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Menara lonceng kayu pesisir kecil beratap tembaga, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/lighthouse_lantern_top.sculta` | `WT=ok NM=0 B=0` | 8 | `radar_dish` | Kepala lentera mercusuar berkaca Fresnel & optik putar, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/wreck_buoy_flashing.sculta` | `WT=ok NM=0 B=0` | 2 | `bob_pivot` | Pelampung penanda bangkai kapal berlampu amber, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/tide_marker_board.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Papan pengukur pasang surut bertiang, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/rescue_dory_beached.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Perahu dayung penyelamat terdampar lengkap dengan dayung, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/submarine_gate_float_pair.sculta` | `WT=ok NM=0 B=0` | 8 | `gate_hinge` | Sepasang pelampung gerbang jaring kapal selam, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/harbor_chain_boom_unit.sculta` | `WT=ok NM=0 B=0` | 8 | `boom_pivot` | Unit boom rantai penutup pelabuhan, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/beach_mine_warning_sign.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Papan peringatan bahaya ranjau pantai dua sisi, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/concrete_groin_wall_6m.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Dinding pemecah ombak beton (groin) 6m bertangga, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/timber_breakwater_frame.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Rangka tiang kayu pemecah ombak X-brace, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/floating_target_pyramid.sculta` | `WT=ok NM=0 B=0` | 7 | `bob_pivot` | Rakit sasaran tembak meriam bentuk piramida, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/torpedo_net_barge.sculta` | `WT=ok NM=0 B=0` | 8 | `bob_pivot` | Tongkang penggulung jaring torpedo ber-gantry, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/salvage_anchor_marker.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Jangkar Admiralty penanda penyelamatan bertali, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/coastal_depth_staff_pair.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Sepasang tiang pengukur kedalaman air pantai, grounding `z=0.0` |
| Fase 14 | `assets/props/sea_obstacles/beach_supply_net_bundle.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Bundel kargo peti & drum terikat jaring tali, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/drydock_keel_block_lg.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Blok lunas galangan besar kayu ek & baji baja, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/drydock_keel_block_sm.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Blok lunas galangan kecil berpelat besi, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/drydock_bilge_crib_a.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Tumpuan lambung kayu bertingkat tipe A, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/drydock_bilge_crib_b.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Tumpuan lambung kayu lebar 2-bay tipe B, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/drydock_side_shore_timber.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Balok penyangga samping kayu miring & pelat baja, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/hull_scaffolding_tower_a.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Menara perancah lambung 3 tingkat bertangga, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/hull_scaffolding_tower_b.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Menara perancah lebar 2-bay berplatform, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/hull_scaffolding_plank_6m.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Modul papan titian perancah 6m berpagar, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/shipyard_staging_frame.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Rangka staging baja berat 3 tingkat, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/drydock_step_wall_module.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Modul dinding bertangga (altar steps) drydock beton, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/portal_crane_rail_base.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Rangka kaki portal derek rel berat beroda, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/portal_crane_jib_heavy.sculta` | `WT=ok NM=0 B=0` | 3 | `crane_boom`, `crane_hook` | Lengan derek portal kisi baja berat, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/hammerhead_crane_top.sculta` | `WT=ok NM=0 B=0` | 2 | `yaw_pivot` | Bagian atas derek hammerhead berpenyeimbang beton, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/gantry_bridge_truss_12m.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Gelagar jembatan gantry rangka baja truss 12m, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/overhead_crane_trolley.sculta` | `WT=ok NM=0 B=0` | 3 | `winch_drum`, `crane_hook` | Troli derek atas dengan drum winch & kait, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/jib_wall_crane_yard.sculta` | `WT=ok NM=0 B=0` | 3 | `crane_boom`, `crane_hook` | Derek jib dinding bengkel galangan, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/crane_rail_track_10m.sculta` | `WT=ok NM=0 B=0` | 3 | - (statis) | Modul rel baja berat derek portal 10m, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/crane_buffer_stop_heavy.sculta` | `WT=ok NM=0 B=0` | 3 | - (statis) | Bumper penahan ujung rel derek berat, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/crane_power_box_yard.sculta` | `WT=ok NM=0 B=0` | 2 | `door_hinge` | Kotak panel listrik tegangan tinggi derek, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/crane_cabin_operator.sculta` | `WT=ok NM=0 B=0` | 3 | `door_hinge` | Kabin operator derek kaca berpagar, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/steel_plate_rack_vertical.sculta` | `WT=ok NM=0 B=0` | 8 | - (statis) | Rak baja vertikal penyimpan 5 pelat lambung, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/steel_plate_stack_flat.sculta` | `WT=ok NM=0 B=0` | 9 | - (statis) | Tumpukan datar 8 pelat baja di atas dunnage, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/rivet_forge_hearth_cart.sculta` | `WT=ok NM=0 B=0` | 12 | `wheel_fl`, `wheel_fr`, `wheel_rl`, `wheel_rr` | Gerobak tungku pemanas paku keling beroda, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/plate_bending_press.sculta` | `WT=ok NM=0 B=0` | 10 | - (statis) | Mesin pres hidrolik penekuk pelat baja galangan, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/shipyard_welding_cart.sculta` | `WT=ok NM=0 B=0` | 14 | `wheel_fl`, `wheel_fr`, `wheel_rl`, `wheel_rr` | Gerobak mesin las galangan bertabung oksigen/asetilen, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/gas_cylinder_rack_6.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Rak baja isi 6 tabung gas oksigen & asetilen, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/timber_framing_bents.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Rangka trestle kayu berat 2-bay konstruksi kapal, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/sawhorse_steel_heavy.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Kuda-kuda penyangga baja I-beam berat galangan, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/propeller_stand_cradle.sculta` | `WT=ok NM=0 B=0` | 4 | `propeller` | Baling-baling kuningan 4-daun raksasa di cradle A-frame, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/rudder_cradle_yard.sculta` | `WT=ok NM=0 B=0` | 4 | `rudder` | Daun kemudi kapal merah oksida di atas cradle baja, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/caisson_pump_house_sm.sculta` | `WT=ok NM=0 B=0` | 7 | `door_hinge` | Rumah pompa pintu caisson drydock kecil, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/drydock_flood_sluice_gate.sculta` | `WT=ok NM=0 B=0` | 6 | `gate_hinge` | Pintu air pengisi drydock roda ulir, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/dock_capstan_heavy_yard.sculta` | `WT=ok NM=0 B=0` | 5 | `yaw_pivot` | Kapstan listrik penarik kapal berat galangan, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/dock_bollard_giant_cast.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Bollard besi cor ganda raksasa dermaga drydock, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/dock_drain_trench_10m.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Modul saluran drainase lantai drydock 10m berjeruji, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/shipyard_hose_manifold.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Manifold pipa & 5 katup selang udara/air galangan, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/electric_junction_pillar.sculta` | `WT=ok NM=0 B=0` | 3 | `door_hinge` | Pilar kotak sambungan listrik shore-power galangan, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/floodlight_tower_yard.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Menara lampu sorot galangan malam rangka kisi (~12.8m), grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/dock_safety_rail_8m.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Pagar pengaman tepi drydock modular 8m + lifebuoy, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/dock_gangway_truss_10m.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Jembatan tangga akses kapal Warren-truss 10m, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/boiler_drum_cradle.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Drum ketel uap kapal raksasa di atas cradle kayu/baja, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/turbine_casing_stand.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Rumah turbin uap HP/IP/LP di atas dudukan baja, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/shaft_propeller_12m_rack.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Poros baling-baling kapal 12m pada 4 trestle kayu, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/armor_plate_crate_heavy.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Peti rangka kayu berat berisi 3 pelat baja zirah, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/ship_chain_bin_yard.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Bak baja besar penyimpan tumpukan rantai jangkar, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/dock_tool_shack_timber.sculta` | `WT=ok NM=0 B=0` | 4 | `door_hinge` | Gubuk alat kayu galangan beratap seng, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/yard_notice_gantry_sign.sculta` | `WT=ok NM=0 B=0` | 3 | - (statis) | Papan pengumuman keselamatan rangka besi galangan, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/paint_drum_rack_oxide.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Rak baja isi drum cat lambung merah oksida 2 tingkat, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/tar_kettle_caulking.sculta` | `WT=ok NM=0 B=0` | 5 | `wheel_rl`, `wheel_rr`, `hatch_lid` | Tungku peleleh ter/aspal dempul kapal beroda, grounding `z=0.0` |
| Fase 15 | `assets/shipyard_heavy/keel_alignment_transit.sculta` | `WT=ok NM=0 B=0` | 3 | `yaw_pivot` | Alat optik teodolit penjajar lunas di atas tripod, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/shell_46cm_type91_ap.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Peluru 46cm Type 91 AP di atas cradle kayu, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/shell_46cm_type3_aa.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Peluru AA 46cm Type 3 Sanshikidan merah-putih, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/shell_46cm_he_common.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Peluru HE 46cm vertikal di atas palet kayu, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/shell_203mm_ap_pair.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Sepasang peluru penjelajah 203mm AP di palet, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/shell_155mm_ap_stack_4.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Tumpukan 2×2 peluru 155mm AP berikat rak kayu, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/shell_155mm_he_stack_4.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Tumpukan 2×2 peluru 155mm HE berband kuning-merah, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/shell_127mm_fixed_rack.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Rak baja 3×2 peluru utuh 127mm kuningan, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/shell_100mm_aa_rack.sculta` | `WT=ok NM=0 B=0` | 8 | - (statis) | Rak baja 6 peluru AA 100mm Type 98, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/shell_76mm_salute_box.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Kotak kayu terbuka isi 6 peluru hormat 76mm, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/shell_40mm_clip_tray.sculta` | `WT=ok NM=0 B=0` | 9 | - (statis) | Baki baja isi 3 klip × 4 peluru 40mm, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/powder_bag_46cm_silk.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Kantong mesiu sutra 46cm berikat tali & igniter, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/powder_case_46cm_brass.sculta` | `WT=ok NM=0 B=0` | 6 | `hatch_lid` | Tabung mesiu kuningan 46cm berengsel, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/powder_case_155mm_pair.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Sepasang tabung mesiu 155mm di skid besi, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/cartridge_case_127mm_bin.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Bak kawat baja isi 14 selongsong kuningan 127mm, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/fuze_box_brass_tray.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Kotak kayu bersekat 4×2 isi 8 fuze kuningan, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/primer_canister_wooden.sculta` | `WT=ok NM=0 B=0` | 5 | `hatch_lid` | Peti kayu penyimpan primer mesiu, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/ammo_pallet_46cm_triple.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Palet kayu berat mengangkut 3 peluru 46cm, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/ammo_hoist_sling_46cm.sculta` | `WT=ok NM=0 B=0` | 7 | `crane_hook` | Sangkar/sling baja pengangkat peluru 46cm, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/shell_nose_cap_rack.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Rak kayu 3 tingkat isi 15 tutup hidung peluru, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/ordnance_inspection_bench.sculta` | `WT=ok NM=0 B=0` | 9 | `yaw_pivot` | Meja inspeksi amunisi dengan kaliper & lampu kerja, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/torpedo_type93_cradle.sculta` | `WT=ok NM=0 B=0` | 8 | `propeller` | Torpedo Long Lance Type 93 610mm di cradle, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/torpedo_type95_sub.sculta` | `WT=ok NM=0 B=0` | 9 | `propeller` | Torpedo kapal selam Type 95 533mm di trestle, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/torpedo_type91_aerial.sculta` | `WT=ok NM=0 B=0` | 13 | `wheel_fl`, `wheel_fr`, `wheel_rl`, `wheel_rr`, `propeller` | Torpedo udara Type 91 bersirip kayu di troli, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/torpedo_warhead_nose_rack.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Rak baja penyimpan 2 hulu ledak torpedo, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/torpedo_air_flask_stand.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Dudukan baja tabung oksigen tekanan tinggi torpedo, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/torpedo_tail_fin_jig.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Jig perakitan sirip ekor & baling-baling torpedo, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/torpedo_gyro_case_wood.sculta` | `WT=ok NM=0 B=0` | 7 | `hatch_lid` | Kotak kayu presisi giroskop torpedo kuningan, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/torpedo_prep_bench.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Meja bengkel persiapan torpedo & pengukur tekanan, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/torpedo_loading_rail_6m.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Rel pemuat torpedo depot 6m & 7 rol V kuningan, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/torpedo_davit_depot.sculta` | `WT=ok NM=0 B=0` | 5 | `crane_boom`, `winch_drum` | Derek davit pengangkat torpedo depot, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/bomb_800kg_ap_cradle.sculta` | `WT=ok NM=0 B=0` | 8 | - (statis) | Bom udara AP 800kg Type 99 di atas cradle baja, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/bomb_500kg_gp_pair.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Sepasang bom udara 500kg GP di balok kayu, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/bomb_250kg_gp_rack_4.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Rak baja 2×2 penyimpan 4 bom udara 250kg GP, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/bomb_60kg_gp_crate_4.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Peti kayu kisi berisi 4 bom ringan 60kg, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/bomb_incendiary_cluster.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Bundel 7 bom pembakar cluster silinder, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/depth_charge_type95_rack.sculta` | `WT=ok NM=0 B=0` | 12 | `gate_hinge` | Rak miring penyimpan 4 bom dalam Type 95, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/depth_charge_pistol_box.sculta` | `WT=ok NM=0 B=0` | 9 | `hatch_lid` | Kotak kayu isi 6 pemicu hidrostatik bom dalam, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/mine_contact_horn_stand.sculta` | `WT=ok NM=0 B=0` | 9 | `yaw_pivot` | Dudukan inspeksi tanduk kimia Hertz ranjau laut, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/mine_anchor_sinker_block.sculta` | `WT=ok NM=0 B=0` | 5 | `drum_yaw` | Blok pemberat jangkar ranjau laut berdrum kabel, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/mine_paravane_depot_rack.sculta` | `WT=ok NM=0 B=0` | 8 | - (statis) | Rak penyimpan sepasang paravane penyapu ranjau, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/ordnance_cart_heavy_46cm.sculta` | `WT=ok NM=0 B=0` | 9 | `wheel_fl`, `wheel_fr`, `wheel_rl`, `wheel_rr` | Troli angkut berat peluru 46cm beroda besi, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/ordnance_fork_dolly.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Gerobak garpu pengangkut bom/torpedo rendah, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/ordnance_chain_hoist.sculta` | `WT=ok NM=0 B=0` | 5 | `winch_drum` | Derek rantai gantry kecil depot amunisi, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/magazine_rack_4tier.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Rak baja gudang amunisi 4 tingkat berpengunci, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/magazine_blast_baffle.sculta` | `WT=ok NM=0 B=0` | 5 | `door_hinge` | Sekat baja penahan ledakan lorong gudang amunisi, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/ordnance_scale_platform.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Timbangan lantai industri amunisi berdial kuningan, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/ammo_temp_gauge_box.sculta` | `WT=ok NM=0 B=0` | 7 | `door_hinge` | Kotak panel termometer/higrometer gudang mesiu, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/ordnance_warning_sign.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Papan peringatan bahan peledak merah-kuning, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/shell_cleaning_brush_rack.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Rak penyimpan sikat & tongkat pembersih laras, grounding `z=0.0` |
| Fase 16 | `assets/props/naval_ordnance/ordnance_fire_blanket_box.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge` | Kotak merah penyimpan selimut tahan api, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/arresting_wire_hook_bar.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Kabel & batang penahan pendaratan pesawat, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/arresting_sheave_box.sculta` | `WT=ok NM=0 B=0` | 6 | `hatch_lid` | Kotak puli/katrol tepi dek kabel penahan, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/crash_barrier_stanchion.sculta` | `WT=ok NM=0 B=0` | 7 | `boom_pivot` | Tiang penghalang jaring pendaratan darurat, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/deck_elevator_edge_lip.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Bibir pengaman lift pesawat dek terbang 4m, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/jet_blast_deflector_low.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge` | Pelat deflektor semburan baling-baling berengsel, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/tie_down_padeye_grid.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Kisi pelat dek 3×3 titik kait padeye, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/deck_floodlight_recess.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Lampu sorot dek terbang berpelindung kisi, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/flight_deck_line_paint_cart.sculta` | `WT=ok NM=0 B=0` | 11 | `wheel_fl`, `wheel_fr`, `wheel_rl`, `wheel_rr` | Gerobak pengecat garis marka dek terbang, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/wind_deflector_palisade.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Pagar penahan angin dek depan (palisade), grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/catapult_shuttle_block.sculta` | `WT=ok NM=0 B=0` | 8 | - (statis) | Blok shuttle peluncur katapel pesawat di rel, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/deck_crane_aircraft_boom.sculta` | `WT=ok NM=0 B=0` | 3 | `yaw_pivot`, `crane_boom` | Derek dek kisi pengangkat pesawat, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/aircraft_tail_dolly.sculta` | `WT=ok NM=0 B=0` | 3 | `wheel_fl`, `wheel_fr` | Troli pengangkat roda ekor pesawat, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/aircraft_wing_jack_tall.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Dongkrak sayap tripod tinggi kuning pesawat, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/aircraft_engine_hoist_aframe.sculta` | `WT=ok NM=0 B=0` | 6 | `wheel_fl`, `wheel_fr`, `wheel_rl`, `wheel_rr` | Derek gantry A-frame mesin radial beroda, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/aircraft_boarding_ladder.sculta` | `WT=ok NM=0 B=0` | 2 | - (statis) | Tangga naik kokpit pesawat baja/kayu, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/cowling_work_platform.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Tangga platform kerja perawatan cowling mesin, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/propeller_balancer_stand.sculta` | `WT=ok NM=0 B=0` | 2 | `propeller` | Dudukan baja penyeimbang baling-baling 3 bilah, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/fuselage_cradle_trestle.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Kuda-kuda penyangga badan pesawat saat servis, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/cockpit_access_step_sm.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Tangga pijakan kecil portabel akses kokpit, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/hangar_gantry_hoist_unit.sculta` | `WT=ok NM=0 B=0` | 2 | `crane_hook` | Unit troli hoist langit-langit hanggar pesawat, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/lso_signal_platform_box.sculta` | `WT=ok NM=0 B=0` | 8 | - (statis) | Platform kecil petugas LSO tepi dek, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/lso_wind_screen_frame.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Rangka pelindung angin berjaring platform LSO, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/landing_signal_paddles.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Rak sepasang dayung sinyal pendaratan LSO, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/deck_marshaller_wand_rack.sculta` | `WT=ok NM=0 B=0` | 8 | - (statis) | Rak tongkat & bendera pemandu parkir pesawat, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/flight_ops_chalkboard.sculta` | `WT=ok NM=0 B=0` | 11 | `wheel_fl`, `wheel_fr`, `wheel_rl`, `wheel_rr` | Papan tulis kayu jadwal sortie beroda, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/pilot_ready_room_chair.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Kursi ruang siaga pilot berlengan kulit, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/briefing_table_map_top.sculta` | `WT=ok NM=0 B=0` | 9 | - (statis) | Meja briefing penerbangan jati berpeta laut, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/ready_room_locker_row.sculta` | `WT=ok NM=0 B=0` | 5 | `door_hinge` | Deretan 4 lemari loker pilot baja, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/signal_lamp_flight_deck.sculta` | `WT=ok NM=0 B=0` | 3 | `yaw_pivot` | Lampu sinyal Aldis dek di atas tripod, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/deck_status_light_pole.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Tiang lampu status merah-kuning-hijau dek, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/oxygen_cart_twin_bottle.sculta` | `WT=ok NM=0 B=0` | 3 | `wheel_rl`, `wheel_rr` | Troli dua tabung oksigen penerbang biru, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/nitrogen_bottle_trolley.sculta` | `WT=ok NM=0 B=0` | 3 | `wheel_rl`, `wheel_rr` | Troli tabung gas nitrogen hidrolik pesawat, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/oil_dispensing_cart.sculta` | `WT=ok NM=0 B=0` | 5 | `wheel_fl`, `wheel_fr`, `wheel_rl`, `wheel_rr` | Gerobak pompa oli mesin pesawat beroda, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/coolant_drum_stand.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Rak baja drum cairan pendingin pesawat + keran, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/spare_radial_engine_crate.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Peti kayu terbuka isi mesin radial cadangan (brace samping agak menjorok), grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/spare_propeller_3blade_rack.sculta` | `WT=ok NM=0 B=0` | 3 | `prop_front`, `prop_rear` | Rak baja 2 baling-baling cadangan 3 bilah, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/spare_drop_tank_rack_4.sculta` | `WT=ok NM=0 B=0` | 5 | `tank_lower_l`, `tank_lower_r`, `tank_upper_l`, `tank_upper_r` | Rak kayu/baja 2×2 isi 4 tangki drop tank, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/spare_tail_wheel_bin.sculta` | `WT=ok NM=0 B=0` | 3 | `hatch_lid` | Peti/bak besi berisi 6 roda ekor cadangan, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/aviation_battery_charger.sculta` | `WT=ok NM=0 B=0` | 5 | `wheel_fl`, `wheel_fr`, `wheel_rl`, `wheel_rr` | Unit pengisi daya aki pesawat beroda, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/spark_plug_test_bench.sculta` | `WT=ok NM=0 B=0` | 3 | `pump_lever` | Meja uji busi mesin pesawat & gauge, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/hangar_curtain_winch_box.sculta` | `WT=ok NM=0 B=0` | 7 | `hatch_lid` | Kotak mesin winch tirai baja hanggar, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/hangar_fire_foam_monitor.sculta` | `WT=ok NM=0 B=0` | 5 | `yaw_pivot` | Nozel meriam busa pemadam kebakaran hanggar, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/hangar_vent_duct_elbow.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Siku saluran ventilasi udara hanggar berflange, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/hangar_workbench_vise.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Meja kerja mekanik hanggar lengkap dengan ragum, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/hangar_parts_bin_cabinet.sculta` | `WT=ok NM=0 B=0` | 5 | `door_hinge` | Lemari kabinet laci suku cadang pesawat, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/parachute_drying_rack.sculta` | `WT=ok NM=0 B=0` | 8 | `canopy_sway` | Rak gantung pengering 2 parasut kanvas putih, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/life_vest_hangar_rack.sculta` | `WT=ok NM=0 B=0` | 8 | - (statis) | Rak kayu gantungan 4 rompi pelampung pilot, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/deck_push_broom_rack.sculta` | `WT=ok NM=0 B=0` | 12 | - (statis) | Rak kayu penyimpan sapu dorong & pel dek, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/drip_pan_oil_sheet.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Baki besi rendah penampung tetesan oli pesawat, grounding `z=0.0` |
| Fase 17 | `assets/props/carrier_deck/aircraft_canvas_engine_cover.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Penutup kanvas pelindung cowling mesin di rak, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_periscope_attack_mast.sculta` | `WT=ok NM=0 B=0` | 6 | `yaw_pivot` | Tiang periskop serang ramping berkepala lensa, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_periscope_search_mast.sculta` | `WT=ok NM=0 B=0` | 6 | `yaw_pivot` | Tiang periskop pengintai berjendela lebar, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_snorkel_intake_head.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Kepala pipa snorkel udara kapal selam ber-fairing, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_conning_hatch_round.sculta` | `WT=ok NM=0 B=0` | 4 | `hatch_lid` | Palka bulat menara kapal selam beroda kunci, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_escape_hatch_trunk.sculta` | `WT=ok NM=0 B=0` | 6 | `hatch_lid` | Tabung palka evakuasi darurat vertikal, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_df_loop_mast.sculta` | `WT=ok NM=0 B=0` | 5 | `yaw_pivot` | Tiang antena loop DF kapal selam, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_radar_mast_retract.sculta` | `WT=ok NM=0 B=0` | 6 | `radar_dish` | Tiang radar kapal selam lipat berkisi, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_deck_gun_140mm_stub.sculta` | `WT=ok NM=0 B=0` | 4 | `gun_yaw`, `gun_pitch` | Meriam dek 140mm kapal selam berlaras pendek, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_bridge_rail_section.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Modul pagar anjungan menara kapal selam, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_bow_plane_guard.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Pelindung sirip selam haluan kapal selam, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_pen_fender_heavy.sculta` | `WT=ok NM=0 B=0` | 3 | - (statis) | Fender kayu & karet berat dinding pen selam, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_pen_gangway_ramp.sculta` | `WT=ok NM=0 B=0` | 3 | - (statis) | Jembatan tangga akses kapal selam berpagar kuning, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_pen_torpedo_rail.sculta` | `WT=ok NM=0 B=0` | 3 | - (statis) | Rel pemuat torpedo lantai dermaga bunker selam, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_pen_air_manifold.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Panel manifold pipa udara tekanan tinggi bunker, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_pen_shore_power_box.sculta` | `WT=ok NM=0 B=0` | 2 | `door_hinge` | Kotak panel listrik pengisi daya pantai bunker, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_pen_lighting_hood.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Lampu bunker beton kapal selam bertudung baja, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_pen_flood_marker.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Papan skala ketinggian air dinding bunker selam, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_pen_drain_channel.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Saluran drainase beton lantai pen selam berjeruji, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_pen_winch_capstan.sculta` | `WT=ok NM=0 B=0` | 6 | `yaw_pivot` | Kapstan listrik penarik kapal selam dermaga, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_pen_entry_bumper.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Bantalan karet & baja mulut bunker kapal selam, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_battery_cell_crate.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Peti kayu/baja sel baterai besar kapal selam, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_battery_bank_rack.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Rak susun 4 sel baterai besar & busbar tembaga, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/high_pressure_air_flask_6.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Rak baja isi 6 tabung udara tekan tinggi, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/air_compressor_skid_heavy.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Mesin kompresor udara tekan tinggi di skid baja, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/battery_charging_switchboard.sculta` | `WT=ok NM=0 B=0` | 9 | `door_hinge` | Panel saklar pengisian baterai kapal selam, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/distilled_water_carboy_rack.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Rak kayu isi 4 botol kaca carboy air suling, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/ventilation_blower_drum.sculta` | `WT=ok NM=0 B=0` | 5 | `propeller` | Kipas blower ventilasi lambung kapal selam, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/hydraulic_accumulator_bank.sculta` | `WT=ok NM=0 B=0` | 7 | `yaw_pivot` | Bank 4 tabung akumulator hidrolik kapal selam, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/diesel_exhaust_muffler.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Tabung peredam knalpot mesin diesel kapal selam, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/fuel_transfer_pump_unit.sculta` | `WT=ok NM=0 B=0` | 6 | `yaw_pivot` | Unit pompa transfer bahan bakar solar kapal selam, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_rescue_buoy_marker.sculta` | `WT=ok NM=0 B=0` | 8 | `hatch_lid` | Pelampung telepon penyelamatan kapal selam kuning, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_escape_bell_pod.sculta` | `WT=ok NM=0 B=0` | 8 | `hatch_lid` | Lonceng penyelamat bawah laut McCann/pod baja, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/decompression_chamber_sm.sculta` | `WT=ok NM=0 B=0` | 8 | `door_hinge` | Ruang dekompresi penyelam baja silinder horizontal, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/diving_bell_frame.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Lonceng selam berkaca bulat dalam rangka baja, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/diving_suit_rack_wood.sculta` | `WT=ok NM=0 B=0` | 8 | - (statis) | Rak kayu 2 baju selam kanvas & helm tembaga, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/diving_air_pump_manual.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Pompa udara selam engkol manual roda kembar, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/diving_lead_weight_box.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Peti kayu berat isi balok timah penyelam, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/rescue_rope_reel_sub.sculta` | `WT=ok NM=0 B=0` | 4 | `winch_drum` | Gulungan tali penyelamat baja dermaga selam, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sonar_hydrophone_dome.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Kubah sensor sonar hidrofon bawah lambung, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sonobuoy_canister_rack.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Rak penyimpan 6 tabung sonobuoy kuning-abu, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_torpedo_skid_2tier.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Rak baja 2 tingkat penyimpan torpedo kapal selam, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_deck_ammo_locker.sculta` | `WT=ok NM=0 B=0` | 5 | `hatch_lid` | Peti baja kedap air amunisi meriam dek, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_bunk_folding_narrow.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Ranjang lipat sempit kru kapal selam 2 susun, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_chart_desk_compact.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Meja peta navigasi kompak kapal selam berlaci, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_wheel_diving_plane.sculta` | `WT=ok NM=0 B=0` | 6 | `yaw_pivot` | Konsol roda kemudi sirip selam ganda kuningan, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_depth_gauge_panel.sculta` | `WT=ok NM=0 B=0` | 3 | - (statis) | Panel dial pengukur kedalaman kapal selam, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_valve_christmas_tree.sculta` | `WT=ok NM=0 B=0` | 3 | - (statis) | Manifold katup udara selam (Christmas tree), grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_mine_chute_tube.sculta` | `WT=ok NM=0 B=0` | 3 | `hatch_lid` | Tabung peluncur ranjau vertikal kapal selam, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/kaiten_craft_cradle.sculta` | `WT=ok NM=0 B=0` | 5 | `propeller`, `rudder` | Cradle penyangga wahana torpedo mini Kaiten, grounding `z=0.0` |
| Fase 18 | `assets/props/sub_base/sub_marker_flag_buoy.sculta` | `WT=ok NM=0 B=0` | 4 | `flag_cloth` | Pelampung penanda selam berbendera merah-putih, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/naval_hq_building_2f.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge_l`, `door_hinge_r` | Gedung markas AL Jepang 2 lantai beratap genteng, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/officer_quarters_gable.sculta` | `WT=ok NM=0 B=0` | 5 | `door_hinge` | Asrama perwira kayu-beton beratap pelana, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/sailor_barracks_long.sculta` | `WT=ok NM=0 B=0` | 4 | `door_hinge` | Barak panjang pelaut 22m & beranda depan, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/command_annex_timber.sculta` | `WT=ok NM=0 B=0` | 4 | `door_hinge` | Bangunan sayap komando kayu IJN, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/guardhouse_gate_post.sculta` | `WT=ok NM=0 B=0` | 4 | `door_hinge` | Pos jaga gerbang beton & kayu beratap miring, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/radio_house_pitched_roof.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge` | Rumah stasiun radio beratap pelana & isolator, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/sickbay_clinic_building.sculta` | `WT=ok NM=0 B=0` | 5 | `door_hinge` | Klinik kesehatan pangkalan bertanda palang merah, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/mess_hall_building_lg.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge_l`, `door_hinge_r` | Gedung ruang makan besar kru 18m, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/bathhouse_sento_hut.sculta` | `WT=ok NM=0 B=0` | 5 | `door_hinge` | Bangunan pemandian sento kayu & cerobong uap, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/archive_vault_concrete.sculta` | `WT=ok NM=0 B=0` | 4 | `door_hinge` | Gudang arsip beton tebal berpintu baja, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/timber_warehouse_long.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge_l`, `door_hinge_r` | Gudang logistik kayu panjang berpintu ganda, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/corrugated_shed_supply.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge` | Gudang seng bergelombang suplai pangkalan, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/laundry_shed_open.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Bangsal cuci terbuka beratap miring & tali jemur, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/kitchen_galley_house.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge` | Rumah dapur pangkalan & cerobong bata, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/bicycle_shelter_shed.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Bangsal parkir sepeda 12-hoop & 2 sepeda, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/garage_motor_pool_3bay.sculta` | `WT=ok NM=0 B=0` | 5 | `door_hinge_l`, `door_hinge_r` | Garasi kendaraan militer 3 bay berpintu ganda, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/generator_house_brick.sculta` | `WT=ok NM=0 B=0` | 4 | `door_hinge` | Rumah genset bata merah & muffler knalpot, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/boiler_house_small.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge` | Rumah boiler kecil bercerobong & tangki air, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/water_cistern_concrete.sculta` | `WT=ok NM=0 B=0` | 4 | `hatch_lid` | Tangki penampung air beton berpalka atas, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/incinerator_brick_stack.sculta` | `WT=ok NM=0 B=0` | 4 | `door_hinge` | Tungku pembakaran sampah bata bercerobong tinggi, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/base_main_gate_stone.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Pilar gerbang utama granit berlampu & plakat, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/base_gate_iron_double.sculta` | `WT=ok NM=0 B=0` | 2 | `gate_hinge` | Pintu gerbang besi tempa ganda pangkalan, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/perimeter_wall_concrete_6m.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Modul tembok keliling beton 6m berkawat duri, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/perimeter_wall_corner.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Modul sudut tembok keliling beton 90°, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/wooden_fence_slat_6m.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Modul pagar kayu vertikal Jepang 6m beratap kawara, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/stone_retaining_wall_6m.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Dinding penahan tanah batu kali bertingkat 6m, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/footbridge_timber_arch.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Jembatan kayu melengkung berpagar merah giboshi, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/courtyard_stairs_stone.sculta` | `WT=ok NM=0 B=0` | 3 | - (statis) | Tangga halaman batu 8 anak tangga & pipi tembok, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/sentry_box_striped_ijn.sculta` | `WT=ok NM=0 B=0` | 4 | `door_hinge` | Kotak pos jaga bergaris merah-putih IJN, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/barrier_arm_striped.sculta` | `WT=ok NM=0 B=0` | 4 | `gate_hinge` | Palang pintu pos jaga bergaris merah-putih, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/shrine_torii_gate_wood.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Gerbang kuil Shinto Torii kayu merah-hitam, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/stone_lantern_toro_pair.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Sepasang lentera batu taman Jepang tōrō, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/memorial_obelisk_stone.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Tugu peringatan granit bertingkat & plakat kuningan, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/flag_plaza_triple_mast.sculta` | `WT=ok NM=0 B=0` | 4 | `flag_cloth` | Panggung batu dengan 3 tiang bendera tinggi, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/courtyard_bench_stone.sculta` | `WT=ok NM=0 B=0` | 2 | - (statis) | Bangku taman halaman granit berinlay kuningan, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/planter_pine_box_stone.sculta` | `WT=ok NM=0 B=0` | 3 | `canopy_sway` | Bak tanaman granit berisi pinus niwaki kecil, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/stone_pathway_slab_4m.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Modul jalan setapak lempeng batu nobedan 4m, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/zen_rock_cluster_base.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Gugusan batu taman kering zen bertepi kerikil, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/notice_kiosk_roofed.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Kios papan pengumuman kayu beratap genteng kawara, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/clock_tower_harbor_sm.sculta` | `WT=ok NM=0 B=0` | 5 | `door_hinge` | Menara jam pelabuhan kecil beratap tembaga, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/sliding_shoji_door_frame.sculta` | `WT=ok NM=0 B=0` | 4 | `door_hinge_l`, `door_hinge_r` | Kusen pintu geser kayu kisi shoji tradisional, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/wooden_window_shutter_set.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Modul jendela kayu dengan daun amado terbuka, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/tile_roof_ridge_ornament.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Ornamen bubungan atap genteng Jepang onigawara, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/rain_gutter_barrel_set.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Talang hujan tembaga & tong penampung air kayu, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/courtyard_lamp_post_ijn.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Tiang lampu halaman besi cor klasik IJN, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/exterior_fire_escape_stair.sculta` | `WT=ok NM=0 B=0` | 8 | - (statis) | Tangga darurat luar baja bertingkat berpagar, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/covered_walkway_module.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Modul lorong pejalan kaki beratap 4m, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/bulletin_board_roofed.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Papan buletin pengumuman kayu beratap miring, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/trash_bin_iron_pair.sculta` | `WT=ok NM=0 B=0` | 4 | `hatch_lid` | Sepasang tong sampah besi bertutup di alas beton, grounding `z=0.0` |
| Fase 19 | `assets/island_architecture/entry_step_canopy_porch.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Teras tangga masuk beton berkanopi genteng & pilar, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/radar_type14_large_array.sculta` | `WT=ok NM=0 B=0` | 4 | `radar_dish` | Susunan antena radar pantai raksasa Type 14, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/radar_type11_hilltop.sculta` | `WT=ok NM=0 B=0` | 4 | `radar_dish` | Radar puncak bukit Type 11 bertiang kisi, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/radar_type12_mobile_hut.sculta` | `WT=ok NM=0 B=0` | 4 | `radar_dish` | Kabin radar mobile Type 12 beroda/outrigger, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/radar_hut_operator_a.sculta` | `WT=ok NM=0 B=0` | 4 | `door_hinge` | Gubuk operator radar beton/kayu tipe A, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/radar_hut_operator_b.sculta` | `WT=ok NM=0 B=0` | 4 | `door_hinge` | Gubuk operator radar beratap seng tipe B, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/radar_power_shed.sculta` | `WT=ok NM=0 B=0` | 9 | `door_hinge` | Rumah genset/daya stasiun radar, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/radar_cooling_unit.sculta` | `WT=ok NM=0 B=0` | 7 | - (statis) | Unit pendingin radiator/kipas stasiun radar, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/radar_turning_gear_box.sculta` | `WT=ok NM=0 B=0` | 4 | `yaw_pivot` | Kotak gir pemutar antena radar berat, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/radar_maintenance_ladder.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Tangga perawatan rangka baja stasiun radar, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/radar_cable_bridge_6m.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Jembatan jalur kabel koaksial/waveguide 6m, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/antenna_rhombic_pole.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Tiang antena rombik kayu/baja ~11.4m, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/antenna_guyed_mast_24m.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Menara tiang radio tinggi kisi baja ~24m, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/antenna_t_wire_tower_pair.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Sepasang menara kisi antena kawat T-wire, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/antenna_cage_dipole_mast.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Tiang antena dipol sangkar vertikal ~14m, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/antenna_yagi_rotating.sculta` | `WT=ok NM=0 B=0` | 4 | `radar_dish` | Antena Yagi kembar 5-elemen putar di menara, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/antenna_tuning_house.sculta` | `WT=ok NM=0 B=0` | 5 | `door_hinge` | Rumah koil penyetel impedansi antena & isolator, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/antenna_guy_anchor_block.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Blok beton jangkar kawat guy-wire, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/antenna_ground_mat_post.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Tiang terminal pentanahan tembaga antena, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/telegraph_pole_crossarm_a.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Tiang telegraf kayu berpalang ganda tipe A, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/telegraph_pole_crossarm_b.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Tiang telegraf kayu bertangga & trafo tipe B, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/weather_balloon_shelter.sculta` | `WT=ok NM=0 B=0` | 7 | `door_hinge` | Bangunan peluncuran balon cuaca atap clamshell, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/weather_balloon_filled.sculta` | `WT=ok NM=0 B=0` | 2 | `bob_pivot` | Balon cuaca radiosonde putih terikat tali, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/stevenson_screen_box.sculta` | `WT=ok NM=0 B=0` | 3 | `door_hinge` | Sangkar cuaca Stevenson kayu berkisi louver, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/anemometer_mast_spinning.sculta` | `WT=ok NM=0 B=0` | 3 | `yaw_pivot` | Tiang anemometer 3 mangkuk putar, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/rain_gauge_pedestal.sculta` | `WT=ok NM=0 B=0` | 3 | - (statis) | Penakar hujan silinder tembaga di pedestal, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/barometer_shelter_hut.sculta` | `WT=ok NM=0 B=0` | 5 | `door_hinge` | Pondok kayu kecil alat barometer & barograf, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/theodolite_tripod_weather.sculta` | `WT=ok NM=0 B=0` | 3 | `yaw_pivot` | Teodolit balon cuaca kuningan di tripod kayu, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/solar_recorder_stand.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Alat perekam radiasi surya Campbell-Stokes, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/tide_house_stilt_hut.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Rumah pengukur pasang surut kayu panggung, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/storm_signal_cone_mast.sculta` | `WT=ok NM=0 B=0` | 4 | `windsock_pivot` | Tiang sinyal peringatan badai & windsock, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/lighthouse_tower_full.sculta` | `WT=ok NM=0 B=0` | 5 | `radar_dish` | Menara mercusuar pantai utuh putih-merah ~22.4m, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/harbor_range_tower_front.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Menara pemandu haluan pelabuhan depan ~11.9m, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/harbor_range_tower_rear.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Menara pemandu haluan pelabuhan belakang ~19.3m, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/foghorn_diaphone_house.sculta` | `WT=ok NM=0 B=0` | 5 | `door_hinge` | Rumah sirene kabut diaphone bercorong kembar, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/signal_hill_flag_mast.sculta` | `WT=ok NM=0 B=0` | 4 | `flag_cloth` | Tiang sinyal bukit maritim ber-yardarm ~17.4m, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/optical_signal_hut.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge` | Pos sinyal optik lampu Aldis bertingkat, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/searchlight_rail_turntable.sculta` | `WT=ok NM=0 B=0` | 2 | `yaw_pivot` | Meja putar rel lampu sorot pantai 120cm, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/beacon_tripod_portable.sculta` | `WT=ok NM=0 B=0` | 3 | - (statis) | Suar radio/cahaya portabel di atas tripod, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/airfield_approach_light.sculta` | `WT=ok NM=0 B=0` | 3 | - (statis) | Lampu pendekatan landasan pacu kuning-merah, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/runway_edge_cone_pair.sculta` | `WT=ok NM=0 B=0` | 2 | - (statis) | Sepasang kerucut penanda tepi landasan pacu, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/transformer_pole_mounted.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Tiang listrik kayu dengan trafo oli baja, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/cable_reel_wood_giant.sculta` | `WT=ok NM=0 B=0` | 4 | `drum_yaw` | Gulungan kabel bawah tanah kayu raksasa, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/cable_trench_cover_4m.sculta` | `WT=ok NM=0 B=0` | 3 | - (statis) | Modul parit kabel beton 4m bertutup pelat baja, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/junction_box_weatherproof.sculta` | `WT=ok NM=0 B=0` | 5 | `door_hinge` | Kotak sambungan telepon/listrik tahan cuaca, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/telephone_field_booth.sculta` | `WT=ok NM=0 B=0` | 6 | `door_hinge` | Bilik telepon lapangan kayu/besi pangkalan, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/siren_raid_tower_mast.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Menara sirene serangan udara berkisi baja ~11m, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/switchyard_insulator_frame.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Rangka baja gardu saklar & isolator porselen, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/grounding_rod_pit_box.sculta` | `WT=ok NM=0 B=0` | 3 | `hatch_lid` | Kotak bak beton pentanahan (earthing pit), grounding `z=0.0` |
| Fase 20 | `assets/island_comms/generator_exhaust_stack.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Cerobong knalpot baja tinggi berperedam genset, grounding `z=0.0` |
| Fase 20 | `assets/island_comms/antenna_winch_crank_post.sculta` | `WT=ok NM=0 B=0` | 3 | `drum_yaw` | Tiang winch engkol manual penarik kawat antena, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/fuel_tank_vertical_lg.sculta` | `WT=ok NM=0 B=0` | 7 | `hatch_lid` | Tangki bahan bakar silinder vertikal besar & tangga spiral, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/fuel_tank_vertical_med.sculta` | `WT=ok NM=0 B=0` | 8 | `hatch_lid` | Tangki bahan bakar silinder vertikal sedang & pipa vent, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/fuel_tank_spherical_gas.sculta` | `WT=ok NM=0 B=0` | 6 | - (statis) | Tangki bola penyimpanan gas Horton sphere 8 kaki, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/fuel_tank_horizontal_pair.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Sepasang tangki solar horizontal di saddle beton, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/fuel_tank_underground_cap.sculta` | `WT=ok NM=0 B=0` | 4 | `hatch_lid` | Kubah tutup beton & palka baja tangki bawah tanah, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/fuel_bund_wall_straight.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Modul tanggul penahan tumpahan minyak beton 6m, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/fuel_bund_wall_corner.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Modul sudut 90° tanggul beton penahan tumpahan, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/fuel_tank_spiral_stair.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Tangga melingkar baja eksternal tangki 7m, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/fuel_tank_catwalk_ring.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Catwalk melingkar atas tangki Ø9.7m berpagar, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/fuel_tank_foam_riser.sculta` | `WT=ok NM=0 B=0` | 6 | `valve_wheel` | Pipa tegak pemadam busa tangki berkatup merah, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/pipe_rack_bridge_8m.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Jembatan rak pipa industri baja 8m isi 4 pipa, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/pipe_rack_support_bent.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Rangka kolom H-frame penyangga jalur pipa, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/pipe_straight_bundle_6m.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Bundel 3 pipa bahan bakar lurus 6m berflange, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/pipe_elbow_90_bundle.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Modul siku pipa 90° ganda berflange & penyangga, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/pipe_tee_junction_heavy.sculta` | `WT=ok NM=0 B=0` | 2 | `valve_wheel` | Sambungan T pipa berat berflange & katup roda, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/pipe_expansion_loop.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Lengkungan ekspansi pipa U-loop di atas trestle, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/pipe_valve_pit_concrete.sculta` | `WT=ok NM=0 B=0` | 4 | `valve_wheel` | Bak pit beton katup pipa bawah tanah, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/pipe_meter_skid_unit.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Skid baja pengukur aliran bahan bakar berdial, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/pipe_bollard_guard_pair.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Sepasang bollard baja kuning-hitam pelindung pipa, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/pipe_insulation_section.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Modul pipa uap berbalut isolasi aluminium, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/pump_house_fuel_steel.sculta` | `WT=ok NM=0 B=0` | 5 | `door_hinge` | Rumah pompa bahan bakar baja bergelombang, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/fuel_manifold_6_valve.sculta` | `WT=ok NM=0 B=0` | 5 | `valve_wheel` | Manifold pipa 6 katup roda warna-warni di skid, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/fuel_loading_arm_gantry.sculta` | `WT=ok NM=0 B=0` | 4 | `crane_boom` | Gantry lengan pengisi bahan bakar kapal/tangki, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/fuel_loading_rack_truck.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Kanopi rak pengisi truk tangki bahan bakar, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/fuel_drum_filling_shed.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Bangsal pengisian drum minyak terbuka & 8 drum, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/fuel_filter_separator.sculta` | `WT=ok NM=0 B=0` | 5 | `yaw_pivot` | Tabung filter pemisah air-bahan bakar horizontal, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/fuel_pressure_vessel_h.sculta` | `WT=ok NM=0 B=0` | 6 | `hatch_lid` | Bejana tekan horizontal besar di saddle beton, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/oil_heater_exchanger.sculta` | `WT=ok NM=0 B=0` | 5 | `yaw_pivot` | Penukar panas shell-and-tube di rangka baja, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/steam_trap_station.sculta` | `WT=ok NM=0 B=0` | 5 | `yaw_pivot` | Stasiun perangkap uap & katup pintas, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/pump_motor_skid_heavy.sculta` | `WT=ok NM=0 B=0` | 6 | `yaw_pivot` | Mesin pompa sentrifugal & motor listrik berat, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/distillation_column_sm.sculta` | `WT=ok NM=0 B=0` | 7 | `hatch_lid` | Menara kolom distilasi kilang kecil berplatform, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/cooling_tower_timber_lg.sculta` | `WT=ok NM=0 B=0` | 6 | `propeller` | Menara pendingin industri kayu kisi besar, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/boiler_stack_guyed_tall.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Cerobong asap boiler baja tinggi ber-guy wire, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/flue_duct_elbow_steel.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Saluran gas buang baja bersegi siku 90°, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/condenser_tank_elevated.sculta` | `WT=ok NM=0 B=0` | 5 | `hatch_lid` | Tangki kondensor baja di atas menara 4 kaki, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/chemical_storage_tanks.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Sepasang tangki bahan kimia putih-kuning di bund, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/flare_stack_tall_steel.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Menara pembakar gas suar kisi baja ~14.4m, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/ash_hopper_steel_bin.sculta` | `WT=ok NM=0 B=0` | 2 | `hatch_lid` | Corong bak baja penampung abu ketel, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/water_softener_tank.sculta` | `WT=ok NM=0 B=0` | 1 | - (statis) | Tangki pelunak air industri silinder biru-abu, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/oil_skimmer_basin.sculta` | `WT=ok NM=0 B=0` | 2 | `drum_yaw` | Kolam bak pemisah minyak beton & roda skimmer, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/drum_storage_rack_12.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Rak baja 2 tingkat isi 12 drum bahan bakar, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/drum_storage_rack_24.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Rak baja besar 3 tingkat isi 24 drum minyak, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/drum_hazard_shelter.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Bangsal pelindung 8 drum bahan kimia berbahaya, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/foam_tank_hydrant_house.sculta` | `WT=ok NM=0 B=0` | 5 | `door_hinge` | Rumah hidran & tangki busa pemadam merah, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/fuel_spill_berm_curb.sculta` | `WT=ok NM=0 B=0` | 3 | - (statis) | Modul tanggul tumpahan bahan bakar kuning-hitam, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/fuel_warning_board_red.sculta` | `WT=ok NM=0 B=0` | 4 | - (statis) | Papan peringatan mudah terbakar merah dua sisi, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/safety_shower_station.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Stasiun pancuran darurat & cuci mata industri, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/grounding_clamp_post.sculta` | `WT=ok NM=0 B=0` | 5 | - (statis) | Tiang klem kabel pentanahan anti-statis, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/hose_bridge_ramp_pair.sculta` | `WT=ok NM=0 B=0` | 3 | - (statis) | Sepasang jembatan tanjakan pelindung selang, grounding `z=0.0` |
| Fase 21 | `assets/island_fuel/fuel_sampling_cabinet.sculta` | `WT=ok NM=0 B=0` | 4 | `door_hinge` | Lemari baja uji sampel bahan bakar berbotol, grounding `z=0.0` |
