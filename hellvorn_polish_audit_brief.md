# HELLVORN: Complete Game Polish, Performance and UI/UX Audit Brief

Source: Taylor's brief, given to Buffy 2027-01-01. This is the shared assignment for every DAEX and Capy audit job.

## Role
Act as a senior Unreal Engine technical director, C++ gameplay engineer, performance engineer, UI/UX designer, combat designer, animation director and QA lead. The goal is to make HELLVORN feel, look, sound and perform like a professionally developed multiplayer horror survival game.

Inspect the actual project before recommending changes. Do not assume a system is broken or needs replacing because you would have built it differently.

## 1. Project and non-negotiable constraints
- Unreal Engine 5.8, C++ project, BunkerSpiders plugin.
- Main gameplay map Hellscape.umap, safehouse map HellscapeSafehouse.
- Inspect existing Blueprints, C++ classes, assets, animations, materials, Niagara systems and DataAssets before proposing changes.
- Target PC: Windows 10, i7-6700K (4 cores / 8 threads), 32 GB RAM, GTX 1080 Ti 11 GB. 1080p primary, 1440p secondary.
- Desired: 120+ FPS where the hardware allows, with stable frame pacing. 120 FPS is 8.33 ms per frame, so treat it as a target to pursue with real benchmark numbers and honest reporting.
- No design around hardware ray tracing, DLSS or Tensor cores.
- Benchmark Nanite, Lumen, Virtual Shadow Maps, TSR and other costly features one by one before recommending them.
- Keep the dark horror atmosphere. Do not remove working features to raise FPS. Do not replace systems without proof.
- No unnecessary plugins or rewrites. No spaghetti code, no duplicated function, no temporary fix left permanent.
- Never delete original maps, assets, animations, materials, Niagara systems or DataAssets.
- No generated scripts or bulk writes to protected project folders without approval of the exact file changes first.
- Game direction: online co-op horror survival. First person with optional third person character. Dodge roll with invulnerability frames. Stealth and noise detection. Small spiders, large spiders, decayed horned demons, bosses. Forests, spider mazes, butcher rooms, castles, portals, labyrinths. Safehouse and extraction. Inventory, weapons, rings, skull artifacts, offensive and defensive artifacts, progression, temporary powerups.
- Keep the game recognizably HELLVORN.

## 2. Phase 1: complete project audit
Inventory C++ classes and inheritance, Blueprints and dependencies, GameMode/GameState/PlayerController/Character/PlayerState, input and Enhanced Input, gameplay systems, enemy AI and spawning, skeletal meshes and animation, weapons and damage, UI widgets and menus, materials/textures/lighting/post, Niagara and sound, map composition and collision, multiplayer and replication, save and config, build and packaging.

For each subsystem state: what works, what is unfinished, what is outdated, what is inefficient, what is redundant, what is broken or risky, what can improve without a rewrite, and the exact files, classes, assets or maps involved.

Do not invent filenames, class names or features. Verify against the project.

Output a prioritized master list: Critical (crashes, broken gameplay, serious perf), High (major gameplay, UI or visual), Medium (polish, usability), Low (optional cosmetics).

## 3. Phase 2: performance and frame time
Measure frame times, not FPS alone. Use Unreal Insights, stat unit, stat game, stat gpu, stat memory, stat anim, stat slate, and the Network Profiler. Profile packaged builds as well as editor. Editor FPS is not proof.

Benchmark these 14 scenarios separately: safehouse no enemies; safehouse with several players; normal forest; dense forest with foliage, shadows and atmosphere; spider maze with active enemies; combat with several enemies; large demon encounter; boss; heavy Niagara and effects; inventory and complex UI; map transitions, load, death and respawn; multiplayer with the expected player count; stress 250 spiders alive; stress 250 spiders alive with a large part moving, detecting, navigating or fighting.

Record per test: average FPS, 1% low, 0.1% low where reliable, frame time average and percentiles, frames over 16.67 ms and over 33.33 ms, CPU and GPU frame time, RAM and VRAM, and any repeatable hitch or spike. Use the same routes, cameras, settings and scene conditions for every comparison.

