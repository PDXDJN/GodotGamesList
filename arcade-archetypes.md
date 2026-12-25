# Arcade Game Archetypes

A practical taxonomy for finding Godot repositories by old-school arcade design pattern. Most games are hybrids, so repositories may fit more than one section.

Last reviewed: 2026-12-25.

## Top-Level Taxonomy

| Family | Archetypes in this list |
|---|---|
| Shooters | Fixed-screen shooters, scrolling shooters, run-and-gun, light-gun, rail shooters, vehicle/cockpit action, DOOM-style FPS |
| Movement and space control | Maze chase, platformers, brawlers, fighting games, racing, sports, endless runners, climbing action |
| Pattern and pressure games | Puzzle arcade, action puzzle, tile-transform/avoidance, Qix-style area-claim, survival/endurance, score attack, tube shooters |
| Performance and physical arcade | Rhythm/music, pinball, redemption/ticket, whac-a-mole and reflex-tap |
| Cognitive challenge and progression | Skill and knowledge games, roguelikes/roguelites, GTA-style top-down open world |
| Hybrids | Arcade adventure and action-adventure |

## 1. Fixed-Screen Shooters

Enemies attack from above or across a single screen while the player moves in a limited zone.

Classic examples: Space Invaders, Galaga, Galaxian.

Core loop: dodge, shoot, survive waves.

Design DNA: enemy formations, attack patterns, power-ups, score chasing.

