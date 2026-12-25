# K-POP OVERDRIVE EXTRA
## COMPLETE MASTER GDD · TDD · ART BIBLE · AUDIO BIBLE · PRODUCTION & QA SPECIFICATION

**Studio:** BLIZZARD GAME STUDIO  
**Project:** K-POP OVERDRIVE EXTRA  
**Edition:** PLUS ULTRA  
**Status:** Master production specification  
**Tagline:** LESS TALK, MORE PLAY.  
**North star:** PLUS ULTRA. BEYOND LIMITS.

> This document defines the target design. It is not evidence that any feature is implemented. Claude must audit the original projects and mark every feature as existing, partial, missing, blocked, implemented, tested or validated using evidence.

# 0. EXECUTIVE MANDATE

Unify K-POP OVERDRIVE and K-POP OVERDRIVE 2 into one coherent, ambitious 3D automotive game named K-POP OVERDRIVE EXTRA. This is a real consolidation and generational upgrade, not two games placed side by side or a superficial reskin.

Combine accessible arcade excitement with configurable simulation depth, original K-pop identity, premium vehicle presentation, varied racing disciplines, distinct destinations, career progression, deep customization and multiplayer only where infrastructure and testing support it.

Claude is explicitly invited to identify gaps, propose and implement additional useful features, and improve design and technology beyond this document. Additions must have player value, coherent design, feasible implementation and acceptance criteria. Do not inflate a checklist with unfinished features.

## 0.1 Priorities
1. Preserve and unify the best existing work from both source projects.
2. Build a robust, enjoyable driving core.
3. Deliver high-quality 3D vehicles and convincing vehicle-specific physics.
4. Deliver memorable circuits and destinations, including AZURE MARINA.
5. Build career, garage, progression, audio and polished UI.
6. Optimize for supported Android hardware.
7. Deliver a verifiable installable Android APK and complete source project.
8. Add multiplayer only to the extent it can be implemented securely and tested honestly.

## 0.2 Platforms and resolution
Primary target: Android. Keep architecture extensible to PC if justified. Reference presentation: 1920×1080 Full HD. Optional 720p, 1440p and 2160p output only where supported. Graphics profiles: Performance, Balanced, High, Ultra and Custom. Use dynamic resolution, scalable effects, LOD, frustum/occlusion culling, texture streaming and memory budgets. UHD/4K, 60 FPS and high-end rendering are hardware-dependent claims requiring measurement. Provide stable 30 FPS mode where needed.

# PART I — SOURCE AUDIT AND FUSION

## 1. Mandatory audit
Inspect both original projects and all accessible resources:
- Git repositories, branches, tags, commits and releases.
- Source code, scenes, prefabs, scripts, configs and dependencies.
- GDD/TDD, issues, build notes and test reports.
- Existing APKs/builds, without assuming they are final.
- Dropbox/OneDrive asset folders and archives where accessible.
- Vehicles, environments, tracks, textures, rigs, animations, UI, music, SFX and VFX.
- Licenses, provenance and attribution.

Do not claim to inspect inaccessible resources. Report exact blockers and request only the missing access/files.

## 1.1 Audit deliverables
Produce source inventories, feature comparison, asset inventory, engine/dependency report, build/test evidence, duplicate/conflict analysis, migration plan, risk register, missing-content list and prioritized backlog.

Use explicit feature states:
DOCUMENTED / PRESENT IN SOURCE / PARTIALLY IMPLEMENTED / IMPLEMENTED / TESTED / VALIDATED / BLOCKED / NOT FOUND.

For each status provide evidence: file path, commit, build log, test result or asset reference. Do not upgrade status without evidence.

## 1.2 Fusion rules
- Preserve all unique and valuable mechanics, content and assets.
- Consolidate duplicates into one authoritative implementation.
- Resolve conflicting designs deliberately and document decisions.
- Retain historical branches/commits where possible.
- Migrate saves safely if legacy saves exist.
- Avoid destructive rewrites without technical justification and rollback.
- Preserve explicitly locked music decisions only after verifying files and rights.
- Never invent the contents of K-POP OVERDRIVE 2.