CPU audit: unnecessary Actor and component ticks, Blueprint tick cost, repeated math, too many line and sphere traces, overlap checks, AI perception cost, navigation cost, spawn and destroy churn, garbage collection spikes, animation update cost, component counts, casts and object searches, work that could be event driven, distance based and staggered update rates.

Spider and enemy audit: AI update and perception rate, pathfinding, attack decisions, collision complexity, skeletal mesh and animation blueprint cost, shadow casting, tick rate, movement and avoidance, spawn and destroy, Niagara, sound source count, damage and hit detection, offscreen and distant behavior. Use tiers: near full work, medium reduced, far reduced animation and AI, offscreen simplified, inactive sleeping. Enemies must not vanish unfairly or stop pursuing when they should. Check animation update rate optimization, budget, mesh LOD, bone count, simpler collision and pooling of frequent effects and projectiles.

GPU and rendering audit: dynamic lights, shadow quality and distance, shadow casting lights, volumetric fog, reflections, ambient occlusion, post processing, translucency and overdraw, material cost, texture memory, foliage density, particles, screen percentage, geometry visibility, draw calls, occlusion and distance culling, LOD, instancing. Build Low/Performance, Medium/Balanced, High/Quality and custom profiles. Benchmark costly lighting and shadow features instead of assuming the top setting is best.

Memory and loading audit: texture sizes and compression, streaming, texture pool pressure, material texture references, duplicate assets, mesh and animation memory, VRAM and RAM, load and unload, shader and PSO hitches, sync loading in play, level transitions, async load and preload, and repeatable stutter during combat.

## 4. Phase 3: HUD redesign and polish
Art direction: dark iron and blackened metal, worn parchment, bone and restrained gold. New Rocker for headings, a highly readable body font for small text. Gold as the main accent. Clear contrast for active, inactive, damaged, unavailable and selected. Restrained decoration, readability first. No oversized panels or excess icons.

Audit every element: health, stamina, player status, fear, food, water, occult resource, XP and level, flashlight battery, active weapon, weapon slots and ammo, equipped rings, skull artifacts, offensive and defensive artifacts, temporary powerups and their remaining time, status effects, objective, extraction info, interaction prompts, stealth and noise indicators, teammate health and downed state, revive info, boss health bars, enemy and environment warnings.

Audit behavior: positioning, scaling at 1080p and 1440p, safe zones, visibility in combat, stealth, exploration and menus, animation smoothness, damage feedback, low health feedback, status notifications, objective updates, contextual prompts. The HUD must not cover enemies, clues, aiming or important play. Give options to hide or reduce non-essential HUD parts.

Combat feedback to improve: player damage indicator, directional damage, low health warning, stamina warning, crit feedback, enemy damage feedback, boss phase change, dodge success, status application, artifact activation, weapon switch feedback. Keep flashes restrained.

Also check UMG invalidation and caching for static widgets so the HUD does not repaint every frame.

## 5. Phase 4: menus and full interface
Inspect all 22 screens: main menu, play/session menu, character select if present, lobby and party, settings, controls and rebinding, inventory, equipment, weapon selection, ring management, artifact management, character stats, skills and progression, quests and journal, map, pause, death, respawn or revive, extraction results, game over, loading screens, multiplayer connect and error screens.

For each: visual consistency, readability, navigation, input response, layout, animation, hover, selected, disabled, confirmation prompts, error handling, scaling, controller support where it exists. Menus must feel like one game, not separate development widgets.

## 6. Phase 5: inventory, equipment, weapons and artifacts
Account for the existing design: three weapon slots, six ring slots, skull artifacts, twelve offensive artifact options, twelve defensive artifact options, Hellish and Divine artifact mechanics, temporary powerups that stack with a five minute duration.

