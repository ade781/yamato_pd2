# ASSET_ROADMAP.md — Antrian 10× Factory (IJN Yamato PD2)

> **Mode:** **10× Factory** — **8 subagent paralel × 5 aset = 40 aset per fase**, render `--size 512`, wajib **`WT=ok NM=0 B=0`**, **2-pass visual review** oleh tiap subagent + *spot-check* koordinator.
> **Jadwal:** Mulai **`2026-12-27 06:10 WIB`**, berulang tiap 1 jam (`10 * * * *`) sampai seluruh fase selesai.
> **Status Valid:** `TODO` · `IN_PROGRESS (YYYY-MM-DDTHH:MMZ)` · `DONE` · `DONE_WITH_SKIPS` · `PAUSED`.
> **Baseline Awal:** `57` aset `.sculta` awal + `4` aset Fase 1 (`61` total saat ini) → **14 fase tersisa × 40 aset = `560` aset target tambahan**.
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

## Fase 7 — Airbase Structures, Docks & Defenses *(40 Aset)*
- **Status:** `TODO`
- **Folder:** `assets/island_props/`
- **Node Animasi Wajib:** `door_hinge`, `drum_yaw`, `radar_dish`, `windsock_pivot`, `crane_boom`, `hatch_lid`, `flag_cloth`.
- **Aset (8 grup × 5):**
  - *Bunker & Penyimpanan (1–10):* `ammo_magazine_igloo.sculta`, `fuel_pump_shed.sculta`, `generator_bunker_small.sculta`, `bomb_assembly_shed.sculta`, `storage_warehouse_tin.sculta`, `revetment_aircraft_earth.sculta`, `revetment_aircraft_concrete.sculta`, `shelter_air_raid_entry.sculta`, `torpedo_storage_house.sculta`, `repair_shop_timber.sculta`
  - *Menara & Pengamatan (11–20):* `watchtower_wood.sculta`, `watchtower_concrete_tall.sculta`, `observation_post_cliff.sculta`, `windsock_mast_animated.sculta`, `weather_station_box.sculta`, `flagpole_base_plinth.sculta`, `runway_beacon_light.sculta`, `floodlight_pole_airfield.sculta`, `megaphone_siren_pole.sculta`, `range_marker_board.sculta`
  - *Dermaga & Pangkalan Laut (21–30):* `pier_dock_module.sculta`, `pier_corner_l_module.sculta`, `pier_ramp_slipway.sculta`, `mooring_dolphin_timber.sculta`, `dock_bollard_concrete.sculta`, `cargo_shed_pier_edge.sculta`, `seaplane_ramp_apron.sculta`, `seaplane_winch_house.sculta`, `boat_slip_shed.sculta`, `tide_gauge_post.sculta`
  - *Pertahanan & Barrier (31–40):* `coastal_searchlight_pit.sculta`, `sandbag_wall_straight.sculta`, `sandbag_wall_corner.sculta`, `sandbag_ring_small.sculta`, `barbed_wire_knife_rest.sculta`, `barbed_wire_concertina_5m.sculta`, `checkpoint_gate_barrier.sculta`, `guard_booth_wooden.sculta`, `trench_revetment_timber.sculta`, `camouflage_net_canopy.sculta`

---

