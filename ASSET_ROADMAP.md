# ASSET_ROADMAP.md — Antrian 10× Factory (IJN Yamato PD2)

> **Mode:** **12× Factory** — **10 subagent paralel × 5 aset = 50 aset per fase**, render `--size 512`, wajib **`WT=ok NM=0 B=0`**, **2-pass visual review** oleh tiap subagent + *spot-check* koordinator.
> **Jadwal:** Mulai **`2026-12-27 12:00 WIB`**, berulang tiap **30 menit** (`0,30 * * * *`) sampai seluruh fase selesai.
> **Status Valid:** `TODO` · `IN_PROGRESS (YYYY-MM-DDTHH:MMZ)` · `DONE` · `DONE_WITH_SKIPS` · `PAUSED`.
> **Progress Saat Ini:** `301` aset `.sculta` selesai (`57` awal + `4` Fase 1 + `240` Fase 1B–6) → **18 fase tersisa (`Fase 7`–`Fase 24`) × 50 aset = `900` aset target baru** (total akhir `~1.201` aset).
> **Manifest Animasi:** Semua node animasi dicatat di [`ASSET_MANIFEST.md`](./ASSET_MANIFEST.md).

---

## Fase 1 — Yamato Deck Boats & Life-Saving Craft *(Baseline 4 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/props/yamato_boats/`
- **Aset:**
  - [x] `motor_launch_15m.sculta`
  - [x] `admiral_barge_12m.sculta`
  - [x] `cutter_boat_9m.sculta`
  - [x] `inflatable_raft_pack.sculta`

---

## Fase 1B — Ekspansi Sekoci, Perahu & Keselamatan Dek *(40 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/props/yamato_boats_ext/`
- **Node Animasi Wajib (bila bergerak):** `propeller`, `rudder`, `crane_boom`, `winch_drum`, `hatch_lid`, `door_hinge`, `flag_cloth`.
- **Aset (8 grup × 5):**
  - *Sekoci & Boat Varian (1–10):* `motor_launch_11m.sculta`, `motor_launch_9m.sculta`, `motor_boat_12m_open.sculta`, `sampan_utility_7m.sculta`, `cutter_boat_7m.sculta`, `whaleboat_8m.sculta`, `dinghy_4m_wood.sculta`, `command_launch_14m.sculta`, `mail_boat_8m.sculta`, `hydro_survey_boat_10m.sculta`
  - *Rakit & Pelampung (11–20):* `carley_float_large.sculta`, `carley_float_medium.sculta`, `carley_float_small.sculta`, `balsa_raft_stacked.sculta`, `kapok_life_ring_single.sculta`, `life_ring_rack_triple.sculta`, `life_jacket_chest_open.sculta`, `life_jacket_chest_closed.sculta`, `smoke_buoy_marker.sculta`, `rescue_net_rolled.sculta`
  - *Davit & Cradle Sekoci (21–30):* `boat_davit_quad_a.sculta`, `boat_davit_quad_b.sculta`, `boat_davit_radial_pair.sculta`, `boat_cradle_chock_large.sculta`, `boat_cradle_chock_med.sculta`, `boat_cradle_chock_small.sculta`, `boat_slings_assembly.sculta`, `boat_gripes_turnbuckle.sculta`, `boat_ladder_jacob.sculta`, `accommodation_ladder_rig.sculta`
  - *Perlengkapan Boat Dek (31–40):* `oar_rack_12_slot.sculta`, `boathook_rack_brass.sculta`, `boat_compass_box.sculta`, `boat_anchor_grapnel.sculta`, `boat_lantern_brass.sculta`, `boat_bailing_bucket_set.sculta`, `boat_water_cask_rack.sculta`, `boat_canvas_cover_arch.sculta`, `boat_fuel_drum_skid.sculta`, `boat_signal_kit_box.sculta`

---

## Fase 2 — Yamato Deck Machinery, Anchoring & Towing *(40 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/props/yamato_machinery/`
- **Node Animasi Wajib:** `winch_drum`, `yaw_pivot`, `crane_boom`, `crane_hook`, `hatch_lid`, `door_hinge`, `chain_roller`.
- **Aset (8 grup × 5):**
  - *Jangkar & Capstan (1–10):* `anchor_capstan_twin.sculta`, `bower_anchor_heavy.sculta`, `stern_anchor_light.sculta`, `anchor_chain_link_10m.sculta`, `chain_stopper_devils_claw.sculta`, `hawse_pipe_lip_heavy.sculta`, `chain_pipe_bellmouth.sculta`, `anchor_bed_recess.sculta`, `windlass_horizontal_drum.sculta`, `anchor_release_lever.sculta`
  - *Derek & Winch (11–20):* `deck_winch_electric.sculta`, `deck_winch_steam_twin.sculta`, `ammunition_hoist_derrick.sculta`, `provision_derrick_post.sculta`, `boat_crane_yamato_boom.sculta`, `cargo_hook_block_heavy.sculta`, `cable_reel_steel_large.sculta`, `cable_reel_steel_small.sculta`, `fairlead_sheave_twin.sculta`, `fairlead_roller_chock.sculta`
  - *Towing, Bollard & Cleat (21–30):* `paravane_otter_gear.sculta`, `paravane_davit_pair.sculta`, `minesweep_cutter_float.sculta`, `double_bollard_heavy.sculta`, `double_bollard_light.sculta`, `mooring_cleat_cruciform.sculta`, `panama_chock_bow.sculta`, `towing_arch_bridge.sculta`, `line_throwing_gun_box.sculta`, `heaving_line_coil_rack.sculta`
  - *Ventilasi & Palka Mesin (31–40):* `mushroom_vent_large.sculta`, `mushroom_vent_small.sculta`, `cowl_ventilator_swivel.sculta`, `gooseneck_vent_pipe.sculta`, `engine_skylight_hatch.sculta`, `armored_deck_hatch_round.sculta`, `armored_deck_hatch_rect.sculta`, `fueling_trunk_manifold.sculta`, `deck_sounding_cap_row.sculta`, `cofferdam_drain_box.sculta`

---

## Fase 3 — Yamato Fire Control, Optics, Radar & Comms *(40 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/props/yamato_optics/`
- **Node Animasi Wajib:** `director_yaw`, `radar_dish`, `yaw_pivot`, `gun_pitch`, `door_hinge`, `drum_yaw`.
- **Aset (8 grup × 5):**
  - *Fire-Control Directors (1–10):* `director_type98_15m.sculta`, `director_type98_10m.sculta`, `director_type94_ha.sculta`, `director_type95_aa.sculta`, `director_type91_aux.sculta`, `rangefinder_8m_secondary.sculta`, `rangefinder_6m_turret.sculta`, `rangefinder_4_5m_spotter.sculta`, `torpedo_director_sight.sculta`, `target_designator_pedestal.sculta`
  - *Teropong & Optik (11–20):* `binocular_pedestal_12cm.sculta`, `binocular_pedestal_18cm.sculta`, `binocular_pedestal_8cm.sculta`, `periscope_bridge_hood.sculta`, `azimuth_circle_repeater.sculta`, `pelorus_compass_stand.sculta`, `alidade_bearing_sight.sculta`, `optical_filter_cabinet.sculta`, `spotting_scope_tripod.sculta`, `sun_screen_bridge_visor.sculta`
  - *Radar & Antena (21–30):* `radar_type21_array.sculta`, `radar_type13_dipole.sculta`, `radar_type22_horn_pair.sculta`, `radar_type22_mod4.sculta`, `rdf_loop_antenna_ring.sculta`, `vhf_whip_mast_array.sculta`, `comms_yardarm_spreader.sculta`, `radio_insulator_bank.sculta`, `signal_halyard_pulley_box.sculta`, `antenna_trunk_junction.sculta`
  - *Sinyal & Komunikasi (31–40):* `signal_lamp_aldis_stand.sculta`, `signal_flag_locker_port.sculta`, `signal_flag_locker_stbd.sculta`, `searchlight_110cm_tower.sculta`, `searchlight_150cm_hooded.sculta`, `blinker_lamp_masthead.sculta`, `nav_light_port_box.sculta`, `nav_light_stbd_box.sculta`, `masthead_range_light.sculta`, `steam_whistle_horn_twin.sculta`

---