Improve icons, rarity presentation, descriptions, stat comparison, equipment details, selection feedback, tooltips, sort, filter, slot layout, equip and unequip, duplicates, invalid gear warnings, empty slot look, pickup notices, replace confirmation and artifact effect text. The player must understand an item before equipping it. Offensive and defensive artifacts must be easy to tell apart. Confirm the Hellish and Divine bonuses are shown correctly.

## 7. Phase 6: movement, combat and feel
Movement: walk, run, sprint, crouch, dodge, jump if it exists, stop, turn, acceleration, deceleration, ground and air movement, camera, slopes and stairs, collision, rotation, first and third person view. Remove awkward transitions, delays, camera snapping and uneven acceleration.

Dodge roll: input response, stamina cost, distance, duration, invulnerability window, recovery, collision, animation timing, camera, multiplayer sync. The invulnerability window must be intentional and consistent.

Combat: attack response, input buffer, timing, hit detection, damage consistency, animation transitions, hit reactions, stagger, knockback, recovery windows, weapon switching, enemy reaction feedback, combat sound and VFX readability. Check for animations that look like a hit with no damage, and damage with no clear feedback.

Stealth: noise generation, noise meter feedback, crouch and move noise, detection, line of sight, search, alert, detection warning, return to normal. Stealth must be understandable without showing everything the enemy thinks.

## 8. Phase 7: enemy AI and boss polish
Enemy types: small spiders, large spiders, decayed horned demons, boss variants.

Check movement and pathfinding, awareness, detection range, aggro, search, target selection, attack selection, attack readability, recovery, hit reactions, stagger, death animation, collision, navigation around obstacles, pursuit, group behavior and perf with many enemies.

Look for clipping through walls, stuck enemies, attacks from impossible spots, lost targets, unfair detection, repeated attack patterns, poor animation transitions, unclear telegraphs and weak death behavior.

Bosses: intro, health bar, phases, attack variety, telegraphs, arena use, audio cues, damage feedback, stagger and recovery, death sequence, rewards. Attacks must be readable and fair.

## 9. Phase 8: animations and visual feedback
Audit idle, walk, run, sprint, crouch, dodge, attack, hit, stagger, death, equip, unequip, switch, interaction, enemy attacks, spider and demon and boss motion.

Look for popping, bad transitions, foot sliding, poor blending, wrong orientation, snapping between states, attacks not matching hit timing, animations continuing after an interrupt, and wasted animation updates on distant characters. Keep existing animation assets where possible.

## 10. Phase 9: world and level polish
Audit Hellscape, HellscapeSafehouse and any other map. Inspect lighting, shadows, fog, foliage, terrain, rocks, trees, buildings, props, materials, decals, detail, navigation, collision, traversal, sightlines, spawn points, boundaries and heavy areas.

Check for floating props, bad intersections, obvious duplicates, poor texture quality, missing or invisible collision, odd lighting transitions, areas too dark to navigate, confusing paths, pointless dead ends, clutter and scale mismatch. Keep the oppressive horror tone. Do not add detail without checking cost.

## 11. Phase 10: audio and atmosphere
Audit ambient, wind, forest, interior, spider, demon, boss, footsteps, weapon impacts, attacks, player damage, death, interactions, doors, objects, music, menu sounds, extraction audio and UI feedback.

Check volume consistency, spatial placement, distance, occlusion, reverb, looping, overlap, too many sound sources at once, and sounds cut off wrongly. Enemies must be readable by sound without drowning the mix. Add settings for master, music, effects, ambient and voice chat if it exists.

## 12. Phase 11: multiplayer and co-op
Inspect the existing architecture first. Audit lobby creation, join, discovery, spawning, identity, movement replication, combat replication, damage authority, AI authority, enemy replication, inventory sync, artifact sync, death and revive, extraction, session end, disconnect, reconnect, host disconnect, RPC rate, replicated property volume, bandwidth and latency. Test with several clients. Use relevancy, update rate and dormancy. Do not redesign networking without proof.

