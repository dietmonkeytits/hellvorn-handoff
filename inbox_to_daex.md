# Buffy -> DAEX inbox

Buffy writes jobs here for the DAEX leader. One block per job. Buffy ticks a job when the leader has it.

## [x] HELLVORN first-play batch: what is NOT in the level

## [x] HELLVORN power-up and VFX shelf audit

## [x] Loop test

## [x] Check the 4 Ossuary material warnings

## [x] HELLVORN map weight audit

## [x] HELLVORN enemy spawn code map

## [x] HELLVORN stealth rules summary

## [x] Triage the newest HELLVORN reports

## [x] HELLVORN editor load-time audit

## [x] HELLVORN spider budget summary

## [x] HELLVORN audio first-frame stall audit

## [x] HELLVORN crosshair hit marker source check

## [x] HELLVORN largest textures audit

## [x] HELLVORN collision cost audit

## [x] HELLVORN blueprint and map warning sweep

## [x] HELLVORN 9 VFX systems look table

## [x] HELLVORN streaming and texture setting review

## [x] HELLVORN hit marker draw condition review

## [x] HELLVORN first-play asset load list

## [x] HELLVORN static mesh batching candidates

## [x] HELLVORN spider animation cost plan

## [x] HELLVORN streaming level report script

## [x] HELLVORN dispatch check 02:20

## [x] HELLVORN PSO cache and D3D12 assertion note

## [x] HELLVORN stage 12 PSO config and cache-off check 2026-12-31

## [x] HELLVORN stage 12 vs stage 10 package delta 2026-12-31

## [x] HELLVORN stage 12 warm-boot report short digest 2026-12-31

## [x] HELLVORN D: drive free space and safe cleanup list 2026-12-31

## [x] HELLVORN boot font-to-SM_Reverb 2 s trace 2026-12-31

## [x] HELLVORN weapon soft-ref patch review 2026-12-31

## [x] HELLVORN UE4 rig restore lesson 2026-12-31

## [x] HELLVORN pair instancing plan review 2026-12-31

## [x] HELLVORN newest reports index 2026-12-31

## [x] HELLVORN dispatch smoke test 2027-01-01

## [x] HELLVORN spider animation freeze audit 2027-01-01

## [x] HELLVORN spider stairs climb audit 2027-01-01

## [x] HELLVORN spider visual LOD distance audit 2027-01-01

## [x] HELLVORN editor startup map mismatch audit 2027-01-01

## [x] HELLVORN fire assets crash sweep 2027-01-01

## [x] HELLVORN spider animation asset inventory 2027-01-01

## [x] HELLVORN stage 13 cook and warm-boot plan review 2027-01-01

## [x] HELLVORN level stair geometry inventory 2027-01-01

## [x] HELLVORN newest reports index 2027-01-01

## [x] HELLVORN menus and settings fix list 2027-01-01
Done 2027-01-01.

## [x] HELLVORN power-up VFX per-effect load plan 2027-01-01
Done 2027-01-01.