## Fase 4 — Yamato AA & Ready-Use Deck Fittings *(40 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/props/yamato_aa_fittings/`
- **Node Animasi Wajib:** `yaw_mount`, `gun_cradle`, `gun_barrel`, `door_hinge`, `winch_drum`, `hatch_lid`.
- **Aset (8 grup × 5):**
  - *Meriam AA & MG (1–10):* `aa_25mm_single_mount.sculta`, `aa_25mm_twin_mount.sculta`, `aa_25mm_triple_shielded.sculta`, `mg_13mm_twin_mount.sculta`, `mg_13mm_single_pedestal.sculta`, `aa_depth_charge_mortar.sculta`, `rocket_launcher_12cm_aa.sculta`, `aa_sight_ring_type95.sculta`, `aa_shell_loader_tray.sculta`, `aa_spent_brass_bin.sculta`
  - *Amunisi Siap Pakai (11–20):* `ready_locker_25mm.sculta`, `ready_locker_127mm.sculta`, `ready_locker_155mm.sculta`, `ready_locker_13mm.sculta`, `ammo_crate_25mm_clip.sculta`, `ammo_crate_127mm_pair.sculta`, `ammo_drum_rack_twin.sculta`, `powder_canister_46cm.sculta`, `shell_cart_127mm_hand.sculta`, `shell_cart_155mm_rail.sculta`
  - *Pemadam & Damage Control (21–30):* `hose_reel_station.sculta`, `hydrant_twin_valve.sculta`, `foam_extinguisher_cart.sculta`, `fire_axe_locker.sculta`, `sand_bucket_rack_4.sculta`, `damage_control_timber_rack.sculta`, `canvas_patch_roll_box.sculta`, `emergency_pump_portable.sculta`, `smoke_generator_stern.sculta`, `lifeline_stanchion_section.sculta`
  - *Akses & Struktur Dek (31–40):* `aa_tub_circular_25mm.sculta`, `aa_tub_octagonal_shield.sculta`, `splinter_shield_curved_4m.sculta`, `splinter_shield_straight_3m.sculta`, `deck_stairs_inclined_4m.sculta`, `deck_ladder_vertical_3m.sculta`, `catwalk_grating_module_4m.sculta`, `watertight_door_bulkhead.sculta`, `blast_screen_vented.sculta`, `deck_scupper_drain_pair.sculta`

---

## Fase 5 — Yamato Interior Detail Props *(40 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/props/yamato_interiors/`
- **Node Animasi Wajib:** `wheel_fl`, `wheel_fr`, `wheel_rl`, `wheel_rr`, `door_hinge`, `dial_lever`, `yaw_pivot`, `hatch_lid`.
- **Aset (8 grup × 5):**
  - *Ruang Amunisi & Turret (1–10):* `breech_shell_cart_46cm.sculta`, `turret_rammer_tray.sculta`, `shell_hoist_cage_46cm.sculta`, `powder_hoist_door.sculta`, `hydraulic_pump_unit.sculta`, `turret_gear_box_large.sculta`, `turret_seat_gunner.sculta`, `turret_voice_pipe_bundle.sculta`, `breech_tool_board.sculta`, `shell_inspection_gauge.sculta`
  - *Anjungan & Navigasi (11–20):* `engine_telegraph_chadburn.sculta`, `compass_binnacle_brass.sculta`, `ships_wheel_helm_stand.sculta`, `chart_table_drawer_unit.sculta`, `gyro_compass_repeater.sculta`, `rudder_angle_indicator.sculta`, `inclinometer_wall_box.sculta`, `bridge_chair_swivel.sculta`, `logbook_desk_sloped.sculta`, `bridge_speaking_tube_rack.sculta`
  - *Barak & Messroom (21–30):* `crew_bunk_frame.sculta`, `crew_locker_steel_double.sculta`, `mess_table_folding.sculta`, `mess_bench_wood.sculta`, `hammock_netting_rack.sculta`, `officer_desk_cabinet.sculta`, `officer_chair_leather.sculta`, `wardroom_sideboard.sculta`, `galley_rice_boiler_vat.sculta`, `galley_stove_coal_iron.sculta`
  - *Mesin & Klinik (31–40):* `boiler_gauge_panel.sculta`, `steam_valve_manifold_4.sculta`, `electrical_switchboard_a.sculta`, `radio_transceiver_desk.sculta`, `morse_key_table_unit.sculta`, `sickbay_cot_frame.sculta`, `medical_cabinet_steel.sculta`, `workshop_lathe_bench.sculta`, `tool_chest_heavy_iron.sculta`, `emergency_lamp_cage.sculta`

---

## Fase 6 — Airbase Logistics & Ground Vehicles *(40 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/island_vehicles/`
- **Node Animasi Wajib:** `wheel_fl`, `wheel_fr`, `wheel_rl`, `wheel_rr`, `wheel_rl2`, `wheel_rr2`, `door_hinge`, `crane_boom`, `yaw_pivot`, `gun_barrel`.
- **Aset (8 grup × 5):**
  - *Truk & Logistik (1–10):* `truck_cargo_2ton.sculta`, `fuel_bowser_truck.sculta`, `water_tanker_truck.sculta`, `truck_flatbed_ammo.sculta`, `truck_radio_van.sculta`, `truck_workshop_box.sculta`, `truck_dump_engineering.sculta`, `truck_fire_crash_tender.sculta`, `staff_sedan_ijn.sculta`, `ambulance_van_field.sculta`
  - *Kendaraan Intai & Tarik (11–20):* `jeep_scout_4x4.sculta`, `tug_tractor_airfield.sculta`, `crawler_tractor_tow.sculta`, `motorcycle_sidecar_ijn.sculta`, `forklift_dockyard_early.sculta`, `hand_cart_bomb_dolly.sculta`, `torpedo_trolley_airfield.sculta`, `fuel_pump_trailer.sculta`, `generator_trailer_wheeled.sculta`, `searchlight_trailer_unit.sculta`
  - *Artileri & Lapis Baja (21–30):* `tank_type95_ha_go.sculta`, `tank_type97_chi_ha.sculta`, `armored_car_type93.sculta`, `aa_gun_truck_20mm.sculta`, `tractor_prime_mover.sculta`, `ammo_trailer_tracked.sculta`, `bulldozer_airfield_clear.sculta`, `road_roller_runway.sculta`, `crane_truck_mobile_6t.sculta`, `rail_flatcar_narrow.sculta`
  - *Prop Kendaraan & Bandaran (31–40):* `aircraft_chocks_pair.sculta`, `aircraft_tow_bar_steel.sculta`, `engine_starter_cart.sculta`, `wing_maintenance_stand.sculta`, `fuel_drum_hand_truck.sculta`, `spare_wheel_rack_6.sculta`, `tire_stack_rubber.sculta`, `oil_barrel_pallet_4.sculta`, `cargo_crate_pallet_mix.sculta`, `wooden_ramp_loading.sculta`

---

## Fase 7 — Airbase Structures, Docks & Defenses *(50 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/island_props/`
- **Node Animasi Wajib:** `door_hinge`, `drum_yaw`, `radar_dish`, `windsock_pivot`, `crane_boom`, `hatch_lid`, `flag_cloth`.
- **Aset (10 grup × 5):**
  - *Bunker & Penyimpanan (1–10):* `ammo_magazine_igloo.sculta`, `fuel_pump_shed.sculta`, `generator_bunker_small.sculta`, `bomb_assembly_shed.sculta`, `storage_warehouse_tin.sculta`, `revetment_aircraft_earth.sculta`, `revetment_aircraft_concrete.sculta`, `shelter_air_raid_entry.sculta`, `torpedo_storage_house.sculta`, `repair_shop_timber.sculta`
  - *Menara & Pengamatan (11–20):* `watchtower_wood.sculta`, `watchtower_concrete_tall.sculta`, `observation_post_cliff.sculta`, `windsock_mast_animated.sculta`, `weather_station_box.sculta`, `flagpole_base_plinth.sculta`, `runway_beacon_light.sculta`, `floodlight_pole_airfield.sculta`, `megaphone_siren_pole.sculta`, `range_marker_board.sculta`
  - *Dermaga & Pangkalan Laut (21–30):* `pier_dock_module.sculta`, `pier_corner_l_module.sculta`, `pier_ramp_slipway.sculta`, `mooring_dolphin_timber.sculta`, `dock_bollard_concrete.sculta`, `cargo_shed_pier_edge.sculta`, `seaplane_ramp_apron.sculta`, `seaplane_winch_house.sculta`, `boat_slip_shed.sculta`, `tide_gauge_post.sculta`
  - *Pertahanan & Barrier (31–40):* `coastal_searchlight_pit.sculta`, `sandbag_wall_straight.sculta`, `sandbag_wall_corner.sculta`, `sandbag_ring_small.sculta`, `barbed_wire_knife_rest.sculta`, `barbed_wire_concertina_5m.sculta`, `checkpoint_gate_barrier.sculta`, `guard_booth_wooden.sculta`, `trench_revetment_timber.sculta`, `camouflage_net_canopy.sculta`
  - *Ekspansi Utilitas Pangkalan (41–50):* `fire_station_shed_small.sculta`, `airfield_map_kiosk.sculta`, `water_well_pump_house.sculta`, `latrine_hut_timber.sculta`, `mess_hall_tent_large.sculta`, `supply_tent_canvas_a.sculta`, `supply_tent_canvas_b.sculta`, `guard_tower_steel_lattice.sculta`, `runway_number_marker_box.sculta`, `perimeter_fence_section_5m.sculta`

---

