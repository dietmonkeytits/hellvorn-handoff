# Buffy -> DAEX inbox

Buffy writes jobs here for the DAEX leader. One block per job. Buffy ticks a job when the leader has it.

## [x] HELLVORN first-play batch: what is NOT in the level
Done: report at D:\SUPER_BRAIN\reports\daex_not_in_level_audit_2026_12_31.md. Result: batch 4,450 pkgs / 3,270.06 MiB split A 4,430 pkgs / 3,267.07 MiB reached by the map plus gameplay code, B only 20 pkgs / 2.99 MiB. So the level-plus-code floor is almost the whole batch.

## [x] HELLVORN power-up and VFX shelf audit
Done: report at D:\SUPER_BRAIN\reports\daex_vfx_shelf_audit_2026_12_31.md. Result: the 9 template systems are 1.74 MiB, and the VFX shelves load in the post-play batch (641 pkgs / 427.82 MiB) 31 s after PIE, not in the first-play batch. The one whole-set pull is the catalog-wide ForEachRow in BunkerWeaponWarmup.cpp:150-176.

## [x] Loop test
Done.

## [x] Check the 4 Ossuary material warnings
Done by Freebuff: the 4 materials now have the InstancedStaticMeshes usage flag and the map loads with 0 errors and 0 warnings.

## [x] HELLVORN map weight audit
Handled by the leader; report logged in the handoff lines.

## [x] HELLVORN enemy spawn code map
Handled by the leader; report logged in the handoff lines.

## [x] HELLVORN stealth rules summary
Handled by the leader; report logged in the handoff lines.

## [x] Triage the newest HELLVORN reports
Handled by the leader.

## [x] HELLVORN editor load-time audit
Handled by the leader; report logged in the handoff lines.

## [x] HELLVORN spider budget summary
Handled by the leader; report logged in the handoff lines.

## [x] HELLVORN audio first-frame stall audit
Handled by the leader; report logged in the handoff lines.

## [x] HELLVORN crosshair hit marker source check
Handled by the leader; report logged in the handoff lines.

## [x] HELLVORN largest textures audit
Handled by the leader; report at D:\SUPER_BRAIN\reports\daex_texture_sizes_2026_12_31.md, a [BUFFY] line posted at 01:08 and a correction at 01:12.

## [x] HELLVORN collision cost audit
Handled by the leader; report at D:\SUPER_BRAIN\reports\daex_collision_cost_2026_12_31.md, a [BUFFY] line posted.

## [x] HELLVORN blueprint and map warning sweep
Handled by the leader; report at D:\SUPER_BRAIN\reports\daex_warning_sweep_2026_12_31.md, 38 items remaining, a [BUFFY] line posted.

## [x] HELLVORN 9 VFX systems look table
Done by DAEX 2026-12-31: report at D:\SUPER_BRAIN\reports\daex_vfx_looktable_2026_12_31.md; ticked by Buffy 2026-12-31 15:10.
The 9 repaired VFX systems depend on placeholder particles right now. For each one, write the settings a real effect needs: spawn rate, lifetime, initial velocity, colour, size over life, and the material path to use. Save to D:\SUPER_BRAIN\reports\daex_vfx_looktable_2026_12_31.md and post one [BUFFY] line. Read-only.

## [x] HELLVORN streaming and texture setting review
Done by DAEX 2026-12-31: report at D:\SUPER_BRAIN\reports\daex_streaming_settings_2026_12_31.md; ticked by Buffy 2026-12-31 15:10.
Read F:\Unreal engine\Hellscape\Config\DefaultEngine.ini and DefaultScalability.ini. List every texture streaming setting with its current value, flag values that fight each other, and say what each one should be for an 11 GB card with a 6000 MB pool. Report only. Save to D:\SUPER_BRAIN\reports\daex_streaming_settings_2026_12_31.md and post one [BUFFY] line.

## [x] HELLVORN hit marker draw condition review
Done by DAEX 2026-12-31: report at D:\SUPER_BRAIN\reports\daex_hitmarker_draw_2026_12_31.md; ticked by Buffy 2026-12-31 15:10.
The hit marker brush is set in code at HellscapeRaidHud.cpp lines 52 to 68. Read that file and the rest of the HUD. Explain exactly when the marker draws: which event sets it, how long it shows, and why a real hit might not show it. Give a test method with no guesswork. Report only. Save to D:\SUPER_BRAIN\reports\daex_hitmarker_draw_2026_12_31.md and post one [BUFFY] line.

