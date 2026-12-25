# DOOM-Style FPS

Godot repositories for DOOM remakes, DOOM-style retro shooters, projects that run the actual 1993 DOOM engine inside Godot, and WAD tooling.

Last reviewed: 2026-12-25.

There is no single large-scale full remake of DOOM in Godot; the significant work falls into three groups: embedding the real DOOM engine in Godot, DOOM-style FPS clones, and WAD map/tool support.

## Running the Actual DOOM Engine Inside Godot

| Repository | Approach | Notes |
|---|---|---|
| [ashtonmeuser/godot-wasm-doom](https://github.com/ashtonmeuser/godot-wasm-doom) | WebAssembly | Runs a precompiled Wasm port of 1993 DOOM inside Godot 4.3 using the Godot Wasm addon; the glue is about 34 lines of GDScript, with rendering, input, and timing bridged from Wasm memory to Godot textures. |
| [adamscott/godot-doom-node](https://github.com/adamscott/godot-doom-node) | GDExtension | Node that runs DOOM inside Godot via a C/C++ GDExtension; subject of a GodotCon 2023 talk, MIT licensed, includes a demo project. |
| [jorisvddonk/doom-godot](https://github.com/jorisvddonk/doom-godot) | GDExtension (PureDOOM) | Godot 4.1 GDExtension addon that embeds DOOM using the PureDOOM source port; requires your own IWAD or FreeDoom. |
| [SlateyDev/godoom](https://github.com/SlateyDev/godoom) | GDExtension (doomgeneric) | Runs DOOM inside Godot with a demo project; the README lists Windows-only support and no sound. |

## DOOM-Style Clones and Studies

| Repository | Inspired by | Notes |
|---|---|---|
| [HooniusDev/GoDoM](https://github.com/HooniusDev/GoDoM) | DOOM 2 | FPS school project in DOOM 2 style with Blender-modeled levels; GDScript, MIT licensed, basic weapons implemented. |
| [Miziziziz/DoomClone](https://github.com/Miziziziz/DoomClone) | DOOM | Simple GDScript DOOM clone with sprite-based enemies, built in the author's [YouTube tutorial](https://www.youtube.com/watch?v=LbyyjmOji0M); MIT licensed. |
| [BenVuong/GodotFPSDoomClone](https://github.com/BenVuong/GodotFPSDoomClone) | DOOM | Retro FPS in the style of DOOM using GDScript and C#; playable build on itch.io. |
| [DogedomStudioS/Doomed](https://github.com/DogedomStudioS/Doomed) | DOOM | Small GDScript project demonstrating DOOM-like billboard sprite rendering with player and imp enemy scripts. |
| [Windastella/fps-game](https://github.com/Windastella/fps-game) | DOOM | Open-source Godot project aiming to build an FPS similar to DOOM. |
| [rdparedes/doom-godot](https://github.com/rdparedes/doom-godot) | Wolfenstein 3D / DOOM | Ray-casting rendering demo made in Godot, in the style of early id Software engines. |
| [unfa/liblast](https://github.com/unfa/liblast) | Sci-fi multiplayer FPS | Archived GitHub mirror of a substantial MIT-licensed Godot sci-fi FPS with source, assets, design material, screenshots, and multiplayer systems; useful for FPS code and industrial/station-like environments. |
| [yql5213576/Sci-Fi-FPS-game-for-godot-4](https://github.com/yql5213576/Sci-Fi-FPS-game-for-godot-4) | Sci-fi FPS prototype | Larger Godot 4 FPS project with futuristic environments, original characters, weapons, combat systems, and several playable scenes; requires Git LFS. |
| [BenMcLean/WolfSharp](https://github.com/BenMcLean/WolfSharp) | Wolfenstein 3D | Godot 4 C# reimplementation of the Wolfenstein 3-D engine for VR, successor to the author's archived WOLF3D-Godot; loads the original game files, GPL-2.0. |
| [JamesK89/godot-wolf](https://github.com/JamesK89/godot-wolf) | Wolfenstein 3D | Godot 3 port that needs the shareware or registered data files; GPL-3.0. |
| [bearlikelion/BoomerShooter](https://github.com/bearlikelion/BoomerShooter) | Boomer shooter | Weekend prototype built to study state machines; Godot 4.7, browser build, MIT licensed. |
| [skyelynwaddell/vector0-godot](https://github.com/skyelynwaddell/vector0-godot) | Quake-era FPS | Retro FPS engine using FuncGodot and TrenchBroom maps; Godot 4.3, GPL-2.0. |
| [ShadowFungi/Mossism](https://github.com/ShadowFungi/Mossism) | Quake | Early Quake-style FPS for Godot 4.4; zlib licensed. |
| [BluesM18A1/Gladiator-2094](https://codeberg.org/BluesM18A1/Gladiator-2094) | Boomer shooter | Free arcade-style C# FPS; hosted on Codeberg. |
| [sunder/sunder](https://codeberg.org/sunder/sunder) | Fast-paced shooter | Free-software shooter, unfinished and open to contributors; hosted on Codeberg, AGPL-3.0. |
| [solver-orgz/project-solver](https://codeberg.org/solver-orgz/project-solver) | Counter-Strike | Tactical FPS in development for Godot; hosted on Codeberg, AGPL-3.0. |
| [CrazyWars/CrazyWars](https://codeberg.org/CrazyWars/CrazyWars) | Multiplayer FPS | Separate client and server Godot projects with downloadable releases; hosted on Codeberg. |
| [Liblast/liblast-framework](https://codeberg.org/Liblast/liblast-framework) | Sci-fi multiplayer FPS | Godot 4 systems for online FPS development, made for Liblast; hosted on Codeberg, MIT licensed. |
| [Huitsi/PhantomOverload](https://codeberg.org/Huitsi/PhantomOverload) | Atmospheric FPS | Hunt phantoms in procedurally generated worlds, with four world types and three modes; Godot 4.7, hosted on Codeberg, GPL-3.0. |
| [Power-Run/Power-Run](https://codeberg.org/Power-Run/Power-Run) | Battle royale | First-person shooter set in a generated world; Godot 4.8, hosted on Codeberg, AGPL-3.0. |
| [Pixificial/3d-project](https://codeberg.org/Pixificial/3d-project) | Movement FPS | Godot 3 base for fast first-person movement, meant for reuse in other free games; hosted on Codeberg, GPL-3.0. |
| [VortexFPS/VortexArena](https://github.com/VortexFPS/VortexArena) | Xonotic | Fast arena shooter rebuilt in C# from Xonotic; Godot 4.6. |
| [Demetrius-Dixon/Monkanics](https://github.com/Demetrius-Dixon/Monkanics) | Arena shooter | Free monkey-themed arena shooter for Windows and Linux; Godot 4.8. |
| [vaibhavpandeyvpz/kylr](https://github.com/vaibhavpandeyvpz/kylr) | Arena shooter | Robot arena shooter with ten weapons, bots, and online play; Apache-2.0. |
| [FelicePollano/Boom](https://github.com/FelicePollano/Boom) | Old-school FPS | Simple but playable retro FPS using navigation meshes; MIT licensed. |
| [zees-games/game-fatal-contact](https://github.com/zees-games/game-fatal-contact) | Movement shooter | Sliding, wall running, bunny hopping, and surfing across seven modes; Godot 4.7, MIT licensed. |
| [MezzoSplash/gevechtspel2](https://github.com/MezzoSplash/gevechtspel2) | Arena FPS | Multiplayer shooter with surfing and style tricks for Linux and Windows; Godot 4.7. |
| [ash4rk/guake](https://github.com/ash4rk/guake) | Quake | Fast multiplayer shooter in development; Godot 4.0, MIT-licensed code. |
| [Bauxitedev/meteorite](https://github.com/Bauxitedev/meteorite) | Metroid Prime | Low-resolution metroidvania FPS made for LOWREZJAM 2018; Godot 3. |
| [brodcoli/Godot-Small-FPS](https://github.com/brodcoli/Godot-Small-FPS) | Small FPS | Compact example game updated from Godot 3.3 to 4.6; CC0-1.0. |
| [w84death/the-complex-project](https://github.com/w84death/the-complex-project) | Multiplayer FPS | Prototype that loads TrenchBroom maps through Qodot; Godot 3, MIT licensed. |
| [AetherRadar/operation-steel-tide](https://github.com/AetherRadar/operation-steel-tide) | Tactical extraction shooter | C# game with AI squadmates, online co-op, and 5v5 demolition; Godot 4, MIT licensed, README in Chinese and English. |
| [godotengine/tps-demo](https://github.com/godotengine/tps-demo) | Third-person shooters | Official Godot third-person shooter demo with high-quality assets and lighting; Godot 4.7. |
| [JohnnyRouddro/Godot_Third_Person_Shooter](https://github.com/JohnnyRouddro/Godot_Third_Person_Shooter) | Third-person shooters | Third-person shooter project; Godot 3. |
| [Droivox/godot-engine-fps](https://github.com/Droivox/godot-engine-fps) | First-person shooters | Open first-person shooter project; Godot 3, MIT licensed. |
| [lucassene/CapsuleWars](https://github.com/lucassene/CapsuleWars) | Quake III Arena | Short multiplayer matches for up to six players; Godot 3. |
| [Janders1800/Godot-Tournament](https://github.com/Janders1800/Godot-Tournament) | Unreal Tournament | Fast FPS controller and arena project; Godot 3 with C#, MIT licensed. |
| [grazianobolla/ricepot](https://github.com/grazianobolla/ricepot) | Multiplayer shooters | Multiplayer first-person game with its own networking code; Godot 4.1 with C#. |
| [Travh98/fpsdeathmatch](https://github.com/Travh98/fpsdeathmatch) | Deathmatch shooters | Teaching project for the GodotCon Boston 2025 multiplayer workshop; Godot 4.4, MIT licensed. |
| [ikilinc1/-Godot-Engine-Retro-3D-FPS](https://github.com/ikilinc1/-Godot-Engine-Retro-3D-FPS) | Retro FPS games | Finished basic retro FPS; Godot 3. |
| [FunNoober/SierraSandstormGame](https://github.com/FunNoober/SierraSandstormGame) | First-person shooters | Source of a cancelled FPS; Godot 3, MIT licensed. |
| [unfa/FPS](https://github.com/unfa/FPS) | First-person shooters | Second attempt at an FPS by the developer unfa; Godot 3, MIT licensed. |
| [nixfred/sigkill](https://github.com/nixfred/sigkill) | First-person shooters | Pre-alpha native Linux shooter about hunting rogue daemons inside a computer; Godot 4.7, MIT licensed. |
| [voithos/uprooted](https://github.com/voithos/uprooted) | First-person jam shooters | Global Game Jam 2023 game made in 48 hours; Godot 3. |
| [2nafish117/gdoom](https://github.com/2nafish117/gdoom) | DOOM | Study of DOOM-style mechanics; Godot 3. |
| [RezAIT00/breakwater](https://github.com/RezAIT00/breakwater) | Single-player FPS campaigns | Four operations on a North Atlantic relay station, playable in a browser; Godot 4.5. |
| [sundowns/fools-gold](https://github.com/sundowns/fools-gold) | Retro FPS games | Made for a 7 Day FPS jam; Godot 3. |
| [Raccoon-Formality/Scaling-Up-Industries](https://github.com/Raccoon-Formality/Scaling-Up-Industries) | Sci-fi shooters | Sci-fi FPS made for Game Off 2023; Godot 3. |
| [Ghaiyur/Untitled-fps](https://github.com/Ghaiyur/Untitled-fps) | Boomer shooters | Small boomer shooter; Godot 3. |
| [Lunavael-Studios/IONFALL](https://github.com/Lunavael-Studios/IONFALL) | Arena shooters | Sci-fi arena shooter with bots or friends for Android, Windows, Linux, and the web; Godot 4.7, MIT licensed. |
| [Ai-Sukmoren/TECTICA](https://github.com/Ai-Sukmoren/TECTICA) | Tactical shooters | Military shooter playable top-down or in first person, with campaign, zombie, and online modes; Godot 4.7. |
| [Checkmate-Chris1/lucifers-colosseum](https://github.com/Checkmate-Chris1/lucifers-colosseum) | Roguelike arena shooters | Round-based FPS about an experienced sinner; Godot 4.6. |
| [neonmoe/ascension-by-explosion](https://github.com/neonmoe/ascension-by-explosion) | Rocket-jumping shooters | Endless arena FPS with a rocket launcher as its only weapon; Godot 2-era. |
| [Nerolithos/Disinfest_Inc.](https://github.com/Nerolithos/Disinfest_Inc.) | Liminal-space shooters | Cel-shaded first- and third-person shooter in endless liminal spaces, made with AI help; Godot 4.7. |
| [GravityI/kilvault](https://github.com/GravityI/kilvault) | Procedural shooters | FPS with procedurally generated stages, made as a college project; Godot 3, MIT licensed. |
| [ForLoveOfCats/SkyOfSteel](https://github.com/ForLoveOfCats/SkyOfSteel) | Building and shooting games | Unfinished multiplayer building game; archived; Godot 3 with C#, MIT licensed. |
| [Mickeon/team-fortress-jumper](https://github.com/Mickeon/team-fortress-jumper) | Team Fortress 2 | Demo that recreates the feel of rocket jumping; Godot 4.5, MIT licensed. |
| [Miziziziz/PrincessMononokeFPS](https://github.com/Miziziziz/PrincessMononokeFPS) | First-person fan games | First-person combat inspired by Princess Mononoke; Godot 3. |
| [CosineGaming/nv-moba](https://github.com/CosineGaming/nv-moba) | Overwatch and Zineth | Team game about movement with no shooting; Godot 3, AGPL-3.0 licensed. |
| [DeStout/MannequinShooter](https://github.com/DeStout/MannequinShooter) | Arena shooters | FPS with bots, a scoreboard, and campaign enemies; Godot 4.4, MIT licensed. |
| [ssube/zombie-game](https://github.com/ssube/zombie-game) | Quake III Arena | Zombie shooter set in a small town, built on an entity-component system; Godot 4.5, GPL-3.0 licensed. |
| [LudumDare41/LD41](https://github.com/LudumDare41/LD41) | FPS and maze hybrids | Way Out, a survival FPS inside a maze, made for Ludum Dare 41; Godot 3, MIT licensed. |

## WAD Tools and DOOM Utilities

| Repository | Use case | Notes |
|---|---|---|
| [DataPlusProgram/GodotWadImporter](https://github.com/DataPlusProgram/GodotWadImporter) | WAD map import | Godot 4 plugin that imports DOOM WAD maps as playable geometry, supporting default DOOM linetypes and some Boom linetypes; includes a character controller with movement, shooting, and weapon switching. |
| [Chaosus/GDWADLevelLoader](https://github.com/Chaosus/GDWADLevelLoader) | WAD level loading | GDScript loader that reads WAD levels from DOOM-alike games and renders them as line meshes; older Godot 3-era project, includes a Freedoom test file. |
| [popcar2/CleanDoom](https://github.com/popcar2/CleanDoom) | DOOM mod launcher | Modern DOOM mod launcher built in Godot with drag-and-drop WAD management, profiles, and GZDoom support. |
| [func-godot/func_godot_plugin](https://github.com/func-godot/func_godot_plugin) | Quake map import | Godot 4 plugin that generates scenes from Quake and Valve map files, for use with editors such as TrenchBroom; MIT licensed. |
| [jitspoe/godot_bsp_importer](https://github.com/jitspoe/godot_bsp_importer) | Quake BSP import | Imports Quake BSP and BSP2 files; Quake 2, Quake 3, and Half-Life support is in progress. MIT licensed. |
| [alanfischer/goldsrc-godot](https://github.com/alanfischer/goldsrc-godot) | Half-Life asset import | GDExtension that loads GoldSrc BSP maps, MDL models, SPR sprites, and WAD textures; MIT licensed. |