## Fase 8 — Heavy Coastal & Island Fortifications *(50 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/island_heavy/`
- **Node Animasi Wajib:** `gun_yaw`, `gun_pitch`, `gun_barrel`, `turret_yaw`, `radar_dish`, `door_hinge`, `hatch_lid`, `crane_boom`.
- **Aset (10 grup × 5):**
  - *Meriam Pantai Berat (1–10):* `coastal_gun_155mm_pit.sculta`, `coastal_gun_200mm_casemate.sculta`, `coastal_gun_120mm_twin.sculta`, `coastal_gun_140mm_shielded.sculta`, `howitzer_240mm_mortar_pit.sculta`, `aa_heavy_127mm_pit.sculta`, `aa_heavy_88mm_pit.sculta`, `aa_quad_25mm_pit.sculta`, `rangefinder_bunker_coastal.sculta`, `coastal_battery_shell_niche.sculta`
  - *Menara & Benteng Beton (11–20):* `flak_tower_concrete.sculta`, `command_bunker_two_story.sculta`, `pillbox_hex_concrete.sculta`, `pillbox_mg_slit_low.sculta`, `tunnel_portal_reinforced.sculta`, `cliff_gallery_gunport.sculta`, `concrete_bastion_corner.sculta`, `blast_wall_baffle_6m.sculta`, `underground_stair_shaft.sculta`, `armored_cupola_observation.sculta`
  - *Komunikasi & Utilitas Berat (21–30):* `radio_bunker_antenna.sculta`, `airfield_water_tower.sculta`, `radio_lattice_mast_20m.sculta`, `radar_bunker_rotating.sculta`, `power_substation_yard.sculta`, `concrete_chimney_stack.sculta`, `fuel_silo_reinforced.sculta`, `pump_station_cistern.sculta`, `cable_trench_junction.sculta`, `seawall_parapet_10m.sculta`
  - *Pelabuhan & Pertahanan Berat (31–40):* `drydock_caisson_gate.sculta`, `torpedo_tube_shore_twin.sculta`, `harbor_boom_winch_house.sculta`, `rail_turntable_coastal.sculta`, `gantry_crane_coastal_heavy.sculta`, `concrete_bridge_span_12m.sculta`, `bridge_abutment_fortified.sculta`, `lighthouse_concrete_base.sculta`, `signal_station_ridge.sculta`, `ammo_lift_elevator_shaft.sculta`
  - *Ekspansi Benteng & Bunker Berat (41–50):* `casemate_heavy_flank_a.sculta`, `casemate_heavy_flank_b.sculta`, `aa_director_concrete_pit.sculta`, `coastal_mine_control_hut.sculta`, `armored_blast_door_frame.sculta`, `concrete_magazine_vault.sculta`, `coastal_vent_shaft_hood.sculta`, `tank_ditch_revetment_6m.sculta`, `reinforced_bridge_pier.sculta`, `heavy_searchlight_casemate.sculta`

---

## Fase 9 — Upgrade Ultra-Detail Aset Pulau & Pantai + Pelengkap *(50 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/props/coastal_pack/` (upgrade lama) + `assets/props/coastal_ext/` (pelengkap baru)
- **Catatan:** Baca `.sculta` lama terlebih dulu; **pertahankan nama node animasi** & grounding `z=0.0`.
- **Aset (3 upgrade + 47 pelengkap):**
  - *Upgrade Aset Lama (1–3):* `coastal_pack/coastal_bunker.sculta`, `coastal_pack/radar_tower_shore.sculta`, `coastal_pack/harbor_crane_kure.sculta`
  - *Pelengkap Pelabuhan & Pantai (4–50):* `coastal_ext/harbor_bollard_row_4.sculta`, `harbor_fender_timber.sculta`, `harbor_ladder_iron.sculta`, `cargo_net_sling_loaded.sculta`, `crate_cluster_naval_a.sculta`, `crate_cluster_naval_b.sculta`, `drum_cluster_fuel_12.sculta`, `drum_cluster_oil_6.sculta`, `anchor_spare_shore_rack.sculta`, `buoy_mooring_spherical.sculta`, `buoy_channel_conical.sculta`, `buoy_bell_navigation.sculta`, `quay_rail_section_6m.sculta`, `quay_lamp_post_vintage.sculta`, `quay_capstan_electric.sculta`, `timber_pile_cluster_5.sculta`, `coal_pile_bunker_bin.sculta`, `coal_cart_tipper.sculta`, `dock_bell_frame.sculta`, `dock_signal_semaphore.sculta`, `cargo_scale_platform.sculta`, `rope_coil_dock_giant.sculta`, `chain_pile_heavy_anchor.sculta`, `wooden_pallet_stack_8.sculta`, `tarpaulin_cargo_pile_a.sculta`, `tarpaulin_cargo_pile_b.sculta`, `sand_bag_pallet_reserve.sculta`, `concrete_tetrapod_single.sculta`, `concrete_tetrapod_group.sculta`, `coastal_warning_sign_ijn.sculta`, `harbor_notice_board.sculta`, `life_ring_post_pier.sculta`, `dock_fire_hose_box.sculta`, `dock_bench_timber.sculta`, `fuel_hose_standpipe.sculta`, `dock_gauge_clock_post.sculta`, `dock_gangplank_wheeled.sculta`, `dock_winch_house_small.sculta`, `quay_cleat_heavy_pair.sculta`, `harbor_buoy_rack_shore.sculta`, `timber_crate_tall_machinery.sculta`, `cargo_hook_rack_shore.sculta`, `port_captain_kiosk.sculta`, `pier_lantern_bracket_pair.sculta`, `shore_oil_separator_tank.sculta`, `dock_rain_drain_grate.sculta`, `quay_step_landing_module.sculta`

---

## Fase 10 — Upgrade Ultra-Detail Kapal Kecil + Pelengkap Armada *(50 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/ships/` (upgrade lama) + `assets/props/fleet_ext/` (pelengkap baru)
- **Catatan:** Baca `.sculta` lama terlebih dulu; pertahankan dimensi dasar, waterline `z=0.0`, `+Y` bow forward, & node animasi.
- **Aset (3 upgrade + 47 pelengkap):**
  - *Upgrade Kapal Lama (1–3):* `enemy_cruiser_pt/pt_boat.sculta`, `enemy_destroyer/landing_craft.sculta`, `enemy_destroyer/supply_tanker.sculta`
  - *Sub-Aset & Pelengkap Armada (4–50):* `fleet_ext/torpedo_type93_long_lance.sculta`, `torpedo_mk15_allied.sculta`, `torpedo_rack_deck_triple.sculta`, `depth_charge_barrel_mk6.sculta`, `depth_charge_rack_stern.sculta`, `naval_mine_horned_type93.sculta`, `paravane_towed_body.sculta`, `fleet_buoy_target_raft.sculta`, `target_sleeve_towed.sculta`, `ship_catapult_rail_base.sculta`, `ship_funnel_cap_grille.sculta`, `ship_bridge_wing_alcove.sculta`, `ship_anchor_hawse_unit.sculta`, `ship_propeller_4blade_lg.sculta`, `ship_propeller_3blade_sm.sculta`, `ship_rudder_spade_large.sculta`, `ship_mast_tripod_small.sculta`, `ship_yardarm_signal_set.sculta`, `ship_radar_dome_cover.sculta`, `ship_lifeboat_davit_pair.sculta`, `ship_skylight_armored.sculta`, `ship_turret_barbette_ring.sculta`, `ship_turret_127mm_shield.sculta`, `ship_director_tub_small.sculta`, `ship_companionway_hood.sculta`, `ship_watertight_bulkhead.sculta`, `ship_vent_trunk_intake.sculta`, `ship_fuel_hose_reel_atsea.sculta`, `ship_cargo_kingpost_pair.sculta`, `ship_bow_chrysanthemum_crest.sculta`, `ship_jackstaff_ensign_unit.sculta`, `ship_stern_ensign_unit.sculta`, `ship_deck_bollards_pair.sculta`, `ship_depth_charge_davit.sculta`, `ship_smoke_funnel_pipe.sculta`, `ship_searchlight_platform.sculta`, `ship_accommodation_platform.sculta`, `ship_bilge_keel_module.sculta`, `ship_stern_skeg_cast.sculta`, `ship_hawse_buckler_plate.sculta`, `ship_bow_fairlead_casting.sculta`, `ship_deck_coaming_hatch.sculta`, `ship_torpedo_warhead_rack.sculta`, `ship_minesweep_kites_pair.sculta`, `ship_degaussing_coil_box.sculta`, `ship_bridge_signal_bridge.sculta`, `ship_mast_crows_nest.sculta`

---