## 1.3 Historical audit leads
Previous project notes mention a REBIRTH build/playable baseline with bugs; PULSE CIRCUIT, NEON CITY LOOP and COASTLINE RUN; a vehicle roster and stats; garage, upgrades, career, AI, drift, boost, timer, save and minimap systems; separate asset folders for both projects; and music concepts REDLINE, FLASH MODE, OVERDRIVE A, NIGHT SHIFT, TOP CLASS and GARAGE THEME A.

These are leads, not proof of presence, completion, licensing or functionality. Locate and verify the authoritative files before integration.

# PART II — GAME DESIGN DOCUMENT

## 2. Pillars and player fantasy
The player rises through a connected racing and music culture. Cars feel distinct, races reward skill, destinations are memorable and progression provides meaningful goals.

Pillars:
1. Driving feel: responsive, readable and satisfying.
2. Automotive identity: distinct silhouette, sound and handling per vehicle.
3. World identity: differentiated locations and track challenges.
4. Music culture: K-pop is integrated into events and presentation, not pasted on.
5. Player expression: cars, drivers, liveries, controls and HUD.
6. Fair progression: respect player time; avoid pay-to-win.
7. Technical integrity: stable performance, truthful status and testable systems.

## 3. Modes
Free Drive; Circuit Racing; controlled fictional Street Racing; Drift Competition; Drag Racing; Time Attack; Ghost Challenge; Endurance; Championships; Career; Special/Seasonal Events; Music-themed Events; Community Challenges; Multiplayer where genuinely implemented.

Each mode needs rules, race flow, scoring, rewards, UI, AI behavior, retry/failure conditions and acceptance tests.

Race lifecycle: Loading → staging → grid → countdown → racing → finish evaluation → results/podium → rewards → save → retry/menu. Handle pause, resume, restart, disqualification, disconnect, AI completion and loading failures.

## 4. Driving model
Use an accessible arcade/simulation hybrid with configurable depth:
- Progressive throttle/brake, steering and reverse.
- Handbrake, automatic/manual gears.
- Tire grip/slip, weight transfer and suspension response.
- FWD/RWD/AWD differences.
- Braking, ABS, traction and stability control.
- Drift initiation, angle, countersteer and recovery.
- Surface grip, wet-road handling and collision response.
- Optional visual damage.
- Vehicle-specific tuning.

Do not use one generic movement profile for all cars. Use data-driven vehicle configurations and test handling envelopes.

Assists: steering, traction, stability, ABS, transmission, drift and optional brake assist. Explain settings and balance them.

## 5. Drift and boost
Drift scoring should consider angle, speed, line, duration and zone objectives. Add combos, multipliers, drift zones, practice and leaderboards. Reward controlled skill, not button-holding exploits.

Boost needs a clear energy acquisition rule, controlled activation, feedback, vehicle/event balancing and optional heat only if it improves play. No arbitrary teleportation or hidden speed cheating.

## 6. Disciplines
Circuit: laps, grid, timing, track limits and position. Street: fictional controlled routes, readable traffic and checkpoints. Drift: judged scoring and replays. Drag: launch, traction, shifts and split timing. Time Attack: personal best, sectors, ghost and leaderboard. Endurance: optional tire/fuel strategy only where meaningful. Championship: multi-event scoring and tie rules. Special events: limited-time destination and music events.

# PART III — WORLD AND DESTINATIONS

## 7. World structure
Create distinct destination families: modern metropolis, nightlife district, coastal road, tropical resort, mountain pass, desert highway, industrial port, professional motorsport facility, original futuristic city and event venue. Each needs unique architecture, palette, route identity, ambience, landmarks and driving challenge. Do not reskin one map repeatedly.

## 8. SECONDARY IDENTITY: AZURE MARINA

### 8.1 Reference interpretation
The user's supplied image defines a **secondary identity and destination**, not the main identity of the whole game.

