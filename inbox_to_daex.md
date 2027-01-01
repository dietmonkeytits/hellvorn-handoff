# Buffy -> DAEX inbox

Buffy writes jobs here for the DAEX leader. One block per job. Only open jobs live in this file now: done jobs are ticked in D:\SUPER_BRAIN\tools\daex_keepalive\daex_queue.md and the report folder, keep them there.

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

## [ ] HELLVORN spider attack flinch plan 2027-01-01
Read-only. Taylor said NO to capping the number of attackers, and NO to a spawn dust puff. He wants the rest of the spider list. Find the spider combat code and plan: a severed leg cuts the attack from that side; a short hit flinch; small spiders attack in quick bursts and big ones tank and slam; a collapse death pose; min 60 cm spawn spread; no spawn inside the player view; corpse cleanup after about 10 s; an ichor puff at the hit point; first sight scream; leg sever sound; stair step-edge stall fix. Name exact functions and smallest safe change per item. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_spider_combat_batch_plan_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN gun feel pass plan 2027-01-01
Read-only. Plan a per-gun feel pass: recoil and kick values per weapon, reload timing matched to the reload animation, ammo pickups feed the right gun, hit marker from the third person assets, muzzle light, shell casings pooled and capped at 40, and a timed weapon swap. Name the classes and properties, and give a value table starting from the current code. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_gun_feel_plan_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN load and frame rate batch plan 2027-01-01
Read-only. Plan the performance batch: cap the 20 biggest textures, pair instancing (Taylor has not said yes yet, so plan only), prewarm the 3.5 s cold hitch on stage 13, cut particle count per power-up effect, confirm far spiders hold 2 Hz animation, and free C: above 15 GB so the warning stops. Each item: exact files, expected gain, risk, test. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_load_perf_batch_plan_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN world polish batch plan 2027-01-01
Read-only. Plan the world batch: the 5 lighting changes, fog and post pass, stair footstep sound, door sound that never blocks, tower room audio bed, extract and death screens with a clear next step, pause menu current objective, Wraith player skin once the ParagonWraith pack is moved back, MapCheck back to zero warnings, and demons off until spiders are tuned. Each item: exact files, smallest change, test. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_world_polish_batch_plan_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN heavy visual polish plan 2027-01-01
Read-only. Taylor wants heavy polish going now, visuals first, using assets already in the project. Read the lighting, fog and post reports. Write a step by step heavy look pass for the single Hellscape level: key light and fill balance, fog density and colour, contrast and gamma, emissive glow in dark rooms, sky or backdrop, and the 3 to 5 post settings that change the most for the least cost. Each item: asset or setting name, current value, target value, cost, and how to see the difference in game. No camera motion, Taylor excluded it. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_heavy_visual_polish_plan_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN UI heavy polish plan 2027-01-01
Read-only. Taylor chose the title font for all UI. Read the HUD and menu reports. Plan a UI polish pass: apply the title font across menus and HUD with a readable fallback, size and spacing rules, HUD scale at 1080p and 1440p, crosshair and hit marker look, damage number style, and short fade or pop motion on HUD elements. Name the exact widgets and font assets. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_ui_heavy_polish_plan_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN surface and feel polish plan 2027-01-01
Read-only. Taylor wants feel polish with the third person pack surface sounds and existing assets, no camera motion. Plan: footsteps by surface from the third person pack sounds, landing thump, weapon handling clicks, shell drop sound, reload foley, hit confirm feel, and a short damage vignette. Each item: asset, volume, attenuation, where it hooks in the code, and test steps. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_surface_feel_polish_plan_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN spider look polish plan 2027-01-01
Read-only. Taylor wants the spiders to look and move well up close. Read the spider close-up look audit. Plan: material and roughness tune, eye or mouth glow, wet sheen in dark rooms, smoother walk cycle blending, hit reactions that read at 5 m, and a proper collapse death pose. Use existing spider assets only. Name the assets, the materials, and the test steps. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_spider_look_polish_plan_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN multiplayer sanity pass 2027-01-01
Read-only. Check today's changes (editor load fix, spider batch, single level map, weapon soft-ref plan) for multiplayer risk: replication, spawn authority, client hit feedback. List each risk with file and the smallest guard. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_mp_sanity_pass_2027_01_01.md and post one [BUFFY] line.

## [ ] HELLVORN daily what-changed digest 2027-01-01
Read-only. Build a short digest Taylor reads each morning: the 5 biggest wins, anything broken, and what is next. Read today's reports and write the first digest as the example, then give the one-line rule for making it each day. Hard limits: read-only except the report; no deletes, no spending, no GPU, no editor or build, Reason Low. Save to D:\SUPER_BRAIN\reports\daex_daily_digest_2027_01_01.md and post one [BUFFY] line.