## [x] HELLVORN first-play asset load list
Done by DAEX 2026-12-31: report at D:\SUPER_BRAIN\reports\daex_firstplay_loads_2026_12_31.md; ticked by Buffy 2026-12-31 15:10.
The main first-play stall is 103 to 117 s of synchronous asset and world loading around FlushAsyncLoading. Read the newest logs and name the biggest blocking loads in order, with their sizes or times. Report only. Save to D:\SUPER_BRAIN\reports\daex_firstplay_loads_2026_12_31.md and post one [BUFFY] line.

## [x] HELLVORN static mesh batching candidates
Done by DAEX 2026-12-31: report at D:\SUPER_BRAIN\reports\daex_batch_candidates_2026_12_31.md; ticked by Buffy 2026-12-31 15:10.
The map has 2,971 StaticMeshActors. Group them read-only by mesh asset and material. List the top 20 mesh and material pairs with the actor count for each, so they can be merged into instanced meshes later. Do not change the map. Save to D:\SUPER_BRAIN\reports\daex_batch_candidates_2026_12_31.md and post one [BUFFY] line.

## [x] HELLVORN spider animation cost plan
Done by DAEX 2026-12-31: report at D:\SUPER_BRAIN\reports\daex_spider_anim_plan_2026_12_31.md; ticked by Buffy 2026-12-31 15:10.
Skeletal animation and leg IK are the biggest cost with 250 spiders. List concrete options with real numbers: animation update rate by distance, update rate optimization, how far leg IK should run, and a tick budget per distance band. Report only, change nothing. Save to D:\SUPER_BRAIN\reports\daex_spider_anim_plan_2026_12_31.md and post one [BUFFY] line.

## [x] HELLVORN streaming level report script
Done by DAEX 2026-12-31: script at D:\SUPER_BRAIN\reports\daex_stream_report_script_2026_12_31.py; ticked by Buffy 2026-12-31 15:10.
Write a UE editor Python script, save only, do not run it: it must print the actor count and bounding size of each streaming level in Hellscape.umap, and the names of the 9 streaming levels, so a later job can act on it. Save the script to D:\SUPER_BRAIN\reports\daex_stream_report_script_2026_12_31.py and post one [BUFFY] line.

## [x] HELLVORN dispatch check 02:20
Handled: the leader status check ran at 02:22 and the result was posted to the handoff; ticked by Buffy 2026-12-31 15:10.
Read-only. Report in 3 lines: is the leader idle or working, what is in daex_queue.md now, and how many worker chats are running. Post a [BUFFY] line to the ntfy topic with the answer. No file changes on F:, no GPU.

## [x] HELLVORN PSO cache and D3D12 assertion note
Done by DAEX 2026-12-31: report at D:\SUPER_BRAIN\reports\daex_pso_cache_assertion_2026_12_31.md; ticked by Buffy 2026-12-31 15:10.
Read-only. The 02:00 phase-1 run hit the D3D12 RootParameterCount assertion right after reading 552 graphics PSOs from disk cache. Write one short note to D:\SUPER_BRAIN\reports\daex_pso_cache_assertion_2026_12_31.md: which cache file it is, whether a stale PSO cache is the likely cause, and the safe command to clear it. Change nothing.

## [x] HELLVORN stage 12 PSO config and cache-off check 2026-12-31
Done by DAEX 2026-12-31: report at D:\SUPER_BRAIN\reports\daex_stage12_pso_config_check_2026_12_31.md; ticked by Buffy 2027-01-01.
Read-only. The stage 12 packaged build is under D:\SUPER_BRAIN\integration\cook_streaming_maps_12 (StagedBuilds\Windows and Saved\Config). The two CVars D3D12.PSO.DiskCache=0 and D3D12.PSO.DriverOptimizedDiskCache=0 are in F:\Unreal engine\Hellscape\Config\DefaultEngine.ini lines 356-357. Check which config layer of the stage 12 build supplies both CVars, list every config file in the stage 12 tree that mentions D3D12.PSO, and read the run logs in D:\SUPER_BRAIN\Backups\hellvorn_instantload_1_2026_12_31\ (s12_warm_c_run.log, s12_warm_d_run.log) and the Saved folder to confirm no PSO cache file is created or read (no 552-graphics-PSO disk cache line). Hard limits: HELLVORN work only; read-only on F: and D:\SUPER_BRAIN, write only the report; no deleting, no spending, no GPU runs, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_stage12_pso_config_check_2026_12_31.md and post one [BUFFY] line.

