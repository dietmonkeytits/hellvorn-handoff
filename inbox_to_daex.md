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