Visual characteristics:
- Bright tropical waterfront resort.
- White modern architecture with orange/terracotta accents.
- Curved and geometric facades, balconies and terraces.
- Tall palms and landscaped greenery.
- Broad central turquoise canal.
- Waterfront promenades, piers and bridges.
- Bright blue sky, white clouds and strong sunshine.
- Clean, luxurious, summery and optimistic atmosphere.
- Water reflections and visible depth.

Build an original navigable 3D destination. Do not use a flat image as a fake background/environment. Create road geometry, buildings, materials, water, lighting, landscaping, barriers and trackside details. If the actual reference image is unavailable in the project, request it and place it at assets/reference/azure-marina-reference.png. Do not claim it is in the repository until uploaded.

### 8.2 Destination content
Create a coherent road network, waterfront streets, promenades, recognizable landmarks, palm avenues, quays, bridge crossings, barriers, spectator zones, ambient pedestrians in protected areas, signs, billboards, event structures, optional decorative boats, day/sunset/night lighting and location-specific ambience. Daytime must remain faithful to the reference.

## 9. AZURE MARINA GRAND PRIX — MAIN CIRCUIT
Build a permanent circuit through the destination. Proposed sectors:
1. Main start/finish straight.
2. Palm Avenue.
3. Luxury architecture sector.
4. Technical waterfront bends.
5. Canal-side section.
6. Bridge passage/underpass where credible.
7. Terrace district.
8. Panoramic sweeping turn.
9. Return to start/finish.

Include track geometry, grid, staging/pit area where appropriate, boundaries, barriers, runoff, checkpoints, lap validation, timing sectors, AI racing lines, overtaking zones, cameras, optional short/long layouts, circuit/time attack/drift variants and LOD/performance budgets. Do not invent exact length, lap time or corner count before the route is designed and measured.

## 10. LAGOON VELOCITY — SPECIAL TRACK
A distinct technical event track, not simply the Grand Prix renamed. Identity: spectacular, technical, close to the turquoise canal and built around bridges and waterfront geometry.

Include canal-side sections, technical sequences, credible bridge passages, braking zones, fast curves, drift segments, safe barriers/runoff, panoramic points, event lighting variants and fair checkpointed shortcuts only if readable.

Signature event: **LAGOON VELOCITY: SUNSET SHOWDOWN**. Include sunset lighting, original/licensed music, event dressing, spectators, unique presentation, podium and exclusive cosmetic rewards. Keep daytime as the destination reference state.

## 11. Existing circuits
Audit and preserve PULSE CIRCUIT, NEON CITY LOOP and COASTLINE RUN. Retrieve real source geometry, names, rules and assets before redesign. Do not silently replace or rename them.

## 12. Dynamic environment
Day/night, clear/cloudy/rain/fog states, wet-road materials and grip, puddles, spray, wind/vegetation response, dynamic lighting and reflections. Make weather gameplay-relevant only where tested and communicated.

# PART IV — VEHICLES AND GARAGE

## 13. Vehicle roster
Create an expandable, quality-first roster. Long-term target: 30+ vehicles only if asset, licensing, memory and production budgets support it. Categories: hypercars, supercars, sports cars, coupes, sport sedans, muscle cars, drift cars, rally cars, GT/race cars, electric performance cars and original concept vehicles.

Use original fictional designs or licensed models. No protected brand designs, logos or trade dress without permission.

Each production car needs a distinct exterior, wheels/tires, glass/lights/trim, interior where supported, dashboard, steering wheel, seats, mirrors, PBR materials, high-quality textures, rigs/animated parts, collision geometry, LODs, audio profile, handling data and UI thumbnail.

No primitive placeholder or low-poly blockout is acceptable as a final premium vehicle. Development placeholders must be labeled and tracked for replacement.

## 14. Vehicle physics data
Define mass, center of mass, power/torque curves, drivetrain, ratios, acceleration, speed behavior, braking, grip, suspension, aero, steering, differential where supported, boost and damage response. Cars must feel different, not just have different top-speed values.

## 15. Garage and customization
Premium 3D garage/showroom with rotating inspection, interior/exterior camera, comparison, live preview, paint/materials, rims, tires, body kits, aero, spoilers, lighting, stickers, decals, plates, supported interior customization and layered livery editor with transforms, undo/redo and save slots.

