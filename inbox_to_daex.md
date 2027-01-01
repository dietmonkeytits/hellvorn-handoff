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

## [ ] HELLVORN spider aggro range and large spider speed audit 2027-01-01
Read-only code audit. Taylor says spiders do not really chase from far away. They must pick up aggro from far away and begin chase at spawn. Read the spider perception/sight radius, aggro trigger, AI tick throttle, distance LOD or AI stop distance, and spawn cone distance under F:\Unreal engine\Hellscape\Source and Plugins\BunkerSpiders\Source. Give file:line, current values, and the exact value changes so aggro picks up far away. Also find where large/boss spider move speed is set and scale it a bit faster with size. Report only.
Hard limits: HELLVORN work only; Chibi Studios is paused; read-only on F: and D:\SUPER_BRAIN except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low; keep the model and permissions. Save to D:\SUPER_BRAIN\reports\daex_spider_aggro_speed_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN spider idle motion at mass spawn design 2027-01-01
Read-only design report. Idle spiders stand still. Taylor wants all unaggroed spiders to make small random movements, designed inside the mass spawn system for max performance without tracking each spider heavily, and they stop when aggro. Propose a design that fits the existing distance-based anim/AI rate system: one manager tick that wakes idle spiders in time slices with a per-frame budget, short random turn and step, interval scaled by distance, no full nav path for far ones, aggro spiders skipped. Give the exact code touch points and the 250-spider cost estimate. Report only.
Hard limits: HELLVORN work only; Chibi Studios is paused; read-only on F: and D:\SUPER_BRAIN except the named report; no deleting, no spending, no GPU runs, no editor or build, Reason Low; keep the model and permissions. Save to D:\SUPER_BRAIN\reports\daex_spider_idle_motion_design_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN weapon pickup soft-ref apply plan 2027-01-01
Read-only. Read D:\SUPER_BRAIN\reports\capy_weapon_softref_review_2027_01_01.md and the weapon code and patches in D:\SUPER_BRAIN\tools\hv_weapon_softref. Taylor approved the soft-ref plan: no load screen when picking up or switching guns, never empty handed, keep start guns slot 01 automatic rifle and slot 02 pistol. Write the exact apply order (files, backups, build, one pickup test with 2 weapons), every risk and its fallback. Report only, apply nothing. Hard limits: HELLVORN work only; Chibi Studios is paused; read-only on F: and D:\SUPER_BRAIN except the report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_weapon_softref_apply_plan_2027_01_01.md and post one [BUFFY] line.

## [x] HELLVORN power-up VFX per-effect load plan 2027-01-01
Done 2027-01-01 (report in D:\SUPER_BRAIN\reports\).

## [ ] HELLVORN texture cap apply plan 2027-01-01
Read-only. Read D:\SUPER_BRAIN\reports\capy_texture_cap_list_2027_01_01.md and daex_texture_trim_decision_2026_12_31.md. The GTX 1080 Ti has 11 GB and the game asks for far more texture than that. Turn the cap list into a safe apply plan: which textures to cap and to what size, which to leave uncapped (faces, characters), expected memory saved, how to set the cap without breaking materials, and how to A/B check the look. Report only. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_texture_cap_plan_2027_01_01.md and post one [BUFFY] line.

## [x] HELLVORN menus and settings fix list 2027-01-01
Done 2027-01-01 (report in D:\SUPER_BRAIN\reports\).

## [ ] HELLVORN cold hitch and first load cut plan 2027-01-01
Read-only. Read D:\SUPER_BRAIN\reports\capy_cold_hitch_trace_2027_01_01.md and capy_instantload_pick_2027_01_01.md plus the newest PerfRun logs. The cold run has a 3.5 s hitch and first load is 7 to 10 s. Give the exact code or config change with the best gain and least risk, expected seconds saved, and how to prove it. Report only. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_cold_hitch_plan_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN old rig cut 1b pin plan 2027-01-01
Read-only. The remaining old UE4 rig files are pinned by live UE5 assets (35 pins, 739 old assets, CHT_AnimationsForSM_UE5 stale rows, PSD choosers). Cut 1b was blocked on 50 missing UE5 pose assets; the workaround is to clear the pins and fall back to the UE5 default pose for those 2 feeds. Write the exact safe edit list, the backup needed, the load test to prove the pawn still animates, and the rollback. Report only, change nothing. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_old_rig_cut1b_plan_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN visual check list for Taylor 2027-01-01
Read-only. Build one short in-game checklist Taylor can follow in 5 minutes to check the recent changes: 9 VFX systems, capped textures, spiders-only spawns, spawn facing, far enemy LOD, spider visual drop at about 25 feet, spider animations and spider stairs. For each, say exactly where to look and what good looks like. Report only. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_taylor_visual_checklist_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN lighting fog and post polish plan 2027-01-01
Read-only. Read D:\SUPER_BRAIN\reports\capy_lighting_fog_post_polish_2027_01_01.md and the current lighting, fog and post settings. Pick the 5 visual polish changes with the best look gain per cost that keep the dark gold HELLVORN look and the GTX 1080 Ti target. Give exact asset or ini changes, risk, and before/after check steps. Report only. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_lighting_post_plan_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN spawn facing and far enemy LOD verification 2027-01-01
Read-only. Read D:\SUPER_BRAIN\reports\capy_spawn_far_lod_check_2027_01_01.md and the spawn and visual LOD code. Confirm whether spawn facing and far enemy LOD work as intended now, list any code path that can still fail, and give the exact in-game steps for Taylor to see both. Report only. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_spawn_far_lod_verify_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN spider close-up look audit 2027-01-01
Read-only. Taylor said spider close-up look is weak, and the spider batch will fix animation freeze, stairs, aggro range, big spider speed, idle motion and LOD at 7.6 m. Review the spider materials, mesh LOD0, lighting response and anim clip set for close range and list the 5 changes that most improve the close-up look without breaking the 250-spider frame budget. Report only. Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_spider_closeup_look_2027_01_01.md and post one [BUFFY] line.