| Repository | Inspired by | Notes |
|---|---|---|
| [drxwat/godot-invaders](https://github.com/drxwat/godot-invaders) | Space Invaders | Direct Space Invaders clone made in Godot 4. |
| [Jazuk1970/godot-space_invaders](https://github.com/Jazuk1970/godot-space_invaders) | Space Invaders | Godot Space Invaders remake with scenes, scripts, fonts, graphics, and sound assets. |
| [Hernandez712/SpaceInvaders-Godot](https://github.com/Hernandez712/SpaceInvaders-Godot) | Space Invaders | Godot 4.4 clone with retro gameplay and wave-based attacks. |
| [TNicolleDev/SpaceInvaders](https://github.com/TNicolleDev/SpaceInvaders) | Space Invaders | Compact Godot Space Invaders project with scenes and scripts. |
| [GeekyMonkey/Godot-SpaceInvaders](https://github.com/GeekyMonkey/Godot-SpaceInvaders) | Space Invaders | Godot 4 Space Invaders project with both C# and GDScript versions under `SpaceInvaders_CS` and `SpaceInvaders_GD`. |
| [Yom3n/godot-space-invaders](https://gitlab.com/Yom3n/godot-space-invaders) | Space Invaders | GitLab-hosted Godot Space Invaders project with assets, scenes, scripts, and `project.godot`. |
| [powerhuda/learn-space-invaders-godot](https://gitlab.com/powerhuda/learn-space-invaders-godot) | Space Invaders | GitLab-hosted learning project recreating Space Invaders in Godot. |
| [ibbathon/space-invaders-godot](https://gitlab.com/ibbathon/space-invaders-godot) | Space Invaders | GitLab-hosted Space Invaders recreation used for Godot practice. |
| [johnpitchers/arcade-tribute](https://github.com/johnpitchers/arcade-tribute) | Galaga / Space Invaders | 3D tribute built with Godot 3.5.1. |
| [j4bush14/NebulaFighters](https://github.com/j4bush14/NebulaFighters) | Galaga | Galaga-style project with score management and enemy movement patterns. |
| [maxogod/Save-The-Galaxy](https://github.com/maxogod/Save-The-Galaxy) | Galaga / Space Invaders | 8-bit arcade shoot-'em-up made in Godot. |
| [Janosoft/Galaga](https://github.com/Janosoft/Galaga) | Galaga | Godot 4.x Galaga project with MIT license. |
| [DatHydroGuy/GodotGalaxians](https://github.com/DatHydroGuy/GodotGalaxians) | Galaxian | Godot recreation of the coin-op classic with assets, shaders, scenes, and scripts. |
| [terenctbrobots/godot_galaxian](https://github.com/terenctbrobots/godot_galaxian) | Galaxian | Godot Galaxian project; playable source lives under the `galaxian` folder. |
| [iwoithe/PlanetDefender](https://codeberg.org/iwoithe/PlanetDefender) | Meteor defense | Shoot down meteors to protect a planet; Godot 3, hosted on Codeberg, GPL-3.0. |
| [z810d/BB-sAdventure](https://github.com/z810d/BB-sAdventure) | Galaga | Math-practice shooter for first and second graders, made as a university project; Godot 3, MIT licensed. |

## 2. Scrolling Shooters / Shmups

The screen scrolls automatically or steadily, forcing movement through enemy waves and bullet patterns.

Classic examples: R-Type, Gradius, 1942, Raiden.

Core loop: memorize patterns, dodge projectiles, upgrade weapons.

Subtypes: horizontal shooter, vertical shooter, bullet hell.

| Repository | Inspired by | Notes |
|---|---|---|
| [robotzero/l-well](https://github.com/robotzero/l-well) | R-Type-like horizontal shooter | Godot project with player/enemy bullets, starfield layers, enemies, and level scene. |
| [JSolde/Godot-demo-2D-Side-Scrolling-and-Wraparound-Shooter](https://github.com/JSolde/Godot-demo-2D-Side-Scrolling-and-Wraparound-Shooter) | Defender-like side-scroller | MIT-licensed Godot demo with wraparound world examples for Godot 4.2 and 4.3. |
| [Toxe/godot-defender-clone](https://github.com/Toxe/godot-defender-clone) | Defender | MIT-licensed WIP clone of the 1980s arcade game Defender. |
| [crystal-bit/space-shooter](https://github.com/crystal-bit/space-shooter) | Shoot-'em-up | GPL-3.0 Godot 3 shoot-'em-up created for Hacktoberfest 2019. |
| [jardel-codes/SMHUP](https://github.com/jardel-codes/SMHUP) | Sideways shoot-'em-up | Small Godot shoot-'em-up explicitly described as sideways. |
| [liamchristerry/shmup](https://github.com/liamchristerry/shmup) | Shmup | Simple 2D Godot shoot-'em-up with health, powerups, and progressive enemy waves. |
| [SkyanSam/BulletHellTutorial](https://github.com/SkyanSam/BulletHellTutorial) | Bullet hell | Godot bullet-hell tutorial project with player, bullet, bullet-spawner, and game-over scenes. |
| [jordycimo/bullethell](https://github.com/jordycimo/bullethell) | Bullet hell | Compact GDScript bullet-hell game with player, stamina, UI, and main scenes. |
| [rrdd-repo/GodotBulletHellPrototype](https://github.com/rrdd-repo/GodotBulletHellPrototype) | Bullet hell prototype | Unfinished but runnable Godot prototype with movement, shots, resolution switching, characters, and levels. |
| [Trece1101/Bullet-Rain](https://gitlab.com/Trece1101/Bullet-Rain) | Bullet hell / shmup | GitLab-hosted PC shmup and bullet-hell project made in Godot with GDScript. |
| [djokavex_gamedev/mygames/yabh](https://gitlab.com/djokavex_gamedev/mygames/yabh) | Bullet hell | GitLab-hosted "Yet Another Bullet Hell" Godot project. |
| [jaerrib/photon-frenzy](https://codeberg.org/jaerrib/photon-frenzy) | Space shooter | Wave-based shooter with bombers, saucers, and homing missiles that grew out of a beginner course project; Godot 4.4, hosted on Codeberg, AGPL-3.0 (the README says the artwork's author is unknown). |
| [one-winged-craft/gogodotjam-growth](https://codeberg.org/one-winged-craft/gogodotjam-growth) | Shoot 'em up | "Stash'em up", a GoGodotJam 2021 entry with several weapon types and enemy loot; Godot 3, hosted on Codeberg, MIT-licensed code. |
| [rajin-s/hyperspace_drifter](https://github.com/rajin-s/hyperspace_drifter) | Shmup | Compact 2019 shoot-'em-up project; Godot 3, LGPL-3.0. |
| [renato-grottesi/moonarchists](https://github.com/renato-grottesi/moonarchists) | Orbital shmup | Rebel moons fight for control of their planetary systems; GitHub Game Off 2020 entry, Godot 3, MIT licensed. |
| [samuelbigos/break_the_sky](https://github.com/samuelbigos/break_the_sky) | Fleet-command shmup | Hold out against Martians by commanding a fleet; Godot 4.2, MIT licensed. |
| [Rocknight-Studios/FreyjaTheWildCats](https://github.com/Rocknight-Studios/FreyjaTheWildCats) | Norse shoot-'em-up | Freyja's cat-drawn chariot against giants and spirits; Godot 3.0, MIT licensed. |
| [aznoqmous/fish-storm](https://github.com/aznoqmous/fish-storm) | Fish shooter | GitHub Game Off 2025 entry ranked first for graphics and gameplay; Godot 4.5. |
| [TamerSoup625/just-shapes-or-beats](https://github.com/TamerSoup625/just-shapes-or-beats) | Just Shapes & Beats | Open-source take on the music-driven dodging game; Godot 3, MIT licensed. |
| [cobolfoo/godot3-spacegame](https://github.com/cobolfoo/godot3-spacegame) | Classic spaceship shooters | Working multiplayer space game that accompanies a tutorial; Godot 3, MIT licensed. |
| [foosel/pew-pew-pew-danger-zone](https://github.com/foosel/pew-pew-pew-danger-zone) | Score-attack shmups | Health doubles as firepower: losing health earns bullets; Go Godot Jam 4 entry; Godot 4.0, MIT licensed. |
| [Paraldos/ColonyDefender](https://github.com/Paraldos/ColonyDefender) | Atari 2600 shooters | Simple arcade shooter in the style of old Atari 2600 games; Godot 3. |
| [V-ktor/hull-breach](https://github.com/V-ktor/hull-breach) | Underwater shooters | 2D arcade shooter set underwater; Godot 3, MIT licensed. |
| [Beelzenef/StarMadness](https://github.com/Beelzenef/StarMadness) | Classic shmups | Small space shoot 'em up that also suits mobile; Godot 3. |
| [danodin69/LocusBlaster](https://github.com/danodin69/LocusBlaster) | 3D space shooters | Arcade 3D space shooter with simple controls; Godot 3. |

## 3. Maze Chase Games

The player navigates a maze while avoiding or manipulating enemies.

Classic examples: Pac-Man, Ms. Pac-Man, Lady Bug.

Core loop: collect items, evade enemies, use temporary power states.

Design DNA: enemy AI personalities, route optimization, risk/reward pickups.

| Repository | Inspired by | Notes |
|---|---|---|
| [clarkjohn/wizard-chase](https://github.com/clarkjohn/wizard-chase) | Pac-Man / Lock 'n' Chase | Godot 3.3.1 maze-chase game with documented enemy AI. |
| [DOAmaster/PacmanGodot](https://github.com/DOAmaster/PacmanGodot) | Pac-Man | Classic Pac-Man-like gameplay in Godot. |
| [Gianpyy/yet-another-pacman-clone](https://github.com/Gianpyy/yet-another-pacman-clone) | Pac-Man | Pixel-perfect arcade-style clone targeting Godot 4.4 or higher. |
| [Flyboy1010/GodotPacman](https://github.com/Flyboy1010/GodotPacman) | Pac-Man | Pac-Man implementation in Godot using C#. |
| [ClaytonWheeler0205/20GamesMsPacMan](https://github.com/ClaytonWheeler0205/20GamesMsPacMan) | Ms. Pac-Man | 20 Games Challenge entry focused on ghost AI and state machines. |
| [GeorgFH/godot-pacman-relaunch](https://github.com/GeorgFH/godot-pacman-relaunch) | Pac-Man | Recent Godot Pac-Man relaunch project with collectables, enemies, maps, and 3D/scene structure. |
| [Mustafaiqbal2/GodotPacman](https://github.com/Mustafaiqbal2/GodotPacman) | Pac-Man | C# Godot Pac-Man project with scenes, scripts, shaders, and export presets. |
| [3deric/godot-pacman-game](https://github.com/3deric/godot-pacman-game) | Pac-Man | Simple Pac-Man clone; Godot source lives under the `Pacman` folder. |
| [rpanda0421/godot-pacman-demo](https://github.com/rpanda0421/godot-pacman-demo) | Pac-Man | Godot Pac-Man recreation with actor, ghost, map, game, and asset folders. |
| [Oscar_Andres/pacman-godot](https://gitlab.com/Oscar_Andres/pacman-godot) | Pac-Man | GitLab-hosted Pac-Man team project; Godot source lives under the `pac-yours` folder. |
| [iwoithe/Escape](https://codeberg.org/iwoithe/Escape) | Ghost maze | Find keys and the exit in a dungeon full of ghosts; seven levels made for Godot Wild Jam 52, hosted on Codeberg, MIT licensed. |
| [arran-nz/RapidRescue](https://github.com/arran-nz/RapidRescue) | Labyrinth | Reinvention of the maze-shifting board game; Godot 3, GPL-3.0 licensed. |
| [Yatchanek/3D-Maze](https://github.com/Yatchanek/3D-Maze) | 3D maze games | 3D maze project; Godot 4.4, MIT licensed. |
| [tautminas/sphere-in-a-maze](https://github.com/tautminas/sphere-in-a-maze) | Marble mazes | Guide a sphere through mazes with varied challenges; Godot 4.2. |
| [jlcarr/IsoMAZEtric](https://github.com/jlcarr/IsoMAZEtric) | Isometric mazes | 1-bit maze puzzles about reading isometric projections; Godot 3. |
| [pinky39/catmaze](https://github.com/pinky39/catmaze) | Maze puzzles | Lure a cat through mazes with toys or food; Godot 3, GPL-3.0 licensed. |

## 4. Platformers

The player jumps, climbs, avoids hazards, and usually reaches an endpoint or clears a compact stage.

Classic examples: Donkey Kong, Bubble Bobble, Ghosts 'n Goblins.

Core loop: movement precision, timing, enemy avoidance.

Subtypes: single-screen platformer, scrolling platformer, action platformer.

| Repository | Inspired by | Notes |
|---|---|---|
| [brandanstradling/Godot-BubbleBobble-Clone](https://github.com/brandanstradling/Godot-BubbleBobble-Clone) | Bubble Bobble | Godot Bubble Bobble clone with assets, scenes, and `project.godot`. |
| [jeetrayotu/godot-bubble-bobble](https://github.com/jeetrayotu/godot-bubble-bobble) | Bubble Bobble | Godot Bubble Bobble study project with assets, scenes, scripts, and export presets. |
| [JHDev2006/Super-Mario-World-Remastered-Public](https://github.com/JHDev2006/Super-Mario-World-Remastered-Public) | Super Mario World | Public remake/remaster project with added features. |
| [JHDev2006/Super-Mario-Bros.-Remastered-Public](https://github.com/JHDev2006/Super-Mario-Bros.-Remastered-Public) | Super Mario Bros. | Public remake/remaster project based on Super Mario Bros. |
| [charpurrr/SuperMarioSolarEngine](https://github.com/charpurrr/SuperMarioSolarEngine) | Super Mario | Mario-style 2D engine/project in Godot. |
| [marmitoTH/Godot-Sonic-Physics](https://github.com/marmitoTH/Godot-Sonic-Physics) | Classic Sonic | Archived but widely referenced classic Sonic physics recreation. |
| [Moonlight-Team/MoonCast](https://github.com/Moonlight-Team/MoonCast) | Sonic | Godot 4 2D/3D Sonic physics engine. |
| [Topguy100/godot-donkey-kong](https://github.com/Topguy100/godot-donkey-kong) | Donkey Kong | Godot 4 clone of Donkey Kong with levels, sprites, interface, and project source. |
| [Interactive-Media-Projects/Godot-BubbleBobble-Clone-Modified](https://github.com/Interactive-Media-Projects/Godot-BubbleBobble-Clone-Modified) | Bubble Bobble | Modified Godot Bubble Bobble clone with docs, scenes, and modified assets. |
| [vnovus-jam/bag-of-bones](https://gitlab.com/vnovus-jam/bag-of-bones) | Action platformer | GitLab-hosted 2D platformer action arcade game made in Godot using C#. |
| [annaaurora/Find-Billy](https://codeberg.org/annaaurora/Find-Billy) | Jump and run | 2D pixel-art platformer with browser, Windows, and macOS builds; Godot 4.4, hosted on Codeberg, MIT licensed. |
| [rozworld/final-roz-game-new](https://codeberg.org/rozworld/final-roz-game-new) | Speedrun platformer | Complete 2D platformer with 17 levels, slopes, shooting, and enemies; Godot 4.3, hosted on Codeberg. |
| [MysticJungle/jump-bear](https://codeberg.org/MysticJungle/jump-bear) | Precision platformer | Linear 2D platformer with five secrets and no upgrades; Godot 4.6, hosted on Codeberg, CC0-1.0. |
| [NNB/septuple](https://codeberg.org/NNB/septuple) | Precision platformer | Platformer built around a piece of paper that can jump seven times; Godot 3, hosted on Codeberg, GPL-3.0. |
| [NNB/airplane-tower](https://codeberg.org/NNB/airplane-tower) | Two-button platformer | Fly a paper airplane up a spiral tower through 25 levels; 2 Buttons Jam 2023 entry, hosted on Codeberg, GPL-3.0. |
| [MaerchenfeeimGarten/soft-platformer-2d](https://codeberg.org/MaerchenfeeimGarten/soft-platformer-2d) | Physics platformer | Simple but challenging physics-based platformer playable in the browser; Godot 4.7, hosted on Codeberg, AGPL-3.0. |
| [CoEck/Dinonuggys-Journey](https://codeberg.org/CoEck/Dinonuggys-Journey) | 2D platformer | School project starring a dinosaur-shaped nugget; Godot 3, browser build, hosted on Codeberg, MIT licensed. |
| [xolatgames/godot-portfolio-project](https://codeberg.org/xolatgames/godot-portfolio-project) | 3D platformer | Simple 3D platformer for Godot 4.4; hosted on Codeberg, GPL-3.0. |
| [LettucePie/druid](https://codeberg.org/LettucePie/druid) | 3D platformer | In-progress shapeshifting platformer inspired by the D&D druid and aimed at the Retroid Pocket handheld; hosted on Codeberg, GPL-3.0. |
| [HarmonyHoney/ROTA](https://github.com/HarmonyHoney/ROTA) | Gravity puzzle platformer | "ROTA: Bend Gravity", a full game released on Steam and itch.io; Godot 3.6, MIT licensed. |
| [Bauxitedev/bendyworm](https://github.com/Bauxitedev/bendyworm) | World-bending platformer | Platformer in which the whole level bends around you inside a giant worm. |
| [ravimo42/malware-slayer](https://github.com/ravimo42/malware-slayer) | Hacking platformer | Hack-and-slash platformer with a Unix-like terminal; early development, Godot 4.5, GPL-3.0. |
| [diego-escalante/GO2023-GrapplePack](https://github.com/diego-escalante/GO2023-GrapplePack) | Grappling platformer | A fox grapples out of an underground facility; GitHub Game Off 2023 entry for Godot 4.2. |
| [diego-escalante/GO2022-Stomper](https://github.com/diego-escalante/GO2022-Stomper) | Celeste / Super Mario World | Tricky platformer made in a month for GitHub Game Off 2022; Godot 3.5, MIT licensed. |
| [Garydos/jump-sword-dash](https://github.com/Garydos/jump-sword-dash) | Action platformer | Small platformer finished in about two weeks, with a browser build; Godot 3, MIT licensed. |
| [alexhuntley/Hunt-for-the-Shadow-Rider](https://github.com/alexhuntley/Hunt-for-the-Shadow-Rider) | 2D platformer | Open Jam 2019 entry; Godot 3, GPL-3.0. |
| [vasiltop/straif](https://github.com/vasiltop/straif) | Source movement games | Fast 3D platforming shooter with hand-made maps and global leaderboards; Godot 4.7, MIT licensed. |
| [codernunk/flick](https://github.com/codernunk/flick) | 2D platformer | Open-source platformer for Godot 4.2; MIT licensed. |
| [wolfgangkatzensprung/PolarSpirit](https://github.com/wolfgangkatzensprung/PolarSpirit) | Bubble-shooting platformer | Student-made platformer starring a penguin that shoots bubbles; Godot 4.2. |
| [unfa/Sho](https://github.com/unfa/Sho) | 3D platformer | Godot 3 game with downloadable releases. |
| [PondSec/JoeysSlimeventure](https://github.com/PondSec/JoeysSlimeventure) | Cave platformer | Pixel-art adventure about a small slime in a procedurally generated underground; Godot 4.7, MIT licensed. |
| [NodotProject/konna3d](https://github.com/NodotProject/konna3d) | 3D platformer | Frog platformer based on Tossu's Konna that demonstrates the Nodot library; Godot 4.3. |
| [Orama-Interactive/The-roots-of-all-our-problems](https://github.com/Orama-Interactive/The-roots-of-all-our-problems) | Narrative platformer | Guide a helicopter seed looking for a place to grow; Godot 4.2. |
| [p4inz-code/project-ascent](https://github.com/p4inz-code/project-ascent) | Precision platformer | Hard platformer with 40 levels and 8 bosses; Godot 4.7, GPL-3.0. |
| [wojciech-graj/penguin-platformer](https://github.com/wojciech-graj/penguin-platformer) | PS1-style 3D platformer | "Penguin's Platforming Christmas Adventure", a 2021 jam game; Godot 3, archived, MIT licensed. |
| [BananaHolograma/alys](https://github.com/BananaHolograma/alys) | Celeste | Precision-platformer demo built on reusable movement components; Godot 4.1, MIT licensed. |
| [nearbycoder/Jeste](https://github.com/nearbycoder/Jeste) | Precision platformer | A jester climbs a mountain in this pixel-art platformer with a browser build; Godot 4.6. |
| [seehiong/the-jade-crypt](https://github.com/seehiong/the-jade-crypt) | Wuxia platformer | 2.5D action platformer with 30 chambers built from text maps; Godot 4.7, MIT licensed. |
| [yepgoryo/EggReturnsHome](https://github.com/yepgoryo/EggReturnsHome) | Teleporter platformer | Simple platformer with 40 levels about an egg going home; Godot 4.6, CC0-1.0. |
| [samuelbigos/todd_the_caver](https://github.com/samuelbigos/todd_the_caver) | Limb-by-limb caving | Fling Todd through caves by moving each limb with the mouse; Ludum Dare 48 entry, Godot 3, MIT licensed. |
| [remyrf/Candy-Run](https://github.com/remyrf/Candy-Run) | Speedrun platformer | Retro-looking platformer set in a candy factory; Godot 4.4. |
| [tomice/super-bread-girl](https://github.com/tomice/super-bread-girl) | Super Meat Boy | Speedrunning platformer prototype with 10 levels; Godot 4.3, MIT licensed. |
| [telmotrooper/squash-the-creeps](https://github.com/telmotrooper/squash-the-creeps) | 3D platformer | Play a squid-like creature that squashes enemies, based on Godot's 3D tutorial game; Godot 4.8. |
| [amorykiet/Fansipan](https://github.com/amorykiet/Fansipan) | Celeste | Low-resolution fangame made solo in three weeks; Godot 4.4. |
| [o7Moon/mini-celeste](https://github.com/o7Moon/mini-celeste) | Celeste | 64x64 demake made for a demake jam; Godot 3. |
| [endercat-studios/pog-dog-simulator](https://codeberg.org/endercat-studios/pog-dog-simulator) | 2D platformer | Bosco the dog collects chips and unlocks power-ups and abilities; Godot 3, MIT licensed. |
| [LibreTen/BlobCube](https://codeberg.org/LibreTen/BlobCube) | Room-rotating platformer | A slime turns whole rooms and finds keys inside a giant cube; Godot 3, GPL-3.0. |
| [LibreTen/CatsHaveMoreThan9Rewinds](https://codeberg.org/LibreTen/CatsHaveMoreThan9Rewinds) | Rewind platformer | Platformer with a rewind button, a jetpack, and no-gravity areas; Godot 3, GPL-3.0. |
| [LibreTen/BlobAndFriends](https://codeberg.org/LibreTen/BlobAndFriends) | Puzzle platformer | Platformer with throwing, pressure plates, and caged eggs; Godot 3, GPL-3.0. |
| [tomkoid/platformer](https://codeberg.org/tomkoid/platformer) | 2D platformer | Simple platformer project; Godot 4.1, MIT licensed. |
| [tomkoid/brackeys_game_jam_202502](https://codeberg.org/tomkoid/brackeys_game_jam_202502) | Gambling platformer | Brackeys Game Jam project with coins, slot machines, and timed effects; Godot 4.4. |
| [HarmonyHoney/tiny_crate](https://github.com/HarmonyHoney/tiny_crate) | Puzzle platformers | Precision puzzle platformer about picking up and throwing crates; Godot 3, Unlicense. |
| [securas/Daemon-vs-Demon](https://github.com/securas/Daemon-vs-Demon) | Action platformers | GitHub Game Off 2017 demo in which a fallen hero slays rogue demons to stay among the living; Godot 2-era, MIT licensed. |
| [geegaz/A-Key-s-Path](https://github.com/geegaz/A-Key-s-Path) | Puzzle platformers | Short puzzle platformer with both jam and post-jam releases; Godot 3, GPL-3.0 licensed. |
| [KOBUGE-Games/minilens](https://github.com/KOBUGE-Games/minilens) | Puzzle platformers | A cleaning robot that cannot jump clears radioactive barrels and rescues plants on a ruined Earth; Godot 2-era, GPL-3.0 licensed. |
| [Ark2000/world_of_alpheratz](https://github.com/Ark2000/world_of_alpheratz) | Retro platformers | Single-level retro platformer demo; Godot 4.0 with C#, MIT licensed. |
| [aydenspringer/Everplast](https://github.com/aydenspringer/Everplast) | Fast platformers | Full 2D platformer with weapons, collectible items, and player progression; Godot 3. |
| [endlessm/moddable-platformer](https://github.com/endlessm/moddable-platformer) | Classic 2D platformers | Small platformer from Endless Access designed to be modified by people learning Godot; Godot 4.7, MIT licensed. |
| [Janders1800/3D-Platformer](https://github.com/Janders1800/3D-Platformer) | 3D platformers | Basic 3D platformer with mouse or gamepad camera control; Godot 3, MIT licensed. |
| [Pawlogates/Exponaut](https://github.com/Pawlogates/Exponaut) | Score-attack platformers | Competitive scoring platformer with a collectible combo system, online leaderboard, and replays; Godot 4.4, MIT licensed. |
| [GameabillityOnYt/obbying-revival-project](https://github.com/GameabillityOnYt/obbying-revival-project) | Roblox obbies | Obstacle-course game that brings Roblox-style obbies and user-made levels to Godot; Godot 4.6. |
| [SlayHorizon/godot-2d-platformer-demo](https://github.com/SlayHorizon/godot-2d-platformer-demo) | Classic 2D platformers | Educational 2D platformer demo documented in English and French; Godot 4.4, MIT licensed. |
| [KOBUGE-Games/Herbi](https://github.com/KOBUGE-Games/Herbi) | Retro platformers | Retro platformer about collecting every diamond; Godot 2-era, MIT licensed. |
| [Lucass97/SamuraiGame](https://github.com/Lucass97/SamuraiGame) | Mobile platformers | Samurai-themed platformer for mobile and desktop; Godot 3, GPL-3.0 licensed. |
| [skaarj1989/PixelAdventure](https://github.com/skaarj1989/PixelAdventure) | Classic 2D platformers | Pixel-art 2D platformer; Godot 3, CC0. |
| [hyhy111/2dplatformer](https://github.com/hyhy111/2dplatformer) | Classic 2D platformers | 2D platformer demo built around a robust character controller; Godot 4.4. |
| [Escada-Games/starcatcher-jam](https://github.com/Escada-Games/starcatcher-jam) | One-button platformers | One-button space platformer about collecting stars, made for the One Button Jam 2022; Godot 3, GPL-2.0 licensed. |
| [Yatchanek/Platformer](https://github.com/Yatchanek/Platformer) | Classic 2D platformers | 2D platformer opened up by its author for others to study and extend; Godot 4.1, MIT licensed. |
| [gamedev-juli/all-movement-mechanics](https://github.com/gamedev-juli/all-movement-mechanics) | First-person platformers | First-person 3D platformer that aims to implement as many movement mechanics as possible; Godot 4.4. |
| [FireEntity1/n-u-l-l](https://github.com/FireEntity1/n-u-l-l) | Story platformers | Story platformer that lasts about five to ten minutes; Godot 4.3, MIT licensed. |
| [NewDEV-github/pixel-zone-master](https://github.com/NewDEV-github/pixel-zone-master) | Classic 2D platformers | Simple 2D platformer; Godot 3. |
| [AatishAsh/project-Hues-n-Dash](https://github.com/AatishAsh/project-Hues-n-Dash) | Color puzzle platformers | Retro-style puzzle platformer built around color, made as an academic project; Godot 4.6, GPL-2.0 licensed. |
| [SnoringCatGames/meteor_power](https://github.com/SnoringCatGames/meteor_power) | Platformer and RTS hybrids | Point-and-click platformer in which robots build solar stations and dodge meteors; Godot 3, MIT licensed. |
| [Nademtis/Where-The-Water-Flows](https://github.com/Nademtis/Where-The-Water-Flows) | Isometric puzzle platformers | Isometric puzzle platformer made for Game Off 2025; Godot 4.5. |
| [GDQuest/godot-2d-action-platformer](https://github.com/GDQuest/godot-2d-action-platformer) | Action platformers | Archived GDQuest action platformer with dashes, grenades, and several guns; Godot 3. |
| [CharlExMachina/Hoppy-Woods](https://github.com/CharlExMachina/Hoppy-Woods) | Action platformers | Small 2D action platformer; Godot 3. |
| [Miziziziz/TwitchChatPlatformer](https://github.com/Miziziziz/TwitchChatPlatformer) | Chat-controlled games | Platformer that connects to a Twitch channel's chat; Godot 3. |
| [Miziziziz/horrorkenneyplatformer](https://github.com/Miziziziz/horrorkenneyplatformer) | Horror platformers | Short horror platformer made with Kenney art, with levers, crates, and lights; Godot 3. |
| [rafa-fiedo/Hammer-King](https://github.com/rafa-fiedo/Hammer-King) | Classic 2D platformers | Simple 2D platformer by a developer who documents the work in video logs; Godot 3. |
| [Orama-Interactive/Re-Pairing...](https://github.com/Orama-Interactive/Re-Pairing...) | Jam platformers | 2D platformer made for Global Game Jam 2020; Godot 3. |
| [Escada-Games/diver_down](https://github.com/Escada-Games/diver_down) | Stealth platformers | Stealth platformer that won Godot Wild Jam 2; Godot 3, GPL-2.0 licensed. |
| [HarishTCZ/PicoParkClone](https://github.com/HarishTCZ/PicoParkClone) | Pico Park | 2D puzzle platformer about reaching a key past obstacles; Godot 4.2. |
| [HarmonyHoney/wrap_it_up](https://github.com/HarmonyHoney/wrap_it_up) | Screen-wrapping platformers | Arcade platformer in which the level loops around the screen edges; Godot 3, MIT licensed. |
| [JeffSabol/Paper-Dog](https://github.com/JeffSabol/Paper-Dog) | Hop-and-bop platformers | A newspaper delivery dog hops through levels to finish the paper route; Godot 4.4. |
| [CosmiCZephyR/CyberChip](https://github.com/CosmiCZephyR/CyberChip) | Classic 2D platformers | A small robot wanders across circuit boards; Godot 4.2, MIT licensed. |
| [voithos/tale-of-two-sides](https://github.com/voithos/tale-of-two-sides) | Jam platformers | Global Game Jam 2022 game about restoring shattered isles, made by four people in 48 hours; Godot 3. |
| [AlexRamosBrazil/sharknight](https://github.com/AlexRamosBrazil/sharknight) | Action platformers | A shark knight fights with a fishbone sword in an underwater medieval world; Godot 4.6, MIT licensed. |
| [AlekseySilver/SpaceAkroSport](https://github.com/AlekseySilver/SpaceAkroSport) | Ragdoll platformers | Ragdoll physics platformer; Godot 4.3, MIT licensed. |
| [Orama-Interactive/Bubble-Wizard](https://github.com/Orama-Interactive/Bubble-Wizard) | Classic 2D platformers | A wizard uses a bubble spell to get across levels; Godot 4.5. |
| [Sparrowworks/Platformer](https://github.com/Sparrowworks/Platformer) | Speedrun platformers | Short platformer remade with cleaner code and a speedrunning focus; Godot 4.4, MIT licensed. |
| [deltea/power-cut](https://github.com/deltea/power-cut) | Puzzle platformers | Small puzzle platformer made for the Gamedev.js Jam 2024; Godot 4.2. |
| [jv-vogler/Treasure-Hunters](https://github.com/jv-vogler/Treasure-Hunters) | Pirate platformers | Portuguese-language 2D platformer about a captain retaking a stolen ship; Godot 4.5, CC0. |
| [Alkhemrt/Cursed-To-Jump](https://github.com/Alkhemrt/Cursed-To-Jump) | One-button platformers | The character never stops moving and jumping is the only control; Godot 4.4, MIT licensed. |
| [HARDYSLICE/Forest-Chaos](https://github.com/HARDYSLICE/Forest-Chaos) | Classic 2D platformers | Simple 2D platformer that can be played online; Godot 3. |
| [pxlgamedev/Punk-Robot](https://github.com/pxlgamedev/Punk-Robot) | Jazz Jackrabbit 2 | Robot action platformer with comic-book visuals; Godot 3. |
| [data-overflow/notebook-game](https://github.com/data-overflow/notebook-game) | Doodle platformers | Platformer set inside a notebook full of hazards and puzzles; Godot 3. |
| [bucketfish/christmas-lights](https://github.com/bucketfish/christmas-lights) | Story platformers | Quick platformer with a short, cute story; Godot 3. |
| [icarito/Odisea](https://github.com/icarito/Odisea) | 3D platformers | Spanish-language low-poly 3D platformer aboard a colony ship bound for Titan; Godot 3. |
| [orivio/super_orbital](https://github.com/orivio/super_orbital) | Precision platformers | Precision platformer with mid-air gravity switching and a throwable wrench; Godot 4.7, MIT licensed. |
| [Sukarth/The-Custodian](https://github.com/Sukarth/The-Custodian) | Puzzle platformers | Pixel-art puzzle platformer made in 48 hours at Hack Club Daydream Helsinki; Godot 4.5. |
| [mlange-42/Graviton](https://github.com/mlange-42/Graviton) | Gravity platformers | Puzzle platformer about walking on walls and ceilings; Godot 3, GPL-3.0 licensed. |
| [laplante-sean/torn](https://github.com/laplante-sean/torn) | Time-loop platformers | Proof-of-concept puzzle platformer with time-travel loops; Godot 3, GPL-3.0 licensed. |
| [connervieira/Bloom](https://github.com/connervieira/Bloom) | Classic 2D platformers | Platformer starring a robot named Oliver; Godot 3, GPL-3.0 licensed. |
| [DiscoveringGodot/3_Hoppy_Days](https://github.com/DiscoveringGodot/3_Hoppy_Days) | Classic 2D platformers | Rabbit platformer from a GameDev.tv Godot course; Godot 3. |
| [OsakiTsukiko/magmaboy-and-icegirl](https://github.com/OsakiTsukiko/magmaboy-and-icegirl) | Fireboy and Watergirl | Two-player multiplayer platformer made as a final-year school project; Godot 3, MIT licensed. |
| [nndda/Timekeeper](https://github.com/nndda/Timekeeper) | Jam platformers | Web platformer about a giant clock, made for the Gamedev.js Jam 2023; Godot 4.0, MIT licensed. |
| [embdevv/FishOutofWater](https://github.com/embdevv/FishOutofWater) | 2.5D platformers | A fish with legs escapes from an aquarium; Godot 4.3. |
| [AD-Archer/shoomhopper](https://github.com/AD-Archer/shoomhopper) | Doodle Jump | Vertical platformer about a mushroom that climbs past obstacles; Godot 4.3. |
| [YAL-Godot/GodotPortals](https://github.com/YAL-Godot/GodotPortals) | Portal | Platformer about portals and non-Euclidean spaces, made for the Stop Waiting For Godot jam; Godot 3. |
| [samuelbigos/tether_well](https://github.com/samuelbigos/tether_well) | Rope-swinging platformers | Tether-based platformer made for Brackeys Game Jam 2020.2; Godot 3, MIT licensed. |
| [JulianaGaibler/portal2d](https://github.com/JulianaGaibler/portal2d) | Portal | 2D remake of the Portal puzzle games; Godot 3, GPL-3.0 licensed. |
| [nonunknown/crash-bandicoot-godot](https://github.com/nonunknown/crash-bandicoot-godot) | Crash Bandicoot | Fangame that recreates Crash Bandicoot's movement and mechanics; Godot 3, MIT licensed. |
| [Wafflenaut-Games/Evaw_Demo](https://github.com/Wafflenaut-Games/Evaw_Demo) | Puzzle platformers | Ten-level platformer demo with a world map, made for a jam themed around waves; Godot 4.7. |
| [nicolasbize/Scalazard](https://github.com/nicolasbize/Scalazard) | Action platformers | Fantasy action game with resizable boxes, spells, and monster bosses; Godot 4.1. |
| [GameEndeavor/Bunny-Whallop](https://github.com/GameEndeavor/Bunny-Whallop) | Trap platformers | Ludum Dare 43 platformer with sawblades and shifting platforms; Godot 3. |

## 5. Beat 'Em Ups / Brawlers

The player fights groups of enemies, often moving across staged arenas or side-scrolling streets.

Classic examples: Double Dragon, Final Fight, Teenage Mutant Ninja Turtles, Streets of Rage.

Core loop: punch, kick, crowd-control, pick up weapons.

Design DNA: co-op, enemy waves, bosses, simple combos.

| Repository | Inspired by | Notes |
|---|---|---|
| [quiver-dev/template-beat-em-up](https://github.com/quiver-dev/template-beat-em-up) | Streets of Rage-style beat-'em-up | MIT-licensed Godot 4 template with configurable characters, attacks, enemy AI, stages, debug tools, and free assets. |
| [Anatolij-Grigorjev/StreetsOfDynasty](https://github.com/Anatolij-Grigorjev/StreetsOfDynasty) | Streets of Rage | Beat-'em-up tribute/reference project. |
| [yockgen/godot-tut01](https://github.com/yockgen/godot-tut01) | Beat-'em-up tutorial/template | Godot 4.3+ beat-'em-up tutorial project covering animation, collisions, entity architecture, AI behaviors, and data-driven stages. |
| [kfj001/g-orctober](https://github.com/kfj001/g-orctober) | Altered Beast / Golden Axe-style brawler | Sample Godot project asset with parallax scrolling, touch controls, gamepad support, chiptune SFX, and side-scrolling brawler action. |
| [opi225/Godot-Beat-Em-Up](https://github.com/opi225/Godot-Beat-Em-Up) | Beat-'em-up | Godot beat-'em-up project with scenes, sprites, world scene, and `project.godot`. |
| [NightParker725/Devil-s-Beatdown](https://github.com/NightParker725/Devil-s-Beatdown) | Beat-'em-up | Godot beat-'em-up game project. |
| [adam-j-s/dungeonsmash](https://github.com/adam-j-s/dungeonsmash) | Brawler | Godot brawler game with assets, scenes, scripts, and `project.godot`. |
| [ShirleyNekoDev/GameJam-PortalBrawler](https://github.com/ShirleyNekoDev/GameJam-PortalBrawler) | Minimal brawler | Small Godot brawler/game-jam project with project source, levels, materials, and sync code. |
| [Anatolij-Grigorjev/Godot32dBeatemUpTest](https://github.com/Anatolij-Grigorjev/Godot32dBeatemUpTest) | Beat-'em-up architecture test | MIT-licensed Godot project testing code architectures for a 2D beat-'em-up style game; project source lives under `game`. |
| [TaHaiLam2k6/UntitledGame](https://github.com/TaHaiLam2k6/UntitledGame) | Mobile beat-'em-up | Godot beat-'em-up mobile game project. |
| [WIL-TZY/beat-em-up](https://github.com/WIL-TZY/beat-em-up) | Beat-'em-up | Retro-style beat-'em-up game developed in Godot. |
| [eh-jogos/Beatwo](https://github.com/eh-jogos/Beatwo) | Beat-'em-up | King-of-the-Hill beat-'em-up using only two buttons; built with Godot. |
| [Chaotic-Legend/Fists-of-Fury](https://gitlab.com/Chaotic-Legend/Fists-of-Fury) | Beat-'em-up tutorial game | GitLab-hosted Godot beat-'em-up project with assets, scenes, world script, and project source. |

## 6. Fighting Games

One-on-one combat with distinct characters, move sets, spacing, and competitive depth.

Classic examples: Street Fighter II, Mortal Kombat, Tekken, Virtua Fighter.

Core loop: spacing, blocking, combos, reading the opponent.

Design DNA: special moves, character matchups, competitive mastery.

| Repository | Inspired by | Notes |
|---|---|---|
| [hadougamer/godot-street-fighter](https://github.com/hadougamer/godot-street-fighter) | Street Fighter II | Educational SFII-style Godot project with scenes, scripts, sprites, music, and SFX. |
| [devkonrad/godot-street-fighter](https://github.com/devkonrad/godot-street-fighter) | Street Fighter | GDScript Street Fighter version for educational purposes. |
| [FoxFX87/Godot-FightingGameTemplate](https://github.com/FoxFX87/Godot-FightingGameTemplate) | Fighting game framework | Godot fighting-game template with fighters, hitboxes/hurtboxes, stage, UI, and resources. |
| [blast-harbour/Godot-Rollback-Fighter-Demo](https://github.com/blast-harbour/Godot-Rollback-Fighter-Demo) | Rollback fighter demo | Godot fighting-game demo built around rollback netcode concepts. |
| [JamesK-AI/Godot-Rollback-Fighter-Game-Demo](https://github.com/JamesK-AI/Godot-Rollback-Fighter-Game-Demo) | Rollback fighter demo | Godot rollback fighter game demo with project files and example clip. |
| [ca3games/Godot-fighter-demo](https://github.com/ca3games/Godot-fighter-demo) | Kung-fu fighter demo | Godot fighter demo; project source lives under the `Yeah Kung Fu` folder. |
| [patkilleen/field_trip_fighters](https://github.com/patkilleen/field_trip_fighters) | 2D fighting game | Open-source Godot 3.1.2 fighter with characters, abilities, UI, stages, and project files. |
| [NoisyChain/Sakuga-Engine](https://github.com/NoisyChain/Sakuga-Engine) | Anime fighting-game engine | MIT-licensed Godot fighting-game engine project with fighters, game modes, scenes, scripts, and C# project files. |
| [Apexal/wrathskeller](https://github.com/Apexal/wrathskeller) | Street Fighter II-style fighter | Local multiplayer Godot fighting game with source, documentation, and test characters. |

## 7. Run-and-Gun Shooters

The player moves through levels on foot while shooting enemies, often with platforming.

Classic examples: Contra, Metal Slug, Gunstar Heroes.

Core loop: move, shoot, dodge, collect weapons.

Design DNA: chaotic action, bosses, weapon variety, co-op.

| Repository | Inspired by | Notes |
|---|---|---|
| [imperativelyfunctional/godot_contra](https://github.com/imperativelyfunctional/godot_contra) | Contra | Compact GDScript project with player, bullet, HUD, and map folders. |
| [AaronW-BE/godot-contra](https://github.com/AaronW-BE/godot-contra) | Contra | Apache-2.0 Godot project with player, enemy, bullet, level, and animation scenes/scripts. |
| [VictorRandall/metalslug_clone](https://github.com/VictorRandall/metalslug_clone) | Metal Slug | MIT-licensed Metal Slug clone on Godot. |
| [juan-burtet/RiderFromOuterSpace](https://github.com/juan-burtet/RiderFromOuterSpace) | Run-and-gun | GPL-3.0 run-and-gun game made with Godot Engine. |
| [st3v3nhunt/godot-shooter](https://github.com/st3v3nhunt/godot-shooter) | Platform shooter | Godot platform-shooter tutorial project with assets and source. |
| [Rezzack07/Godot-Platform-Shooter](https://github.com/Rezzack07/Godot-Platform-Shooter) | Platform shooter | Godot platform shooter with player, enemies, collectibles, effects, and project source. |
| [sivtsovame/contra](https://github.com/sivtsovame/contra) | Contra | C# Godot Contra project with project file, source folder, solution, and export presets. |

More: [Side-scrolling shooters](side-scrolling-shooters.md).

## 8. Racing Games

The player competes against time, AI drivers, or other players.

Classic examples: Out Run, Pole Position, Daytona USA, Sega Rally.

Core loop: steer, accelerate, brake, optimize routes.

Design DNA: checkpoints, time extensions, drifting, cabinet controls.

| Repository | Inspired by | Notes |
|---|---|---|
| [pranav-dp/rashroad](https://github.com/pranav-dp/rashroad) | Road Rash-like combat racing | Pseudo-3D Godot racing game with combat mechanics and AI. |
| [avi-0/godot-racing-game](https://github.com/avi-0/godot-racing-game) | Trackmania-like racing | Godot/C# racing project with tracks, blocks, materials, scenes, and scripts. |
| [jrecuero/racing_game](https://github.com/jrecuero/racing_game) | Racing game example | Older Godot racing-game example with scenes and assets. |
| [FernandoH-G/Turtles-Racing](https://github.com/FernandoH-G/Turtles-Racing) | 2D racing | Small 2D Godot racing game with race logic and scenes. |
| [kirca/godot_vehicle_arcade](https://github.com/kirca/godot_vehicle_arcade) | Kart / arcade racing | Godot kart-racing example with arcade car and motorcycle scenes. |
| [kylrw/GodotKartRacing3d](https://github.com/kylrw/GodotKartRacing3d) | Kart racing | 3D Godot kart-racing project with scenes, scripts, and export presets. |
| [Usama-Afzal-SQA/Toybox-Rally](https://github.com/Usama-Afzal-SQA/Toybox-Rally) | Kart racing | Toybox-themed Godot kart prototype with AI opponents, garage selection, and touch controls. |
| [firet/3D-Racing-Game](https://gitlab.com/firet/3D-Racing-Game) | 3D racing | GitLab-hosted 3D racing game made with Godot. |
| [vhahn/zero-vector](https://gitlab.com/vhahn/zero-vector) | Racing prototype | GitLab-hosted Godot racing prototype. |
| [omarzaafan732/hillclimbracing-godot](https://gitlab.com/omarzaafan732/hillclimbracing-godot) | Hill Climb Racing-like | GitLab-hosted Godot hill-climb racing project with car, levels, pickups, UI, scripts, and project source. |
| [PowerOlive/arch-racer](https://gitlab.com/PowerOlive/arch-racer) | Endless racing | GitLab-hosted endless runner/racing simulator with road, lobby, camera, score, and player scenes/scripts. |
| [Cheeseness/tiny-chopper-raceway](https://gitlab.com/Cheeseness/tiny-chopper-raceway) | Top-down drifting/racing | GitLab-hosted Tiny Chopper Raceway example; older Godot source lives under the `godot` folder and uses `engine.cfg`. |
| [egore/openstreetmap-racer](https://github.com/egore/openstreetmap-racer) | Real-world driving | Renders OpenStreetMap data as 3D places to drive through; Godot 4.8. |
| [RafaeloxMC/super-taxi-sim](https://github.com/RafaeloxMC/super-taxi-sim) | Crazy Taxi | Taxi-driving game made for a Hack Club program; Godot 4.6. |
| [Yolo-Arts/Wave-Drifter](https://github.com/Yolo-Arts/Wave-Drifter) | Boat drifting | Isometric pirate-ship game about dodging and sinking the royal navy; GitHub Game Off 2025 entry, Godot 4.5. |
| [necrashter/driven-to-evolve](https://github.com/necrashter/driven-to-evolve) | AI racing | Train neural-network drivers with a genetic algorithm and upgrade them; Godot 4.4, MIT licensed. |
| [MechanicalFlower/Marble](https://github.com/MechanicalFlower/Marble) | Marble racing | Watch named marbles race and follow any of them; Godot 4.4, MIT licensed. |
| [Zylann/marbles](https://github.com/Zylann/marbles) | Marble racing | Sandbox for building tracks that sheep roll through; made for Isolation Game Jam 2019, Godot 3. |
| [timower/KwadSim](https://github.com/timower/KwadSim) | Drone racing | Racing and freestyle drone simulator; Godot 3.2, GPL-3.0. |
| [team-godog/NGJ2023_Godog](https://github.com/team-godog/NGJ2023_Godog) | Sled-dog racing | Sámi-inspired sled-dog adventure from Nordic Game Jam 2023; Godot 4.0, MIT licensed. |
| [maksu/Moped-Turn-Malfunction](https://codeberg.org/maksu/Moped-Turn-Malfunction) | Hover-moped driving | Keep a faulty flying moped charged by passing through rings; Godot Wild Jam 60 entry, Godot 4.1, MIT licensed. |
| [AdrianneJupi/InconvenientConveyance](https://codeberg.org/AdrianneJupi/InconvenientConveyance) | Truck delivery | Ludum Dare game about hauling up to three trailers to houses against a timer; Godot 3. |
| [Cykyrios/GodotDrone](https://github.com/Cykyrios/GodotDrone) | FPV drone racing | Quadcopter simulator with recreated MultiGP tracks and adjustable drones; Godot 3, GPL-3.0 licensed. |
| [toger5/Go.Race](https://github.com/toger5/Go.Race) | FPV drone racing | Racing-drone FPV simulator; Godot 3. |
| [wmww/DroneRace](https://github.com/wmww/DroneRace) | FPV drone racing | Drone racing game; Godot 2-era. |
| [bultodepapas/OpenRCsimulator](https://github.com/bultodepapas/OpenRCsimulator) | RC flight simulators | RC airplane simulator that also includes an FPV racing quad; Godot 4.8, MIT licensed. |
| [stavguo/procedural-city-truck-sim](https://github.com/stavguo/procedural-city-truck-sim) | Truck driving games | Drive a truck through a procedurally generated city; Godot 4.1, MIT licensed. |
| [darkyboys/Drunk-Driving-Simulator](https://github.com/darkyboys/Drunk-Driving-Simulator) | Driving simulators | Comedy driving game; Godot 4.5, MIT licensed. |
| [mdjunayet10/Hill-Rider](https://github.com/mdjunayet10/Hill-Rider) | Off-road driving games | 3D off-road driving game for web and Android; Godot 4.6. |
| [FEDE0D/Planet-Rider](https://github.com/FEDE0D/Planet-Rider) | Hover-bike racing | Collect fuel across randomly generated levels on an alien planet; Godot 2-era, GPL-3.0 licensed. |
| [Pro1d/Reckless-Wings](https://github.com/Pro1d/Reckless-Wings) | Air racing games | Light-aircraft racing game; Godot 3, MIT licensed. |
| [jonri/StuntPlaygroundGodot](https://github.com/jonri/StuntPlaygroundGodot) | Stunt Playground | Remake of Walaber's stunt-building game; Godot 3. |
| [rikedyp/RikedyRacer](https://github.com/rikedyp/RikedyRacer) | Racing and tower-defense hybrids | Multiplayer mashup of racing and tower defense; Godot 3. |
| [super-repair-bros/super-repair-bros](https://github.com/super-repair-bros/super-repair-bros) | Vehicle party games | Drive around repairing broken cars; Global Game Jam 2020 entry under CC BY-NC-SA 4.0; Godot 3. |

## 9. Sports Arcade Games

Simplified sports games focused on speed, readability, and local multiplayer.

Classic examples: NBA Jam, Track & Field, Virtua Tennis, NFL Blitz.

Core loop: quick matches, reflexes, exaggerated physics.

Design DNA: simplified rules, big animations, multiplayer rivalry.

| Repository | Inspired by | Notes |
|---|---|---|
| [matheuscumpian/godot-soccer](https://github.com/matheuscumpian/godot-soccer) | Soccer | Cubedude Kickabout soccer game by GameDev.tv, built with Godot. |
| [ryan-haskell/godot-soccer-demo](https://github.com/ryan-haskell/godot-soccer-demo) | Soccer physics | Small Godot soccer demo for physics experimentation. |
| [krimshi/godot-soccer](https://github.com/krimshi/godot-soccer) | 2D soccer | MIT-licensed 2D soccer game in Godot. |
| [ktawaststjerna/godot-ball-game](https://github.com/ktawaststjerna/godot-ball-game) | Soccer-like ball game | Simple Godot soccer/ball game with multiplayer capabilities. |
| [bububirb/godot-hockey](https://github.com/bububirb/godot-hockey) | Air hockey | Simple air-hockey game made with Godot. |
| [Oskar-Norberg/Godot-Golf](https://github.com/Oskar-Norberg/Godot-Golf) | Mini-golf | Mini-golf game made in Godot with physics, materials, scenes, and scripts. |
| [Felix754/godot-golf-game](https://github.com/Felix754/godot-golf-game) | 3D golf | University 3D golf project; Godot source lives under the `golf` folder. |
| [Samuel-Lewis/godot-minigolf](https://github.com/Samuel-Lewis/godot-minigolf) | Mini-golf | Godot mini-golf project with GUI, components, scenes, mesh library, and docs. |
| [sebastian-ptz/godot_volleyball](https://github.com/sebastian-ptz/godot_volleyball) | Volleyball | Small 2D Godot volleyball game with ball, animated characters, art, and game scripts. |
| [Chaotic-Legend/Soccer-Course](https://gitlab.com/Chaotic-Legend/Soccer-Course) | Soccer | GitLab-hosted Godot soccer-course project with assets, scenes, utilities, and project source. |

## 10. Puzzle Arcade Games

Fast repeatable puzzle systems built around pattern recognition and pressure.

Classic examples: Tetris, Puyo Puyo, Puzzle Bobble, Columns.

Core loop: arrange pieces, clear space, survive increasing speed.

Design DNA: combos, chains, garbage blocks, escalating tempo.

| Repository | Inspired by | Notes |
|---|---|---|
| [jpcerrone/PokeTetris](https://github.com/jpcerrone/PokeTetris) | Tetris | Godot 4 modern Tetris clone with SRS, hold, seven-bag, ghost piece, and scoring. |
| [Sparrowworks/Tetris](https://github.com/Sparrowworks/Tetris) | Tetris | Godot Tetris clone with visual polish and ghost block support. |
| [russmatney/blox](https://github.com/russmatney/blox) | Tetris / Puyo Puyo | Cozy falling-block puzzle made for Godot Wild Jam 70. |
| [Starbit04/DrMarioMania](https://github.com/Starbit04/DrMarioMania) | Dr. Mario | Godot 4.3 .NET Dr. Mario fan game. |
| [Sparrowworks/Sokoban](https://github.com/Sparrowworks/Sokoban) | Sokoban | Godot 4 Sokoban clone with improved menus and undo support. |
| [mistertaftcreates/Godot_match_3](https://github.com/mistertaftcreates/Godot_match_3) | Match-3 | Large Godot match-3 tutorial repository; a complete project is included under the scrolling-background menu folder. |
| [blikoor/godot-match-3](https://github.com/blikoor/godot-match-3) | Match-3 | Godot match-3 project/tutorial for Candy Crush-style puzzle systems; source lives under `godot`. |
| [makifdb/godot-match3-template](https://github.com/makifdb/godot-match3-template) | Match-3 | Godot match-3 template with scenes, scripts, assets, and MIT license. |
| [ImNotFood/tetris-godot](https://gitlab.com/ImNotFood/tetris-godot) | Tetris | GitLab-hosted Tetris project with logic, models, UI, utilities, and `project.godot`. |
| [danikernel/godot-tetris](https://gitlab.com/danikernel/godot-tetris) | Tetris | GitLab-hosted Godot Tetris project with audio, sprites, scenes, scripts, and exports. |
| [fdz/godot-tetris](https://gitlab.com/fdz/godot-tetris) | Tetris | GitLab-hosted Godot Tetris project with main/high-score scenes, scripts, and project source. |
| [GodofGrunts/tetris-clone-godot](https://gitlab.com/GodofGrunts/tetris-clone-godot) | Tetris | GitLab-hosted Godot 3 Tetris clone with scenes, assets, screenshot, and project file. |
| [Bulsatar/godot-tetris-clone](https://gitlab.com/Bulsatar/godot-tetris-clone) | Tetris | GitLab-hosted Tetris clone; Godot source lives under the `src` folder. |
| [luiz734/match3_game](https://github.com/luiz734/match3_game) | Match-3 | Complete Godot 4.2 match-3 game with documented core scripts; MIT licensed. |
| [Dragonboon/Trispark](https://github.com/Dragonboon/Trispark) | Match-3 | Configurable match-3 board toolkit for Godot 4.7 with nine movement modes; MIT licensed. |
| [gitbrent/godot-match-3](https://github.com/gitbrent/godot-match-3) | Match-3 | GDScript gem-matching game with food and space boards; GPL-2.0. |
| [Sparrowworks/Crystal-Dash](https://github.com/Sparrowworks/Crystal-Dash) | Match-3 | Simple match-3 game for Godot 4.7; MIT licensed. |
| [LeanEntropy/godot_bubbleshooter](https://github.com/LeanEntropy/godot_bubbleshooter) | Bubble shooter | Basic aim-and-match example for Godot 4.5; MIT licensed. |
| [MysticJungle/probot](https://codeberg.org/MysticJungle/probot) | Programming puzzle | Write code to move your character through 18 levels; Godot 4.4, hosted on Codeberg. |
| [dulvui/yin-and-yang](https://codeberg.org/dulvui/yin-and-yang) | Co-op puzzle | Game-jam puzzle about contrasts for two players; Godot 4.5, hosted on Codeberg, AGPL-3.0. |
| [Yeldham/aqua-journey](https://codeberg.org/Yeldham/aqua-journey) | State-change puzzle | Guide a drop of water to the goal by changing its state; made for GodotJam June 2018, archived on Codeberg, AGPL-3.0. |
| [Ick/Mycelerate](https://codeberg.org/Ick/Mycelerate) | Mobile puzzle | Puzzle game made for Linux phones such as the Librem 5; Godot 3, hosted on Codeberg, GPL-3.0. |
| [damnjan/zuma-godot](https://github.com/damnjan/zuma-godot) | Zuma | Clone made from scratch as a learning exercise, with a web demo; Godot 4.2. |
| [FelicePollano/Soma](https://github.com/FelicePollano/Soma) | Zuma | Small Zuma-inspired game made mostly over a weekend; MIT licensed. |
| [240700/Puzzle-Bobble](https://github.com/240700/Puzzle-Bobble) | Puzzle Bobble | Clone for Godot 4.3. |
| [mlm-games/plutonic](https://github.com/mlm-games/plutonic) | Suika Game | Launch and merge planets inside gravity fields; Godot 4.7, GPL-3.0. |
| [syun77/gd_suikagame](https://github.com/syun77/gd_suikagame) | Suika Game | Fruit-merging clone; MIT licensed. |
| [derukaeru/atom-keys](https://github.com/derukaeru/atom-keys) | Suika Game | Merge matching elements into the next one on the periodic table; Godot 4.6, MIT licensed. |
| [hannelorelue/pebble-match](https://github.com/hannelorelue/pebble-match) | Match-3 | Collect ores to reach the next level; Godot 3, MIT licensed. |
| [Lorenz-127/GemCascade](https://github.com/Lorenz-127/GemCascade) | Match-3 | Includes color bombs, line blasts, and cross blasts; Godot 4.4. |
| [Revelnaut/blokki](https://github.com/Revelnaut/blokki) | Block puzzle | Simple block puzzle aimed at mobile devices; Godot 4.3, MIT licensed. |
| [Fuzzyzilla/Holonomy](https://github.com/Fuzzyzilla/Holonomy) | Non-Euclidean puzzle | Made in two days for GMTK Game Jam 2022; Godot 3, GPL-2.0. |
| [ligen131/equal_to_p](https://github.com/ligen131/equal_to_p) | Boolean logic puzzle | "Equal to P", a Global Game Jam 2024 project that later got a Steam page; Godot 4.3, GPL-3.0. |
| [Izook/knotris](https://github.com/Izook/knotris) | Knot-tile puzzle | Tile game for studying knot mosaics, from an undergraduate research project; Godot 3, MIT licensed. |
| [DanielKilgallon/Tanks-N-Switches](https://github.com/DanielKilgallon/Tanks-N-Switches) | Tank puzzle | Find four switches in every level; Godot 3, playable in the browser. |
| [rikled/couch-and-cookies](https://codeberg.org/rikled/couch-and-cookies) | Line-drawing physics puzzle | Draw strokes that guide Floppy to the cookies and the couch across 100 levels; Godot 3, AGPL-3.0 code, also on F-Droid. |
| [Zargio/Meme-reaction](https://codeberg.org/Zargio/Meme-reaction) | Chain Reaction | Small open-source take on the mobile game about exploding molecules; Godot 4.6, AGPL-3.0. |
| [ray-pH/quantumQ](https://github.com/ray-pH/quantumQ) | Logic-gate puzzles | Puzzles about quantum circuits and logic gates for Android, Windows, and Linux; Godot 3, GPL-3.0 licensed. |
| [StampedeStudios/sum-zero](https://github.com/StampedeStudios/sum-zero) | Math puzzles | Use number sliders to bring every tile on a grid down to zero; Godot 4.6, GPL-3.0 licensed. |
| [alex-karev/PixelOrb](https://github.com/alex-karev/PixelOrb) | Mobile puzzles | Free cross-platform puzzle game; Godot 3, MIT licensed. |
| [koopmyers/Boba-Fusion](https://github.com/koopmyers/Boba-Fusion) | Suika Game | Watermelon-merge mobile game with a bubble-tea theme; Godot 4.4. |
| [koopmyers/watermelon-fusion](https://github.com/koopmyers/watermelon-fusion) | Suika Game | Watermelon-merge mobile game that preceded Boba Fusion; Godot 3. |
| [Lisapple/noon](https://github.com/Lisapple/noon) | 3D puzzle games | Official source of the 3D puzzle game noon; Godot 3. |
| [andrew-wilkes/cubic](https://github.com/andrew-wilkes/cubic) | Rubik's Cube | Rubik's Cube simulator; Godot 4.2, MIT licensed. |
| [Alith-Game-Studio/WhatTheWitness](https://github.com/Alith-Game-Studio/WhatTheWitness) | The Witness | Fan-made line-drawing puzzle game; Godot 3, GPL-3.0 licensed. |
| [lennart-finke/hackenbush](https://github.com/lennart-finke/hackenbush) | Hackenbush | Red-Blue Hackenbush, John Conway's mathematical game, for mobile devices; Godot 3 with C#, GPL-2.0 licensed. |
| [DevMubarak1/Circuit-Weaver](https://github.com/DevMubarak1/Circuit-Weaver) | Logic-gate puzzles | Complete circuit boards while learning how computers work; Godot 4.5, MIT licensed. |
| [django-s/Portal](https://github.com/django-s/Portal) | Portal | First-person Portal remake with working portals and maps loaded from Blender; Godot 4.0 with C#, MIT licensed. |
| [1shevelov/test-tubes](https://github.com/1shevelov/test-tubes) | Water-sort puzzles | Water-sort prototype with new rules and imported levels; Godot 3, MIT licensed. |
| [Lilith-In-Starlight/xau](https://github.com/Lilith-In-Starlight/xau) | The Witness and Yume Nikki | Puzzle game about connecting nodes in a graph; Godot 4.7, MIT licensed. |
| [exts/godotsharp-shortserve](https://github.com/exts/godotsharp-shortserve) | Jam puzzles | Puzzle game made for Ludum Dare 42; Godot 3 with C#, Unlicense. |
| [exts/godot-godeweled](https://github.com/exts/godot-godeweled) | Bejeweled | Bejeweled clone; Godot 3 with C#. |
| [saicom/JigsawPuzzle](https://github.com/saicom/JigsawPuzzle) | Jigsaw puzzles | Jigsaw puzzle game; Godot 4.2. |
| [Red-Teapot/LostSignal](https://github.com/Red-Teapot/LostSignal) | Robot programming puzzles | Control a robot whose pressed keys stay active; unfinished; Godot 3, MIT licensed. |
| [YouAreUto/YouAreUto](https://github.com/YouAreUto/YouAreUto) | Lateral-thinking puzzles | Ad-free mobile puzzle game that rewards thinking outside the box; Godot 3, GPL-3.0 licensed. |
| [Patashu/Entwined-Time](https://github.com/Patashu/Entwined-Time) | Time-manipulation puzzles | Puzzle game about manipulating time, playable on itch.io; Godot 3, MIT licensed. |
| [blinry/wurst-day-ever](https://github.com/blinry/wurst-day-ever) | Jam puzzles | Sausage-repair puzzles with simple rules, made for Global Game Jam 2020; Godot 3. |
| [Gustaviusss/monochrome](https://github.com/Gustaviusss/monochrome) | Minimalist puzzles | Portuguese-language monochrome puzzle game; Godot 3. |
| [msnsk/Match3](https://github.com/msnsk/Match3) | Bejeweled | Project files for a match-three tutorial; Godot 3. |
| [Acvarium/GoParking](https://github.com/Acvarium/GoParking) | Rush Hour | 3D parking puzzle game; Godot 3, MIT licensed. |
| [Acvarium/BabylonTower2](https://github.com/Acvarium/BabylonTower2) | Babylon Tower | Sort colored balls into vertical order; Godot 2-era, MIT licensed. |
| [thamara/colorall](https://github.com/thamara/colorall) | Flood-It | Grow a blob by matching the colors of neighboring tiles; Godot 3. |
| [SteveSmith16384/TinyTrainsToy](https://github.com/SteveSmith16384/TinyTrainsToy) | Mini Metro | Build tracks and trains to connect stations; Godot 3, MIT licensed. |
| [mbrlabs/nebula-m09](https://github.com/mbrlabs/nebula-m09) | Symmetry puzzles | Nine cosmic levels about mirrored symmetry, made for Godot Wild Jam 47; Godot 3, MIT licensed. |
| [Cthulhu2/match3](https://github.com/Cthulhu2/match3) | Bejeweled | Match-three game with bomb and line pieces; Godot 4.2 with C#, MIT licensed. |
| [MechanicalFlower/HazyRoad](https://github.com/MechanicalFlower/HazyRoad) | Atmospheric puzzles | Short, dark puzzle game set in a hazy forest; Godot 4.2, MIT licensed. |
| [Phyll1s0/echo](https://github.com/Phyll1s0/echo) | Turn-based puzzles | Each step also moves your past selves; playable in a browser; Godot 4.6. |
| [pxlinspace/gmtk-2026](https://github.com/pxlinspace/gmtk-2026) | Tile-memory puzzles | Fast puzzle game with tiles that vanish after you step on them, made for GMTK Jam 2026; Godot 4.7. |
| [HassanHeydariNasab/k2](https://github.com/HassanHeydariNasab/k2) | Physics puzzles | Collect stars and finally catch the moon; Godot 2-era. |
| [bw-yuhogg/what-the-hex](https://github.com/bw-yuhogg/what-the-hex) | Hexagon puzzles | Geometric puzzle game on a hexagonal board; Godot 3 with C#, Apache-2.0 licensed. |
| [SaraFreitas-dev/Sabotage-Express](https://github.com/SaraFreitas-dev/Sabotage-Express) | Pipe-connecting puzzles | Route cables to the dynamite before the train arrives; made for the 42 Game Jam 2026; Godot 4.7. |
| [sundowns/shafted](https://github.com/sundowns/shafted) | First-person puzzles | Short first-person puzzle game about being stuck in a loop, made for Ludum Dare 47; Godot 3. |
| [Mirror83/match-3](https://github.com/Mirror83/match-3) | Bejeweled | Match-three exercise from Harvard's CS50 game course; archived; Godot 4.4. |
| [kirbycope/candy-match](https://github.com/kirbycope/candy-match) | Candy Crush Saga | Candy-themed match-three game; Godot 4.2, MIT licensed. |
| [MateuSai/Matchland](https://github.com/MateuSai/Matchland) | Candy Crush Saga | Match-three game with levels and a treasure to find; Godot 3, MIT licensed. |
| [The-Four-Lords/CongressCrush](https://github.com/The-Four-Lords/CongressCrush) | Candy Crush Saga | Spanish-language match-three game about winning 350 seats in 99 seconds; Godot 3. |
| [dionsradio/macth3_demo](https://github.com/dionsradio/macth3_demo) | Candy Crush Saga | Match-three demo built from Mister Taft Creates tutorials; Godot 4.2. |
| [kidshideaway/IceHockeyConnect3](https://github.com/kidshideaway/IceHockeyConnect3) | Match-three games | Ice hockey-themed connect-three game; Godot 4.3. |
| [KentBrought/mole-maker](https://github.com/KentBrought/mole-maker) | Educational puzzles | Build atoms and molecules; made for an MIT class on learning games; Godot 4.4. |
| [mango-gremlin/arch-enemies](https://github.com/mango-gremlin/arch-enemies) | Bridge-building puzzles | A fox recruits animals to form bridges across a flooded forest; student jam project; Godot 4.2, MIT licensed. |
| [Chainsawkitten/Placement](https://github.com/Chainsawkitten/Placement) | Chess puzzles | Minimalist logic puzzle game based on chess pieces; Godot 2-era, MIT licensed. |
| [henriquelalves/Ambrigram](https://github.com/henriquelalves/Ambrigram) | Word and symbol puzzles | Puzzle game made during a 2015 university jam; Godot 2-era, MIT licensed. |
| [NimbleBeasts/GodotWildJam17](https://github.com/NimbleBeasts/GodotWildJam17) | Roll-and-write board games | Rail&Write, a railway-building puzzle game that connects cities and factories; Godot 3, MIT licensed. |
| [ukr8b3g-cmyk/tsuminamako-android-APK](https://github.com/ukr8b3g-cmyk/tsuminamako-android-APK) | Stacking puzzles | Stack colorful sea cucumbers to fill a tank, on Android or the web; Godot 4.7. |
| [milanvarady/Bouncy-Deer](https://github.com/milanvarady/Bouncy-Deer) | Physics puzzles | Launch a deer to the goal with trampolines and cannons; Godot 3, GPL-3.0 licensed. |
| [puppetmaster-/2_or_3](https://github.com/puppetmaster-/2_or_3) | Math puzzles | Arithmetic game for children about turning one number into another; archived; Godot 2-era, MIT licensed. |

## 11. Light-Gun Shooters

Players aim at targets and shoot, originally with physical gun controllers.

Classic examples: Duck Hunt, Operation Wolf, Time Crisis, House of the Dead.

Core loop: aim, shoot, reload, avoid civilians.

Design DNA: target prioritization, timed sections, branching scenes.

The public Godot repo pool for literal light-gun arcade clones is thin, so Duck Hunt-style mouse/reticle projects are the most useful matches.

| Repository | Inspired by | Notes |
|---|---|---|
| [AndresDavidCalderon/Godot-Duck-Hunt](https://github.com/AndresDavidCalderon/Godot-Duck-Hunt) | Duck Hunt | MIT-licensed Godot Duck Hunt project with gun, duck, bullet, and game scenes. |
| [wlribeiro/godot-duck-hunter](https://github.com/wlribeiro/godot-duck-hunter) | Duck Hunt | Duck-hunter project with Godot source under the `source` folder. |
| [0xNunoMiranda/Godot-DuckHunt](https://github.com/0xNunoMiranda/Godot-DuckHunt) | Duck Hunt | Small Duck Hunt-style Godot project. |
| [panihans/godot-duck-hunt](https://github.com/panihans/godot-duck-hunt) | Duck Hunt | Small Duck Hunt-style Godot repository. |
| [alfredo1995/duck-hunt](https://github.com/alfredo1995/duck-hunt) | Duck Hunt | Godot Duck Hunt-inspired project with target shooting mechanics, animations, and turn-style flow. |
| [Sparrowworks/Shooting-Gallery](https://github.com/Sparrowworks/Shooting-Gallery) | Shooting gallery | Godot point-and-shoot gallery game with assets, addons, source, and export presets. |
| [Daniel-The-Fox/duck-hunt-remastered](https://github.com/Daniel-The-Fox/duck-hunt-remastered) | Duck Hunt | Fan game made while learning Godot 4. |
| [sundowns/primary-connection](https://github.com/sundowns/primary-connection) | Color-matching gallery | Destroy waves of targets with the matching color; Kenney Jam 2024 entry, Godot 4.2. |
| [TNT-A/Orphbone](https://github.com/TNT-A/Orphbone) | Shooting gallery | Shoot treats at Hack Club's mascot; example project for Godot 4.4. |
| [RuanSR/poc-duck-hunt](https://github.com/RuanSR/poc-duck-hunt) | Duck Hunt | Proof of concept played with a mouse or a phone over WebSocket; README in Portuguese. |
| [groud/DuckHunt](https://github.com/groud/DuckHunt) | Duck Hunt | Basic shooting-gallery game with Kenney art; Godot 3. |

## 12. Rail Shooters

The game moves the player through a path while they aim, dodge, and shoot.

Classic examples: Space Harrier, Star Fox, After Burner, Panzer Dragoon.

Core loop: aim, dodge, shoot while the game controls forward motion.

Design DNA: spectacle, cinematic movement, reflex dodging.

| Repository | Inspired by | Notes |
|---|---|---|
| [crogersdev/rail_shooter_v1](https://github.com/crogersdev/rail_shooter_v1) | Star Fox 64-like rail shooter | Godot rail shooter with camera rig, enemies, bullets, rings, targets, and 3D assets. |
| [lunarcloud/ggj-2024-rail-shooter](https://github.com/lunarcloud/ggj-2024-rail-shooter) | On-rails shooter | MIT-licensed Global Game Jam 2024 Godot 4.2 rail-shooter prototype with crosshair, HUD, targets, and level assets. |
| [pixelized-anarchy-ld52/adra](https://gitlab.com/pixelized-anarchy-ld52/adra) | Rail shooter | GitLab-hosted Godot 4 rail shooter with 3D assets, Blender imports, and game scene. |
| [johnpitchers/arcade-tribute](https://github.com/johnpitchers/arcade-tribute) | 3D Galaga / Space Invaders | Not a pure rail shooter, but useful for 3D arcade shooting and staged enemy patterns. |
| [Hugo-Dz/super-godot-galaxy](https://github.com/Hugo-Dz/super-godot-galaxy) | Mario Galaxy-like 3D movement | Not a shooter, but useful as a Godot 4 reference for guided 3D movement and camera feel. |
| [gingerageous/StarFox1](https://github.com/gingerageous/StarFox1) | Star Fox | Godot 3 project from an older tutorial series. |
| [halotroop2288/GodotFoxSwitchty4](https://github.com/halotroop2288/GodotFoxSwitchty4) | Star Fox 64 | Godot 3 recreation attempt, best played with a controller. |
| [spaceyjase/starfox-like-godot](https://github.com/spaceyjase/starfox-like-godot) | Star Fox | Small Godot 3 example of on-rails movement with a PathFollow node; CC0-1.0. |
| [123mikeyd/hermes-wing-godot](https://github.com/123mikeyd/hermes-wing-godot) | Rail shooter | Procedural Godot 4.5 prototype with enemy formations and acrobatics; MIT licensed. |
| [JustinSpedding/senior-grad-project-game](https://github.com/JustinSpedding/senior-grad-project-game) | Music-driven rail shooter | Generates its levels from music; Godot 3. |
| [WNPendleton/Oozi](https://github.com/WNPendleton/Oozi) | First-person rail shooter | Jam game for UNO's Spoopy Jam 5; Godot 4.1. |

## 13. Vehicle Combat / Cockpit Action

The player controls a vehicle, often emphasizing steering, aiming, and spectacle.

Classic examples: Battlezone, Star Wars Arcade, After Burner, Hydro Thunder.

Core loop: steer/fly/drive, shoot or avoid hazards.

Design DNA: immersive cabinets, physical controls, spectacle-first design.

Direct Battlezone/After Burner-style Godot repos are uncommon. Battle City/tank and combat-racing projects are the closest verified public matches.

| Repository | Inspired by | Notes |
|---|---|---|
| [redspirit/godot-battle-city](https://github.com/redspirit/godot-battle-city) | Battle City | 8-bit tank game implemented with Godot 2D Engine. |
| [dms-akshat/godot_battle_city](https://github.com/dms-akshat/godot_battle_city) | Battle City | GPL-3.0 Godot Battle City-style project with levels, bullets, scenes, and assets. |
| [hxhieu/godot-battle-city](https://github.com/hxhieu/godot-battle-city) | Battle City | Godot Battle City project with models, objects, scenes, scripts, and GDNative library. |
| [madhupprasad/Tank1999](https://github.com/madhupprasad/Tank1999) | Retro tank game | Godot retro tank game with assets, scenes, and scripts. |
| [kiralymark/GodotTankGame](https://github.com/kiralymark/GodotTankGame) | 3D tank action | 3D tank game made in Godot; source lives under `TankGame`. |
| [PDXDJN/GD_BattleZone](https://github.com/PDXDJN/GD_BattleZone) | Battlezone-style tank combat | Godot 4.5 vector tank-combat project with scenes, scripts, assets, and sound notes. |
| [daniellittledev/hover-tank](https://github.com/daniellittledev/hover-tank) | Hover tank action | C# Godot hover-tank project with scenes, scripts, docs, and project source. |
| [vyacheslav.vanin/godottanks](https://gitlab.com/vyacheslav.vanin/godottanks) | Tank arena | GitLab-hosted Godot tank game with player/enemy tanks, spawners, explosions, and project source. |
| [Arc676/tanks-godot](https://gitlab.com/Arc676/tanks-godot) | Tanks | GitLab-hosted Godot rewrite of Tanks with scenes, scripts, sprites, textures, sounds, and exports. |
| [Friedly/game_tank1990_clone_godot](https://gitlab.com/Friedly/game_tank1990_clone_godot) | Tank 1990 | GitLab-hosted Tank 1990 clone in Godot with project file and export presets. |
| [Samsai/godot-2d-tanky-shooty-thingy](https://gitlab.com/Samsai/godot-2d-tanky-shooty-thingy) | 2D tank shooter | GitLab-hosted 2D tank shooting project with data, scenes, license files, and project source. |
| [pranav-dp/rashroad](https://github.com/pranav-dp/rashroad) | Combat racing | Road Rash-like pseudo-3D racing with combat. |
| [kirca/godot_vehicle_arcade](https://github.com/kirca/godot_vehicle_arcade) | Arcade vehicle controller | Godot arcade vehicle example with car, motorcycle, suspension, camera, and test stage scenes. |
| [Acvarium/goTanks](https://github.com/Acvarium/goTanks) | Battle City | Godot game inspired by Battle City; MIT licensed. |
| [Godot-en-Espanol/Node-City](https://github.com/Godot-en-Espanol/Node-City) | Battle City | Community project from the Spanish-speaking Godot group, based on the NES game; MIT licensed. |
| [buhtig47/godot_battlecity](https://github.com/buhtig47/godot_battlecity) | Battle City / Tank 1990 | Single-file Godot 4.6 clone with two-player co-op, five stages, and procedural audio. |
| [pro-vi/tanke](https://github.com/pro-vi/tanke) | Battle City | Godot 4.6 implementation that extends Battle City with depots, mortars, and biomes; MIT licensed. |
| [b0realis/Skoda305](https://github.com/b0realis/Skoda305) | Scorched Earth | Minimal artillery duel on the WWI Isonzo Front; Godot 4.7, MIT licensed. |
| [BogDaine/tanked](https://github.com/BogDaine/tanked) | Scorched Earth | Godot 4.3 artillery clone project. |
| [Wandering-Door-Games/Drain-Duels](https://codeberg.org/Wandering-Door-Games/Drain-Duels) | Bumper boats | Knock the rival boat into a giant drain before your battery runs out; Kenney Jam 2025 entry, hosted on Codeberg, AGPL-3.0 code. |
| [matiaslavik/ToyHavoc](https://codeberg.org/matiaslavik/ToyHavoc) | Airfix Dogfighter | Work-in-progress toy-plane combat in C#; Godot 4.2, hosted on Codeberg, GPL-3.0 code. |
| [jupiterbjy/OpenAT](https://github.com/jupiterbjy/OpenAT) | Armada Tanks | University project that recreates ENKORD's arcade tank game; MIT licensed. |
| [absolve/battlecity-clone](https://github.com/absolve/battlecity-clone) | Battle City | Separate Godot 3 and Godot 4 versions; MIT licensed. |
| [mikahimself/tanked](https://github.com/mikahimself/tanked) | Tank (1974) | Tank duel for one or two players, inspired by Kee Games; Godot 3, MIT licensed. |
| [pierreGarciaRaf/tanks](https://github.com/pierreGarciaRaf/tanks) | Tank arena | Online 3D twin-stick tank shooter; Godot 3, MIT licensed. |
| [tnibert/Panzer-Deathmatch-3D](https://github.com/tnibert/Panzer-Deathmatch-3D) | Tank deathmatch | Networked 3D tank battles in C#; Godot 3, MPL-2.0. |
| [teeeece/godot_open_star_fighter](https://github.com/teeeece/godot_open_star_fighter) | Star-fighter combat | Simple team dogfighting base for other games; Godot 4.0, MIT licensed. |
| [Bithisarea2010/Helion-Vanguard](https://github.com/Bithisarea2010/Helion-Vanguard) | Space combat | Third-person macOS game with eight ships and ten missions and training modes; Godot 4.7, MIT licensed. |
| [heliaxx/Ignition](https://github.com/heliaxx/Ignition) | Newtonian space combat | Six-degrees-of-freedom dogfights and checkpoint races; Godot 4.7 C#, GPL-3.0. |
| [Sammy-T/Aero-Fight](https://github.com/Sammy-T/Aero-Fight) | Aerial dogfight | Small dogfighting game over procedurally generated maps; Godot 4.0, GPL-3.0. |
| [alhasan-ramadan/starfighter-alliance](https://github.com/alhasan-ramadan/starfighter-alliance) | Endless flight | Single-player space flight game made as a university project; Apache-2.0. |
| [TitanNano/SimChopper](https://github.com/TitanNano/SimChopper) | Helicopter missions | Mission-driven helicopter sandbox; Godot 4.6, MPL-2.0. |
| [smil-is-vibe-coding/Unfocus](https://github.com/smil-is-vibe-coding/Unfocus) | Wipeout-style combat racing | Neon anti-gravity racer with combat abilities; Godot 4.7. |
| [jaxarthur/PlaneGame](https://github.com/jaxarthur/PlaneGame) | Dogfighting games | LAN multiplayer airplane dogfighting game; Godot 3. |
| [kidscancode/Godot3_tanks](https://github.com/kidscancode/Godot3_tanks) | Tank battles | 2D tank battle game that accompanies KidsCanCode lessons; Godot 3, MIT licensed. |
| [Arc676/Tanks-Godot](https://github.com/Arc676/Tanks-Godot) | Tanks | Rewrite of an online Flash tank game; Godot 3, GPL-3.0 licensed. |
| [jpcerrone/TanksGodot](https://github.com/jpcerrone/TanksGodot) | Wii Play: Tanks | Bouncing bullets, mines, destructible tiles, and all nine enemy types; Godot 3. |
| [YSleepy/TankBattle](https://github.com/YSleepy/TankBattle) | Battle City | Recreation of a childhood tank battle game; Godot 4.1. |
| [FannyDevz/tank-tankan-game](https://github.com/FannyDevz/tank-tankan-game) | Battle City | Indonesian-language tank battle project with development notes; Godot 4.3. |
| [fqdeng/tank-war-world](https://github.com/fqdeng/tank-war-world) | Online tank shooters | Multiplayer tank shooter with an authoritative server and native or web clients; Godot 4.6. |
| [NagyDoesStuff/open-bt](https://github.com/NagyDoesStuff/open-bt) | Bubble Tanks 3 | Recreation and extension of the discontinued Flash game; Godot 4.7. |
| [tryfinsigabrt/Artillery-Rampage](https://github.com/tryfinsigabrt/Artillery-Rampage) | Tank Wars | Turn-based artillery game modeled on the DOS classic; Godot 4.5, MIT licensed. |
| [remtaine/Bombs-Equal-Magic](https://github.com/remtaine/Bombs-Equal-Magic) | Worms | Worms-style game with mages; Godot 3, MIT licensed. |
| [Loethor/Alpacos](https://github.com/Loethor/Alpacos) | Worms | Worms-style game with alpacas; Godot 4.0, MIT licensed. |
| [awaescher/MedievalMadness](https://github.com/awaescher/MedievalMadness) | Artillery games | Turn-based 3D artillery for two to eight players or bots, locally or online; Godot 4.4, MIT licensed. |
| [ivanskodje-godotengine/2d-Top-Down-Vehicle-Shooter](https://github.com/ivanskodje-godotengine/2d-Top-Down-Vehicle-Shooter) | Car combat | Top-down vehicle shooter that is still in development; Godot 2-era, GPL-3.0 licensed. |
| [andyp123/godot_MagnetMechs](https://github.com/andyp123/godot_MagnetMechs) | Mech games | Mech game made for Mech Jam 2; Godot 3. |
| [averyhiebert/LD49](https://github.com/averyhiebert/LD49) | Helicopter games | Unstable-helicopter game made in 48 hours for Ludum Dare 49; Godot 3. |
| [roalyr/GDTLancer-legacy](https://github.com/roalyr/GDTLancer-legacy) | Freelancer and EVE Online | Performance-friendly 3D space game for desktop and mobile; legacy version; Godot 3, GPL-3.0 licensed. |
| [directive0/Close-Quarters-Battle](https://github.com/directive0/Close-Quarters-Battle) | Turn-based ship combat | Top-down, turn-based spaceship combat with a two-player mode; Godot 3. |

## 14. Rhythm and Music Games

The player performs timed inputs to music.

Classic examples: Dance Dance Revolution, Beatmania, GuitarFreaks, Taiko no Tatsujin.

Core loop: match prompts to the beat.

Design DNA: custom controllers, score ranking, performance mastery.

| Repository | Inspired by | Notes |
|---|---|---|
| [v-pukman-gd/godot-taiko](https://github.com/v-pukman-gd/godot-taiko) | Taiko no Tatsujin | CC0 Taiko clone in Godot with songs, notes, drums, score, controls, and screens. |
| [vulshio/Godot-RhythmGameCore](https://github.com/vulshio/Godot-RhythmGameCore) | Rhythm-game framework | MIT-licensed lightweight Godot rhythm game framework. |
| [jppan/rhythmgame](https://github.com/jppan/rhythmgame) | osu!mania-style rhythm | Godot rhythm game with osu!mania 4K import. |
| [SrtHero278/idk-rhythm](https://github.com/SrtHero278/idk-rhythm) | Rhythm game | Small Godot rhythm game with scenes, scripts, assets, and autoloads. |
| [bai-caiye/godot-osu-mania](https://github.com/bai-caiye/godot-osu-mania) | osu!mania-style rhythm | GPL-3.0 Godot rhythm game with scenes, shaders, classes, autoloads, and assets. |
| [MikePowerhack/didactic-succotash](https://github.com/MikePowerhack/didactic-succotash) | Rhythm game | Small Godot rhythm-game project; source lives under the `rhythm_game` folder. |
| [ThatRatDev/Rhythm-Game](https://github.com/ThatRatDev/Rhythm-Game) | Rhythm game | Godot 4 sample rhythm game with scenes, scripts, songs, sounds, sprites, and export presets. |
| [gdquest-demos/godot-2d-rhythm](https://github.com/gdquest-demos/godot-2d-rhythm) | Rhythm game demo | GDQuest Godot 2D rhythm demo; playable project lives under the `godot` folder. |
| [scenent/gd-rhythm](https://github.com/scenent/gd-rhythm) | Rhythm game sample | Godot 4.0.1 rhythm sample with generated notes, long notes, judgment, autoplay, and combo tracking. |
| [harrypujols/rhythm-game](https://github.com/harrypujols/rhythm-game) | Rhythm game | Godot rhythm game with interface, rooms, scripts, fonts, and project source. |
| [v-pukman-gd/beat-shooter-godot](https://github.com/v-pukman-gd/beat-shooter-godot) | Rhythm shooter | Godot rhythm-based shooter inspired by mobile beat-shooter games. |
| [najmam/game-disco-seducium](https://gitlab.com/najmam/game-disco-seducium) | Rhythm minigames | GitLab-hosted Ludum Dare rhythm game; Godot source lives under the `godot` folder. |
| [HaMM4R/RhythmTrainGodot](https://gitlab.com/HaMM4R/RhythmTrainGodot) | Rhythm game | GitLab-hosted Rhythm Train project with addons, assets, scenes, Android files, and project source. |
| [mgschwan/VRWorkout](https://github.com/mgschwan/VRWorkout) | Beat Saber | VR music workout for Quest headsets that works more muscle groups than other rhythm games; Godot 3. |
| [EIRTeam/Project-Heartbeat](https://github.com/EIRTeam/Project-Heartbeat) | Clone Hero and Project DIVA | Community-driven rhythm game with music from Eurobeat artists; Godot 4.7. |
| [LeProfesseurStagiaire/crypt-of-the-Godot-Dancer](https://github.com/LeProfesseurStagiaire/crypt-of-the-Godot-Dancer) | Crypt of the NecroDancer | Reproduction of NecroDancer's rhythm-dungeon mechanics; Godot 3, MIT licensed. |
| [AhPlace2/RhythiaPlus](https://github.com/AhPlace2/RhythiaPlus) | Rhythia | Community fork that adds replay analysis, map editing, and new modifiers; Godot 4.7 with C#, AGPL-3.0 licensed. |
| [coppolaemilio/groove-cut](https://github.com/coppolaemilio/groove-cut) | Beat Saber | Open-source VR rhythm game; Godot 3. |
| [Peatral/Music-World](https://github.com/Peatral/Music-World) | LG phone rhythm game | Proof of concept that covers the start of the first level; Godot 4.1. |
| [catsonr/rhythm-game](https://github.com/catsonr/rhythm-game) | Lane-based rhythm games | BEATBOXX, a rhythm game written in C++ with godot-cpp; Godot 4.6. |
| [tomatosoupcan/soupTrainer](https://github.com/tomatosoupcan/soupTrainer) | Fighting-game combo training | Rhythm-based trainer for fighting-game combos; Godot 3, MIT licensed. |
| [KareelHicks/HarmonicDriveSteam](https://github.com/KareelHicks/HarmonicDriveSteam) | Arcade rhythm games | Arcade rhythm game with custom charts and reactive visuals; Godot 4.6, Apache-2.0 licensed. |
| [taylorbrook/polyrhythmia](https://github.com/taylorbrook/polyrhythmia) | Polyrhythms | Rhythm game about playing polyrhythms; Godot 4.8, MIT licensed. |
| [FireEntity1/rythm-2d-platformer](https://github.com/FireEntity1/rythm-2d-platformer) | Just Shapes & Beats | Beat Jumper, a 2D game about dodging lasers fired to the beat; Godot 4.2. |
| [solizardly/RhythmNet](https://github.com/solizardly/RhythmNet) | Rhythm Heaven | Rhythm Heaven fangame; Godot 3. |
| [orakless/PikuPiku](https://github.com/orakless/PikuPiku) | Theatrhythm Final Bar Line | Student rhythm game; archived; Godot 4.4. |
| [Flanxhv/DynamiCore](https://github.com/Flanxhv/DynamiCore) | Dynamix | Chinese-language fan-made player that imports song packages; Godot 4.6. |
| [joeljanzen/Bitstreamer](https://github.com/joeljanzen/Bitstreamer) | Lane-based rhythm games | Receive streams of bits as a processor and avoid crashing the program; Godot 4.6. |
| [rainefall/autorhythm](https://github.com/rainefall/autorhythm) | Audiosurf | Procedural rhythm game generated from music; Godot 3, GPL-3.0 licensed. |
| [NoodleSushi/Kaiketsu-Zorori-Manzai-Theater](https://github.com/NoodleSushi/Kaiketsu-Zorori-Manzai-Theater) | Rhythm Heaven | Fan-made comedy rhythm game based on Kaiketsu Zorori; Godot 3 with C#. |

## 15. Action Puzzle / Single-Screen Action

Hybrid games where the challenge is contained in compact arenas or puzzle-like combat spaces.

Classic examples: Dig Dug, Bomberman, Qix, Lode Runner.

Core loop: manipulate the environment, trap enemies, clear objectives.

Design DNA: simple rules that create deep tactical pressure.

| Repository | Inspired by | Notes |
|---|---|---|
| [akien-mga/dynadungeons](https://github.com/akien-mga/dynadungeons) | Bomberman | GPL-3.0 Bomberman clone for Godot 3.x with local multiplayer and power-ups. |
| [ydanielsb97/godot-bomberman-remake](https://github.com/ydanielsb97/godot-bomberman-remake) | Bomberman | MIT-licensed Godot 4 Bomberman remake made for learning purposes. |
| [Amegatron/godot-bomberman](https://github.com/Amegatron/godot-bomberman) | Bomberman | Experimental implementation of Bomberman using Godot. |
| [rleira/godot-frogger](https://github.com/rleira/godot-frogger) | Frogger | Godot Frogger project with scenes, sprites, assets, and game script. |
| [technolingo/frogger](https://github.com/technolingo/frogger) | Frogger | Godot Frogger game with audio, fonts, graphics, scenes, and scripts. |
| [localhost-chetan/godot-frogger](https://github.com/localhost-chetan/godot-frogger) | Frogger | Godot Frogger project with assets, scenes, and project source. |
| [dswisher/godot-frogger](https://github.com/dswisher/godot-frogger) | Frogger | C# Godot Frogger reimplementation for the 20 Games Challenge. |
| [Sparrowworks/Sokoban](https://github.com/Sparrowworks/Sokoban) | Sokoban | Godot 4 push-box puzzle clone with improved menus and undo support. |
| [NEW-CYLANDIA/little-warioware](https://github.com/NEW-CYLANDIA/little-warioware) | WarioWare-style microgames | Godot microgame collection built around fast single-screen challenges. |
| [Mateus-Carmo31/dig-dug-godot](https://github.com/Mateus-Carmo31/dig-dug-godot) | Dig Dug | Dig Dug made entirely in Godot Engine 3.2.1. |
| [DukeDesmond/Game-7--Dig-Dug](https://github.com/DukeDesmond/Game-7--Dig-Dug) | Dig Dug | Dig Dug clone made in Godot as part of the 20 Games Challenge. |
| [mikerodd/RoddRunner](https://github.com/mikerodd/RoddRunner) | Lode Runner | Lode Runner clone written in Godot. |
| [bombertux/bombertux-story](https://gitlab.com/bombertux/bombertux-story) | Bomberman | GitLab-hosted 2D Godot Bomberman Story/Tournament project. |
| [Overflwn/bombermangd](https://gitlab.com/Overflwn/bombermangd) | Bomberman | GitLab-hosted Bomberman clone made in Godot for testing purposes. |
| [LDK/godot-runner](https://github.com/LDK/godot-runner) | Lode Runner | Lode Runner recreation with several levels; Godot 4.7. |
| [maguravertigo-ghost/lode_runner_remake](https://github.com/maguravertigo-ghost/lode_runner_remake) | Lode Runner | Remake project for Godot 4.4. |
| [hlin91/CS4700_DigDug](https://github.com/hlin91/CS4700_DigDug) | Dig Dug | Godot 3 implementation with five levels. |
| [Tartelati/Jousting](https://github.com/Tartelati/Jousting) | Joust | GDScript remake made as a hobby learning project; MIT licensed. |
| [pgleghorn/godot-joust](https://github.com/pgleghorn/godot-joust) | Joust | Simple Godot 3 Joust game. |
| [billybong/goust](https://github.com/billybong/goust) | Joust | Learning and hackathon project for Godot 4.2. |
| [hurrycurry/hurrycurry](https://codeberg.org/hurrycurry/hurrycurry) | Overcooked-style co-op | "Hurry Curry!", a 3D multiplayer cooking game with a Godot 4.7 client and a separate server; hosted on Codeberg, AGPL-3.0. |
| [Taffer/robots-game](https://codeberg.org/Taffer/robots-game) | Robots / Daleks | Turn-based chase in which you trick robots into crashing; project lives under `godot`, hosted on Codeberg, MIT licensed. |
| [NNB/bulley](https://codeberg.org/NNB/bulley) | Bullet control | You steer the bullet instead of the gunner; GMTK Game Jam 2023 entry, hosted on Codeberg, GPL-3.0. |
| [Nokorpo/rat-and-furrius](https://codeberg.org/Nokorpo/rat-and-furrius) | Timed action | Rush a mouse-controlled rat through levels, matching sword colors to enemy cats; Godot 4.7, hosted on Codeberg, GPL-3.0. |
| [moraguma/GamutoWare](https://github.com/moraguma/GamutoWare) | WarioWare-style microgames | Collection made by many members of a student game-development group; Godot 4.6, GPL-3.0. |
| [NonsenseNH/CaptchaWare](https://github.com/NonsenseNH/CaptchaWare) | WarioWare-style microgames | Fast game about solving captchas; Godot 4.6, Apache-2.0. |
| [LucasFASouza/Overforged](https://github.com/LucasFASouza/Overforged) | Overcooked-style | A blacksmith cat forges swords to defend a village; Godot 4.3. |
| [ogilliland/overcooked-warehouse-game](https://github.com/ogilliland/overcooked-warehouse-game) | Overcooked-style | "Undercooked", a multiplayer party game built in a day; Godot 3. |
| [MinotaursAtWork/Chainrenders-Game](https://codeberg.org/MinotaursAtWork/Chainrenders-Game) | Turn-based puzzle | Switch between characters and use pressure plates and items, with support for custom levels; Godot Wild Jam 91 origin, Godot 4.6, AGPL-3.0. |
| [lucien-rowan/Bomb-Quest](https://codeberg.org/lucien-rowan/Bomb-Quest) | Bomb disposal | Defuse bombs over several short levels; Godot 3, GPL-3.0. |
| [vlad94568/LoadMaze](https://github.com/vlad94568/LoadMaze) | Lode Runner | Remake of the 1986 Soviet game LAND, itself a Lode Runner clone; Godot 3, MIT licensed. |
| [electric-jammers/Wire](https://github.com/electric-jammers/Wire) | Switchboard operator games | Connect calls as a mid-century telephone operator; Global Game Jam 2020 entry; Godot 3. |
| [Miziziziz/LD50](https://github.com/Miziziziz/LD50) | Balancing games | Balance the Stick, a Ludum Dare 50 game with wind and thrown rocks; Godot 4.7. |
| [teeeece/godot_3_hacking_mini_games](https://github.com/teeeece/godot_3_hacking_mini_games) | Hacking minigames | Growing collection of small hacking puzzles, including lock picking; Godot 3 with C#, MIT licensed. |

Related archetypes: [Tile-Transform / Avoidance](#27-tile-transform--avoidance), [Qix-Style Area Claim](#29-qix-style-area-claim), [Whac-a-Mole / Reflex-Tap](#30-whac-a-mole--reflex-tap)

## 16. Survival / Endurance Games

The point is to last as long as possible under escalating pressure.

Classic examples: Asteroids, Robotron: 2084, Defender, Geometry Wars.

Core loop: survive escalating enemy pressure.

Design DNA: high-score chasing, enemy swarms, tight controls.

| Repository | Inspired by | Notes |
|---|---|---|
| [kidscancode/space_rocks](https://github.com/kidscancode/space_rocks) | Asteroids | Asteroids-like game from the KidsCanCode Godot tutorial ecosystem. |
| [tstamborski/mission-apophis-2036](https://github.com/tstamborski/mission-apophis-2036) | Asteroids | Godot 4.0 Asteroids clone with story framing and downloads. |
| [taylorhansen/Asteroids-Clone](https://github.com/taylorhansen/Asteroids-Clone) | Asteroids | Learning project with keyboard and mouse controls. |
| [Kiel97/Snake](https://gitlab.com/Kiel97/Snake) | Snake | GitLab-hosted Snake prototype made in Godot 3.0 under MIT license. |
| [bfedie518/freight-snake](https://gitlab.com/bfedie518/freight-snake) | Snake | GitLab-hosted freight-line themed Snake game made in Godot. |
| [Toxe/godot-defender-clone](https://github.com/Toxe/godot-defender-clone) | Defender | WIP Defender clone with side-scrolling survival pressure. |
| [mlm-games/asteroids-revenge](https://github.com/mlm-games/asteroids-revenge) | Asteroids | Asteroids-inspired arcade shooter. |
| [SakuyaCN/TowDownGame](https://github.com/SakuyaCN/TowDownGame) | Top-down survival shooter | Godot 4 top-down 2D shooter with roguelite pressure, weapons, upgrades, sprites, audio, and project source. |
| [Chaotic-Legend/Asteroid-Attack](https://gitlab.com/Chaotic-Legend/Asteroid-Attack) | Asteroids | GitLab-hosted Godot 4 Asteroids tutorial project. |
| [eduardomorato/space_rocks_minigame](https://gitlab.com/eduardomorato/space_rocks_minigame) | Asteroids | GitLab-hosted Asteroids-inspired Godot minigame. |
| [kellegram/fossteroids](https://gitlab.com/kellegram/fossteroids) | Asteroids | GitLab-hosted Asteroids implementation in Godot. |
| [SradnickDev/FullMetalAI](https://github.com/SradnickDev/FullMetalAI) | Twin-stick shooter | Student 3D twin-stick shooter with waves of drones; Godot 3.0, GPL-3.0. |
| [oceanm42/godotron](https://github.com/oceanm42/godotron) | Robotron: 2084 | Small Godot 3 Robotron clone. |
| [Wandering-Door-Games/Satellite-Bash](https://codeberg.org/Wandering-Door-Games/Satellite-Bash) | Planet defense | Defend a small planet by swinging its satellites into hazards; hosted on Codeberg, AGPL-3.0 code. |
| [MysticJungle/space-shooter](https://codeberg.org/MysticJungle/space-shooter) | Endless space shooter | Endless top-down shooter playable in the browser; Godot 4.3, hosted on Codeberg, CC0-1.0. |
| [MysticJungle/random-deadly-events](https://codeberg.org/MysticJungle/random-deadly-events) | Disaster survival | Survive random events that strike the world; Godot 4.6, hosted on Codeberg, CC0-1.0. |
| [Wadan3/shadow-survivors](https://github.com/Wadan3/shadow-survivors) | Survivors-like | Top-down survival shooter with waves, upgrades, and bosses; Godot 4.7, MIT licensed. |
| [jefersonbelmiro/endless-waves-survival-ce](https://github.com/jefersonbelmiro/endless-waves-survival-ce) | Survivors-like | Community edition of "Endless Waves Survival"; Godot 3.5, MIT licensed. |
| [teeeece/all_alone](https://github.com/teeeece/all_alone) | Round-based zombies | Unlock rooms, buy guns, and collect power-ups; Godot 3.5 C#, MIT licensed. |
| [ObsidianBlk/Twin-Sticky](https://github.com/ObsidianBlk/Twin-Sticky) | Twin-stick shooter | Multiplayer 3D top-down shooter; Godot 3, MIT licensed. |
| [wareya/Nostalgiac-Blues](https://github.com/wareya/Nostalgiac-Blues) | Twin-stick shooter | 3D shooter starring Alice from the Touhou Project; Godot 3.4. |
| [ape1121/Godot4-Multiplayer-Survivor-IO-Game](https://github.com/ape1121/Godot4-Multiplayer-Survivor-IO-Game) | Survivor.io | Server-authoritative multiplayer web game; Godot 4.3, MIT licensed. |
| [Kenny-Haworth/Asteroids](https://github.com/Kenny-Haworth/Asteroids) | Asteroids | Includes the classic game plus a modern variant with power-ups. |
| [AlexNottaBen/Tank-Carnival](https://github.com/AlexNottaBen/Tank-Carnival) | Tank waves | 3D tank battles against waves of enemy tanks; Godot 3, GPL-3.0. |
| [KasaLahtinen/Hexagon-Shooter](https://github.com/KasaLahtinen/Hexagon-Shooter) | Ring defense | Beat-synced arcade defender with three rings; Godot 4.8, MIT licensed. |
| [dystopia/dermestes](https://codeberg.org/dystopia/dermestes) | Top-down survival | A starving beetle eats coffins, fights rival insects, and collects cards; Godot 4.6, playable on itch.io. |
| [stormyyy/nightfall](https://codeberg.org/stormyyy/nightfall) | Survival horror | Top-down 2D survival horror in development; Godot 4.4, MIT licensed. |
| [vlbeaudoin/egg-td](https://codeberg.org/vlbeaudoin/egg-td) | Tower defense | Godot Wild Jam 28 entry; Godot 3, MIT-licensed code. |
| [AdrianneJupi/GogodotJam2](https://codeberg.org/AdrianneJupi/GogodotJam2) | Tower defense | "EnergySource", with turrets placed around a river to stop waves of slimes; Godot 3. |
| [AdrianneJupi/1BitJam](https://codeberg.org/AdrianneJupi/1BitJam) | Lantern shooter | "LightDrought", a jam game about fighting monsters with a gun and a lantern; Godot 3. |
| [Praytic/youtd2](https://github.com/Praytic/youtd2) | Warcraft III tower defense | Remake of the YouTD mod with RPG elements and multiplayer; Godot 4.3, MIT licensed. |
| [crystal-bit/defending-todot](https://github.com/crystal-bit/defending-todot) | Kingdom Rush | Open-source 2D tower defense game; Godot 3, GPL-3.0 licensed. |
| [KOBUGE-Games/project-kumquat](https://github.com/KOBUGE-Games/project-kumquat) | Tower defense | Work-in-progress tower defense game from KOBUGE's first hackathon; Godot 2-era, GPL-3.0 licensed. |
| [samOtero/PTD_Game_Godot](https://github.com/samOtero/PTD_Game_Godot) | Pokemon Tower Defense | Reimagining of the Flash fangame; Godot 3. |
| [LiGameAcademy/GodotTowerDefense](https://github.com/LiGameAcademy/GodotTowerDefense) | Tower defense | Tower defense demo with four tower and five enemy types; Godot 4.2, LGPL-3.0 licensed. |
| [MiniDigger/ProjectTD-Godot](https://github.com/MiniDigger/ProjectTD-Godot) | Tower defense | Tower defense game; Godot 3 with C#, MIT licensed. |
| [gingerageous/Isometric-Tower-Defense-3.2](https://github.com/gingerageous/Isometric-Tower-Defense-3.2) | Tower defense | Isometric tower defense with artillery, laser, and lightning tests; Godot 3. |
| [oxben/TowerDefense](https://github.com/oxben/TowerDefense) | Tower defense | Simple tower defense game; Godot 4.6. |
| [gdquest-demos/godot-2d-tower-defense](https://github.com/gdquest-demos/godot-2d-tower-defense) | Tower defense | GDQuest's 2D tower defense demo; Godot 3, MIT licensed. |
| [uspgamedev/path-of-the-wicked](https://github.com/uspgamedev/path-of-the-wicked) | Tower defense | Procedural tower defense with AI; Godot 3, GPL-3.0 licensed. |
| [clbagrat/AmmoTD](https://github.com/clbagrat/AmmoTD) | Tower defense | Tower defense in which you also supply the ammunition; Godot 4.0. |
| [anonomity/3D-Tower-Defence-Godot](https://github.com/anonomity/3D-Tower-Defence-Godot) | Tower defense | 3D tower defense game made in under two hours; Godot 4.2. |
| [0xPD33/Infiltration-TD](https://github.com/0xPD33/Infiltration-TD) | Tower defense | Tower defense game with Kenney art; Godot 3, MIT licensed. |
| [TimoMika/Godot_towerDefence](https://github.com/TimoMika/Godot_towerDefence) | Tower defense | Early Godot tower defense game; Godot 2-era, GPL-3.0 licensed. |
| [alorthius/Kavoons](https://github.com/alorthius/Kavoons) | Bloons Tower Defense | 2D tower defense game with a design document; Godot 3. |
| [duel-defense/duel-defense](https://github.com/duel-defense/duel-defense) | Tower defense | Tower defense game for Linux and Windows; archived; Godot 4.5, MIT licensed. |
| [quantum-defence/quantum-defence](https://github.com/quantum-defence/quantum-defence) | Tower defense | Tower defense with a quantum computing twist; Godot 3, MIT licensed. |
| [Lila-Kuhlt/That-time-I-got-reincarnated-as-a-barn](https://github.com/Lila-Kuhlt/That-time-I-got-reincarnated-as-a-barn) | Tower defense | Farm-themed tower defense made for Ludum Dare 52; Godot 3. |
| [DagobertDev/dungeon-defender](https://github.com/DagobertDev/dungeon-defender) | Tower defense | 2D tower defense game; Godot 4.2 with C#, GPL-3.0 licensed. |
| [HidekiAI/sidescroll-towerdefense](https://github.com/HidekiAI/sidescroll-towerdefense) | Side-scrolling tower defense | Hybrid of base management and side-scrolling tactical combat; Godot 4.7, MIT licensed. |
| [BenjaminThio/dafans](https://github.com/BenjaminThio/dafans) | Tower defense | Tower defense game with a downloadable build; Godot 4.2. |
| [Woynert/toytower](https://github.com/Woynert/toytower) | First-person tower defense | Small tower defense game played in first person; Godot 4.0. |
| [SanjayBoricha/out-of-color](https://github.com/SanjayBoricha/out-of-color) | Tower defense | Place turrets against increasingly difficult waves; Godot 4.5. |
| [Cat-aclsym/Cat-aclsym_Claw_of_the_dead](https://github.com/Cat-aclsym/Cat-aclsym_Claw_of_the_dead) | Tower defense | Cats defend themselves in a zombie apocalypse; alpha version; Godot 4.3, GPL-3.0 licensed. |
| [Befrimon/Chess-vs-Elves](https://github.com/Befrimon/Chess-vs-Elves) | Plants vs. Zombies | Parody with chess pieces and elves; Godot 4.2, Apache-2.0 licensed. |
| [felipesousafs/plants_vs_deforesters](https://github.com/felipesousafs/plants_vs_deforesters) | Plants vs. Zombies | Portuguese-language course project about protecting trees; Godot 3. |
| [saebyn/zom-nom-defense](https://github.com/saebyn/zom-nom-defense) | Tower defense | Lighthearted zombie tower defense in which clicks also attack; Godot 4.7, AGPL-3.0 licensed. |
| [somebody1212/meson-studios-tower-defence](https://github.com/somebody1212/meson-studios-tower-defence) | Tower defense | Community tower defense game by members of the Aurora 4X Discord; archived; Godot 3. |
| [PetTurtle/LudumDare46](https://github.com/PetTurtle/LudumDare46) | Tower defense | Tower defense made for Ludum Dare 46; archived; Godot 3, GPL-3.0 licensed. |
| [Valks-Games/zombies](https://github.com/Valks-Games/zombies) | Zombie survival games | Zombie game that explores engine limits; archived; Godot 4.1 with C#, MIT licensed. |
| [Lakamfo/Zombies-Must-Die](https://github.com/Lakamfo/Zombies-Must-Die) | Wave-based zombie shooters | Zombie shooter with an included backend server; Godot 4.6. |
| [Sparrowworks/Left2Die](https://github.com/Sparrowworks/Left2Die) | Left 4 Dead | LAN co-op zombie shooter; Godot 4.4, MIT licensed. |
| [noor-shalaby/velvet-venom](https://github.com/noor-shalaby/velvet-venom) | Top-down zombie shooters | Fast single-player zombie shooter under a non-commercial Creative Commons license; Godot 4.6. |
| [horacehylee/wgj148-defender](https://github.com/horacehylee/wgj148-defender) | One-minute survival games | Defend and survive for 60 seconds; made for Weekly Game Jam 148 and MIT licensed; Godot 3. |
| [TopDownSurvival-Dev-Team/TopDownSurvival](https://github.com/TopDownSurvival-Dev-Team/TopDownSurvival) | Zombs.io | Top-down multiplayer survival game; Godot 3, GPL-2.0 licensed. |
| [aurex-ai-os/everroot](https://github.com/aurex-ai-os/everroot) | Survival sandbox games | 2.5D isometric survival sandbox RPG; Godot 4.8. |
| [rothiotome/diggy-doggo-IndieSpainJam23](https://github.com/rothiotome/diggy-doggo-IndieSpainJam23) | Survival management games | Keep a dog fed and rested while it digs out of a dungeon; Godot 4.3, MIT licensed. |
| [stealthio/Kings-Pawn](https://github.com/stealthio/Kings-Pawn) | Chess with waves | Chess combined with wave survival; Godot 3, GPL-3.0 licensed. |

Related archetypes: [Endless Runners](#22-endless-runners), [Roguelikes and Roguelites](#23-roguelikes-and-roguelites), [Skill and Knowledge Games](#21-skill-and-knowledge-games)

## 17. Pinball and Electromechanical Descendants

Physics-driven games descended from pinball and other mechanical arcade machines.

Classic examples: traditional pinball, video pinball, redemption hybrids.

Core loop: keep the ball alive, hit targets, trigger modes.

Design DNA: physics, score multipliers, objectives layered on chaos.

| Repository | Inspired by | Notes |
|---|---|---|
| [dbisdorf/professor-pinball](https://github.com/dbisdorf/professor-pinball) | Pinball | Full 2D pinball game with bonuses, challenge events, and controller support. |
| [Calinou/libre-pinball](https://github.com/Calinou/libre-pinball) | Pinball | Free/libre pinball table with translations and classic table mechanics. |
| [LeeTeng2001/Pac-Pin-Pong](https://github.com/LeeTeng2001/Pac-Pin-Pong) | Pac-Man / Pinball / Space Invaders | Local multiplayer arcade mash-up. |
| [Yazir/godot-pinball](https://github.com/Yazir/godot-pinball) | Pinball | Simple physics-based Godot 3 pinball project. |
| [Demolishun/GodotPinballMachine](https://github.com/Demolishun/GodotPinballMachine) | 3D pinball | Godot learning project for a 3D pinball machine. |
| [GandalfDG/pinhead](https://github.com/GandalfDG/pinhead) | Virtual pinball | MIT-licensed virtual pinball project in Godot with core systems, elements, meshes, materials, and playfield assets. |
| [Calinou/escape-space](https://github.com/Calinou/escape-space) | Pong / Breakout / pinball hybrid | Top-down Godot game mixing Pong, Breakout, and pinball mechanics. |
| [ZhekaHauska/pinball](https://github.com/ZhekaHauska/pinball) | Pinball physics sandbox | Godot pinball environment for testing artificial agents, with scenes, scripts, configs, and project source. |
| [PPUC/MPF-pinball-ZeDMD-demo](https://github.com/PPUC/MPF-pinball-ZeDMD-demo) | MPF pinball display demo | Basic Godot example for Mission Pinball Framework with ZeDMD slides, modes, config, and project source. |
| [armbrusterjacob/pinball-dreams](https://gitlab.com/armbrusterjacob/pinball-dreams) | Pinball | GitLab-hosted small pinball game made while learning Godot. |

## 18. Redemption / Ticket Games

Games designed around tickets, prizes, or short physical-skill reward loops.

Classic examples: skee-ball, basketball hoops, coin pushers, claw machines.

Core loop: short skill or chance challenge, then reward payout.

Design DNA: physicality, prizes, payout tuning.

The Godot public repo pool is very thin here. Coin-pusher and simple sports-arcade projects are the best current anchors.

| Repository | Inspired by | Notes |
|---|---|---|
| [emanlaw/godot-Coin-Pusher](https://github.com/emanlaw/godot-Coin-Pusher) | Coin pusher | Godot coin-pusher project with scenes, scripts, docs, and `project.godot`. |
| [hijiseop/godot-pachinko-game](https://github.com/hijiseop/godot-pachinko-game) | Pachinko-inspired mechanics | MIT-licensed Godot auto-battle game using pachinko-style mechanics. |
| [Nchan8120/ProjectRamp](https://github.com/Nchan8120/ProjectRamp) | Skee-ball-like ramp game | C# Godot skee-ball-style roguelike project with scenes, scripts, docs, and project source. |
| [florton/pachinko](https://github.com/florton/pachinko) | Pachinko / plinko | Godot 3D pachinko project with balls, boxes, assets, machine reference image, and project source. |
| [hporro/Pachinko_tutorial](https://github.com/hporro/Pachinko_tutorial) | Pachinko tutorial | Godot pachinko tutorial series with runnable project folders under `pachinko-tutorial-01`, `02`, and `03`. |
| [JosephGaiser/pachinko](https://github.com/JosephGaiser/pachinko) | Pachinko | Godot 4.1 pachinko project with assets, scene folder, addons, and project source. |
| [FernandoH-G/Turtles-Racing](https://github.com/FernandoH-G/Turtles-Racing) | Short-loop race | Small race project useful as a short, repeatable arcade challenge reference. |
| [dtg01100/pachinkette](https://github.com/dtg01100/pachinkette) | Pachinko / coin pusher | Tabletop pachinko and coin-pusher toy using Jolt Physics; Godot 4.8, GPL-3.0. |
| [bouyant-keys/ClawMachine](https://github.com/bouyant-keys/ClawMachine) | Claw machine | Godot 4.3 game about a claw machine; MIT licensed. |
| [shaunhegarty/coin-pusher-godot](https://github.com/shaunhegarty/coin-pusher-godot) | Coin pusher | Godot 4.1 coin-pusher project. |
| [MysticJungle/atlas-idle](https://codeberg.org/MysticJungle/atlas-idle) | Plinko | Idle game about dropping balls on a plinko board; Godot 4.4, hosted on Codeberg, CC0-1.0. |
| [piwi-code/claw-machine](https://github.com/piwi-code/claw-machine) | Claw machine | Cozy physics-based game made by a parent and child; Godot 4.7, MIT licensed. |
| [Joseph2812/ClawingForMyLife](https://github.com/Joseph2812/ClawingForMyLife) | Claw machine | Jam game in which you are the prize trying to survive; Godot 4.1 C#. |
| [BenJeau/peggle](https://github.com/BenJeau/peggle) | Peggle | First Godot project, mixing GDScript with Rust; Godot 3. |
| [Burns3y/Plinko-Empire](https://github.com/Burns3y/Plinko-Empire) | Plinko | Play plinko and upgrade buildings; Godot 4.2. |
| [Th3Catalyst/Plinkremental](https://github.com/Th3Catalyst/Plinkremental) | Plinko | Idle game about a plinko board; Godot 4.6. |
| [jimmyy-67/AquaRings](https://github.com/jimmyy-67/AquaRings) | Water-ring toy | Pump water jets to float nine balls through a hoop; Godot 4.7, Apache-2.0. |
| [CadanoX/Godot-Slot-Machine](https://github.com/CadanoX/Godot-Slot-Machine) | Slot machines | Simple configurable slot machine; Godot 3, MIT licensed. |

Related archetypes: [Whac-a-Mole / Reflex-Tap](#30-whac-a-mole--reflex-tap), [Tube Shooters](#28-tube-shooters), [Qix-Style Area Claim](#29-qix-style-area-claim)

## 19. Score Attack / Abstract Action

Games built around pure mechanics rather than character progression or narrative.

Classic examples: Tempest, Centipede, Missile Command, Breakout.

Core loop: survive, clear threats, maximize score.

Design DNA: elegant rules, brutal difficulty curves, one-more-run pressure.

| Repository | Inspired by | Notes |
|---|---|---|
| [Jazuk1970/godot-centipede](https://github.com/Jazuk1970/godot-centipede) | Centipede | MIT-licensed Centipede clone written in Godot. |
| [richardbonneau/godot-missile-command-clone](https://github.com/richardbonneau/godot-missile-command-clone) | Missile Command | Godot Missile Command clone with bunkers, nukes, anti-nukes, buildings, and GUI scenes. |
| [bubblgames/NewMissileCommand-Godot](https://github.com/bubblgames/NewMissileCommand-Godot) | Missile Command | Godot recreation of the 1980 Missile Command arcade game. |
| [wtpisaac/80K-ClimateCommand](https://github.com/wtpisaac/80K-ClimateCommand) | Missile Command | Climate-Command: Missile Command clone made in Godot as a university final project. |
| [Sparrowworks/Brick-Breaker](https://github.com/Sparrowworks/Brick-Breaker) | Arkanoid / Breakout | Godot 4 brick-breaker with a level editor. |
| [YeOldeDM/godot-breakout-example](https://github.com/YeOldeDM/godot-breakout-example) | Breakout / Arkanoid | Simple Godot 2.1.4 Breakout/Arkanoid example. |
| [mjablecnik/Godot-Arkanoid](https://github.com/mjablecnik/Godot-Arkanoid) | Arkanoid | Early Godot Arkanoid project with fonts, images, scenes, and scripts. |
| [powerpsy/godot_arkanoid](https://github.com/powerpsy/godot_arkanoid) | Arkanoid | Compact Godot Arkanoid project with ball, player, block scripts, and sprites. |
| [ArmanKianian/Godot_Breakout](https://github.com/ArmanKianian/Godot_Breakout) | Breakout | Classic Breakout clone made with Godot 4. |
| [lucapasquale/Godot-Breakout](https://github.com/lucapasquale/Godot-Breakout) | Breakout | Basic Godot Breakout project with scenes, scripts, and textures. |
| [GeoRosa2019/GodotBreakout](https://github.com/GeoRosa2019/GodotBreakout) | Breakout | Godot Breakout project with assets, scenes, and scripts. |
| [vinizap/Block-breaker](https://gitlab.com/vinizap/Block-breaker) | Arkanoid / Block Breaker | GitLab-hosted Arkanoid-inspired Godot project with components, scenes, sounds, and graphics. |
| [g2745/breakout](https://gitlab.com/g2745/breakout) | Breakout | GitLab-hosted simple Godot Breakout game. |
| [learn-godot-3/breakout](https://gitlab.com/learn-godot-3/breakout) | Breakout | GitLab-hosted take on old-school Breakout in Godot. |
| [k.freeman/space-out](https://gitlab.com/k.freeman/space-out) | Breakout / Arkanoid | GitLab-hosted Breakout/Arkanoid clone built with Godot. |
| [zrckr/pong](https://github.com/zrckr/pong) | Pong | Simple Godot 4 Pong implementation released under the Unlicense. |
| [gameidea-studio/godot-pong-game](https://github.com/gameidea-studio/godot-pong-game) | Pong | Pong game made in Godot 4.5 with ball, paddle, font, and level folders. |
| [omniuni/Godot_Pong_Gong](https://github.com/omniuni/Godot_Pong_Gong) | Pong | Physics-based Pong written in Godot. |
| [Chaotic-Legend/Ping-Pong](https://gitlab.com/Chaotic-Legend/Ping-Pong) | Pong | GitLab-hosted Godot 4 Pong tutorial project. |
| [danikernel/godot-pong](https://gitlab.com/danikernel/godot-pong) | Pong | GitLab-hosted Godot Pong project with controller, entities, scenes, UI, and exports. |
| [vnglst/pong-wars](https://github.com/vnglst/pong-wars) | Pong-like abstract action | Godot implementation of the Pong Wars concept. |
| [T-ROY77/Centipede](https://github.com/T-ROY77/Centipede) | Centipede | Godot 4.3 remake with centipede, segment, and mushroom scenes. |
| [luimedi/missile-a2600](https://github.com/luimedi/missile-a2600) | Missile Command | Godot 3 clone of the Atari 2600 version; GPL-3.0. |
| [daredakke/metal-rain](https://github.com/daredakke/metal-rain) | Missile Command | Godot 4.2 clone in which leftover ammo carries over and lost guns reduce it permanently. |
| [Samsai/incoming](https://codeberg.org/Samsai/incoming) | Turret shooter | University project about defending a destroyer from missiles and aircraft over five levels; hosted on Codeberg. |
| [Weetbix/moon-mishap](https://github.com/Weetbix/moon-mishap) | Lunar Lander | Godot 4.3 clone playable in the browser. |
| [pbrandt1/lunar-lander](https://github.com/pbrandt1/lunar-lander) | Lunar Lander | Land a Starship before the propellant runs out; Godot 3. |
| [OddlyLogical/LunarLander](https://github.com/OddlyLogical/LunarLander) | Lunar Lander | 3D lunar lander with a cockpit view and flight guidance; Godot 4.7 C# project. |
| [vLX42/candy-marble](https://github.com/vLX42/candy-marble) | Marble Madness | Isometric candy-themed marble race with a level editor and browser build; Godot 4.7. |
| [HyperGodot/godot-marble_madness_demo](https://github.com/HyperGodot/godot-marble_madness_demo) | Marble Madness | Simple Godot 3 demo of HyperGodot and its features. |
| [HexagonNico/DolphinSimulator](https://codeberg.org/HexagonNico/DolphinSimulator) | Trick scoring | Score points with dolphin jumps and acrobatics over five levels; GMTK Game Jam 2025 entry, hosted on Codeberg. |
| [Wandering-Door-Games/The-Chamber-Crowd](https://codeberg.org/Wandering-Door-Games/The-Chamber-Crowd) | Tilting ball arena | Tilt a chamber to roll a ball into the right targets in four timed modes; hosted on Codeberg, AGPL-3.0 code. |
| [xolatgames/Battle-for-Burgers](https://codeberg.org/xolatgames/Battle-for-Burgers) | Online collecting race | Grab more burgers than the other players in 30 seconds; Godot 4.6, hosted on Codeberg, GPL-3.0. |
| [haycoistation/MissileCommand](https://github.com/haycoistation/MissileCommand) | Missile Command | Clone with batteries, cities, and bonus scoring; Godot 3.1. |
| [tanupoo/TinyMissileCommand](https://github.com/tanupoo/TinyMissileCommand) | Missile Command | Small version made from memory for desktop and mobile browsers; Godot 3, MIT licensed. |
| [Chickaloo/MissileCommand](https://github.com/Chickaloo/MissileCommand) | Missile Command | Course project with a classic mode and an expanded version. |
| [lursz/AI-LunarLander](https://github.com/lursz/AI-LunarLander) | Lunar Lander | Arcade version with AI agents that learn to land; Godot 4.2. |
| [xabibulloshamsiddinov/rocketboosty](https://github.com/xabibulloshamsiddinov/rocketboosty) | Lunar Lander | "Rocket Boost", a 3D rocket game with 100 levels; Godot 4.6. |
| [Dariasteam/TowerJumper](https://github.com/Dariasteam/TowerJumper) | Helix Jump-style | Bounce a ball down randomly generated towers; Godot 2, GPL-3.0. |
| [HassanHeydariNasab/turo](https://github.com/HassanHeydariNasab/turo) | Tower stacking | Build a tower as tall as possible; Godot 2. |
| [crystal-bit/angry-aliens](https://github.com/crystal-bit/angry-aliens) | Angry Birds | Mobile slingshot game used for tutorials; Godot 3.2, MIT licensed. |
| [Cevantime/BirdsFurry](https://github.com/Cevantime/BirdsFurry) | Angry Birds | Slingshot clone for Godot 3. |
| [ansgarR/angry-moons](https://github.com/ansgarR/angry-moons) | Slingshot | Sling trash from Earth to the Moon; Godot 3, MIT licensed. |
| [pnutball/GalacticKatamari](https://github.com/pnutball/GalacticKatamari) | Katamari Damacy | Prototype fangame aiming to be a new series entry; Godot 4.3. |
| [sndrec/GodotKatamariGame](https://github.com/sndrec/GodotKatamariGame) | Katamari Damacy | Work-in-progress gameplay clone; Godot 4.1, MIT-licensed code. |
| [WesKw/VectorBall](https://github.com/WesKw/VectorBall) | Super Monkey Ball | C# clone for Godot 3. |
| [etherealxx/cornucobia](https://github.com/etherealxx/cornucobia) | Arcade collecting | A living scarecrow collects corn and fends off pests on Android; Godot 4.3, Apache-2.0. |
| [ibrews/godot-avp-cascade](https://github.com/ibrews/godot-avp-cascade) | Hand-tracked arcade | "Cascade Countdown", a physics game for Apple Vision Pro; MIT licensed. |
| [rjust/ReCoil](https://codeberg.org/rjust/ReCoil) | Recoil shooter | Zero-gravity wave shooter in which shotgun recoil is the only way to move; Godot 4.4, GPL-3.0. |
| [maksu/Bullet_Catcher](https://codeberg.org/maksu/Bullet_Catcher) | Catch-and-throw shooter | Catch enemy bullets with the mouse and throw them back; weekend jam game, Godot 4.1, MIT-licensed code. |
| [AdrianneJupi/SwordDance](https://codeberg.org/AdrianneJupi/SwordDance) | Sword combo action | Chain hits on bats, skulls, and spiders for score; Godot 3. |
| [dystopia/final-trial](https://codeberg.org/dystopia/final-trial) | Falling-figure action | Work in progress about the day of judgement, with good and bad figures that jump and bounce; Godot 4.6, MIT licensed. |
| [kyzfrintin/Wild-Free](https://github.com/kyzfrintin/Wild-Free) | Space shooters | Space shooter made for the Unity vs Unreal vs Godot jam in 2018; Godot 3, MIT licensed. |
| [speedacm/GameDevSHMUP](https://github.com/speedacm/GameDevSHMUP) | Shoot 'em ups | Student-club shoot 'em up project; Godot 3. |
| [Xusk947/RivoSpace](https://github.com/Xusk947/RivoSpace) | Space shooters | 2D space shooter; Godot 3, GPL-3.0 licensed. |
| [FluffyTheWeeb/Space_Shooter](https://github.com/FluffyTheWeeb/Space_Shooter) | Space shooters | Small space shooter; Godot 3, MIT licensed. |
| [mikolajww/GUI_Game](https://github.com/mikolajww/GUI_Game) | Retro shoot 'em ups | Retro-style pixel-art shoot 'em up; Godot 3. |
| [Pydgey/Shumup2D](https://github.com/Pydgey/Shumup2D) | Shoot 'em ups | Pixel-art survival shooter with asteroids and alien ships, also built for Android; Godot 3. |
| [Kasper-Bankler/GMTA](https://github.com/Kasper-Bankler/GMTA) | Shoot 'em ups | 2D shoot 'em up that can be played in the browser; Godot 3. |
| [fbrunet99/Missile](https://github.com/fbrunet99/Missile) | Missile Command | Defend cities from missile attacks; Godot 3. |
| [ghfox/MissileCommand](https://github.com/ghfox/MissileCommand) | Missile Command | Quick reimagining of the arcade game; Godot 3. |
| [kidscancode/circle_jump](https://github.com/kidscancode/circle_jump) | One-tap mobile games | Mobile jumping game that accompanies a KidsCanCode tutorial series; Godot 3. |
| [KOBUGE-Games/Ninja-Training](https://github.com/KOBUGE-Games/Ninja-Training) | One-button action | Tiny ninja running game made as a one-hour challenge; Godot 2-era, GPL-3.0 licensed. |
| [kidscancode/Godot3_dodge](https://github.com/kidscancode/Godot3_dodge) | Dodge the Creeps | Official "getting started" game for Godot 3, used with the engine documentation; Godot 3, MIT licensed. |
| [w84death/dr-worm](https://github.com/w84death/dr-worm) | Collect-and-survive arcade games | Simple arcade game about a worm, with several maps and a scoreboard; Godot 2-era, MIT licensed. |
| [Pratik0182/slime](https://github.com/Pratik0182/slime) | Catch-the-object games | Catch falling slimes before they hit the platforms; Godot 4.3. |
| [terra2o/Fairy-Catch](https://github.com/terra2o/Fairy-Catch) | Catch-the-object games | Catch falling apples as a fairy; Godot 4.6, GPL-3.0 licensed. |
| [Sajeg/falling-blocks](https://github.com/Sajeg/falling-blocks) | Color-matching reflex games | Mobile game about collecting blocks that match your color; Godot 3, MIT licensed. |
| [meinkush/itsallcakes](https://github.com/meinkush/itsallcakes) | Fruit Ninja | Fruit Ninja clone with touch input; Godot 3. |
| [alexg-lviv/FruitTheNinja](https://github.com/alexg-lviv/FruitTheNinja) | Fruit Ninja | Role-reversed jam game in which the fruit attacks the ninja; Godot 4.0. |
| [aydenspringer/BlockHit](https://github.com/aydenspringer/BlockHit) | Dodge games | Dodge objects and manage health across three levels; Godot 3 with C#, MIT licensed. |
| [Arivval/Game-Project](https://github.com/Arivval/Game-Project) | One-tap mobile games | Minimal mobile game in which a tap reflects a moving dot; Godot 3, Apache-2.0 licensed. |
| [jerryshell/agarust](https://github.com/jerryshell/agarust) | Agar.io | Real-time multiplayer game with a server written in Rust; Godot 4.5, MIT licensed. |
| [KOBUGE-Games/jetpaca](https://github.com/KOBUGE-Games/jetpaca) | Jetpack games | A rocket-powered flying alpaca; KOBUGE's continuation of the original by Juan Linietsky and Ariel Manzur; MIT code and CC BY 4.0 art; Godot 3. |
| [LettucePie/flicky_bee](https://github.com/LettucePie/flicky_bee) | Doodle Jump | Casual mobile game about flicking a bee between flowers; Godot 4.3, GPL-3.0 licensed. |
| [QAQ-HYSJ/GoldMiner](https://github.com/QAQ-HYSJ/GoldMiner) | Gold Miner | Swinging-hook mining game with gold, diamonds, and dynamite; Godot 4.2 with C#, MIT licensed. |
| [Novastrike/stargazer](https://github.com/Novastrike/stargazer) | Catch-the-object games | Steer a balloon-lifted basket to gather stars without being popped; Godot Game Jam 2017 entry; Godot 2-era. |
| [leopoldek/Collapsing-Arena](https://github.com/leopoldek/Collapsing-Arena) | Arena shooters | Arcade shooter in an arena that shrinks and grows, made for Ludum Dare 42; Godot 3. |
| [brezden/Nano-Brawl](https://github.com/brezden/Nano-Brawl) | Arena shooters | A nanobot battles through varied arenas; Godot 4.2 with C#. |
| [erdavids/Simplifall](https://github.com/erdavids/Simplifall) | Mobile arcade games | Simple arcade game built for a mobile app tutorial series; Godot 3. |
| [w84death/pi4-arcade-1](https://github.com/w84death/pi4-arcade-1) | Arcade flying games | Spaceship game developed on a Raspberry Pi 4 and sized to fit a floppy disk; Godot 4.1, MIT licensed. |

Related archetypes: [GTA-Style / Top-Down Open World](#25-gta-style--top-down-open-world), [DOOM-Style FPS / Boomer Shooters](#24-doom-style-fps--boomer-shooters), [Roguelikes and Roguelites](#23-roguelikes-and-roguelites)

## 20. Arcade Adventure / Action-Adventure Hybrids

Arcade immediacy mixed with exploration, rooms, objectives, or light RPG structure.

Classic examples: Gauntlet, Wonder Boy, Golden Axe, Cadash.

Core loop: fight, collect, progress, survive.

Design DNA: fantasy themes, light RPG elements, co-op progression.

| Repository | Inspired by | Notes |
|---|---|---|
| [randyyaj/Godauntlet](https://github.com/randyyaj/Godauntlet) | Gauntlet 1985 | GPL-3.0 recreation of Gauntlet 1985 in Godot 4. |
| [loudsmilestudios/TetraForce](https://github.com/loudsmilestudios/TetraForce) | Game Boy Color Zelda | Zelda-inspired action-adventure with online multiplayer. |
| [fornclake/zelda](https://github.com/fornclake/zelda) | The Legend of Zelda | Godot 4.0 Zelda clone. |
| [Delta12Studio/Lango_GodotRPG](https://github.com/Delta12Studio/Lango_GodotRPG) | Zelda-like RPG | RPG/action-adventure project with Zelda-like framing. |
| [w84death/mystic-treasure-hunt](https://github.com/w84death/mystic-treasure-hunt) | Arcade adventure | MIT-licensed first-person tile-based arcade adventure/RPG made with Godot. |
| [zuned11/godotDungeonCrawler](https://github.com/zuned11/godotDungeonCrawler) | Dungeon crawler | Basic Godot 4 FPS RPG/dungeon crawler with addons, assets, levels, scenes, and scripts. |
| [jvo34/pixel-dungeon-runner](https://github.com/jvo34/pixel-dungeon-runner) | Dungeon crawler | 2D Godot dungeon crawler with rooms, enemies, loot, waves, UI, and clean game architecture. |
| [weilerk02/GodotActionAdventure](https://github.com/weilerk02/GodotActionAdventure) | Action adventure | Godot action-adventure project using Ninja Adventure-style assets, templates, and scenes. |
| [Games-Fleadh/segmentation-fault](https://github.com/Games-Fleadh/segmentation-fault) | VR action-adventure | MIT-licensed complete Godot 4.2 3D VR project set inside the Tycho Brahe space station, with reusable corridor sections, maintenance tunnels, OpenXR interactions, grabbing, weapons, telekinesis, station props, PBR materials, low-poly models, and design docs; useful as FPS/sea-base environment guts if the VR rig is replaced or supplemented. |
| [perfoon/Abandoned-Spaceship-Godot-Demo](https://github.com/perfoon/Abandoned-Spaceship-Godot-Demo) | Sci-fi environment demo | Polished first-person Godot 4.0 environmental art benchmark: an abandoned spacecraft complex inside an overgrown hangar, with baked lightmaps, volumetric fog, SSIL, SSAO, reflection probes, custom trim-sheet materials, and editable source models/scenes. Later Godot versions may require conversion fixes and performance tuning. |
| [chrisl8/space-game](https://github.com/chrisl8/space-game) | Modular spaceship interior | Godot multiplayer 3D spaceship "dollhouse" with reusable doors, bridge, hallways, ramped halls, room sections, furniture, wall displays, and a complete `spaceship.tscn`; useful as a station, dungeon-like ship, or FPS-map foundation. |
| [MrMinimal/godot-pbr-showcase](https://github.com/MrMinimal/godot-pbr-showcase) | Spaceship interior rendering | MIT-licensed Godot 3.x/GLES3 PBR rendering showcase with `spaceship.tscn`, baked lighting data, animated lights, and a CC BY 4.0 sci-fi interior asset; useful as a lighting/materials donor. |
| [unfa/liblast](https://github.com/unfa/liblast) | Sci-fi multiplayer FPS | Archived GitHub mirror of a substantial MIT-licensed Godot sci-fi FPS with source, assets, design material, and screenshots; useful for FPS systems and station-like industrial environments. |
| [Zylann/solar_system_demo](https://github.com/Zylann/solar_system_demo) | Voxel space/asteroid-base demo | Godot 4 Voxel Tools demo with editable planets, ravines, deep cave systems, spaceship flight, persistent terrain modification, planetary travel, and character movement; useful for asteroid-base foundations. |
| [New-Horizon-Studios/Project-Strike](https://github.com/New-Horizon-Studios/Project-Strike) | Space-mining prototype | Prototype-grade Godot third-person 3D sci-fi space-mining game with cosmic-horror framing, asteroid fields, ships, station-loop ideas, and separate assets/scenes/source directories; uses Git LFS. |
| [Awe0/Stellar-Station](https://github.com/Awe0/Stellar-Station) | Space-station RPG | Godot 4.3 RPG about developing an inhospitable floating rock into an interspecies space station, with debris clearing, material gathering, and station-development gameplay. |
| [yql5213576/Sci-Fi-FPS-game-for-godot-4](https://github.com/yql5213576/Sci-Fi-FPS-game-for-godot-4) | Sci-fi FPS prototype | Larger Godot 4 sci-fi FPS project with futuristic environments, original characters, weapons, combat systems, and several playable scenes; requires Git LFS and is most useful as an FPS gameplay layer. |
| [AngularAngel/temple-of-the-elements](https://gitlab.com/AngularAngel/temple-of-the-elements) | Dungeon crawler | GitLab-hosted Godot dungeon crawler with assets, scenes, scripts, and project source. |
| [meditator-games/loot-master](https://gitlab.com/meditator-games/loot-master) | Dungeon crawler | GitLab-hosted 2.5D dungeon crawler made for Godot Wild Jam 2. |
| [libre-nikki-devs/libre-nikki](https://codeberg.org/libre-nikki-devs/libre-nikki) | Yume Nikki | Collaborative surreal exploration fangame with downloadable builds; Godot 4.7, GPL-3.0 code. |
| [akatsukilevi/colors_of_afterlife](https://codeberg.org/akatsukilevi/colors_of_afterlife) | 3D adventure | Collect crystal shards to bring the world's colors back; Godot 4.3, MPL-2.0. |
| [NonGMOTrash/teralite](https://github.com/NonGMOTrash/teralite) | Top-down action games | Top-down action game released with its full source; Godot 3, GPL-3.0 licensed. |
| [Ryhon0/BitKnight](https://github.com/Ryhon0/BitKnight) | Nokia 3310 games | Side-scrolling adventure in the style of old Nokia phone games; Godot 3 with C#, GPL-3.0 licensed. |
| [khairul169/cubiventure](https://github.com/khairul169/cubiventure) | Open-world adventures | Simple open-world adventure game; Godot 2-era, MIT licensed. |
| [sprngr/unplanned-adventure](https://github.com/sprngr/unplanned-adventure) | Classic RPGs | Throwback RPG with grid movement, made for Game Off 2017; Godot 2-era, MIT licensed. |
| [HazarBakir/void_blade](https://github.com/HazarBakir/void_blade) | Top-down action games | Minimalist geometric top-down action game; Godot 4.5, MIT licensed. |
| [oKatanaaa/HLD-Godot](https://github.com/oKatanaaa/HLD-Godot) | Hyper Light Drifter | Study that recreates parts of Hyper Light Drifter; Godot 3. |
| [MechanicalFlower/GhostSnap](https://github.com/MechanicalFlower/GhostSnap) | Fatal Frame | First-person ghost photography minigame made for A Game By Its Cover 2023; Godot 4.2, MIT licensed. |
| [Eibriel/DeltaKayak](https://github.com/Eibriel/DeltaKayak) | Open-world horror | Explore an island by kayak while a giant boat stalks you; experimental VR support; Godot 4.3, GPL-3.0 licensed. |
| [Taifuun1/Pistoleros-Of-Santa-Rose](https://github.com/Taifuun1/Pistoleros-Of-Santa-Rose) | Western adventures | Isometric open-world Wild West adventure; Godot 4.8. |
| [abidzzz/Monarch](https://github.com/abidzzz/Monarch) | Dark Souls | Small game built around Souls-style combat; Godot 4.1, MIT licensed. |
| [zakkor/dungeon](https://github.com/zakkor/dungeon) | Dark Souls | Top-down 2D game with Souls-style combat; Godot 2-era. |
| [jspahrsummers/Merc](https://github.com/jspahrsummers/Merc) | Escape Velocity | Space trading and combat game; archived; Godot 4.4. |
| [krobbi/coldest-night](https://github.com/krobbi/coldest-night) | Stealth games | Prototype stealth game; archived; Godot 4.0. |
| [DiscoveringGodot/4_Heist_Meisters](https://github.com/DiscoveringGodot/4_Heist_Meisters) | Top-down stealth games | Top-down stealth project from a GameDev.tv course; Godot 3. |
| [rafa-fiedo/DungeonRescuer](https://github.com/rafa-fiedo/DungeonRescuer) | Top-down stealth games | Casual 2D stealth game about light; Godot 3. |
| [coderabbitai/coderabbit-arcade](https://github.com/coderabbitai/coderabbit-arcade) | Arcade collections | Mascot-themed set of platformers, brawlers, an endless runner, and other modes; Godot 4.7, MIT licensed. |
| [AM1N8/Godot-MiniGames](https://github.com/AM1N8/Godot-MiniGames) | Arcade collections | Bundle of small early projects by one developer; Godot 4.6. |

Related archetypes: [Whac-a-Mole / Reflex-Tap](#30-whac-a-mole--reflex-tap), [Redemption / Ticket Games](#18-redemption--ticket-games), [Survival / Endurance Games](#16-survival--endurance-games)

## 21. Skill and Knowledge Games

Quick-cognition and recall loops where the player solves non-motor puzzles under time, speed, or progression pressure.

Classic examples: Wordle, trivia rounds, Simon Says, Minesweeper, reaction taps.

Core loop: answer, remember, match, deduce, type, or react.

| Reference page | Scope |
|---|---|
| [Skill and knowledge games](skill-knowledge-games.md) | Trivia/quiz, memory/pattern, word/typing, logic/sudoku/2048, and reaction/reflex microgames. |
| [Board and card games](board-card-games.md) | Chess, shogi, solitaire, FreeCell, mahjong, and tic-tac-toe. |

Related archetypes: [Racing Games](#8-racing-games), [Survival / Endurance Games](#16-survival--endurance-games), [Roguelikes and Roguelites](#23-roguelikes-and-roguelites)

## 22. Endless Runners

The character auto-runs and the player optimizes timing to survive continuously while dodging obstacles.

Classic examples: Flappy Bird, Temple Run, Chrome Dino.

Core loop: speed rhythm, obstacle reads, and incremental acceleration.

| Reference page | Scope |
|---|---|
| [Endless runners](endless-runners.md) | Flappy Bird-style endless runners, side-scrolling auto-runners, and 3D Temple Run / dino clones. |

Related archetypes: [Arcade Adventure / Action-Adventure Hybrids](#20-arcade-adventure--action-adventure-hybrids), [Survival / Endurance Games](#16-survival--endurance-games), [DOOM-Style FPS / Boomer Shooters](#24-doom-style-fps--boomer-shooters)

## 23. Roguelikes and Roguelites

Short-term dungeon loops with procedural variety and repeated risk-reward progression.

Core loop: explore, choose risk, manage resources, die, and restart with progress.

| Reference page | Scope |
|---|---|
| [Roguelikes and roguelites](roguelikes.md) | Turn-based roguelikes, action roguelites, and deckbuilder-adjacent roguelike references in Godot. |

Related archetypes: [Arcade Adventure / Action-Adventure Hybrids](#20-arcade-adventure--action-adventure-hybrids), [Roguelikes and Roguelites](#23-roguelikes-and-roguelites), [GTA-Style / Top-Down Open World](#25-gta-style--top-down-open-world)

## 24. DOOM-Style FPS / Boomer Shooters

Retro FPS movement-and-fire loops with room-based traversal, monster swarms, and weapon loadout progress.

Core loop: corridor combat, map flow, pickup management, and survival.

| Reference page | Scope |
|---|---|
| [DOOM-style FPS](doom-style-fps.md) | DOOM engine embedders, DOOM-like clones, and WAD-oriented tools. |

Related archetypes: [Racing Games](#8-racing-games), [Arcade Adventure / Action-Adventure Hybrids](#20-arcade-adventure--action-adventure-hybrids), [DOOM-Style FPS / Boomer Shooters](#24-doom-style-fps--boomer-shooters)

## 25. GTA-Style / Top-Down Open World

Open-world systems with top-down traversal, on-foot combat, and mission pacing over a compact map.

Core loop: roam, engage, evade response systems, and keep missions moving.

| Reference page | Scope |
|---|---|
| [GTA-style and top-down open world](gta-style-open-world.md) | GTA1/GTA2-style structure, top-down driving/combat components, and legal reimplementation references. |

## 26. Climbing Action

Fast vertical hazard timing and repeated vertical ascent in a compact arena.

Classic examples: Crazy Climber, Ice Climber, Rampage-style climbing and destruction.

Core loop: rhythm on ladders/scaffolds, vertical positioning, and one-screen reset risk.

| Repository | Inspired by | Notes |
|---|---|---|
| [joao-dev152/Ice-Climber-Remake-Source-Code](https://github.com/joao-dev152/Ice-Climber-Remake-Source-Code) | Ice Climber | Godot 4.7 remake of the NES game; README in Portuguese, uses assets from the original. |
| [SnoringCatGames/inner-tube-climber](https://github.com/SnoringCatGames/inner-tube-climber) | Endless climber | Climb endlessly by bouncing off walls; Godot 3, playable in the browser, MIT licensed. |
| [Forsidia/openclimber](https://github.com/Forsidia/openclimber) | Physics climbing | "OpenClimber v2", a 3D urban climbing game with a physics-driven climbing system; Godot 4.7. |
| [not-reuty/jumpy](https://github.com/not-reuty/jumpy) | Doodle Jump | Very simple 2D jumping game with a two-scene structure; Godot 3, MIT licensed. |
| [stormyyy/void-ascender](https://codeberg.org/stormyyy/void-ascender) | Rising-hazard climber | Keep moving up to escape a rising void; Godot 4.4, GPL-3.0. |
| [AdrianneJupi/FoddianJam](https://codeberg.org/AdrianneJupi/FoddianJam) | Foddian climbing | "Mt.Kyebarod", a jam game with charged moves and an online leaderboard; Godot 3. |
| [BastiaanOlij/godot_vr_climbing_demo](https://github.com/BastiaanOlij/godot_vr_climbing_demo) | VR climbing games | Demo for a VR climbing tutorial; Godot 3, MIT licensed. |
| [TSherpa10/Brave-Summit](https://github.com/TSherpa10/Brave-Summit) | Jump King | Precision platformer about a boy's climb to the top; Godot 4.2, MIT licensed. |
| [TheTinkerersHaven/TerraLevel](https://github.com/TheTinkerersHaven/TerraLevel) | Tower-climbing platformers | Simple tower climb made at a Hack Club Daydream jam; Godot 4.5. |
| [theIntethesis/Hero-Climb](https://github.com/theIntethesis/Hero-Climb) | Tower-climbing platformers | Class-based platformer set in a necromancer's lair; archived; Godot 4.3. |
| [NoodleSushi/Hack-Scratchers](https://github.com/NoodleSushi/Hack-Scratchers) | Competitive climbing games | Two cat burglars race up towers and set traps; needs two gamepads; Godot 3, MIT licensed. |

## 27. Tile-Transform / Avoidance

The player moves along a small graph of tiles or routes while changing tile state and dodging hazards.

Classic examples: Q*bert, BurgerTime, Tapper.

Core loop: path optimization, tile state management, and obstacle negotiation.

| Repository | Inspired by | Notes |
|---|---|---|
| [orbitmechanic/hamburger-helper](https://github.com/orbitmechanic/hamburger-helper) | BurgerTime | Godot 4.7 burger-stacking game: walk along ingredients to drop them floor by floor. |
| [CamComDuck/TapTheDucks](https://github.com/CamComDuck/TapTheDucks) | Tapper | Course project that swaps the bar theme for ducks and fruit; playable on itch.io. |
| [ondrejsvarny/School_project-Godot_game-Tapper](https://github.com/ondrejsvarny/School_project-Godot_game-Tapper) | Tapper | School project with documentation in Slovak. |
| [FlynnD273/colour-tiles](https://codeberg.org/FlynnD273/colour-tiles) | Undertale color-tile maze | Generated boards with shareable seeds; Godot 4.4. |
| [hyhgames/people-poker](https://codeberg.org/hyhgames/people-poker) | Avoidance | Ludum Dare 44 game about tiny people hiding from giant fingers behind cards and drinks; Godot 3. |
| [Tralexium/Chippy_Avoidance](https://github.com/Tralexium/Chippy_Avoidance) | Avoidance games | Popular avoidance game; the MIT license covers the author's original files only; Godot 3. |
| [JLW-7/Eclipsed](https://github.com/JLW-7/Eclipsed) | Shadow-avoidance games | Stay in the shadows and avoid the light; Godot 4.5. |

## 28. Tube Shooters

Axis-limited arena shooters where the player rotates or navigates a tube/sphere-like edge and destroys waves of enemies.

Classic example: Tempest.

Core loop: perimeter movement, shot timing, and escalating radial threat management.

| Repository | Inspired by | Notes |
|---|---|---|
| [sl4ppy/tempest-godot](https://github.com/sl4ppy/tempest-godot) | Tempest | Godot 4 recreation of the 1981 arcade game's logic, attract mode, and high-score entry. |
| [jaerrib/attack-vector-alpha](https://codeberg.org/jaerrib/attack-vector-alpha) | Orbital core defense | Related perimeter shooter: players move only along a path around a central core, with co-op; hosted on Codeberg, GPL-3.0. |
| [krdh/game_TunnelShooter](https://github.com/krdh/game_TunnelShooter) | Gyruss | Tunnel shooter inspired by the arcade game; Godot 3. |

## 29. Qix-Style Area Claim

The player marks territory under enemy pressure to complete closed loops while surviving threats.

Classic example: Qix.

Core loop: carve regions, deny space, manage timing between safe and unsafe zones.

| Repository | Inspired by | Notes |
|---|---|---|
| [flaviotinococoutinho/qix-game](https://github.com/flaviotinococoutinho/qix-game) | Qix / Volfied | Territory-capture game with a three-round campaign and an 80% capture goal; Godot 4.7, README in Portuguese, MIT licensed. |
| [Habidakus/mirror-qix](https://github.com/Habidakus/mirror-qix) | Qix | Game-jam implementation with a tutorial scene; Godot 4.3. |

## 30. Whac-a-Mole / Reflex-Tap

Fast repetitive input tasks where the loop is rapid target appearance and immediate reaction timing.

Classic examples: Whac-a-Mole, arcade speed-tap machines.

Core loop: short bursts, visual scanning, rapid response, score multipliers.

| Repository | Inspired by | Notes |
|---|---|---|
| [Kapioga/WhackAMole](https://github.com/Kapioga/WhackAMole) | Whack-a-Mole | Simple Whack-a-Mole arcade game made with Godot Engine 4.2. |
| [GamerNight/Whack-A-Frog](https://github.com/GamerNight/Whack-A-Frog) | Whack-a-Mole | Whack-a-Mole variant (frogs instead of moles) written in GDScript with Godot. |
| [mike0697/Catch-The-Mole](https://github.com/mike0697/Catch-The-Mole) | Whack-a-Mole | Click moles while avoiding pumpkins; Godot 4.4. |
| [icheft524/Folder-Brawler](https://github.com/icheft524/Folder-Brawler) | Whac-A-Mole | Click viruses before they fill a folder; Game Off 2023 entry; Godot 4.1. |
| [AdrKacz/scaling-broccoli](https://github.com/AdrKacz/scaling-broccoli) | Tap games | Mobile arcade game about smashing cards to unlock levels; Godot 4.2, MIT licensed. |

More Whack-a-Mole, microgame, and reaction projects are listed in [Reaction and Reflex Games](skill-knowledge-games/reaction-reflex.md).