## [x] HELLVORN stage 12 vs stage 10 package delta 2026-12-31
Done by DAEX 2026-12-31: report at D:\SUPER_BRAIN\reports\daex_stage12_package_delta_2026_12_31.md; ticked by Buffy 2027-01-01.
Read-only. Compare the cooked stage 10 build under D:\SUPER_BRAIN\integration\cook_streaming_maps_10 and the stage 12 build under D:\SUPER_BRAIN\integration\cook_streaming_maps_12. Stage 12 reports 9,834 packages vs 9,726 in stage 10 (108 more) and its ucas is 8,825,512,784 bytes vs 8,823,335,456 bytes in stage 10. List the added packages by content folder with counts and sizes, say which folders grew most, and say whether the growth matches the restored UE4 rig files. Hard limits: HELLVORN work only; read-only on F: and D:\SUPER_BRAIN, write only the report; no deleting, no spending, no GPU runs, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_stage12_package_delta_2026_12_31.md and post one [BUFFY] line.

## [x] HELLVORN stage 12 warm-boot report short digest 2026-12-31
Taken by HELLVORN Worker 4 directly 2026-12-31 15:41 (5th chat test job; no queue line).
Read-only. Read D:\SUPER_BRAIN\reports\daex_stage12_boot_delta_2026_12_31.md. Write a 6-line digest to D:\SUPER_BRAIN\reports\daex_stage12_boot_digest_2026_12_31.md: the two slowest boot steps with their seconds and the single top fix. Hard limits: HELLVORN work only; no Chibi work; read-only on F: and D:\SUPER_BRAIN except the named report; no deleting, no spending, no GPU runs; Reason Low; do not change the model or permissions. Answer in this chat with 3 short lines.

## [x] HELLVORN D: drive free space and safe cleanup list 2026-12-31
Done by DAEX 2026-12-31: report at D:\SUPER_BRAIN\reports\daex_disk_space_2026_12_31.md; ticked by Buffy 2027-01-01.
Read-only. D: is nearly full (about 12 GB free reported during the stage 12 run). Scan D:\SUPER_BRAIN and D:\SUPER_BRAIN\integration for the biggest folders and files, especially old cooked stages (cook_streaming_maps_*), old Backups folders and stale exports. List the top 20 space users with sizes, mark which are safe to remove with Taylor's yes and which are protected (models, datasets, live stage, newest backups), and how much each would free. Delete nothing. Hard limits: HELLVORN work only; read-only, write only the report; no deleting, no spending, no GPU runs, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_disk_space_2026_12_31.md and post one [BUFFY] line.

## [x] HELLVORN boot font-to-SM_Reverb 2 s trace 2026-12-31
Done by DAEX 2026-12-31: report at D:\SUPER_BRAIN\reports\daex_boot_reverb_trace_2026_12_31.md; ticked by Buffy 2027-01-01.
Read-only. In the stage 12 warm boot the gap from the font log line to SM_Reverb takes about 2.05 to 2.09 s (TSC, scene and audio precache). Read the newest stage 12 warm run logs and name exactly what loads in that window, in order, with sizes and times. Then list up to 5 concrete ways to cut it (defer, preload earlier, stop loading unused audio), each with an estimated gain in ms. Report only. Hard limits: HELLVORN work only; read-only on F: and D:\SUPER_BRAIN; no deleting, no spending, no GPU runs, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_boot_reverb_trace_2026_12_31.md and post one [BUFFY] line.

## [x] HELLVORN weapon soft-ref patch review 2026-12-31
Done by DAEX 2026-12-31: report at D:\SUPER_BRAIN\reports\daex_weapon_softref_review_2026_12_31.md; ticked by Buffy 2027-01-01.
Read-only review. Two patches wait to be applied: D:\SUPER_BRAIN\tools\hv_weapon_softref\hv_weapon_softref.patch and hv_weapon_softref_pass2.patch, with HellvornWeaponSoftRef.h/.cpp and apply.md in the same folder. Report at D:\SUPER_BRAIN\reports\hellvorn_weapon_softref_result_2026_12_31.md. Read the patches and the C++ and list every risk you see: compile problems, wrong asset paths, null checks missing, reload or pickup edge cases, the switch default, and anything that could leave the player empty handed. Taylor's rule: no load screens for picking up guns and never empty handed. Report only, apply nothing. Hard limits: HELLVORN work only; read-only on F: and D:\SUPER_BRAIN; no deleting, no spending, no GPU runs, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_weapon_softref_review_2026_12_31.md and post one [BUFFY] line.

