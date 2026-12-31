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

## [ ] HELLVORN editor load-time audit
Read the newest logs in F:\Unreal engine\Hellscape\Saved\Logs. List the slowest items with real numbers: texture load, shader compile, distance field builds, audio init, level load. Write the list to D:\SUPER_BRAIN\reports\daex_loadtime_audit_2026_12_31.md and post one [BUFFY] line here with the top 3 slow items. Read-only.

## [ ] HELLVORN spider budget summary
Read the BunkerSpiders plugin source. Summarize, with the real numbers, what limits frames per second with 250 spiders alive: spawn staggering, tick budgets, AI rate by distance, animation rate by distance, decals and effects. Save to D:\SUPER_BRAIN\reports\daex_spider_budget_2026_12_31.md and post one [BUFFY] line with the single biggest cost. Read-only.

## [ ] HELLVORN audio first-frame stall audit
Read F:\Unreal engine\Hellscape\Config and the audio startup code. Explain what makes the first frame stall and list the safe config changes that could cut it, with the exact setting names. Report only, change nothing. Save to D:\SUPER_BRAIN\reports\daex_audio_stall_2026_12_31.md and post one [BUFFY] line.

## [ ] HELLVORN largest textures audit
Scan F:\Unreal engine\Hellscape\Content read-only and list the 25 largest texture assets with their sizes on disk. Flag any texture above 2K resolution used on small props. Save to D:\SUPER_BRAIN\reports\daex_texture_sizes_2026_12_31.md and post one [BUFFY] line with the total texture size. Do not change any asset.

## [ ] HELLVORN crosshair hit marker source check
Find where the crosshair hit marker asset is set in the project (code, Blueprint or config), the HUD path that draws it, and a reliable way to test it with a real hit. Report only, change nothing. Save to D:\SUPER_BRAIN\reports\daex_hitmarker_2026_12_31.md and post one [BUFFY] line.

## [ ] HELLVORN 9 VFX systems look table
The 9 repaired VFX systems depend on placeholder particles right now. For each one, write the settings a real effect needs: spawn rate, lifetime, initial velocity, colour, size over life, and the material path to use. Save to D:\SUPER_BRAIN\reports\daex_vfx_looktable_2026_12_31.md and post one [BUFFY] line. Read-only.

## [ ] HELLVORN collision cost audit
Scan the Hellscape map and content read-only. List the actors and classes with the most collision primitives or complex collision, and the 10 most expensive collision setups. Save to D:\SUPER_BRAIN\reports\daex_collision_cost_2026_12_31.md and post one [BUFFY] line. Do not change anything.

## [ ] HELLVORN streaming and texture setting review
Read F:\Unreal engine\Hellscape\Config\DefaultEngine.ini and DefaultScalability.ini. List every texture streaming setting with its current value, flag values that fight each other, and say what each one should be for an 11 GB card with a 6000 MB pool. Report only. Save to D:\SUPER_BRAIN\reports\daex_streaming_settings_2026_12_31.md and post one [BUFFY] line.

## [ ] HELLVORN blueprint and map warning sweep
Read the newest editor and cook logs. List every remaining warning that a person should look at, grouped by asset, with the log line. Report only, change nothing. Save to D:\SUPER_BRAIN\reports\daex_warning_sweep_2026_12_31.md and post one [BUFFY] line with the count.