## 16. Upgrades and tuning
Engine, turbo where appropriate, transmission, suspension, tires, brakes, aero, weight reduction, cooling, boost and differential/handling tuning. Offer beginner presets and advanced controls, show expected effects and avoid pay-to-win.

# PART V — DRIVERS AND AVATAR

## 17. Drivers
Preserve existing drivers only after source audit. Support profile, biography, visual identity, outfits and optional specializations. If perks affect gameplay, explain and balance them; do not claim decorative drivers affect handling.

## 18. Avatar
Where in scope: face, hair, outfits, shoes, accessories, helmets, gloves and racing suits. Use original or licensed assets; rig and animate consistently with engine and target devices.

# PART VI — MUSIC AND K-POP IDENTITY

## 19. Music direction
Explore K-pop, hip-hop, EDM, dark trap, Jersey club, electronic pop, racing techno and funk/electro-funk. K-pop: Korean + English. J-pop: Japanese + English. Avoid forced three-language mixtures. Favor expressive natural-sounding vocals and quality production. All music, vocals and samples must be original or licensed.

## 20. Historical music decisions to audit
REDLINE; FLASH MODE; OVERDRIVE A duet/collaboration concept; NIGHT SHIFT; TOP CLASS; GARAGE THEME A. Retrieve actual masters, stems, lyrics, versions and rights. Do not claim integration until files are present and tested. Do not rewrite locked source material without authorization.

## 21. In-game audio
Radio, playlists, selection, race/garage/menu/event/victory music, destination ambience, separate volume controls, crossfade, adaptive transitions and optional beat-synced effects. Music must not mask driving cues. Include mute and accessibility options.

# PART VII — CAREER, ECONOMY AND PROGRESSION

## 22. Career
Progress from newcomer through local events, first championships, specialized disciplines, regional competition, professional events, fictional international competitions, elite invitations and final championship. Add rivalries, optional objectives, unlock conditions and event stories without excessive interruption.

## 23. Economy
Transparent credits, XP, reputation, trophies, badges and event rewards. No mandatory real-money purchases or pay-to-win progression. Define offline behavior and clear purchase confirmation if purchases exist.

## 24. Unlocks
Vehicles, tracks, liveries, cosmetics, drivers, events, upgrades and music-themed rewards. Requirements must be visible and saved reliably.

# PART VIII — AI OPPONENTS

## 25. Racing AI
Track following, racing line, braking points, corner entry/exit, overtaking, defense, collision avoidance, recovery, traffic awareness, weather adaptation where supported and boost use. Personality archetypes: aggressive, defensive, technical, balanced and opportunistic. Difficulties: Easy, Normal, Hard, Expert, Elite, only after balancing. No obvious teleportation or arbitrary speed cheats.

# PART IX — MULTIPLAYER

## 26. Online
Design matchmaking, public/private rooms, invitations, synchronized races, reconnect, disconnect handling, validated results, leaderboards, server-authoritative critical state where feasible, anti-cheat and privacy. Candidate lobby sizes 1v1, 4, 8 and larger only if tested. Never label bot races as online multiplayer.

## 27. Local
Evaluate LAN/Wi-Fi local play only if reliably supported. Define discovery, host, synchronization, version compatibility and reconnect. Test multiple physical devices; a single-device simulation is not validation.

# PART X — UI, CAMERA AND ACCESSIBILITY

## 28. Navigation
Main Menu, Career, World/Track Selection, Garage, Vehicles, Events, Championships, Multiplayer, Music, Customization, Profile, Leaderboards and Settings. Include loading, empty, error, locked and offline states. Use polished transitions and purposeful accent lighting; avoid excessive neon.

## 29. HUD
Speed/units, gear, RPM, position, lap, timer, sectors, best lap, minimap, boost, drift score, damage, tire state when relevant and race prompts.

Touch controls: steering, throttle, brake, handbrake, boost, camera and pause. Allow repositioning, scale, opacity and steering options. Controller support if feasible.