## Fase 11 — Kru, Pelaut, Pilot & Figur Dek *(50 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/characters/ijn_crew/`
- **Node Animasi Wajib:** `head_pivot`, `arm_left`, `arm_right`, `torso_pivot`, `leg_left`, `leg_right` (figur low-poly proporsional stylized PD2, grounding `z=0.0`).
- **Aset (10 grup × 5):**
  - *Perwira & Anjungan (1–10):* `admiral_standing.sculta`, `admiral_saluting.sculta`, `captain_binoculars.sculta`, `officer_pointing.sculta`, `officer_chart_reading.sculta`, `navigator_pelorus.sculta`, `signal_officer_lamp.sculta`, `helmsman_wheel_pose.sculta`, `radio_operator_seated.sculta`, `lookout_bridge_wing.sculta`
  - *Kru Meriam & AA (11–20):* `aa_gunner_seated.sculta`, `aa_loader_standing.sculta`, `aa_shell_carrier_25mm.sculta`, `turret_crew_46cm_helmet.sculta`, `powder_handler_running.sculta`, `spotter_director_pose.sculta`, `depth_charge_crew.sculta`, `torpedo_tube_operator.sculta`, `rangefinder_operator.sculta`, `gun_captain_flag.sculta`
  - *Pelaut Dek & Teknis (21–30):* `sailor_attention.sculta`, `sailor_saluting.sculta`, `sailor_walking.sculta`, `sailor_signal_flags.sculta`, `sailor_rope_pulling.sculta`, `sailor_bucket_brigade.sculta`, `sailor_hose_firefighter.sculta`, `mechanic_wrench_kneel.sculta`, `crane_signalman.sculta`, `quartermaster_standing.sculta`
  - *Pilot & Kru Darat (31–40):* `pilot_zero_standing.sculta`, `pilot_zero_flight_suit.sculta`, `pilot_running_sortie.sculta`, `ground_crew_marshaller.sculta`, `ground_crew_fueling.sculta`, `ground_crew_armorer.sculta`, `medic_stretcher_bearer.sculta`, `sentry_rifle_standing.sculta`, `sentry_guard_crouch.sculta`, `engineer_clipboard.sculta`
  - *Ekspansi Kru Kapal & Pelabuhan (41–50):* `cook_galley_apron.sculta`, `stoker_boiler_shovel.sculta`, `welder_dockyard_mask.sculta`, `diver_helmet_suit.sculta`, `military_police_kempeitai.sculta`, `radio_boy_headset.sculta`, `boatswain_pipe_call.sculta`, `ship_clerk_ledger.sculta`, `dock_worker_crate_carry.sculta`, `naval_surgeon_coat.sculta`

---

## Fase 12 — Damage States, Puing, Asap & Rongsokan *(50 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/props/damage_debris/`
- **Node Animasi Wajib:** *(umumnya statis atau `sway_pivot` untuk pelat menggantung)* — grounding `z=0.0`.
- **Aset (10 grup × 5):**
  - *Puing Kapal & Baja (1–10):* `hull_plate_bent_a.sculta`, `hull_plate_bent_b.sculta`, `hull_plate_punctured.sculta`, `bulkhead_torn_section.sculta`, `steel_girder_twisted_a.sculta`, `steel_girder_twisted_b.sculta`, `broken_mast_section.sculta`, `collapsed_radar_dish.sculta`, `burnt_funnel_cap.sculta`, `shattered_turret_hatch.sculta`
  - *Rongsokan Dek & Prop (11–20):* `crushed_life_raft.sculta`, `capsized_cutter_hull.sculta`, `damaged_aa_25mm_mount.sculta`, `bent_gun_barrel_46cm.sculta`, `charred_ammo_crate_pile.sculta`, `burst_oil_drum_group.sculta`, `tangled_anchor_chain.sculta`, `snapped_crane_boom.sculta`, `burnt_truck_chassis.sculta`, `wrecked_jeep_hulk.sculta`
  - *Puing Pesawat (21–30):* `plane_wing_broken_a.sculta`, `plane_wing_broken_b.sculta`, `plane_tail_fin_wreck.sculta`, `plane_prop_bent_3blade.sculta`, `plane_radial_engine_wreck.sculta`, `plane_fuselage_nose.sculta`, `plane_canopy_frame_bent.sculta`, `plane_drop_tank_dented.sculta`, `plane_wheel_strut_broken.sculta`, `plane_wreck_cluster.sculta`
  - *Kawah, Beton & Sisa Kebakaran (31–40):* `crater_runway_small.sculta`, `crater_runway_large.sculta`, `crater_dirt_shellhole.sculta`, `rubble_concrete_pile_a.sculta`, `rubble_concrete_pile_b.sculta`, `broken_wall_concrete_4m.sculta`, `charred_timber_heap.sculta`, `debris_scatter_metal_a.sculta`, `debris_scatter_metal_b.sculta`, `collapsed_sandbag_heap.sculta`
  - *Ekspansi Rongsokan Berat (41–50):* `wrecked_tank_hull_a.sculta`, `exploded_turret_ring.sculta`, `shattered_pier_deck.sculta`, `burnt_hangar_truss.sculta`, `twisted_rail_track_6m.sculta`, `cracked_fuel_tank_wall.sculta`, `sunken_buoy_crushed.sculta`, `split_shell_casing_46cm.sculta`, `charred_palm_stump_pair.sculta`, `oil_slick_debris_patch.sculta`

---

## Fase 13 — Vegetasi Tropis, Tebing & Medan Pulau Pasifik *(50 Aset)*
- **Status:** `DONE_WITH_SKIPS`
- **Folder:** `assets/island_nature/`
- **Node Animasi Wajib:** `canopy_sway` (opsional untuk pohon palem/semak angin). Grounding `z=0.0`.
- **Aset (10 grup × 5):**
  - *Pohon Palem & Kelapa (1–10):* `palm_tree_tall_a.sculta`, `palm_tree_tall_b.sculta`, `palm_tree_curved_a.sculta`, `palm_tree_curved_b.sculta`, `palm_tree_young.sculta`, `palm_cluster_3.sculta`, `palm_cluster_5.sculta`, `palm_broken_stump.sculta`, `palm_fallen_log.sculta`, `coconut_pile_ground.sculta`
  - *Pohon & Semak Tropis (11–20):* `tropical_tree_broad_a.sculta`, `tropical_tree_broad_b.sculta`, `banyan_tree_wide.sculta`, `coastal_pine_windswept.sculta`, `jungle_bush_large_a.sculta`, `jungle_bush_large_b.sculta`, `jungle_bush_small.sculta`, `fern_cluster_a.sculta`, `fern_cluster_b.sculta`, `tall_grass_tuft_group.sculta`
  - *Batu & Tebing Pantai (21–30):* `cliff_rock_wall_8m.sculta`, `cliff_rock_corner_a.sculta`, `cliff_rock_overhang.sculta`, `boulder_volcanic_lg_a.sculta`, `boulder_volcanic_lg_b.sculta`, `boulder_cluster_med.sculta`, `sea_stack_pillar.sculta`, `coastal_reef_ledge.sculta`, `rock_slope_ramp.sculta`, `pebble_scatter_patch.sculta`
  - *Modul Medan & Pantai (31–40):* `beach_berm_sand_8m.sculta`, `runway_strip_slab_10m.sculta`, `dirt_road_straight_8m.sculta`, `dirt_road_curve_90.sculta`, `hill_mound_small.sculta`, `crag_peak_silhouette.sculta`, `coral_head_shallow_a.sculta`, `coral_head_shallow_b.sculta`, `driftwood_log_beach.sculta`, `mangrove_root_cluster.sculta`
  - *Ekspansi Flora & Geologi Pulau (41–50):* `bamboo_clump_tall.sculta`, `bamboo_clump_short.sculta`, `pandanus_coastal_tree.sculta`, `vine_rock_drape.sculta`, `volcanic_vent_ridge.sculta`, `basalt_column_cluster.sculta`, `sand_dune_crest_6m.sculta`, `tidal_pool_rock_ring.sculta`, `jungle_floor_log_moss.sculta`, `cliff_arch_natural.sculta`

---

## Fase 14 — Rintangan Laut, Ranjau, Dermaga & Properti Pantai *(50 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/props/sea_obstacles/`
- **Node Animasi Wajib:** `bob_pivot`, `gate_hinge`, `boom_pivot`, `radar_dish`.
- **Aset (10 grup × 5):**
  - *Rintangan Anti-Pendaratan (1–10):* `czech_hedgehog_steel.sculta`, `czech_hedgehog_cluster_3.sculta`, `dragon_teeth_concrete_row.sculta`, `log_ramp_beach_obstacle.sculta`, `steel_rail_stake_post.sculta`, `tetrahedron_beach_steel.sculta`, `concrete_barricade_block.sculta`, `anti_boat_boom_float.sculta`, `anti_sub_net_buoy_row.sculta`, `anti_sub_net_section.sculta`
  - *Ranjau & Marker Laut (11–20):* `sea_mine_moored_cable.sculta`, `sea_mine_magnetic_bottom.sculta`, `sea_mine_drifting_pair.sculta`, `mine_depot_rack_4.sculta`, `mine_sweeper_float_red.sculta`, `channel_marker_buoy_port.sculta`, `channel_marker_buoy_stbd.sculta`, `navigation_beacon_lattice.sculta`, `anchorage_buoy_heavy.sculta`, `oil_boom_barrier_float.sculta`
  - *Ponton & Jembatan Apung (21–30):* `pontoon_barge_steel_a.sculta`, `pontoon_barge_steel_b.sculta`, `pontoon_bridge_ramp.sculta`, `floating_dock_timber_6m.sculta`, `floating_dock_cleat_unit.sculta`, `floating_fuel_barge_sm.sculta`, `floating_crane_mini.sculta`, `catamaran_work_raft.sculta`, `salvage_buoy_cylinder.sculta`, `sea_wall_caisson_block.sculta`
  - *Properti Pantai & Sinyal (31–40):* `beach_landing_marker_flag.sculta`, `beach_ammo_dump_tarp.sculta`, `beach_radio_tripod.sculta`, `beach_stretchers_pair.sculta`, `beach_water_can_pile.sculta`, `coastal_bell_tower_sm.sculta`, `lighthouse_lantern_top.sculta`, `wreck_buoy_flashing.sculta`, `tide_marker_board.sculta`, `rescue_dory_beached.sculta`
  - *Ekspansi Rintangan & Ponton (41–50):* `submarine_gate_float_pair.sculta`, `harbor_chain_boom_unit.sculta`, `beach_mine_warning_sign.sculta`, `concrete_groin_wall_6m.sculta`, `timber_breakwater_frame.sculta`, `floating_target_pyramid.sculta`, `torpedo_net_barge.sculta`, `salvage_anchor_marker.sculta`, `coastal_depth_staff_pair.sculta`, `beach_supply_net_bundle.sculta`