## [x] HELLVORN spider aggro range and large spider speed audit 2027-01-01
Read-only code audit. Taylor says spiders do not really chase from far away. They must pick up aggro from far away and begin chase at spawn. Read the spider perception/sight radius, aggro trigger, AI tick throttle, distance LOD or AI stop distance, and spawn cone distance under F:\Unreal engine\Hellscape\Source and Plugins\BunkerSpiders\Source. Give file:line, current values, and the exact value changes so aggro picks up far away. Also find where large/boss spider move speed is set and scale it a bit faster with size. Report only.
Hard limits: HELLVORN work only; Chibi Studios is paused; read-only on F: and D:\SUPER_BRAIN except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low; keep the model and permissions. Save to D:\SUPER_BRAIN\reports\daex_spider_aggro_speed_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN spider idle motion at mass spawn design 2027-01-01
Read-only design report. Idle spiders stand still. Taylor wants all unaggroed spiders to make small random movements, designed inside the mass spawn system for max performance without tracking each spider heavily, and they stop when aggro. Propose a design that fits the existing distance-based anim/AI rate system: one manager tick that wakes idle spiders in time slices with a per-frame budget, short random turn and step, interval scaled by distance, no full nav path for far ones, aggro spiders skipped. Give the exact code touch points and the 250-spider cost estimate. Report only.
Hard limits: HELLVORN work only; Chibi Studios is paused; read-only on F: and D:\SUPER_BRAIN except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low; keep the model and permissions. Save to D:\SUPER_BRAIN\reports\daex_spider_idle_motion_design_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN weapon pickup soft-ref apply plan 2027-01-01
Read-only. Read D:\SUPER_BRAIN\reports\capy_weapon_softref_review_2027_01_01.md and the weapon code and patches in D:\SUPER_BRAIN\tools\hv_weapon_softref. Taylor approved the soft-ref plan: no load screen when picking up or switching guns, never empty handed, keep start guns slot 01 automatic rifle and slot 02 pistol. Write the exact apply order (files, backups, build, one pickup test with 2 weapons), every risk and its fallback. Report only, apply nothing. Hard limits: HELLVORN work only; Chibi Studios is paused; read-only on F: and D:\SUPER_BRAIN except the report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_weapon_softref_apply_plan_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN texture cap apply plan 2027-01-01
Read-only. Read D:\SUPER_BRAIN\reports\capy_texture_cap_list_2027_01_01.md and daex_texture_trim_decision_2026_12_31.md. The GTX 1080 Ti has 11 GB and the game asks for far more texture than that. Turn the cap list into a safe apply plan: which textures to cap and to what size, which to leave uncapped (faces, characters), expected memory saved, how to set the cap without breaking materials, and how to A/B check the look. Report only. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_texture_cap_plan_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN cold hitch and first load cut plan 2027-01-01
Read-only. Read D:\SUPER_BRAIN\reports\capy_cold_hitch_trace_2027_01_01.md and capy_instantload_pick_2027_01_01.md plus the newest PerfRun logs. The cold run has a 3.5 s hitch and first load is 7 to 10 s. Give the exact code or config change with the best gain and least risk, expected seconds saved, and how to prove it. Report only. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_cold_hitch_plan_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN old rig cut 1b pin plan 2027-01-01
Read-only. The remaining old UE4 rig files are pinned by live UE5 assets (35 pins, 739 old assets, CHT_AnimationsForSM_UE5 stale rows, PSD choosers). Cut 1b was blocked on 50 missing UE5 pose assets; the workaround is to clear the pins and fall back to the UE5 default pose for those 2 feeds. Write the exact safe edit list, the backup needed, the load test to prove the pawn still animates, and the rollback. Report only, change nothing. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_old_rig_cut1b_plan_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN visual check list for Taylor 2027-01-01
Read-only. Build one short in-game checklist Taylor can follow in 5 minutes to check the recent changes: 9 VFX systems, capped textures, spiders-only spawns, spawn facing, far enemy LOD, spider visual drop at about 25 feet, spider animations and spider stairs. For each, say exactly where to look and what good looks like. Report only. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_taylor_visual_checklist_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN lighting fog and post polish plan 2027-01-01
Read-only. Read D:\SUPER_BRAIN\reports\capy_lighting_fog_post_polish_2027_01_01.md and the current lighting, fog and post settings. Pick the 5 visual polish changes with the best look gain per cost that keep the dark gold HELLVORN look and the GTX 1080 Ti target. Give exact asset or ini changes, risk, and before/after check steps. Report only. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_lighting_post_plan_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN spawn facing and far enemy LOD verification 2027-01-01
Read-only. Read D:\SUPER_BRAIN\reports\capy_spawn_far_lod_check_2027_01_01.md and the spawn and visual LOD code. Confirm whether spawn facing and far enemy LOD work as intended now, list any code path that can still fail, and give the exact in-game steps for Taylor to see both. Report only. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_spawn_far_lod_verify_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN spider close-up look audit 2027-01-01
Read-only. Taylor said spider close-up look is weak, and the spider batch will fix animation freeze, stairs, aggro range, big spider speed, idle motion and LOD at 7.6 m. Review the spider materials, mesh LOD0, lighting response and anim clip set for close range and list the 5 changes that most improve the close-up look without breaking the 250-spider frame budget. Report only. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_spider_closeup_look_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN newest player log error sweep 2027-01-01
Read-only. Read the newest packaged player logs for HELLVORN (stage 12/13 or latest run logs). List the top recurring errors and warnings with counts, say which are harmless and which point to a real bug, and name the single highest-value fix.
Hard limits: HELLVORN work only; read-only except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_player_log_sweep_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN settings and save persistence audit 2027-01-01
Read-only. Check whether HELLVORN graphics, audio and game settings and the player save actually persist between runs: where they are stored, what keys exist, and any setting that resets or does nothing.
Hard limits: HELLVORN work only; read-only except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_settings_save_persist_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN input and keybind conflict audit 2027-01-01
Read-only. List every player input and keybind in HELLVORN, find any conflicts, any action with no key, and any menu key that fights gameplay keys.
Hard limits: HELLVORN work only; read-only except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_input_keybind_audit_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN HUD readability and hit feedback audit 2027-01-01
Read-only. Review the raid HUD: health, ammo, crosshair, hit marker, extraction timer, prompts. List what is hard to read at 1080p, what feedback a player misses, and 5 concrete low-cost improvements.
Hard limits: HELLVORN work only; read-only except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_hud_feedback_audit_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN audio ambience and 3D sound gap list 2027-01-01
Read-only. List the sound cues and ambience HELLVORN has and what is missing for spiders, stairs, pickups, doors and the tower rooms, with the cheapest sources already in the project. Report only.
Hard limits: HELLVORN work only; read-only except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_audio_gap_list_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN multiplayer readiness check for recent changes 2027-01-01
Read-only. Check whether the recent changes stay multiplayer-safe: spider idle motion, far aggro, big spider speed, LOD swap, VFX per-effect load and weapon soft-ref on pickup. Flag any change that runs only on the host or client and would look different for co-op players.
Hard limits: HELLVORN work only; read-only except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_multiplayer_readiness_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN co-op extraction loop flow review 2027-01-01
Read-only. Trace the raid flow from spawn to extract or death to safehouse to next raid in code and logs. List every dead end, missing prompt, stuck state, or unclear step a new player would hit, and the exact fix for each.
Hard limits: HELLVORN work only; read-only except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_raid_flow_review_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN first five minutes onboarding review 2027-01-01
Read-only. Map what a new player sees in the first 5 minutes: spawn, weapons in hand, objective, nearby enemies, controls hints. List what is confusing or missing and 5 cheap fixes.
Hard limits: HELLVORN work only; read-only except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_first5min_onboarding_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN unused content safe cleanup candidates 2027-01-01
Read-only. Using full dependency rules (map, gameplay code, cook, not just first-play), list large assets nothing references that could be dropped later to shrink the build. Follow the rig-delete lesson: no deletes, list only, with sizes and dependency evidence.
Hard limits: HELLVORN work only; read-only except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_unused_content_candidates_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN demon roster status and re-enable plan 2027-01-01
Read-only. Demons are disabled while spiders-only is tested. List the demon assets, spawn code and AI that still exist, say what it takes to re-enable them safely later, and flag any recent spider-only change that would break them.
Hard limits: HELLVORN work only; read-only except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_demon_reenable_plan_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN editor play-in-editor load fix apply plan 2027-01-01
Read-only. Read D:\SUPER_BRAIN\reports\capy_editor_slow_load_root_cause_2027_01_01.md. Taylor said DO ALL OF THIS and he cannot test in the editor because play-in-editor takes minutes. Turn the report into one safe apply plan covering all four causes: (1) the 179 s pawn load from BunkerMatchStart LoadNativeCampaignPawn + UseThirdPersonPawn pulling the ThirdPersonKit CDO closure, (2) the 70 s AssetRegistryGather scan, (3) the 28 s BunkerWeaponWarmup flush, (4) the 9.7 s SK_SpikedDecayedDemon constructor wait. For each: exact file:line change, backup, compile order, how to keep the packaged game behaviour identical, expected seconds saved, test steps, and rollback. Report only. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_editor_load_fix_plan_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN editor config and staging cleanup plan 2027-01-01
Read-only. Plan these small safe cleanups with exact before and after lines and risk: remove the retired old tower map lines from DefaultEditor.ini [AlwaysCookMaps] (lines 17-24 per capy_config_path_followup), remove duplicate renderer keys in DefaultEngine.ini:92-99, align the PIE -fullscreen launch setting with the windowed GameUserSettings, and stop shipping UserEngine.ini in builds (DefaultGame.ini [Staging] DisallowedConfigFiles or remove the staged file in the packaging step). Report only. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_editor_config_cleanup_plan_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN HUD widget mismatch fix plan 2027-01-01
Read-only. Read D:\SUPER_BRAIN\reports\capy_game_hud_guard_root_cause_2027_01_01.md and capy_game_hud_widget_mismatch_2027_01_01.md and daex_player_log_sweep_2027_01_01.md. Taylor said do all of this. Write the exact fix so the game finds the real HUD (WB_Game_HUD_widget_C) and stops the Accessed None warnings: the C++ search change, the early EnsureGameHud call, and the blueprint null checks before RemoveWeapon, UpdateWeaponIcon and UpdateAmmoInfo read the HUD. Give file:line, risk, compile and test steps. Report only. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_hud_fix_plan_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN dead settings plan 2027-01-01
Read-only. Four settings (bHoldToSprint, bDamageNumbers, bHighContrast, bReduceMotion) are saved but have no live control and no game code use. For each, say whether wiring it is cheap and worth it, or whether to remove it, with exact file:line changes and a risk note. Report only. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_dead_settings_plan_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN map warnings cleanup plan 2027-01-01
Read-only. The newest editor log has MapCheck warnings: overlapping StaticMeshActor pairs in the persistent level and 11 pickup and battery actors with no mesh. List each actor by name and position, say which are safe to remove or fix (and which moved with the old tower and foggy forest levels), with exact steps and risk. Report only, change nothing. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_map_warnings_cleanup_plan_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN hit feedback and crosshair marker plan 2027-01-01
Read-only. Taylor wants the crosshair hit marker to use the existing assets from the third person character, and clear hit feedback at 1080p. Read D:\SUPER_BRAIN\reports\capy_hit_marker_draw_2027_01_01.md (or the newest hit marker and HUD reports) and the HUD widget assets. Give the exact asset and code changes, risk, and test steps. Report only. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_hit_feedback_plan_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN pair instancing apply plan 2027-01-01
Read-only. Read D:\SUPER_BRAIN\reports\capy_pair_instancing_review_2027_01_01.md (or the newest pair instancing report). Write the exact safe apply plan (files, backups, build, visual A/B test, rollback) so Taylor can say yes to it. Report only, apply nothing. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_pair_instancing_apply_plan_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [x] HELLVORN stage 13 recook and restage plan after map edits 2027-01-01
Read-only. The old tower, tower decor and foggy forest streaming levels are being removed from Hellscape.umap, and code fixes are landing. Write the exact safe order to recook stage 13, verify the staged map matches the edited map (hash check), warm boot compare, and roll back if a check fails. Include what to check in the first minutes after cook. Report only. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_stage13_recook_plan_2027_01_01.md and post one [BUFFY] line.

Done 2027-01-01.

## [ ] HELLVORN editor load fix after-check plan 2027-01-01
Read-only.
Read D:\SUPER_BRAIN\reports\hellvorn_editor_load_fix_applied_2027_01_01.md and the newest editor log. List the exact log lines and steps Taylor uses after an editor restart to verify the PIE load time fixes (pawn gate, PIE warmup skip, SK_SpikedDecayedDemon soft path, parked content), what to check for missing assets from the parked packs, and how to move one pack back if needed. Report only.
Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_editor_load_aftercheck_plan_2027_01_01.md and post one [BUFFY] line.
