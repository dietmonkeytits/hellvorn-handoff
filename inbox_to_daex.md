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

## [x] HELLVORN power-up VFX per-effect load plan 2027-01-01

## [x] HELLVORN spider aggro range and large spider speed audit 2027-01-01

## [x] HELLVORN spider idle motion at mass spawn design 2027-01-01

## [x] HELLVORN weapon pickup soft-ref apply plan 2027-01-01

## [x] HELLVORN texture cap apply plan 2027-01-01

## [x] HELLVORN cold hitch and first load cut plan 2027-01-01

## [x] HELLVORN old rig cut 1b pin plan 2027-01-01

## [x] HELLVORN visual check list for Taylor 2027-01-01

## [x] HELLVORN lighting fog and post polish plan 2027-01-01

## [x] HELLVORN spawn facing and far enemy LOD verification 2027-01-01

## [x] HELLVORN spider close-up look audit 2027-01-01

## [x] HELLVORN newest player log error sweep 2027-01-01

## [x] HELLVORN settings and save persistence audit 2027-01-01

## [x] HELLVORN input and keybind conflict audit 2027-01-01

## [x] HELLVORN HUD readability and hit feedback audit 2027-01-01

## [x] HELLVORN audio ambience and 3D sound gap list 2027-01-01

## [x] HELLVORN multiplayer readiness check for recent changes 2027-01-01

## [x] HELLVORN co-op extraction loop flow review 2027-01-01

## [x] HELLVORN first five minutes onboarding review 2027-01-01

## [x] HELLVORN unused content safe cleanup candidates 2027-01-01

## [x] HELLVORN demon roster status and re-enable plan 2027-01-01

## [x] HELLVORN editor play-in-editor load fix apply plan 2027-01-01

## [x] HELLVORN editor config and staging cleanup plan 2027-01-01

## [x] HELLVORN HUD widget mismatch fix plan 2027-01-01

## [x] HELLVORN dead settings plan 2027-01-01

## [x] HELLVORN map warnings cleanup plan 2027-01-01

## [x] HELLVORN hit feedback and crosshair marker plan 2027-01-01

## [x] HELLVORN pair instancing apply plan 2027-01-01

## [x] HELLVORN stage 13 recook and restage plan after map edits 2027-01-01