---

## Fase 15 — Shipyard & Drydock Heavy Infrastructure *(50 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/shipyard_heavy/`
- **Node Animasi Wajib:** `crane_boom`, `crane_hook`, `yaw_pivot`, `winch_drum`, `door_hinge`, `gate_hinge`, `wheel_fl/fr/rl/rr`.
- **Aset (10 grup × 5):**
  - *Blok Lunas & Cradle Kering (1–10):* `drydock_keel_block_lg.sculta`, `drydock_keel_block_sm.sculta`, `drydock_bilge_crib_a.sculta`, `drydock_bilge_crib_b.sculta`, `drydock_side_shore_timber.sculta`, `hull_scaffolding_tower_a.sculta`, `hull_scaffolding_tower_b.sculta`, `hull_scaffolding_plank_6m.sculta`, `shipyard_staging_frame.sculta`, `drydock_step_wall_module.sculta`
  - *Derek Portal & Gantry (11–20):* `portal_crane_rail_base.sculta`, `portal_crane_jib_heavy.sculta`, `hammerhead_crane_top.sculta`, `gantry_bridge_truss_12m.sculta`, `overhead_crane_trolley.sculta`, `jib_wall_crane_yard.sculta`, `crane_rail_track_10m.sculta`, `crane_buffer_stop_heavy.sculta`, `crane_power_box_yard.sculta`, `crane_cabin_operator.sculta`
  - *Bengkel & Pelat Baja (21–30):* `steel_plate_rack_vertical.sculta`, `steel_plate_stack_flat.sculta`, `rivet_forge_hearth_cart.sculta`, `plate_bending_press.sculta`, `shipyard_welding_cart.sculta`, `gas_cylinder_rack_6.sculta`, `timber_framing_bents.sculta`, `sawhorse_steel_heavy.sculta`, `propeller_stand_cradle.sculta`, `rudder_cradle_yard.sculta`
  - *Pompa, Pintu & Utilitas Dock (31–40):* `caisson_pump_house_sm.sculta`, `drydock_flood_sluice_gate.sculta`, `dock_capstan_heavy_yard.sculta`, `dock_bollard_giant_cast.sculta`, `dock_drain_trench_10m.sculta`, `shipyard_hose_manifold.sculta`, `electric_junction_pillar.sculta`, `floodlight_tower_yard.sculta`, `dock_safety_rail_8m.sculta`, `dock_gangway_truss_10m.sculta`
  - *Suplai & Komponen Raksasa (41–50):* `boiler_drum_cradle.sculta`, `turbine_casing_stand.sculta`, `shaft_propeller_12m_rack.sculta`, `armor_plate_crate_heavy.sculta`, `ship_chain_bin_yard.sculta`, `dock_tool_shack_timber.sculta`, `yard_notice_gantry_sign.sculta`, `paint_drum_rack_oxide.sculta`, `tar_kettle_caulking.sculta`, `keel_alignment_transit.sculta`

---

## Fase 16 — Naval Ordnance, Shells & Torpedo Depot *(50 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/props/naval_ordnance/`
- **Node Animasi Wajib:** `wheel_fl/fr/rl/rr`, `crane_boom`, `door_hinge`, `hatch_lid`, `winch_drum`.
- **Aset (10 grup × 5):**
  - *Peluru Kaliber Besar & Sedang (1–10):* `shell_46cm_type91_ap.sculta`, `shell_46cm_type3_aa.sculta`, `shell_46cm_he_common.sculta`, `shell_203mm_ap_pair.sculta`, `shell_155mm_ap_stack_4.sculta`, `shell_155mm_he_stack_4.sculta`, `shell_127mm_fixed_rack.sculta`, `shell_100mm_aa_rack.sculta`, `shell_76mm_salute_box.sculta`, `shell_40mm_clip_tray.sculta`
  - *Mesiu & Kontainer (11–20):* `powder_bag_46cm_silk.sculta`, `powder_case_46cm_brass.sculta`, `powder_case_155mm_pair.sculta`, `cartridge_case_127mm_bin.sculta`, `fuze_box_brass_tray.sculta`, `primer_canister_wooden.sculta`, `ammo_pallet_46cm_triple.sculta`, `ammo_hoist_sling_46cm.sculta`, `shell_nose_cap_rack.sculta`, `ordnance_inspection_bench.sculta`
  - *Torpedo & Hulu Ledak (21–30):* `torpedo_type93_cradle.sculta`, `torpedo_type95_sub.sculta`, `torpedo_type91_aerial.sculta`, `torpedo_warhead_nose_rack.sculta`, `torpedo_air_flask_stand.sculta`, `torpedo_tail_fin_jig.sculta`, `torpedo_gyro_case_wood.sculta`, `torpedo_prep_bench.sculta`, `torpedo_loading_rail_6m.sculta`, `torpedo_davit_depot.sculta`
  - *Bom Udara & Ranjau (31–40):* `bomb_800kg_ap_cradle.sculta`, `bomb_500kg_gp_pair.sculta`, `bomb_250kg_gp_rack_4.sculta`, `bomb_60kg_gp_crate_4.sculta`, `bomb_incendiary_cluster.sculta`, `depth_charge_type95_rack.sculta`, `depth_charge_pistol_box.sculta`, `mine_contact_horn_stand.sculta`, `mine_anchor_sinker_block.sculta`, `mine_paravane_depot_rack.sculta`
  - *Troli & Penanganan Depot (41–50):* `ordnance_cart_heavy_46cm.sculta`, `ordnance_fork_dolly.sculta`, `ordnance_chain_hoist.sculta`, `magazine_rack_4tier.sculta`, `magazine_blast_baffle.sculta`, `ordnance_scale_platform.sculta`, `ammo_temp_gauge_box.sculta`, `ordnance_warning_sign.sculta`, `shell_cleaning_brush_rack.sculta`, `ordnance_fire_blanket_box.sculta`

---

## Fase 17 — Aircraft Hangar & Carrier Deck Equipment *(50 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/props/carrier_deck/`
- **Node Animasi Wajib:** `crane_boom`, `wheel_fl/fr/rl/rr`, `propeller`, `door_hinge`, `hatch_lid`, `yaw_pivot`.
- **Aset (10 grup × 5):**
  - *Peralatan Dek Terbang (1–10):* `arresting_wire_hook_bar.sculta`, `arresting_sheave_box.sculta`, `crash_barrier_stanchion.sculta`, `deck_elevator_edge_lip.sculta`, `jet_blast_deflector_low.sculta`, `tie_down_padeye_grid.sculta`, `deck_floodlight_recess.sculta`, `flight_deck_line_paint_cart.sculta`, `wind_deflector_palisade.sculta`, `catapult_shuttle_block.sculta`
  - *Derek & Tangga Pesawat (11–20):* `deck_crane_aircraft_boom.sculta`, `aircraft_tail_dolly.sculta`, `aircraft_wing_jack_tall.sculta`, `aircraft_engine_hoist_aframe.sculta`, `aircraft_boarding_ladder.sculta`, `cowling_work_platform.sculta`, `propeller_balancer_stand.sculta`, `fuselage_cradle_trestle.sculta`, `cockpit_access_step_sm.sculta`, `hangar_gantry_hoist_unit.sculta`
  - *LSO & Sinyal Terbang (21–30):* `lso_signal_platform_box.sculta`, `lso_wind_screen_frame.sculta`, `landing_signal_paddles.sculta`, `deck_marshaller_wand_rack.sculta`, `flight_ops_chalkboard.sculta`, `pilot_ready_room_chair.sculta`, `briefing_table_map_top.sculta`, `ready_room_locker_row.sculta`, `signal_lamp_flight_deck.sculta`, `deck_status_light_pole.sculta`
  - *Tangki Oksigen, Oli & Engine (31–40):* `oxygen_cart_twin_bottle.sculta`, `nitrogen_bottle_trolley.sculta`, `oil_dispensing_cart.sculta`, `coolant_drum_stand.sculta`, `spare_radial_engine_crate.sculta`, `spare_propeller_3blade_rack.sculta`, `spare_drop_tank_rack_4.sculta`, `spare_tail_wheel_bin.sculta`, `aviation_battery_charger.sculta`, `spark_plug_test_bench.sculta`
  - *Komponen Hangar & Keselamatan (41–50):* `hangar_curtain_winch_box.sculta`, `hangar_fire_foam_monitor.sculta`, `hangar_vent_duct_elbow.sculta`, `hangar_workbench_vise.sculta`, `hangar_parts_bin_cabinet.sculta`, `parachute_drying_rack.sculta`, `life_vest_hangar_rack.sculta`, `deck_push_broom_rack.sculta`, `drip_pan_oil_sheet.sculta`, `aircraft_canvas_engine_cover.sculta`