## Fase 8 — Heavy Coastal & Island Fortifications *(40 Aset)*
- **Status:** `TODO`
- **Folder:** `assets/island_heavy/`
- **Node Animasi Wajib:** `gun_yaw`, `gun_pitch`, `gun_barrel`, `turret_yaw`, `radar_dish`, `door_hinge`, `hatch_lid`, `crane_boom`.
- **Aset (8 grup × 5):**
  - *Meriam Pantai Berat (1–10):* `coastal_gun_155mm_pit.sculta`, `coastal_gun_200mm_casemate.sculta`, `coastal_gun_120mm_twin.sculta`, `coastal_gun_140mm_shielded.sculta`, `howitzer_240mm_mortar_pit.sculta`, `aa_heavy_127mm_pit.sculta`, `aa_heavy_88mm_pit.sculta`, `aa_quad_25mm_pit.sculta`, `rangefinder_bunker_coastal.sculta`, `coastal_battery_shell_niche.sculta`
  - *Menara & Benteng Beton (11–20):* `flak_tower_concrete.sculta`, `command_bunker_two_story.sculta`, `pillbox_hex_concrete.sculta`, `pillbox_mg_slit_low.sculta`, `tunnel_portal_reinforced.sculta`, `cliff_gallery_gunport.sculta`, `concrete_bastion_corner.sculta`, `blast_wall_baffle_6m.sculta`, `underground_stair_shaft.sculta`, `armored_cupola_observation.sculta`
  - *Komunikasi & Utilitas Berat (21–30):* `radio_bunker_antenna.sculta`, `airfield_water_tower.sculta`, `radio_lattice_mast_20m.sculta`, `radar_bunker_rotating.sculta`, `power_substation_yard.sculta`, `concrete_chimney_stack.sculta`, `fuel_silo_reinforced.sculta`, `pump_station_cistern.sculta`, `cable_trench_junction.sculta`, `seawall_parapet_10m.sculta`
  - *Pelabuhan & Pertahanan Berat (31–40):* `drydock_caisson_gate.sculta`, `torpedo_tube_shore_twin.sculta`, `harbor_boom_winch_house.sculta`, `rail_turntable_coastal.sculta`, `gantry_crane_coastal_heavy.sculta`, `concrete_bridge_span_12m.sculta`, `bridge_abutment_fortified.sculta`, `lighthouse_concrete_base.sculta`, `signal_station_ridge.sculta`, `ammo_lift_elevator_shaft.sculta`

---

## Fase 9 — Upgrade Ultra-Detail Aset Pulau & Pantai + Pelengkap *(40 Aset)*
- **Status:** `TODO`
- **Folder:** `assets/props/coastal_pack/` (upgrade lama) + `assets/props/coastal_ext/` (pelengkap baru)
- **Catatan:** Baca `.sculta` lama terlebih dulu; **pertahankan nama node animasi** & grounding `z=0.0`.
- **Aset (3 upgrade + 37 pelengkap):**
  - *Upgrade Aset Lama (1–3):* `coastal_pack/coastal_bunker.sculta`, `coastal_pack/radar_tower_shore.sculta`, `coastal_pack/harbor_crane_kure.sculta`
  - *Pelengkap Pelabuhan & Pantai (4–40):* `coastal_ext/harbor_bollard_row_4.sculta`, `harbor_fender_timber.sculta`, `harbor_ladder_iron.sculta`, `cargo_net_sling_loaded.sculta`, `crate_cluster_naval_a.sculta`, `crate_cluster_naval_b.sculta`, `drum_cluster_fuel_12.sculta`, `drum_cluster_oil_6.sculta`, `anchor_spare_shore_rack.sculta`, `buoy_mooring_spherical.sculta`, `buoy_channel_conical.sculta`, `buoy_bell_navigation.sculta`, `quay_rail_section_6m.sculta`, `quay_lamp_post_vintage.sculta`, `quay_capstan_electric.sculta`, `timber_pile_cluster_5.sculta`, `coal_pile_bunker_bin.sculta`, `coal_cart_tipper.sculta`, `dock_bell_frame.sculta`, `dock_signal_semaphore.sculta`, `cargo_scale_platform.sculta`, `rope_coil_dock_giant.sculta`, `chain_pile_heavy_anchor.sculta`, `wooden_pallet_stack_8.sculta`, `tarpaulin_cargo_pile_a.sculta`, `tarpaulin_cargo_pile_b.sculta`, `sand_bag_pallet_reserve.sculta`, `concrete_tetrapod_single.sculta`, `concrete_tetrapod_group.sculta`, `coastal_warning_sign_ijn.sculta`, `harbor_notice_board.sculta`, `life_ring_post_pier.sculta`, `dock_fire_hose_box.sculta`, `dock_bench_timber.sculta`, `fuel_hose_standpipe.sculta`, `dock_gauge_clock_post.sculta`, `dock_gangplank_wheeled.sculta`