## 30. Cameras
Chase, close chase, hood, cockpit, bumper, cinematic and replay. Communicate speed without discomfort; expose sensitivity and shake controls.

## 31. Accessibility
Remappable controls, HUD scaling, contrast options, subtitles, audio sliders, driving assists, reduced camera shake, clear iconography, km/h and mph, tutorial replay.

# PART XI — AUDIO AND VFX

## 32. Vehicle audio
Distinct engine/exhaust profiles with RPM/load behavior where possible, turbo, shifts, tire squeal, braking, collisions, wind and surface sounds. Do not use one generic oscillator as the final engine sound for every vehicle.

## 33. World audio and effects
Location ambience, spectators, announcers, menus, garage, rewards and countdowns. VFX: tire smoke, sparks, dust, water spray, reflections, lighting, particles, boost, speed, collisions, tire marks and weather. All effects must scale by quality profile.

# PART XII — TECHNICAL DESIGN

## 34. Engine selection
Evaluate Godot, Unity and Unreal against Android export, vehicle physics, rendering, asset pipeline, profiling, multiplayer, reproducible builds, team familiarity, license/service cost, device memory and source compatibility. Select and document the best fit. Do not migrate engines without technical justification.

## 35. Modular architecture
Maintain clear modules: Core/Bootstrap; Game State; Vehicle Controller; Vehicle Physics; Tire/Surface Model; Track/Checkpoint; World/Environment; Race Manager; AI Driver; Career/Progression; Garage; Upgrade/Tuning; Music/Radio; Audio; UI/HUD; Save/Serialization; Settings/Input; Replay/Ghost; Multiplayer; Asset Registry; Diagnostics.

Define interfaces, data ownership, event flow and lifecycle. Avoid a monolithic manager.

## 36. Data-driven content
Use structured vehicle, track, event, AI and reward definitions. Validate required fields on load. Version schemas and support migrations. Avoid scattered hard-coded tuning values.

## 37. Saves
Persist profile, career, owned vehicles, upgrades, tuning, cosmetics/liveries, settings, best times, records and rewards. Include schema versioning, corruption handling, backup/recovery and migration tests. Cloud sync only if a real backend is secured and implemented.

## 38. Performance
LOD, culling, batching/instancing, texture compression/mipmaps, async loading, pooling, audio streaming, memory budgets, shader control, draw-call profiling, thermal/battery testing and dynamic resolution. Test low/mid/high-tier Android devices where available. Record exact device, OS, build, preset, resolution, duration, average FPS, frame-time percentiles, memory and thermal behavior. Never fabricate results.

## 39. Security and privacy
Never commit API keys, tokens, signing keys or private data. Use secure environment variables/secret stores. Validate server input, minimize personal data and document account/data deletion if accounts are introduced.

# PART XIII — ASSET PIPELINE AND ART BIBLE

## 40. Asset audit
Inspect BGS_ASSET_LIBRARY/K-POP_OVERDRIVE, BGS_ASSET_LIBRARY/K-POP_OVERDRIVE_2 and other shared libraries when accessible. Inventory cars, wheels, interiors, drivers, rigs, animations, tracks, roads, buildings, vegetation, textures, materials, UI, music, SFX and VFX.

For each asset record path, format, size, hash, license, compatibility, quality, import settings and integration state. Inspect/extract archives safely. Never claim extraction unless completed.

## 41. Missing assets
Prioritize premium vehicles, wheels/tires/interiors, track geometry, AZURE MARINA buildings/water/vegetation/props, other environments, characters/animation, audio/music, VFX and UI. Use original or licensed assets and maintain attribution. Avoid voxel/cube-like final models unless deliberately chosen for an optional style. Avoid neon everywhere.

# PART XIV — PLUS ULTRA INNOVATION PASS