---

## Fase 18 — Submarine Base & Undersea Warfare *(50 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/props/sub_base/`
- **Node Animasi Wajib:** `yaw_pivot`, `hatch_lid`, `door_hinge`, `crane_boom`, `propeller`, `rudder`, `wheel_fl/fr/rl/rr`.
- **Aset (10 grup × 5):**
  - *Periskop & Menara Selam (1–10):* `sub_periscope_attack_mast.sculta`, `sub_periscope_search_mast.sculta`, `sub_snorkel_intake_head.sculta`, `sub_conning_hatch_round.sculta`, `sub_escape_hatch_trunk.sculta`, `sub_df_loop_mast.sculta`, `sub_radar_mast_retract.sculta`, `sub_deck_gun_140mm_stub.sculta`, `sub_bridge_rail_section.sculta`, `sub_bow_plane_guard.sculta`
  - *Dermaga Pen Selam (11–20):* `sub_pen_fender_heavy.sculta`, `sub_pen_gangway_ramp.sculta`, `sub_pen_torpedo_rail.sculta`, `sub_pen_air_manifold.sculta`, `sub_pen_shore_power_box.sculta`, `sub_pen_lighting_hood.sculta`, `sub_pen_flood_marker.sculta`, `sub_pen_drain_channel.sculta`, `sub_pen_winch_capstan.sculta`, `sub_pen_entry_bumper.sculta`
  - *Baterai & Udara Tekan (21–30):* `sub_battery_cell_crate.sculta`, `sub_battery_bank_rack.sculta`, `high_pressure_air_flask_6.sculta`, `air_compressor_skid_heavy.sculta`, `battery_charging_switchboard.sculta`, `distilled_water_carboy_rack.sculta`, `ventilation_blower_drum.sculta`, `hydraulic_accumulator_bank.sculta`, `diesel_exhaust_muffler.sculta`, `fuel_transfer_pump_unit.sculta`
  - *Penyelamatan & Diving (31–40):* `sub_rescue_buoy_marker.sculta`, `sub_escape_bell_pod.sculta`, `decompression_chamber_sm.sculta`, `diving_bell_frame.sculta`, `diving_suit_rack_wood.sculta`, `diving_air_pump_manual.sculta`, `diving_lead_weight_box.sculta`, `rescue_rope_reel_sub.sculta`, `sonar_hydrophone_dome.sculta`, `sonobuoy_canister_rack.sculta`
  - *Properti Kapal Selam (41–50):* `sub_torpedo_skid_2tier.sculta`, `sub_deck_ammo_locker.sculta`, `sub_bunk_folding_narrow.sculta`, `sub_chart_desk_compact.sculta`, `sub_wheel_diving_plane.sculta`, `sub_depth_gauge_panel.sculta`, `sub_valve_christmas_tree.sculta`, `sub_mine_chute_tube.sculta`, `kaiten_craft_cradle.sculta`, `sub_marker_flag_buoy.sculta`

---

## Fase 19 — Japanese Naval Architecture & Command Compound *(50 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/island_architecture/`
- **Node Animasi Wajib:** `door_hinge`, `door_hinge_l/r`, `flag_cloth`, `gate_hinge`, `hatch_lid`.
- **Aset (10 grup × 5):**
  - *Bangunan Markas & Barak (1–10):* `naval_hq_building_2f.sculta`, `officer_quarters_gable.sculta`, `sailor_barracks_long.sculta`, `command_annex_timber.sculta`, `guardhouse_gate_post.sculta`, `radio_house_pitched_roof.sculta`, `sickbay_clinic_building.sculta`, `mess_hall_building_lg.sculta`, `bathhouse_sento_hut.sculta`, `archive_vault_concrete.sculta`
  - *Gudang & Utilitas Pangkalan (11–20):* `timber_warehouse_long.sculta`, `corrugated_shed_supply.sculta`, `laundry_shed_open.sculta`, `kitchen_galley_house.sculta`, `bicycle_shelter_shed.sculta`, `garage_motor_pool_3bay.sculta`, `generator_house_brick.sculta`, `boiler_house_small.sculta`, `water_cistern_concrete.sculta`, `incinerator_brick_stack.sculta`
  - *Gerbang, Pagar & Jembatan (21–30):* `base_main_gate_stone.sculta`, `base_gate_iron_double.sculta`, `perimeter_wall_concrete_6m.sculta`, `perimeter_wall_corner.sculta`, `wooden_fence_slat_6m.sculta`, `stone_retaining_wall_6m.sculta`, `footbridge_timber_arch.sculta`, `courtyard_stairs_stone.sculta`, `sentry_box_striped_ijn.sculta`, `barrier_arm_striped.sculta`
  - *Monumen, Torii & Taman (31–40):* `shrine_torii_gate_wood.sculta`, `stone_lantern_toro_pair.sculta`, `memorial_obelisk_stone.sculta`, `flag_plaza_triple_mast.sculta`, `courtyard_bench_stone.sculta`, `planter_pine_box_stone.sculta`, `stone_pathway_slab_4m.sculta`, `zen_rock_cluster_base.sculta`, `notice_kiosk_roofed.sculta`, `clock_tower_harbor_sm.sculta`
  - *Fasad & Properti Bangunan (41–50):* `sliding_shoji_door_frame.sculta`, `wooden_window_shutter_set.sculta`, `tile_roof_ridge_ornament.sculta`, `rain_gutter_barrel_set.sculta`, `courtyard_lamp_post_ijn.sculta`, `exterior_fire_escape_stair.sculta`, `covered_walkway_module.sculta`, `bulletin_board_roofed.sculta`, `trash_bin_iron_pair.sculta`, `entry_step_canopy_porch.sculta`

---

## Fase 20 — Communication, Radar Station & Weather Base *(50 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/island_comms/`
- **Node Animasi Wajib:** `radar_dish`, `yaw_pivot`, `windsock_pivot`, `door_hinge`, `drum_yaw`, `bob_pivot`.
- **Aset (10 grup × 5):**
  - *Stasiun Radar Pantai (1–10):* `radar_type14_large_array.sculta`, `radar_type11_hilltop.sculta`, `radar_type12_mobile_hut.sculta`, `radar_hut_operator_a.sculta`, `radar_hut_operator_b.sculta`, `radar_power_shed.sculta`, `radar_cooling_unit.sculta`, `radar_turning_gear_box.sculta`, `radar_maintenance_ladder.sculta`, `radar_cable_bridge_6m.sculta`
  - *Tiang & Antena Radio (11–20):* `antenna_rhombic_pole.sculta`, `antenna_guyed_mast_24m.sculta`, `antenna_t_wire_tower_pair.sculta`, `antenna_cage_dipole_mast.sculta`, `antenna_yagi_rotating.sculta`, `antenna_tuning_house.sculta`, `antenna_guy_anchor_block.sculta`, `antenna_ground_mat_post.sculta`, `telegraph_pole_crossarm_a.sculta`, `telegraph_pole_crossarm_b.sculta`
  - *Stasiun Cuaca & Aerologi (21–30):* `weather_balloon_shelter.sculta`, `weather_balloon_filled.sculta`, `stevenson_screen_box.sculta`, `anemometer_mast_spinning.sculta`, `rain_gauge_pedestal.sculta`, `barometer_shelter_hut.sculta`, `theodolite_tripod_weather.sculta`, `solar_recorder_stand.sculta`, `tide_house_stilt_hut.sculta`, `storm_signal_cone_mast.sculta`
  - *Suar & Sinyal Pantai (31–40):* `lighthouse_tower_full.sculta`, `harbor_range_tower_front.sculta`, `harbor_range_tower_rear.sculta`, `foghorn_diaphone_house.sculta`, `signal_hill_flag_mast.sculta`, `optical_signal_hut.sculta`, `searchlight_rail_turntable.sculta`, `beacon_tripod_portable.sculta`, `airfield_approach_light.sculta`, `runway_edge_cone_pair.sculta`
  - *Peralatan Telekomunikasi (41–50):* `transformer_pole_mounted.sculta`, `cable_reel_wood_giant.sculta`, `cable_trench_cover_4m.sculta`, `junction_box_weatherproof.sculta`, `telephone_field_booth.sculta`, `siren_raid_tower_mast.sculta`, `switchyard_insulator_frame.sculta`, `grounding_rod_pit_box.sculta`, `generator_exhaust_stack.sculta`, `antenna_winch_crank_post.sculta`

---

