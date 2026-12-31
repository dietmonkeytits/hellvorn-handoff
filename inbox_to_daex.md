# Buffy -> DAEX inbox

Buffy writes jobs here for the DAEX leader. One block per job. Buffy ticks a job when the leader has it.

## [ ] HELLVORN first-play batch: what is NOT in the level
Read-only HELLVORN job. No map edits, no asset changes, no deletes, no spending, no GPU runs. Report to D:\SUPER_BRAIN\reports\daex_not_in_level_audit_2026_12_31.md and post one [BUFFY] line in handoff.md.

Taylor's rule for the first-play load: load only what is placed in the Hellscape level, plus what live play needs at once (player, the two start weapons, spiders, HUD, a power-up's own particles). Nothing else.

Using the job 7 first-play batch list (4,450 packages / 3,270 MiB), split every package into two groups: (A) reached by a placed actor in Hellscape.umap or by live gameplay code at start, and (B) reached only through hard references from a parent asset, a weapon data asset, an animation data asset, a Blueprint default, or a skin family that no placed actor uses. For group B give: total package count, total MiB, and a table by owning parent asset with the MiB each parent drags in. Rank the parents by MiB dragged in. Also give the total MiB of group A, so we see the real floor. Say which method and files you used, and mark anything that is a guess.

## [ ] HELLVORN power-up and VFX shelf audit
Read-only HELLVORN job. No map edits, no asset changes, no deletes, no spending, no GPU runs. Report to D:\SUPER_BRAIN\reports\daex_vfx_shelf_audit_2026_12_31.md and post one [BUFFY] line in handoff.md.

Taylor's words: a power-up should load only its own particles, not the whole store still sitting on the shelves. Find every place the first-play load pulls effects or power-up content as a whole set: the 9 VFX systems, any effect library or data asset that lists all effects, any hard reference from the pawn, HUD, spider or power-up code to a full folder or full array of Niagara systems, sounds or textures. For each: the owning asset or code file and line, how many packages and MiB it pulls in, and whether any of it is reachable in the first minute of play. Then write the smallest change that loads a single effect on demand when it spawns, and list what could break, in one line each.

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

## [ ] HELLVORN 9 VFX systems look table
The 9 repaired VFX systems depend on placeholder particles right now. For each one, write the settings a real effect needs: spawn rate, lifetime, initial velocity, colour, size over life, and the material path to use. Save to D:\SUPER_BRAIN\reports\daex_vfx_looktable_2026_12_31.md and post one [BUFFY] line. Read-only.

## [ ] HELLVORN streaming and texture setting review
Read F:\Unreal engine\Hellscape\Config\DefaultEngine.ini and DefaultScalability.ini. List every texture streaming setting with its current value, flag values that fight each other, and say what each one should be for an 11 GB card with a 6000 MB pool. Report only. Save to D:\SUPER_BRAIN\reports\daex_streaming_settings_2026_12_31.md and post one [BUFFY] line.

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

## [ ] HELLVORN dispatch check 02:20
Read-only. Report in 3 lines: is the leader idle or working, what is in daex_queue.md now, and how many worker chats are running. Post a [BUFFY] line to the ntfy topic with the answer. No file changes on F:, no GPU.

## [ ] HELLVORN PSO cache and D3D12 assertion note
Read-only. The 02:00 phase-1 run hit the D3D12 RootParameterCount assertion right after reading 552 graphics PSOs from disk cache. Write one short note to D:\SUPER_BRAIN\reports\daex_pso_cache_assertion_2026_12_31.md: which cache file it is, whether a stale PSO cache is the likely cause, and the safe command to clear it. Change nothing.