---

## Fase 10 — Upgrade Ultra-Detail Kapal Kecil + Pelengkap Armada *(40 Aset)*
- **Status:** `TODO`
- **Folder:** `assets/ships/` (upgrade lama) + `assets/props/fleet_ext/` (pelengkap baru)
- **Catatan:** Baca `.sculta` lama terlebih dulu; pertahankan dimensi dasar, waterline `z=0.0`, `+Y` bow forward, & node animasi.
- **Aset (3 upgrade + 37 pelengkap):**
  - *Upgrade Kapal Lama (1–3):* `enemy_cruiser_pt/pt_boat.sculta`, `enemy_destroyer/landing_craft.sculta`, `enemy_destroyer/supply_tanker.sculta`
  - *Sub-Aset & Pelengkap Armada (4–40):* `fleet_ext/torpedo_type93_long_lance.sculta`, `torpedo_mk15_allied.sculta`, `torpedo_rack_deck_triple.sculta`, `depth_charge_barrel_mk6.sculta`, `depth_charge_rack_stern.sculta`, `naval_mine_horned_type93.sculta`, `paravane_towed_body.sculta`, `fleet_buoy_target_raft.sculta`, `target_sleeve_towed.sculta`, `ship_catapult_rail_base.sculta`, `ship_funnel_cap_grille.sculta`, `ship_bridge_wing_alcove.sculta`, `ship_anchor_hawse_unit.sculta`, `ship_propeller_4blade_lg.sculta`, `ship_propeller_3blade_sm.sculta`, `ship_rudder_spade_large.sculta`, `ship_mast_tripod_small.sculta`, `ship_yardarm_signal_set.sculta`, `ship_radar_dome_cover.sculta`, `ship_lifeboat_davit_pair.sculta`, `ship_skylight_armored.sculta`, `ship_turret_barbette_ring.sculta`, `ship_turret_127mm_shield.sculta`, `ship_director_tub_small.sculta`, `ship_companionway_hood.sculta`, `ship_watertight_bulkhead.sculta`, `ship_vent_trunk_intake.sculta`, `ship_fuel_hose_reel_atsea.sculta`, `ship_cargo_kingpost_pair.sculta`, `ship_bow_chrysanthemum_crest.sculta`, `ship_jackstaff_ensign_unit.sculta`, `ship_stern_ensign_unit.sculta`, `ship_deck_bollards_pair.sculta`, `ship_depth_charge_davit.sculta`, `ship_smoke_funnel_pipe.sculta`, `ship_searchlight_platform.sculta`, `ship_accommodation_platform.sculta`

---

## Fase 11 — Kru, Pelaut, Pilot & Figur Dek *(40 Aset)*
- **Status:** `TODO`
- **Folder:** `assets/characters/ijn_crew/`
- **Node Animasi Wajib:** `head_pivot`, `arm_left`, `arm_right`, `torso_pivot`, `leg_left`, `leg_right` (figur low-poly proporsional stylized PD2, grounding `z=0.0`).
- **Aset (8 grup × 5):**
  - *Perwira & Anjungan (1–10):* `admiral_standing.sculta`, `admiral_saluting.sculta`, `captain_binoculars.sculta`, `officer_pointing.sculta`, `officer_chart_reading.sculta`, `navigator_pelorus.sculta`, `signal_officer_lamp.sculta`, `helmsman_wheel_pose.sculta`, `radio_operator_seated.sculta`, `lookout_bridge_wing.sculta`
  - *Kru Meriam & AA (11–20):* `aa_gunner_seated.sculta`, `aa_loader_standing.sculta`, `aa_shell_carrier_25mm.sculta`, `turret_crew_46cm_helmet.sculta`, `powder_handler_running.sculta`, `spotter_director_pose.sculta`, `depth_charge_crew.sculta`, `torpedo_tube_operator.sculta`, `rangefinder_operator.sculta`, `gun_captain_flag.sculta`
  - *Pelaut Dek & Teknis (21–30):* `sailor_attention.sculta`, `sailor_saluting.sculta`, `sailor_walking.sculta`, `sailor_signal_flags.sculta`, `sailor_rope_pulling.sculta`, `sailor_bucket_brigade.sculta`, `sailor_hose_firefighter.sculta`, `mechanic_wrench_kneel.sculta`, `crane_signalman.sculta`, `quartermaster_standing.sculta`
  - *Pilot & Kru Darat (31–40):* `pilot_zero_standing.sculta`, `pilot_zero_flight_suit.sculta`, `pilot_running_sortie.sculta`, `ground_crew_marshaller.sculta`, `ground_crew_fueling.sculta`, `ground_crew_armorer.sculta`, `medic_stretcher_bearer.sculta`, `sentry_rifle_standing.sculta`, `sentry_guard_crouch.sculta`, `engineer_clipboard.sculta`