## Fase 21 — Industrial Fuel Depot, Pipes & Refinery *(50 Aset)*
- **Status:** `DONE`
- **Folder:** `assets/island_fuel/`
- **Node Animasi Wajib:** `valve_wheel`, `hatch_lid`, `door_hinge`, `yaw_pivot`, `crane_boom`.
- **Aset (10 grup × 5):**
  - *Tangki Besar & Bund (1–10):* `fuel_tank_vertical_lg.sculta`, `fuel_tank_vertical_med.sculta`, `fuel_tank_spherical_gas.sculta`, `fuel_tank_horizontal_pair.sculta`, `fuel_tank_underground_cap.sculta`, `fuel_bund_wall_straight.sculta`, `fuel_bund_wall_corner.sculta`, `fuel_tank_spiral_stair.sculta`, `fuel_tank_catwalk_ring.sculta`, `fuel_tank_foam_riser.sculta`
  - *Jembatan Pipa & Rack (11–20):* `pipe_rack_bridge_8m.sculta`, `pipe_rack_support_bent.sculta`, `pipe_straight_bundle_6m.sculta`, `pipe_elbow_90_bundle.sculta`, `pipe_tee_junction_heavy.sculta`, `pipe_expansion_loop.sculta`, `pipe_valve_pit_concrete.sculta`, `pipe_meter_skid_unit.sculta`, `pipe_bollard_guard_pair.sculta`, `pipe_insulation_section.sculta`
  - *Manifold & Stasiun Pompa (21–30):* `pump_house_fuel_steel.sculta`, `fuel_manifold_6_valve.sculta`, `fuel_loading_arm_gantry.sculta`, `fuel_loading_rack_truck.sculta`, `fuel_drum_filling_shed.sculta`, `fuel_filter_separator.sculta`, `fuel_pressure_vessel_h.sculta`, `oil_heater_exchanger.sculta`, `steam_trap_station.sculta`, `pump_motor_skid_heavy.sculta`
  - *Refinery & Boiler Yard (31–40):* `distillation_column_sm.sculta`, `cooling_tower_timber_lg.sculta`, `boiler_stack_guyed_tall.sculta`, `flue_duct_elbow_steel.sculta`, `condenser_tank_elevated.sculta`, `chemical_storage_tanks.sculta`, `flare_stack_tall_steel.sculta`, `ash_hopper_steel_bin.sculta`, `water_softener_tank.sculta`, `oil_skimmer_basin.sculta`
  - *Safety & Drum Yard (41–50):* `drum_storage_rack_12.sculta`, `drum_storage_rack_24.sculta`, `drum_hazard_shelter.sculta`, `foam_tank_hydrant_house.sculta`, `fuel_spill_berm_curb.sculta`, `fuel_warning_board_red.sculta`, `safety_shower_station.sculta`, `grounding_clamp_post.sculta`, `hose_bridge_ramp_pair.sculta`, `fuel_sampling_cabinet.sculta`

---

## Fase 22 — Railway, Narrow-Gauge & Logistics Yard *(50 Aset)*
- **Status:** `IN_PROGRESS (2026-12-27T17:22Z)`
- **Folder:** `assets/island_rail/`
- **Node Animasi Wajib:** `wheel_fl/fr/rl/rr`, `gate_hinge`, `door_hinge`, `boom_pivot`, `crane_boom`, `yaw_pivot`.
- **Aset (10 grup × 5):**
  - *Modul Rel & Wesel (1–10):* `rail_track_straight_10m.sculta`, `rail_track_straight_5m.sculta`, `rail_track_curve_15deg.sculta`, `rail_track_curve_30deg.sculta`, `rail_track_switch_left.sculta`, `rail_track_switch_right.sculta`, `rail_track_crossing_x.sculta`, `rail_buffer_stop_timber.sculta`, `rail_buffer_stop_steel.sculta`, `rail_tie_pile_stack.sculta`
  - *Lokomotif & Gerbong (11–20):* `locomotive_diesel_narrow.sculta`, `locomotive_steam_yard_sm.sculta`, `rail_boxcar_enclosed.sculta`, `rail_tank_car_fuel.sculta`, `rail_gondola_coal_open.sculta`, `rail_flatcar_timber_load.sculta`, `rail_flatcar_shell_load.sculta`, `rail_hopper_gravel_car.sculta`, `rail_handcar_pump_trolley.sculta`, `rail_caboose_yard_sm.sculta`
  - *Peron & Gudang Rel (21–30):* `loading_platform_concrete.sculta`, `loading_platform_timber.sculta`, `freight_shed_rail_side.sculta`, `water_column_loco_fill.sculta`, `coaling_stage_timber.sculta`, `ash_pit_rail_section.sculta`, `loco_turntable_pit_sm.sculta`, `engine_shed_1bay_wood.sculta`, `weighbridge_rail_scale.sculta`, `wheel_drop_pit_frame.sculta`
  - *Sinyal & Perlintasan (31–40):* `rail_signal_semaphore_a.sculta`, `rail_signal_semaphore_b.sculta`, `rail_switch_lever_stand.sculta`, `rail_crossing_gate_bar.sculta`, `rail_crossing_sign_x.sculta`, `rail_crossing_planks_6m.sculta`, `rail_milepost_concrete.sculta`, `rail_whistle_post.sculta`, `rail_warning_bell_post.sculta`, `rail_lamp_signal_post.sculta`
  - *Peralatan Yard & Perawatan (41–50):* `rail_crane_yard_gantry.sculta`, `rail_jack_screw_pair.sculta`, `rail_spare_wheelset_rack.sculta`, `rail_spare_track_pile.sculta`, `rail_bolt_crate_pallet.sculta`, `rail_coal_bunker_bin.sculta`, `rail_sand_drying_box.sculta`, `rail_oil_can_cabinet.sculta`, `rail_yard_booth_wood.sculta`, `rail_rerailer_frog_pair.sculta`

---

## Fase 23 — Pacific Coastal Diorama & Modular Cliffs *(50 Aset)*
- **Status:** `TODO`
- **Folder:** `assets/island_diorama/`
- **Node Animasi Wajib:** `canopy_sway`, `bob_pivot` *(mayoritas modul statis grounding `z=0.0`)*.
- **Aset (10 grup × 5):**
  - *Tebing Bertingkat Modular (1–10):* `cliff_tier_straight_12m.sculta`, `cliff_tier_inner_corner.sculta`, `cliff_tier_outer_corner.sculta`, `cliff_tier_slope_ramp.sculta`, `cliff_cave_bunker_mouth.sculta`, `cliff_overhang_ledge_10m.sculta`, `cliff_stepped_shelf_a.sculta`, `cliff_stepped_shelf_b.sculta`, `cliff_retaining_buttress.sculta`, `cliff_rock_spire_tall.sculta`
  - *Pantai, Karang & Laguna (11–20):* `beach_corner_sand_10m.sculta`, `beach_cove_arc_12m.sculta`, `beach_rocky_shoal_a.sculta`, `beach_rocky_shoal_b.sculta`, `lagoon_sandbar_module.sculta`, `coral_shelf_flat_8m.sculta`, `sea_cave_arch_wide.sculta`, `surf_break_boulder_row.sculta`, `coastal_grass_terrace.sculta`, `shore_erosion_bank_8m.sculta`
  - *Jalan, Jembatan & Landasan (21–30):* `concrete_road_straight_10m.sculta`, `concrete_road_curve_90.sculta`, `concrete_road_t_junction.sculta`, `concrete_road_cracked_a.sculta`, `runway_threshold_slab.sculta`, `runway_taxiway_curve.sculta`, `runway_apron_pad_12m.sculta`, `culvert_bridge_dirt_6m.sculta`, `causeway_stone_module.sculta`, `harbor_promenade_slab.sculta`
  - *Mercusuar & Landmark Pantai (31–40):* `stone_lighthouse_ruin.sculta`, `coastal_watch_arch_stone.sculta`, `broken_stone_pier_stub.sculta`, `sunken_hull_bow_reef.sculta`, `beached_barge_hulk_sand.sculta`, `old_sea_fort_wall_8m.sculta`, `cliff_winch_landing_pad.sculta`, `hilltop_flag_terrace.sculta`, `volcanic_crater_rim_seg.sculta`, `island_ridge_spine_14m.sculta`
  - *Detail Ground Cover & Transisi (41–50):* `sand_drift_mound_a.sculta`, `sand_drift_mound_b.sculta`, `gravel_patch_flat_6m.sculta`, `mud_track_rut_6m.sculta`, `moss_rock_scatter_a.sculta`, `moss_rock_scatter_b.sculta`, `shell_sand_ridge_4m.sculta`, `coastal_shrub_strip_6m.sculta`, `palm_grove_base_mound.sculta`, `trench_dirt_berm_8m.sculta`

---