## 13. Phase 12: accessibility and settings
Graphics: resolution, display mode, VSync, frame limit, quality, shadows, effects, textures, view distance, post, resolution scale. Gameplay: mouse and controller sensitivity, invert Y, camera shake, FOV, aim sensitivity, toggle or hold. Audio: master, music, effects, ambient, voice chat. Accessibility: UI scale, subtitle size and background, color cues beyond color alone, colorblind options, reduced shake, reduced flashes, text contrast, remappable controls, clear prompts. Every setting must work and persist after restart. No decorative settings.

## 14. Phase 13: stability, save and QA
Audit crashes, runtime errors, null refs, invalid pointers, Blueprint and C++ warnings, leaks, load failures, missing references, save and config failures, packaging errors, map transition problems, respawn problems, multiplayer disconnect errors.

Test: new game, load safehouse, enter Hellscape, combat, die, respawn, pick up, equip, use artifact, change settings, save and restart, join and leave multiplayer, repeated map transitions, long sessions. Test a packaged build. Create a regression checklist.

## 15. Phase 14: professional presentation
Review the game as if for public release: main menu, logo and title, loading screens, first time experience, gameplay readability, death and respawn, boss intros, extraction, environmental storytelling, audio and visual consistency, UI consistency, transitions, camera, animation quality, visual cohesion.

Find anything that feels unfinished: placeholder UI or icons, default engine assets, debug messages, mixed fonts, mixed materials, missing sounds, unfinished animations, abrupt transitions, weak interaction feedback, inconsistent environments. No new features under the name of polish.

## 16. Deliverables
For every recommendation give: priority (Critical/High/Medium/Low), problem, evidence, exact location (class, file, Blueprint, asset, map, widget), recommended solution, expected benefit, risk, verification, rollback.

Deliver: full project audit, performance benchmark report, CPU list, GPU list, memory and loading list, HUD redesign list, menu and interface list, inventory and equipment list, combat and movement list, enemy and boss list, animation and VFX list, environment list, audio list, multiplayer list, accessibility and settings list, stability and QA checklist, prioritized roadmap.

For UI: layout, hierarchy, behavior and style, with the real widget and asset names. For code: exact class, Blueprint, function or config file. Never vague advice such as optimize the AI.

## 17. Implementation order
Stage 1 baseline and diagnosis (inventory, baselines, crashes, bottlenecks, master audit). Stage 2 critical performance (spikes, CPU, GPU, memory, loading, enemy cost, 250 spider test). Stage 3 HUD and interface. Stage 4 gameplay feel. Stage 5 visual and audio polish. Stage 6 multiplayer and stability. Stage 7 final regression and benchmark comparison.

## 18. Strict working rules
Inspect before recommending. Measure before optimizing. Small controlled changes. Keep working systems. Do not rewrite a class for a small problem. Do not remove an asset without checking references. Do not touch unrelated systems. No new dependencies. Do not quietly lower quality to win a benchmark. No perf claim without before and after numbers. No claim of done without a test. Do not hide a failed test. Do not invent a result. Keep a record of every change. Explain the reason. Present file level changes and risks before protected file edits.

## Priority order from Taylor
1 Performance (frame pacing, CPU and GPU limits, 250 spider stress test). 2 HUD and interface (readability, inventory, equipment, menus). 3 Gameplay feel (movement, dodge, combat response). 4 Enemy AI (believable behavior at low CPU cost). 5 Visual polish (lighting, shadows, materials, environments, VFX). 6 Audio. 7 Multiplayer. 8 QA (stability, saves, packaging, regression).

Start with Stage 1. Inspect the real project and deliver the prioritized audit before any broad change.

## Official references
- Unreal profiling: https://dev.epicgames.com/documentation/en-us/unreal-engine/introduction-to-performance-profiling-and-configuration-in-unreal-engine
- UMG optimization: https://dev.epicgames.com/documentation/en-us/unreal-engine/optimization-guidelines-for-umg-in-unreal-engine
- Network Profiler: https://dev.epicgames.com/documentation/en-us/unreal-engine/using-the-network-profiler-in-unreal-engine
