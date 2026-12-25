# GTA Reimplementations and References

Godot-family GTA projects, plus non-Godot reference engines useful for understanding GTA1's map data, asset formats, and game structure when building a Godot clone.

Last reviewed: 2026-12-25.

## GTA1 / GTA2-Style Godot Projects

These are the closest public Godot matches found for the original top-down Grand Theft Auto lineage. They are GTA-style or GTA1/GTA2-inspired projects, not verified drop-in GTA1 data reimplementations.

| Repository | Inspired by | Notes |
|---|---|---|
| [Luramoth/the-waffle-house](https://github.com/Luramoth/the-waffle-house) | Classic GTA clone | GDScript project with `project.godot`, maps, scripts, and assets; README describes it as a classic GTA clone. |
| [jasondong971/mini-gta-prototype](https://github.com/jasondong971/mini-gta-prototype) | Mini GTA prototype | Godot 4 prototype with scenes, scripts, and `project.godot`; small GTA-style reference project. |
| [ShivamKR12/GTA-Mobile](https://github.com/ShivamKR12/GTA-Mobile) | GTA-like mobile/desktop game | GDScript GTA-like Godot project with car, city, character, weapon, control, and export folders; README frames it as a car demo for Godot 4. |
| [PoloBrn/GTA-Like-Godot2D](https://github.com/PoloBrn/GTA-Like-Godot2D) | GTA-like 2D build | Repository contains exported Linux and Windows builds of a GTA-2D-like Godot project rather than the full source project. |
| [sSika6K/gta-like-godot](https://github.com/sSika6K/gta-like-godot) | GTA-like prototype | Small GDScript Godot project with `project.godot`, player folder, and assets. |
| [chmod36/neon-harbor](https://github.com/chmod36/neon-harbor) | Top-down GTA | Top-down 2D open world with stealable cars and boats, police, side jobs, and a nine-mission story; Godot 4.7. |

## Other Godot / Redot GTA-Style Implementations

| Repository | Inspired by | Notes |
|---|---|---|
| [openfw-game/OpenLiberty](https://github.com/openfw-game/OpenLiberty) | GTA III | GTA III reimplementation in Godot/Redot Engine. Loads original map and collision data, streams models and textures from the player-supplied game files. Most mature GTA-style project in the Godot ecosystem; study it for how to structure a GTA-style Godot project. |
| [mehulkapadia5/open-theft-auto](https://github.com/mehulkapadia5/open-theft-auto) | GTA-style sandbox | Godot 4.6 open-world sandbox in pure GDScript with procedural city, walking, driving, flying, shooting, wanted/police system, and day/night cycle; 3D GTA-style rather than GTA1 top-down. |
| [AdilsonThiago/Godot-City](https://github.com/AdilsonThiago/Godot-City) | GTA-style city tutorial | Godot 4 city project from a "Creating a GTA game in Godot 4" tutorial, with city, police car, player, NPC, and vehicle scripts/scenes. |
| [rafalagoon/tallergodot_2024Q4](https://github.com/rafalagoon/tallergodot_2024Q4) | GTA workshop project | Spanish Godot workshop material for a GTA-themed project; includes `project.godot`, assets, and scenes. |
| [kamalesh404/Madras-Drift](https://github.com/kamalesh404/Madras-Drift) | Open-world driving | Third-person Godot 4.6 driving and exploration game in active development; MIT licensed. |
| [openfw-game/defy](https://github.com/openfw-game/defy) | GTA series | Open-world game focused on customization and modding; Godot 4.3, MIT licensed. |
| [webgl-games/opencity](https://github.com/webgl-games/opencity) | Open-world driving | Prototype with walking, cars, a truck, a helicopter, and stunt ramps; Godot 4.7, MIT licensed. |
| [GarvGoyal0083/Wanted-City-Game](https://github.com/GarvGoyal0083/Wanted-City-Game) | GTA series | "Wanted City", with stolen cars, jobs, police chases, and flying around a coastal city; Godot 4.7. |
| [openfw-game/crawling-agony](https://github.com/openfw-game/crawling-agony) | Project Zomboid | Open-world survival game meant as an open alternative; Godot 4.3, MIT licensed. |
| [MxAshUp/spamboy-godot](https://github.com/MxAshUp/spamboy-godot) | Paperboy | Work as a junk mail carrier who stuffs flyers into mailboxes; Godot 3, MIT licensed. |

## GTA1 Reference Implementations (Non-Godot)

These are not Godot projects, but are the best open-source references for GTA1's map layout, block/sprite data, vehicle physics, and game logic.

| Repository | Language | Notes |
|---|---|---|
| [codenamecpp/carnage3d](https://github.com/codenamecpp/carnage3d) | C++ | Full GTA1 reimplementation with a web build. Uses Box2D for physics and OpenGL for rendering. The primary technical reference for accurate GTA1 pedestrian AI, vehicle handling, and mission triggers. |
| [GitExl/GTAViewer](https://github.com/GitExl/GTAViewer) | Python | Map/asset viewer for GTA1, GTA1 demos, GTA London, and GTA2. Parses and dumps sprite atlases, block tile textures, and map structure — essential for understanding GTA1 data formats before writing an importer. |
| [madebr/OpenGTA](https://github.com/madebr/OpenGTA) | C | Copy of the original OpenGTA project; older and less active, but documents the GTA1 file format and engine loop in C. Treat as historical reference. |