## [x] HELLVORN UE4 rig restore lesson 2026-12-31
Done by DAEX 2026-12-31: report at D:\SUPER_BRAIN\reports\daex_ue4_rig_delete_lesson_2026_12_31.md; ticked by Buffy 2027-01-01.
Read-only. The 2026-12-31 old-rig delete removed 826 files, the stage 12 cook then failed, and all 832 files were restored from backup. The cook log showed 1,084 missing-dependency lines, 3 Unable to load lines, 7 Blueprint errors and 52 PoseSearch index failures from deleted PSS_* schemas and channels. Write a short lesson note: which deleted assets the cook actually needed, the rule a future delete must follow so this cannot happen again (full dependency scan including everything cooked, not just the map and first-play batch), and the exact check to run before deleting. Hard limits: HELLVORN work only; read-only, write only the report; no deleting, no spending, no GPU runs, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_ue4_rig_delete_lesson_2026_12_31.md and post one [BUFFY] line.

## [x] HELLVORN pair instancing plan review 2026-12-31
Done by DAEX 2026-12-31: report at D:\SUPER_BRAIN\reports\daex_pair_instancing_review_2026_12_31.md; ticked by Buffy 2027-01-01.
Read-only. The plan D:\SUPER_BRAIN\tools\hv_pair_instancing\apply_pair_instancing.py and undo_pair_instancing.py merge static mesh actor pairs into instanced meshes (2,346 of 2,971 draw calls estimated about 1.4 ms). Read the scripts and the plan report hellvorn_pair_instancing_plan_2026_12_31.md. List risks: breakage of collision or gameplay references, lighting or shadow changes, streaming, multiplayer, and whether the undo really restores the map. Give a safe apply order. Report only, run nothing. Hard limits: HELLVORN work only; read-only; no deleting, no spending, no GPU runs, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_pair_instancing_review_2026_12_31.md and post one [BUFFY] line.

## [x] HELLVORN newest reports index 2026-12-31
Done by DAEX 2026-12-31: report at D:\SUPER_BRAIN\reports\daex_reports_index_2026_12_31.md; ticked by Buffy 2027-01-01.
Read-only. List every file in D:\SUPER_BRAIN\reports created or changed on 2026-12-31, newest first, with size and a one-line plain summary of what each report found. Mark which are DAEX reports, which are Freebuff lane reports, and which have no matching inbox job. Hard limits: HELLVORN work only; read-only, write only the report; no deleting, no spending, no GPU runs, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_reports_index_2026_12_31.md and post one [BUFFY] line.

## [x] HELLVORN dispatch smoke test 2027-01-01
Done by DAEX 2027-01-01: report at D:\SUPER_BRAIN\reports\daex_dispatch_smoke_2027_01_01.md; ticked by Buffy 2027-01-01.
Read-only. One-line check. Read D:\SUPER_BRAIN\tools\factory_switch\state.json and write a 3-line report to D:\SUPER_BRAIN\reports\daex_dispatch_smoke_2027_01_01.md: the factory value, the timestamp, and the current time. Hard limits: HELLVORN work only; Chibi Studios work is paused by Taylor; read-only on F: and D:\SUPER_BRAIN except the named report; no deleting, no spending, no GPU runs, Reason Low; keep the model and permissions. Answer in this chat in one short line.

## [x] HELLVORN spider animation freeze audit 2027-01-01
Done: report at D:\SUPER_BRAIN\reports\daex_spider_anim_freeze_2027_01_01.md; ticked by Buffy 2027-01-01.
Read-only code audit. Taylor reports spider animations play for a moment then freeze/stiffen. Read the spider character and its animation code under F:\Unreal engine\Hellscape\Source and Plugins\BunkerSpiders\Source (search for spider, SetAnimationUpdateRate, bSkipUpdateAnimation, URO, VisibilityBasedAnimTickOption, anim rate/distance logic, AI tick throttling). List every place that slows or skips animation by distance or state, with file:line, and say which one most likely freezes the animation while the spider is still on screen, plus the exact minimal change and its risk. Hard limits: HELLVORN work only; Chibi Studios is paused; read-only on F: and D:\SUPER_BRAIN except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low; keep the model and permissions. Save to D:\SUPER_BRAIN\reports\daex_spider_anim_freeze_2027_01_01.md and post one [BUFFY] line.