---

## Fase 12 — Damage States, Puing, Asap & Rongsokan *(40 Aset)*
- **Status:** `TODO`
- **Folder:** `assets/props/damage_debris/`
- **Node Animasi Wajib:** *(umumnya statis atau `sway_pivot` untuk pelat menggantung)* — grounding `z=0.0`.
- **Aset (8 grup × 5):**
  - *Puing Kapal & Baja (1–10):* `hull_plate_bent_a.sculta`, `hull_plate_bent_b.sculta`, `hull_plate_punctured.sculta`, `bulkhead_torn_section.sculta`, `steel_girder_twisted_a.sculta`, `steel_girder_twisted_b.sculta`, `broken_mast_section.sculta`, `collapsed_radar_dish.sculta`, `burnt_funnel_cap.sculta`, `shattered_turret_hatch.sculta`
  - *Rongsokan Dek & Prop (11–20):* `crushed_life_raft.sculta`, `capsized_cutter_hull.sculta`, `damaged_aa_25mm_mount.sculta`, `bent_gun_barrel_46cm.sculta`, `charred_ammo_crate_pile.sculta`, `burst_oil_drum_group.sculta`, `tangled_anchor_chain.sculta`, `snapped_crane_boom.sculta`, `burnt_truck_chassis.sculta`, `wrecked_jeep_hulk.sculta`
  - *Puing Pesawat (21–30):* `plane_wing_broken_a.sculta`, `plane_wing_broken_b.sculta`, `plane_tail_fin_wreck.sculta`, `plane_prop_bent_3blade.sculta`, `plane_radial_engine_wreck.sculta`, `plane_fuselage_nose.sculta`, `plane_canopy_frame_bent.sculta`, `plane_drop_tank_dented.sculta`, `plane_wheel_strut_broken.sculta`, `plane_wreck_cluster.sculta`
  - *Kawah, Beton & Sisa Kebakaran (31–40):* `crater_runway_small.sculta`, `crater_runway_large.sculta`, `crater_dirt_shellhole.sculta`, `rubble_concrete_pile_a.sculta`, `rubble_concrete_pile_b.sculta`, `broken_wall_concrete_4m.sculta`, `charred_timber_heap.sculta`, `debris_scatter_metal_a.sculta`, `debris_scatter_metal_b.sculta`, `collapsed_sandbag_heap.sculta`

---

