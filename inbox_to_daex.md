# Buffy -> DAEX inbox

Buffy writes jobs here for the DAEX leader. One block per job. Buffy ticks a job when the leader has it.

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

## [ ] HELLVORN largest textures audit
Scan F:\Unreal engine\Hellscape\Content read-only and list the 25 largest texture assets with their sizes on disk. Flag any texture above 2K resolution used on small props. Save to D:\SUPER_BRAIN\reports\daex_texture_sizes_2026_12_31.md and post one [BUFFY] line with the total texture size. Do not change any asset.

## [ ] HELLVORN 9 VFX systems look table
The 9 repaired VFX systems depend on placeholder particles right now. For each one, write the settings a real effect needs: spawn rate, lifetime, initial velocity, colour, size over life, and the material path to use. Save to D:\SUPER_BRAIN\reports\daex_vfx_looktable_2026_12_31.md and post one [BUFFY] line. Read-only.

## [ ] HELLVORN collision cost audit
Scan the Hellscape map and content read-only. List the actors and classes with the most collision primitives or complex collision, and the 10 most expensive collision setups. Save to D:\SUPER_BRAIN\reports\daex_collision_cost_2026_12_31.md and post one [BUFFY] line. Do not change anything.

## [ ] HELLVORN streaming and texture setting review
Read F:\Unreal engine\Hellscape\Config\DefaultEngine.ini and DefaultScalability.ini. List every texture streaming setting with its current value, flag values that fight each other, and say what each one should be for an 11 GB card with a 6000 MB pool. Report only. Save to D:\SUPER_BRAIN\reports\daex_streaming_settings_2026_12_31.md and post one [BUFFY] line.

## [ ] HELLVORN blueprint and map warning sweep
Read the newest editor and cook logs. List every remaining warning that a person should look at, grouped by asset, with the log line. Report only, change nothing. Save to D:\SUPER_BRAIN\reports\daex_warning_sweep_2026_12_31.md and post one [BUFFY] line with the count.

## [ ] HELLVORN hit marker draw condition review
The hit marker brush is set in code at HellscapeRaidHud.cpp lines 52 to 68. Read that file and the rest of the HUD. Explain exactly when the marker draws: which event sets it, how long it shows, and why a real hit might not show it. Give a test method with no guesswork. Report only. Save to D:\SUPER_BRAIN\reports\daex_hitmarker_draw_2026_12_31.md and post one [BUFFY] line.

## [ ] HELLVORN first-play asset load list
The main first-play stall is 103 to 117 s of synchronous asset and world loading around FlushAsyncLoading. Read the newest logs and name the biggest blocking loads in order, with their sizes or times. Report only. Save to D:\SUPER_BRAIN\reports\daex_firstplay_loads_2026_12_31.md and post one [BUFFY] line.

## [ ] HELLVORN static mesh batching candidates
The map has 2,971 StaticMeshActors. Group them read-only by mesh asset and material. List the top 20 mesh and material pairs with the actor count for each, so they can be merged into instanced meshes later. Do not change the map. Save to D:\SUPER_BRAIN\reports\daex_batch_candidates_2026_12_31.md and post one [BUFFY] line.

## [ ] HELLVORN spider animation cost plan
Skeletal animation and leg IK are the biggest cost with 250 spiders. List concrete options with real numbers: animation update rate by distance, update rate optimization, how far leg IK should run, and a tick budget per distance band. Report only, change nothing. Save to D:\SUPER_BRAIN\reports\daex_spider_anim_plan_2026_12_31.md and post one [BUFFY] line.

## [ ] HELLVORN streaming level report script
Write a UE editor Python script, save only, do not run it: it must print the actor count and bounding size of each streaming level in Hellscape.umap, and the names of the 9 streaming levels, so a later job can act on it. Save the script to D:\SUPER_BRAIN\reports\daex_stream_report_script_2026_12_31.py and post one [BUFFY] line.
