# Arcade Game Archetypes

A practical taxonomy for finding Godot repositories by old-school arcade design pattern. Most games are hybrids, so repositories may fit more than one section.

Last reviewed: 2026-12-24.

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

Related archetypes: [Whac-a-Mole / Reflex-Tap](#30-whac-a-mole--reflex-tap), [Redemption / Ticket Games](#18-redemption--ticket-games), [Survival / Endurance Games](#16-survival--endurance-games)

## 21. Skill and Knowledge Games

Quick-cognition and recall loops where the player solves non-motor puzzles under time, speed, or progression pressure.

Classic examples: Wordle, trivia rounds, Simon Says, Minesweeper, reaction taps.

Core loop: answer, remember, match, deduce, type, or react.

| Reference page | Scope |
|---|---|
| [Skill and knowledge games](skill-knowledge-games.md) | Trivia/quiz, memory/pattern, word/typing, logic/sudoku/2048, and reaction/reflex microgames. |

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

## 27. Tile-Transform / Avoidance

The player moves along a small graph of tiles or routes while changing tile state and dodging hazards.

Classic examples: Q*bert, BurgerTime, Tapper.

Core loop: path optimization, tile state management, and obstacle negotiation.

| Repository | Inspired by | Notes |
|---|---|---|
| [orbitmechanic/hamburger-helper](https://github.com/orbitmechanic/hamburger-helper) | BurgerTime | Godot 4.7 burger-stacking game: walk along ingredients to drop them floor by floor. |
| [CamComDuck/TapTheDucks](https://github.com/CamComDuck/TapTheDucks) | Tapper | Course project that swaps the bar theme for ducks and fruit; playable on itch.io. |
| [ondrejsvarny/School_project-Godot_game-Tapper](https://github.com/ondrejsvarny/School_project-Godot_game-Tapper) | Tapper | School project with documentation in Slovak. |

## 28. Tube Shooters

Axis-limited arena shooters where the player rotates or navigates a tube/sphere-like edge and destroys waves of enemies.

Classic example: Tempest.

Core loop: perimeter movement, shot timing, and escalating radial threat management.

| Repository | Inspired by | Notes |
|---|---|---|
| [sl4ppy/tempest-godot](https://github.com/sl4ppy/tempest-godot) | Tempest | Godot 4 recreation of the 1981 arcade game's logic, attract mode, and high-score entry. |
| [jaerrib/attack-vector-alpha](https://codeberg.org/jaerrib/attack-vector-alpha) | Orbital core defense | Related perimeter shooter: players move only along a path around a central core, with co-op; hosted on Codeberg, GPL-3.0. |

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

More Whack-a-Mole, microgame, and reaction projects are listed in [Reaction and Reflex Games](skill-knowledge-games/reaction-reflex.md).