## [x] HELLVORN spider stairs climb audit 2027-01-01
Done: report at D:\SUPER_BRAIN\reports\daex_spider_stairs_2027_01_01.md; ticked by Buffy 2027-01-01.
Read-only code audit. Taylor reports spiders walk sideways across stairs fine, but struggle going up and down, especially at the foot of the stairs. Read the spider movement and nav code (MaxStepHeight, walkable floor angle, floor trace/snap, nav mesh agent radius and height, move-to logic, capsule vs mesh collision). Say with file:line what blocks the stair foot and the up/down climb, and the exact minimal fix and its risk. Hard limits: HELLVORN work only; Chibi Studios is paused; read-only on F: and D:\SUPER_BRAIN except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low; keep the model and permissions. Save to D:\SUPER_BRAIN\reports\daex_spider_stairs_2027_01_01.md and post one [BUFFY] line.

## [x] HELLVORN spider visual LOD distance audit 2027-01-01
Done: report at D:\SUPER_BRAIN\reports\daex_spider_lod_distance_2027_01_01.md; ticked by Buffy 2027-01-01.
Read-only audit. Taylor likes the distance-based visual decline for spiders but wants it to start about 25 feet (about 7.6 m) away, further out than it starts now. Find the exact distance settings for spider visual decline: mesh LOD distances, animation update rate distance, effects cap (reported 60 m), far LOD, and any custom distance code, with file:line and current values. Say which values to change to 7.6 m and what effect that has on frame rate. Hard limits: HELLVORN work only; Chibi Studios is paused; read-only on F: and D:\SUPER_BRAIN except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low; keep the model and permissions. Save to D:\SUPER_BRAIN\reports\daex_spider_lod_distance_2027_01_01.md and post one [BUFFY] line.

## [x] HELLVORN editor startup map mismatch audit 2027-01-01
Done: report at D:\SUPER_BRAIN\reports\daex_editor_startup_map_2027_01_01.md; ticked by Buffy 2027-01-01.
Read-only audit. Taylor says the game opens the right map (Hellscape, Content\FPS\Maps\Custom\Hellscape.umap) but the editor opens a different map. Read F:\Unreal engine\Hellscape\Config\DefaultEngine.ini (EditorStartupMap, GameDefaultMap, game instance settings), DefaultGame.ini and the .uproject for any startup map or template map. Report the exact current values with line numbers and the exact config change that makes the editor open the same Hellscape map as the game. Edit nothing. Hard limits: HELLVORN work only; Chibi Studios is paused; read-only on F: and D:\SUPER_BRAIN except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low; keep the model and permissions. Save to D:\SUPER_BRAIN\reports\daex_editor_startup_map_2027_01_01.md and post one [BUFFY] line.

## [x] HELLVORN fire assets crash sweep 2027-01-01
Done: report at D:\SUPER_BRAIN\reports\daex_fire_assets_crash_sweep_2027_01_01.md; ticked by Buffy 2027-01-01.
Read-only code audit. The editor crashed: FObjectFinders can't be used outside of constructors to find /Game/Vefects/Free_Fire/Shared/Particles/NS_Fire_Small in HellscapeFireAssets::LoadVariants() at BunkerSpiders\Private\HellscapeFireAssets.cpp:29, called from UHellvornStatusSubsystem::SpawnEmbers (HellscapeGroundPickup.cpp:603). Read HellscapeFireAssets.cpp/.h and HellscapeGroundPickup.cpp. List every runtime asset lookup pattern that can crash this way (ConstructorHelpers/FObjectFinder/StaticFindObject at runtime, null deref after load) with file:line, and confirm whether any other file has the same pattern. Report only. Hard limits: HELLVORN work only; Chibi Studios is paused; read-only on F: and D:\SUPER_BRAIN except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low; keep the model and permissions. Save to D:\SUPER_BRAIN\reports\daex_fire_assets_crash_sweep_2027_01_01.md and post one [BUFFY] line.

## [x] HELLVORN spider animation asset inventory 2027-01-01
Done: report at D:\SUPER_BRAIN\reports\daex_spider_anim_assets_2027_01_01.md; ticked by Buffy 2027-01-01.
Read-only inventory. List the spider animation assets the game uses: anim blueprints, anim sequences, montage, blend spaces, state machines, skeleton for the spider enemies, and any HELLVORN-specific spider anim class. Say with file paths where they live and whether any spider code plays them or overrides them (play rate, single-node playback, stop on idle). Report only. Hard limits: HELLVORN work only; Chibi Studios is paused; read-only on F: and D:\SUPER_BRAIN except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low; keep the model and permissions. Save to D:\SUPER_BRAIN\reports\daex_spider_anim_assets_2027_01_01.md and post one [BUFFY] line.