## [ ] HELLVORN editor load fix after-check plan 2027-01-01
Read-only.
Read D:\SUPER_BRAIN\reports\hellvorn_editor_load_fix_applied_2027_01_01.md and the newest editor log. List the exact log lines and steps Taylor uses after an editor restart to verify the PIE load time fixes (pawn gate, PIE warmup skip, SK_SpikedDecayedDemon soft path, parked content), what to check for missing assets from the parked packs, and how to move one pack back if needed. Report only.
Hard limits: HELLVORN work only; read-only except the report; no deleting, no spending, no GPU runs, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_editor_load_aftercheck_plan_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN parked content safety check 2027-01-01
Read-only. 14 unused packs (7,832 files, 30.2 GB) were moved from Content\ to F:\Unreal engine\Hellscape_ContentParked\ParkedFromContent\ to speed the asset scan (manifest PARK_MANIFEST_2027_01_01.json). Confirm nothing in code, config, cook, blueprints, maps or the staged build referenced them, list the 648 files over 25 MB that were not byte-scanned and check those too, and say whether any pack must be moved back. Give the exact rollback command set. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_parked_content_check_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN spider scream sounds wiring plan 2027-01-01
Read-only. Taylor has screaming creature sounds in the project (crawler and others). Find them (SoundCue/SoundWave/MetaSound under Content audio folders), then write the exact wiring so small and large spiders play them on idle, aggro, attack and death, with volume and attenuation scaled by spider size, and no per-spider cost at 250 alive. Include risk and test steps. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_spider_sounds_apply_plan_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN damage numbers wiring plan 2027-01-01
Read-only. Taylor wants floating damage numbers that pop off the enemy on hit, red and larger for crits on head hits or leg severs. Write the exact wiring plan: where damage and hit bone are known, pooled widget, screen placement, stack offset for rapid hits, life and pop animation, bDamageNumbers as the on/off, multiplayer-safe, cost at 250 spiders. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_damage_numbers_apply_plan_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN HUD fix apply order 2027-01-01
Read-only. Read the HUD widget mismatch reports. Turn the fix into a step by step apply order for a hands-on chat: files, backups, C++ change, blueprint null checks, compile, and the in-game test that proves the Accessed None warnings are gone and the HUD guard assigns. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_hud_fix_apply_order_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN weapon soft-ref apply order 2027-01-01
Read-only. Turn the weapon soft-ref plan into a step by step apply order for a hands-on chat: files, backups, build, one pickup test with two weapons, rollback. No load screen on pickup, never empty handed, start guns slot 01 automatic rifle and slot 02 pistol. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_weapon_softref_apply_order_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN texture cap apply order 2027-01-01
Read-only. Turn the texture cap plan into a step by step apply order for a hands-on chat: which textures, target sizes, how to set them without breaking materials, expected memory saved, A/B look check, rollback. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_texture_cap_apply_order_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN cold hitch fix apply order 2027-01-01
Read-only. Turn the cold hitch and first load plan into a step by step apply order for a hands-on chat: files, backups, build, timing test with the new editor load fix in place, rollback. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_cold_hitch_apply_order_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN pair instancing apply order 2027-01-01
Read-only. Turn the pair instancing plan into a step by step apply order for a hands-on chat, with visual A/B test and rollback. Taylor has not said yes yet, so this is the order he can approve. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_pair_instancing_apply_order_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN menus fix apply order 2027-01-01
Read-only. Turn the menus and settings fix list into a step by step apply order for a hands-on chat: which buttons do nothing, which settings are dead, the exact widget or C++ change each, compile and test steps. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_menus_fix_apply_order_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN stage 13 recook and restage order 2027-01-01
Read-only. The map now has only the Hellscape level, the old tower and foggy forest are gone, and code fixes landed. Write the exact order to recook stage 13, verify the staged map hash matches the edited map, warm boot compare against stage 12 and 13 baselines, and roll back on any failed check. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_stage13_recook_order_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN first person pawn check after load fix 2027-01-01
Read-only. The editor load fix made PIE use the map FPS pawn unless -HellvornPhase2Playtest. Check that the first person pawn, camera, arms, weapons and spawn still work on that path, list any code that assumed the campaign pawn in editor builds, and give the in-game steps that prove nothing broke. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_fps_pawn_check_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN editor timing proof plan 2027-01-01
Read-only. Write the exact way to prove the editor load fix: which log lines to read before and after (Total Editor Startup Time, AssetRegistryGather Wall time, PIE Play in editor total start time), the old log to compare against, the exact commands to open the map headless or with -log, and the pass or fail numbers. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_editor_timing_proof_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN audio gap apply order 2027-01-01
Read-only. Turn the audio gap list into a step by step apply order for a hands-on chat: spiders, stairs, pickups, doors and tower rooms, using sound assets already in the project, with volume and attenuation settings and test steps. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_audio_apply_order_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN keybind conflict fix order 2027-01-01
Read-only. Turn the keybind audit into a step by step apply order: every conflict, every action with no key, the exact ini or code change, and the in-game test. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_keybind_fix_order_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN settings persist fix order 2027-01-01
Read-only. Turn the settings and save persistence audit into a step by step apply order: which settings reset, which keys are missing, the exact fix for each, and how to test that settings survive a restart. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_settings_fix_order_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN first five minutes hint content 2027-01-01
Read-only. Write the actual short text for the first five minutes: spawn hint, weapon hint, objective line, controls line, and where each shows in the HUD. Keep it dark fantasy tone, short lines, no tutorial walls. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_first5min_hint_text_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN raid flow fix order 2027-01-01
Read-only. Turn the raid flow review into a step by step apply order: every dead end or stuck state, the exact fix, and the test that proves the loop from spawn to extract or death to safehouse and back works. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_raid_flow_fix_order_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN demon re-enable order 2027-01-01
Read-only. Turn the demon roster review into a step by step order to re-enable demons safely later, after spiders-only testing: spawn hook, AI, health and damage numbers, and what must stay spider-only. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_demon_reenable_order_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN unused content second pass 2027-01-01
Read-only. Do a second cleanup pass on the 648 files larger than 25 MB that the first pass did not byte-scan, plus anything the parked pack check flags. List sizes, references and a safe drop list with the rig-delete lesson applied. No deletes, list only. Hard limits: read-only except the report; no deleting, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_unused_content_pass2_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN swarm spawn director review 2027-01-01
Read-only. Taylor wants the swarm behaviours inside his existing multiplayer mass spawn system. When capy_swarm_spawn_director_design_2027_01_01.md exists, review it: confirm it extends the existing system only, no new manager or replication, the six behaviours are covered, cost at 250 alive, and give a safe apply order. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_swarm_director_review_2027_01_01.md and post one [BUFFY] line.