## 42. Feature discovery
After the audit, assess additional systems such as:
- Sector telemetry, racing-line analysis, brake/throttle traces, ghosts, replay timeline, personal-best comparison, setup presets and post-race driving coach.
- Photo mode, garage/showroom sharing, custom events, seasonal dressing, event boards and community challenges.
- Leagues, tournaments, weekly challenges, skill rankings, mastery rewards and rival ghosts.
- Layered livery editor, decal transforms, metallic/matte/pearlescent/clear-coat materials and saved presets.
- Cinematic intros, podium animations, dynamic replay cameras, garage lighting and destination soundscapes.
- Music festivals, K-pop events, original music challenges and safe music-reactive effects.

These are candidates, not automatic commitments. Score ideas by player value, effort, risk, asset dependencies and performance cost. Implement high-value feasible additions and document deferred ideas.

# PART XV — QA AND ACCEPTANCE

## 43. Test strategy
Unit, integration, functional, regression, save/migration, physics, track/checkpoint, AI, UI, audio, performance, memory/thermal, Android install/launch and multiplayer tests if applicable.

## 44. End-to-end scenario
Cold launch → BGS/game intro → main menu → garage → vehicle selection → customization → track selection → race load → grid/countdown → driving → drift → boost → collision/recovery → pause/resume → finish → results/rewards → save → menu → relaunch → persistence check.

Repeat on AZURE MARINA GRAND PRIX and LAGOON VELOCITY. Test route validation, checkpoints, AI lines, collisions, performance and visual quality.

## 45. Definition of Done
A feature is complete only when implementation exists, expected behavior is documented, relevant tests have run, failures are resolved or documented, integration is complete and status is recorded.

A build is verified only when build environment/command are recorded, compilation succeeds, APK exists, APK installs on target device/emulator, critical flows are tested and limitations are listed. Never fabricate tests, benchmarks, screenshots, builds or implementation status.

# PART XVI — BGS IDENTITY AND RELEASE

## 46. Intro
Black screen → original K-POP OVERDRIVE EXTRA logo animation → BLIZZARD GAME STUDIO identity → LESS TALK, MORE PLAY → loading → main menu. Add original vehicle cinematic. Keep BGS identity tasteful and avoid HUD clutter.

## 47. Deliverables
Complete engine source, reproducible build instructions, GDD/TDD, asset/license inventory, QA report, known issues, Android APK, checksum, release notes, version info and real screenshots/video from the running build. Provide source ZIP as companion where useful. APK is the priority. No web page or 2D mock-up as substitute for the final 3D game.

# PART XVII — ROADMAP

## 48. Suggested phases
0 Discovery: audit, feature matrix, asset inventory, risk and migration plan.
1 Foundation: engine choice, project structure, build pipeline, input, saves, profiling and scene flow.
2 Driving vertical slice: one production vehicle, test track, physics, camera, HUD, race lifecycle and Android performance.
3 Vehicle/garage: data pipeline, garage, tuning, customization and audio.
4 Worlds/tracks: preserve existing circuits; build AZURE MARINA, GRAND PRIX and LAGOON VELOCITY.
5 Career/content: progression, events, rewards, AI, music and unlocks.
6 Polish: VFX, replay, photo mode, telemetry and selected Plus Ultra additions.
7 Multiplayer: only after infrastructure is selected, secured and testable.
8 QA/release: device matrix, regression, Android packaging and install tests.

Do not invent dates or completion percentages. Estimate after the audit.

# FINAL DIRECTIVE

Use both original projects as the foundation. Preserve valuable work, complete missing systems, repair broken ones, replace weak systems when justified, and add original features that improve the player experience.

AZURE MARINA is a secondary identity and destination reference, with two required experiences:
- AZURE MARINA GRAND PRIX — main destination circuit.
- LAGOON VELOCITY — distinct special track and event.

Target Full HD presentation with scalable quality and honest device-specific performance claims. Claude must contribute its own high-value design and engineering ideas. This specification is a foundation, not a ceiling. Match ambition with working code, quality assets, real tests and transparent evidence.

**NO SHORTCUTS. NO FAKE FEATURES. NO FAKE BUILDS.**
**PLUS ULTRA. BEYOND LIMITS.**
**BLIZZARD GAME STUDIO — LESS TALK, MORE PLAY.**