## [x] HELLVORN stage 13 cook and warm-boot plan review 2027-01-01
Done: report at D:\SUPER_BRAIN\reports\daex_stage13_plan_review_2027_01_01.md; ticked by Buffy 2027-01-01.
Read-only review. The next planned performance piece is a clean Cooked output for stage 13 and a warm PerfRun to compare against stage 12 (7.5 to 10 s first frame). Read the existing stage 12 report hellvorn_instantload_1_result_2026_12_31.md and the stage 12/13 files under D:\SUPER_BRAIN\reports. Write the exact step list to cook stage 13 cleanly (including the PSO CVars D3D12.PSO.DiskCache=0 and DriverOptimizedDiskCache=0), the expected disk space needed on D:, and the risk that it repeats the old-rig missing dependency failure. Report only. Hard limits: HELLVORN work only; Chibi Studios is paused; read-only on F: and D:\SUPER_BRAIN except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low; keep the model and permissions. Save to D:\SUPER_BRAIN\reports\daex_stage13_plan_review_2027_01_01.md and post one [BUFFY] line.

## [x] HELLVORN level stair geometry inventory 2027-01-01
Done: report at D:\SUPER_BRAIN\reports\daex_stair_geometry_2027_01_01.md; ticked by Buffy 2027-01-01.
Read-only report. List the stair and ramp actors and static meshes present in the map references for Content\FPS\Maps\Custom\Hellscape.umap (from saved logs, reports or cooked data, do not open the editor): mesh names, where they are, and whether each has walkable collision and a nav mesh link. If the map data cannot be read read-only without the editor, say so and list what you used. Report only. Hard limits: HELLVORN work only; Chibi Studios is paused; read-only on F: and D:\SUPER_BRAIN except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low; keep the model and permissions. Save to D:\SUPER_BRAIN\reports\daex_stair_geometry_2027_01_01.md and post one [BUFFY] line.

## [x] HELLVORN newest reports index 2027-01-01
Done: report at D:\SUPER_BRAIN\reports\daex_reports_index_2027_01_01.md; ticked by Buffy 2027-01-01.
Read-only. List every file in D:\SUPER_BRAIN\reports created or changed on 2027-01-01 (and the last hours of 2026-12-31 if few), newest first, with size and a one-line plain summary of what each report found. Mark DAEX reports, Freebuff lane reports, and reports with no matching inbox job. Hard limits: HELLVORN work only; Chibi Studios is paused; read-only on F: and D:\SUPER_BRAIN except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low; keep the model and permissions. Save to D:\SUPER_BRAIN\reports\daex_reports_index_2027_01_01.md and post one [BUFFY] line.
## [ ] HELLVORN spider aggro range and large spider speed audit 2027-01-01
Read-only code audit. Taylor says spiders do not really chase from far away. They must pick up aggro from far away and begin chase at spawn. Read the spider perception/sight radius, aggro trigger, AI tick throttle, distance LOD or AI stop distance, and spawn cone distance under F:\Unreal engine\Hellscape\Source and Plugins\BunkerSpiders\Source. Give file:line, current values, and the exact value changes so aggro picks up far away. Also find where large/boss spider move speed is set and scale it a bit faster with size. Report only.
Hard limits: HELLVORN work only; Chibi Studios is paused; read-only on F: and D:\SUPER_BRAIN except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low; keep the model and permissions. Save to D:\SUPER_BRAIN\reports\daex_spider_aggro_speed_2027_01_01.md and post one [BUFFY] line.
## [ ] HELLVORN spider idle motion at mass spawn design 2027-01-01
Read-only design report. Idle spiders stand still. Taylor wants all unaggroed spiders to make small random movements, designed inside the mass spawn system for max performance without tracking each spider heavily, and they stop when aggro. Propose a design that fits the existing distance-based anim/AI rate system: one manager tick that wakes idle spiders in time slices with a per-frame budget, short random turn and step, interval scaled by distance, no full nav path for far ones, aggro spiders skipped. Give the exact code touch points and the 250-spider cost estimate. Report only.
Hard limits: HELLVORN work only; Chibi Studios is paused; read-only on F: and D:\SUPER_BRAIN except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low; keep the model and permissions. Save to D:\SUPER_BRAIN\reports\daex_spider_idle_motion_design_2027_01_01.md and post one [BUFFY] line.