## Fase 13 — Vegetasi Tropis, Tebing & Medan Pulau Pasifik *(40 Aset)*
- **Status:** `TODO`
- **Folder:** `assets/island_nature/`
- **Node Animasi Wajib:** `canopy_sway` (opsional untuk pohon palem/semak angin). Grounding `z=0.0`.
- **Aset (8 grup × 5):**
  - *Pohon Palem & Kelapa (1–10):* `palm_tree_tall_a.sculta`, `palm_tree_tall_b.sculta`, `palm_tree_curved_a.sculta`, `palm_tree_curved_b.sculta`, `palm_tree_young.sculta`, `palm_cluster_3.sculta`, `palm_cluster_5.sculta`, `palm_broken_stump.sculta`, `palm_fallen_log.sculta`, `coconut_pile_ground.sculta`
  - *Pohon & Semak Tropis (11–20):* `tropical_tree_broad_a.sculta`, `tropical_tree_broad_b.sculta`, `banyan_tree_wide.sculta`, `coastal_pine_windswept.sculta`, `jungle_bush_large_a.sculta`, `jungle_bush_large_b.sculta`, `jungle_bush_small.sculta`, `fern_cluster_a.sculta`, `fern_cluster_b.sculta`, `tall_grass_tuft_group.sculta`
  - *Batu & Tebing Pantai (21–30):* `cliff_rock_wall_8m.sculta`, `cliff_rock_corner_a.sculta`, `cliff_rock_overhang.sculta`, `boulder_volcanic_lg_a.sculta`, `boulder_volcanic_lg_b.sculta`, `boulder_cluster_med.sculta`, `sea_stack_pillar.sculta`, `coastal_reef_ledge.sculta`, `rock_slope_ramp.sculta`, `pebble_scatter_patch.sculta`
  - *Modul Medan & Pantai (31–40):* `beach_berm_sand_8m.sculta`, `runway_strip_slab_10m.sculta`, `dirt_road_straight_8m.sculta`, `dirt_road_curve_90.sculta`, `hill_mound_small.sculta`, `crag_peak_silhouette.sculta`, `coral_head_shallow_a.sculta`, `coral_head_shallow_b.sculta`, `driftwood_log_beach.sculta`, `mangrove_root_cluster.sculta`

---

## Fase 14 — Rintangan Laut, Ranjau, Dermaga & Properti Pantai *(40 Aset)*
- **Status:** `TODO`
- **Folder:** `assets/props/sea_obstacles/`
- **Node Animasi Wajib:** `bob_pivot` / `gate_hinge` / `boom_pivot` / `radar_dish`.
- **Aset (8 grup × 5):**
  - *Rintangan Anti-Pendaratan (1–10):* `czech_hedgehog_steel.sculta`, `czech_hedgehog_cluster_3.sculta`, `dragon_teeth_concrete_row.sculta`, `log_ramp_beach_obstacle.sculta`, `steel_rail_stake_post.sculta`, `tetrahedron_beach_steel.sculta`, `concrete_barricade_block.sculta`, `anti_boat_boom_float.sculta`, `anti_sub_net_buoy_row.sculta`, `anti_sub_net_section.sculta`
  - *Ranjau & Marker Laut (11–20):* `sea_mine_moored_cable.sculta`, `sea_mine_magnetic_bottom.sculta`, `sea_mine_drifting_pair.sculta`, `mine_depot_rack_4.sculta`, `mine_sweeper_float_red.sculta`, `channel_marker_buoy_port.sculta`, `channel_marker_buoy_stbd.sculta`, `navigation_beacon_lattice.sculta`, `anchorage_buoy_heavy.sculta`, `oil_boom_barrier_float.sculta`
  - *Ponton & Jembatan Apung (21–30):* `pontoon_barge_steel_a.sculta`, `pontoon_barge_steel_b.sculta`, `pontoon_bridge_ramp.sculta`, `floating_dock_timber_6m.sculta`, `floating_dock_cleat_unit.sculta`, `floating_fuel_barge_sm.sculta`, `floating_crane_mini.sculta`, `catamaran_work_raft.sculta`, `salvage_buoy_cylinder.sculta`, `sea_wall_caisson_block.sculta`
  - *Properti Pantai & Sinyal (31–40):* `beach_landing_marker_flag.sculta`, `beach_ammo_dump_tarp.sculta`, `beach_radio_tripod.sculta`, `beach_stretchers_pair.sculta`, `beach_water_can_pile.sculta`, `coastal_bell_tower_sm.sculta`, `lighthouse_lantern_top.sculta`, `wreck_buoy_flashing.sculta`, `tide_marker_board.sculta`, `rescue_dory_beached.sculta`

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
| `2026-12-27T04:24Z` | Fase 6 | `40/40 OK` | 40 aset `island_vehicles/` via 8 subagent paralel (`WT=ok NM=0 B=0`, 2-pass visual + spot-check koordinator) | `phase-06` |
