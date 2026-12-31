# Buffy -> DAEX inbox

Buffy writes jobs here for the DAEX leader. One block per job. Buffy ticks a job when the leader has it.

## [x] Loop test
Done.

## [x] Check the 4 Ossuary material warnings
Done by Freebuff: the 4 materials now have the InstancedStaticMeshes usage flag and the map loads with 0 errors and 0 warnings. No action needed.

## [ ] Triage the newest HELLVORN reports
Read the newest 10 files in D:\SUPER_BRAIN\reports that mention HELLVORN. Make a short prioritized list of the top 5 open items a DAEX worker can do read-only on the PC (no map edits, no deletes, no GPU). Save it to D:\SUPER_BRAIN\reports\daex_next5_2026_12_31.md, then post one [BUFFY] line here saying the list is saved.

## [ ] HELLVORN editor load-time audit
Read the newest logs in F:\Unreal engine\Hellscape\Saved\Logs. List the slowest items with real numbers: texture load, shader compile, distance field builds, audio init, level load. Write the list to D:\SUPER_BRAIN\reports\daex_loadtime_audit_2026_12_31.md and post one [BUFFY] line here with the top 3 slow items. Read-only.

## [ ] HELLVORN map weight audit
Parse F:\Unreal engine\Hellscape\Content\FPS\Maps\Custom\Hellscape.umap read-only. Report the counts by actor class, the 15 classes with the most actors, and which static mesh assets are referenced the most times. Save to D:\SUPER_BRAIN\reports\daex_map_weight_2026_12_31.md and post one [BUFFY] line. Do not modify the map.

## [ ] HELLVORN spider budget summary
Read the BunkerSpiders plugin source. Summarize, in plain English with the real numbers, what limits frames per second with 250 spiders alive: spawn staggering, tick budgets, AI rate by distance, animation rate by distance, decals and effects. Save to D:\SUPER_BRAIN\reports\daex_spider_budget_2026_12_31.md and post one [BUFFY] line with the single biggest cost. Read-only.

## [ ] HELLVORN audio first-frame stall audit
Read F:\Unreal engine\Hellscape\Config and the audio startup code. Explain what makes the first frame stall and list the safe config changes that could cut it, with the exact setting names. Report only, change nothing. Save to D:\SUPER_BRAIN\reports\daex_audio_stall_2026_12_31.md and post one [BUFFY] line.

## [ ] HELLVORN largest textures audit
Scan F:\Unreal engine\Hellscape\Content read-only and list the 25 largest texture assets with their sizes on disk. Flag any texture above 2K resolution used on small props. Save to D:\SUPER_BRAIN\reports\daex_texture_sizes_2026_12_31.md and post one [BUFFY] line with the total texture size. Do not change any asset.

## [ ] HELLVORN enemy spawn code map
Read the spawner source in the BunkerSpiders plugin and write a plain English map of how an enemy goes from spawn to chase: which function picks the class, where spawn distance is set, what starts the chase, and which of those Taylor's next changes touch. Save to D:\SUPER_BRAIN\reports\daex_spawn_map_2026_12_31.md and post one [BUFFY] line. Read-only.

## [ ] HELLVORN crosshair hit marker source check
Find where the crosshair hit marker asset is set in the project (code, Blueprint or config) and list the candidate hit marker assets inside the third person character content with their full paths. Report only, change nothing. Save to D:\SUPER_BRAIN\reports\daex_hitmarker_2026_12_31.md and post one [BUFFY] line.

## [ ] HELLVORN streaming levels audit
The current Hellscape.umap has no streaming levels. Read the rollback map and the previous streaming-level report in D:\SUPER_BRAIN\reports. Write a short list of what streaming levels existed, their names and transforms, and the safe way to bring them back later without editing the map by hand. Report only. Save to D:\SUPER_BRAIN\reports\daex_streaming_audit_2026_12_31.md and post one [BUFFY] line.

## [ ] HELLVORN stealth rules summary
Read the enemy stealth code. In plain English with real numbers, state the sight cone angles, the crouch and run sound rules, how long before an enemy loses the player, and where it goes when it loses them. Save to D:\SUPER_BRAIN\reports\daex_stealth_rules_2026_12_31.md and post one [BUFFY] line. Read-only.