## Fase 24 — Hero Close-Up Upgrades & Fleet Command Props *(50 Aset)*
- **Status:** `TODO`
- **Folder:** `assets/props/hero_upgrades/`
- **Node Animasi Wajib:** `turret_yaw`, `gun_pitch`, `gun_barrel`, `director_yaw`, `radar_dish`, `flag_cloth`, `yaw_pivot`, `door_hinge`.
- **Aset (10 grup × 5):**
  - *Senjata Hero Ultra-Detail (1–10):* `hero_46cm_turret_close.sculta`, `hero_46cm_barrel_section.sculta`, `hero_155mm_turret_close.sculta`, `hero_127mm_twin_close.sculta`, `hero_25mm_triple_close.sculta`, `hero_director_15m_close.sculta`, `hero_searchlight_150_close.sculta`, `hero_radar_21_close.sculta`, `hero_torpedo_tube_quad.sculta`, `hero_depth_charge_thrower.sculta`
  - *Bendera & Lencana Armada IJN (11–20):* `ijn_ensign_pole_animated.sculta`, `ijn_admiral_flag_4star.sculta`, `ijn_admiral_flag_3star.sculta`, `ijn_commander_pennant.sculta`, `ijn_signal_flag_z_set.sculta`, `yamato_crest_gold_lg.sculta`, `yamato_nameplate_brass.sculta`, `yamato_ship_bell_brass.sculta`, `yamato_bridge_plaque.sculta`, `fleet_pennant_rack_wood.sculta`
  - *Instrumen Komando Close-Up (21–30):* `hero_telegraph_dual_brass.sculta`, `hero_binnacle_mahogany.sculta`, `hero_ships_wheel_inlay.sculta`, `hero_big_eye_bino_close.sculta`, `hero_range_clock_dial.sculta`, `hero_helm_console_panel.sculta`, `hero_radio_console_main.sculta`, `hero_fire_control_desk.sculta`, `hero_barometer_brass_wall.sculta`, `hero_chronometer_box.sculta`
  - *Perlengkapan Seremonial & Perwira (31–40):* `officer_katana_stand.sculta`, `officer_telescope_case.sculta`, `officer_map_tube_brass.sculta`, `ceremonial_gangway_arch.sculta`, `honor_guard_stand_plinth.sculta`, `admiral_barge_canopy_hero.sculta`, `ship_model_display_case.sculta`, `command_desk_admiral.sculta`, `command_chair_admiral.sculta`, `fleet_battle_map_table.sculta`
  - *Diorama & Presentasi Aset (41–50):* `yamato_bow_section_hero.sculta`, `yamato_anchor_display_plinth.sculta`, `yamato_46cm_shell_plinth.sculta`, `yamato_propeller_4blade_hero.sculta`, `yamato_life_ring_hero.sculta`, `fleet_buoy_display_stand.sculta`, `trophy_plaque_naval_base.sculta`, `brass_lantern_pair_hero.sculta`, `diorama_base_octagon_lg.sculta`, `diorama_base_rect_wood.sculta`

---

## Log Eksekusi (Diperbarui Otomatis Tiap Selesai 1 Fase)

| Timestamp (UTC) | Fase | Hasil (OK/SKIP) | Catatan Ringkas | Commit |
| :--- | :--- | :--- | :--- | :--- |
| `2026-12-27` | Init | `57/57 baseline` | Repo `Opsi 1` + `AGENTS.md` + `VPS_INIT_PROMPT.md` + roadmap awal | `initial` |
| `2026-12-26T19:48Z` | Fase 1 | `4/4 OK` | 4 aset `yamato_boats/` (`WT=ok NM=0 B=0`, 2-pass visual review) via `sculta-3d 0.5.1` | `169b259` |
| `2026-12-26T19:55Z` | Upgrade 10× | `14×40 queued` | Ekspansi roadmap ke 10× Factory (8 subagent × 5 aset = 40/fase, `--size 512`, `ASSET_MANIFEST.md`, mulai `06:10 WIB`) | `9ce4ecc` |
| `2026-12-26T23:25Z` | Fase 1B | `40/40 OK` | 40 aset `yamato_boats_ext/` via 8 subagent paralel (`WT=ok NM=0 B=0`, 2-pass visual + spot-check koordinator) | `806ece7` |
| `2026-12-27T00:22Z` | Fase 2 | `40/40 OK` | 40 aset `yamato_machinery/` via 8 subagent paralel (`WT=ok NM=0 B=0`, 2-pass visual + spot-check koordinator) | `71ad091` |
| `2026-12-27T01:22Z` | Fase 3 | `40/40 OK` | 40 aset `yamato_optics/` via 8 subagent paralel (`WT=ok NM=0 B=0`, 2-pass visual + spot-check koordinator) | `f44ab9c` |
| `2026-12-27T02:26Z` | Fase 4 | `40/40 OK` | 40 aset `yamato_aa_fittings/` via 8 subagent paralel (`WT=ok NM=0 B=0`, 2-pass visual + spot-check koordinator) | `a6fc653` |
| `2026-12-27T03:22Z` | Fase 5 | `40/40 OK` | 40 aset `yamato_interiors/` via 8 subagent paralel (`WT=ok NM=0 B=0`, 2-pass visual + spot-check koordinator) | `9e83541` |
| `2026-12-27T04:24Z` | Fase 6 | `40/40 OK` | 40 aset `island_vehicles/` via 8 subagent paralel (`WT=ok NM=0 B=0`, 2-pass visual + spot-check koordinator) | `1d935d8` |
| `2026-12-27T04:51Z` | Upgrade 12× | `18×50 queued` | +10 fase baru (`Fase 15`–`24`), `10 subagent × 5 = 50 aset/fase`, cron `0,30 * * * *` mulai `12:00 WIB` | `e4865b0` |
| `2026-12-27T05:17Z` | Fase 7 | `50/50 OK` | 50 aset `island_props/` via 10 subagent paralel (`WT=ok NM=0 B=0`, 2-pass visual + spot-check koordinator) | `5d302be` |
| `2026-12-27T05:47Z` | Fase 8 | `50/50 OK` | 50 aset `island_heavy/` via 10 subagent paralel (`WT=ok NM=0 B=0`, 2-pass visual + spot-check koordinator) | `837c5f8` |
| `2026-12-27T06:14Z` | Fase 9 | `50/50 OK` | 3 *upgrade* `coastal_pack/` + 47 baru `coastal_ext/` via 10 subagent paralel (`WT=ok NM=0 B=0`, 2-pass visual + spot-check koordinator) | `9aa87b1` |
| `2026-12-27T06:46Z` | Fase 10 | `50/50 OK` | 3 *upgrade* kapal (`pt_boat`, `landing_craft`, `supply_tanker`) + 47 baru `fleet_ext/` via 10 subagent paralel (`WT=ok NM=0 B=0`, 2-pass visual + spot-check koordinator) | `287c2ba` |
| `2026-12-27T07:22Z` | Fase 11 | `50/50 OK` | 50 figur karakter kru/pelaut/pilot `assets/characters/ijn_crew/` berartikulasi 6-node (`WT=ok NM=0 B=0`, 2-pass visual + spot-check 4 preview; catatan minor bahu `sentry_guard_crouch` agak kotak) | `66b1310` |
| `2026-12-27T11:15Z` | Fase 12 | `50/50 OK` | 50 aset puing, kawah & rongsokan `assets/props/damage_debris/` (7 file syntax/assert `ground->align_z0` & `bevel` diperbaiki koordinator; `WT=ok NM=0 B=0`, spot-check 8 preview) | `dcd1caa` |
| `2026-12-27T11:37Z` | Fase 13 | `49/50 OK, 1 SKIP` | 49 vegetasi, tebing & medan `assets/island_nature/` (`WT=ok NM=0 B=0`, 2-pass visual + spot-check 4 preview; `tall_grass_tuft_group.sculta` SKIPPED karena coplanar boolean setelah 2× retry) | `7395a35` |
| `2026-12-27T11:56Z` | Fase 14 | `50/50 OK` | 50 rintangan laut, ranjau, ponton & properti pantai `assets/props/sea_obstacles/` (`WT=ok NM=0 B=0`, 2-pass visual + spot-check 4 preview) | `7fb2b41` |
| `2026-12-27T12:15Z` | Fase 15 | `50/50 OK` | 50 infrastruktur berat galangan & drydock `assets/shipyard_heavy/` (`WT=ok NM=0 B=0`, 2-pass visual + spot-check 4 preview) | `977128d` |
| `2026-12-27T12:38Z` | Fase 16 | `50/50 OK` | 50 aset amunisi, peluru, torpedo & bom laut `assets/props/naval_ordnance/` (`WT=ok NM=0 B=0`, 2-pass visual + spot-check 4 preview) | `3623b07` |
| `2026-12-27T12:58Z` | Fase 17 | `50/50 OK` | 50 peralatan hanggar & dek terbang `assets/props/carrier_deck/` (`WT=ok NM=0 B=0`, 2-pass visual + spot-check 4 preview) | `2d0818d` |
| `2026-12-27T16:21Z` | Fase 18 | `50/50 OK` | 50 aset pangkalan kapal selam & peperangan bawah laut `assets/props/sub_base/` (`WT=ok NM=0 B=0`, 2-pass visual + spot-check 4 preview) | `3159b4a` |
| `2026-12-27T16:37Z` | Fase 19 | `50/50 OK` | 50 aset arsitektur pangkalan AL Jepang & kompleks komando `assets/island_architecture/` (`WT=ok NM=0 B=0`, 2-pass visual + spot-check 4 preview) | `2e3c914` |
| `2026-12-27T16:57Z` | Fase 20 | `50/50 OK` | 50 aset komunikasi, stasiun radar, mercusuar & cuaca `assets/island_comms/` (`WT=ok NM=0 B=0`, 2-pass visual + spot-check 4 preview) | `1dc0fc9` |
| `2026-12-27T17:19Z` | Fase 21 | `50/50 OK` | 50 aset depot bahan bakar, pipa & kilang industri `assets/island_fuel/` (`WT=ok NM=0 B=0`, 2-pass visual + spot-check 4 preview) | `7fc4571` |
