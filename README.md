# Cornerstone

**Cornerstone turns a small computer into a game console.** Pick up a controller, choose a game and play. No desktop, no mouse, no windows in the way.

It is being built on an [Orange Pi 5 Plus](#the-orange-pi-5-plus), a small computer on a single board. Boards like this are often advertised for gaming. We're making that come true for PC games: Windows games too, translated while they run.

> This is a preview. Cornerstone can't be downloaded yet.
>
> The build preview is yet to come & developing fast. In the meantime we are excitedly adding benchmarks, tests, and functionality sneak peeks while developing. We are also gathering hardware and SBCs to further ensure a wide range of compatibility.

## What it does

- **Your games, ready to play.** The start page shows the games you can play right now: your favourites first, then the ones you played last.
- **One button for everything.** Press Home in the middle of a game: it pauses, and a small menu opens. Carry on, change something, or start another game.
- **More than one game at a time.** Leave a game paused, play another one, and come back to where you were.
- **Out of the way.** While you play, Cornerstone's menu sleeps, so that the device's power goes to the game.
- **Games from where you have them.** From Steam, GOG, Epic and itch.io, or your own files. You only add the stores you use, and none is required.
- **Made for the couch.** Everything can be done with a controller.

| Home, in the middle of a game | Every game has its own options |
|---|---|
| ![The quick menu over a paused game](pictures/quick-menu.png) | ![The options of one game](pictures/game-options.png) |

## The Orange Pi 5 Plus

A whole computer on one small board, with the kind of processor that phones and tablets have.

| | |
|---|---|
| **Processor** | Rockchip RK3588, 64-bit ARM, 8 cores: 4 fast ones and 4 that save power |
| **Graphics** | Mali-G610, part of the same chip |
| **Memory** | 16 GB, shared by everything |
| **System** | Arch Linux ARM, the 64-bit ARM (aarch64) edition of Arch Linux |

Most PC games are made for Windows and for Intel or AMD processors. Here they are translated twice while they run: from Windows to Linux, and from Intel to ARM. That the games below are playable at all on a board like this is the fun of it.

## Games on the Orange Pi

Recorded on the device while someone was playing. The videos are sharper than the moving pictures here, and have no sound.

| | |
|---|---|
| **Pathogenic**, plays well<br><img src="pictures/pathogenic.webp" width="400" alt="Pathogenic in play"><br>[Video, 13 seconds](videos/pathogenic.mp4) | **Hollow Knight**, plays well<br><img src="pictures/hollow-knight.webp" width="400" alt="Hollow Knight in play"><br>[Video, 13 seconds](videos/hollow-knight.mp4) |
| **Rain World**, plays well<br><img src="pictures/rain-world.webp" width="400" alt="Rain World in play"> | **Tails of Iron**, plays well<br><img src="pictures/tails-of-iron.webp" width="400" alt="Tails of Iron in play"><br>[Video, 30 seconds](videos/tails-of-iron.mp4) |
| **Hades**, plays well<br><img src="pictures/hades.webp" width="400" alt="Hades in play"><br>[Video, 13 seconds](videos/hades.mp4) | **TUNIC**, plays, on the first try<br><img src="pictures/tunic.webp" width="400" alt="TUNIC in play"> |
| **Blue Fire**, plays, a little slower in a big room<br><img src="pictures/blue-fire.webp" width="400" alt="Blue Fire in play"><br>[Video, 30 seconds](videos/blue-fire.mp4) | **Deep Rock Galactic**, plays with everything on Low, slower in the big hall between missions<br><img src="pictures/deep-rock-galactic.webp" width="400" alt="Deep Rock Galactic in play"><br>[Video, 13 seconds](videos/deep-rock-galactic.mp4) |
| **Subnautica**, plays with everything on Low, not always evenly<br><img src="pictures/subnautica.webp" width="400" alt="Subnautica in play"> | **Wanderburg**, playable, slower the longer a run goes on<br><img src="pictures/wanderburg.webp" width="400" alt="Wanderburg in play"><br>[Video, 30 seconds of the fight](videos/wanderburg.mp4) |
| **Skyrim Special Edition**, runs, but slowly<br><img src="pictures/skyrim-special-edition.webp" width="400" alt="Skyrim Special Edition in play"><br>[Video, 30 seconds of the opening](videos/skyrim-special-edition.mp4) | **Ghost of a Tale**, plays, but slowly<br><img src="pictures/ghost-of-a-tale.webp" width="400" alt="Ghost of a Tale in play"><br>[Video, half a minute](videos/ghost-of-a-tale.mp4) |
| **Absolum**, plays well<br><img src="pictures/absolum.webp" width="400" alt="Absolum in play"> | **ANIMAL WELL**, plays well<br><img src="pictures/animal-well.webp" width="400" alt="ANIMAL WELL in play"> |
| **Well Dweller**, plays well<br><img src="pictures/well-dweller.webp" width="400" alt="Well Dweller in play"> | **Sonic Generations**, playable<br><img src="pictures/sonic-generations.webp" width="400" alt="Sonic Generations in play"> |
| **Valheim**, runs, but slowly<br><img src="pictures/valheim.webp" width="400" alt="Valheim in play"> | **Another Crab's Treasure**, runs, but slowly<br><img src="pictures/another-crabs-treasure.webp" width="400" alt="Another Crab's Treasure in play"> |

### How fast they run

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/speed-dark.svg">
  <img src="pictures/speed-light.svg" alt="Frames per second in play: Absolum 60, ANIMAL WELL 60, Well Dweller 59, Pathogenic 54, Hollow Knight 51, Tails of Iron 41, Hades 34, Blue Fire 26, Sonic Generations 25, Wanderburg 17, Skyrim Special Edition 14, Valheim 14, Another Crab's Treasure 13, Ghost of a Tale 12">
</picture>

Pictures per second in 20 to 30 seconds of real play, never in a menu, at 1280x720. Blue Fire allows itself 30 at most. Wanderburg was measured in the big fight at the end of its first level; a run starts faster.

Absolum, ANIMAL WELL, Well Dweller, Sonic Generations and Valheim are estimates, counted in a recording of the device's video stream.

Deep Rock Galactic makes about 35 and TUNIC about 27. Those two, Rain World and Subnautica get measured again before they go into the chart. Supraland starts, but we haven't recorded it in play yet.

## The AYN Odin 3

A handheld with its controls on both sides of the screen, and the strongest device Cornerstone runs on so far.

| | |
|---|---|
| **Processor** | Qualcomm Snapdragon 8 Elite, 64-bit ARM, 8 cores: 2 at up to 4.1 GHz and 6 at up to 3.5 GHz |
| **Graphics** | Adreno 830, part of the same chip |
| **Memory** | 16 GB, shared by everything |
| **Screen** | 1920x1080, up to 120 pictures per second |
| **System** | SteamOS for 64-bit ARM, with Linux 7.4 |

Cornerstone is the same here as on the Orange Pi, and so is the way Windows games are translated. Testing has only begun, so there is one measured game so far, and a hard one.

### Phantom Blade Zero on the Odin

New, heavy and made for big graphics cards. It runs, but slowly.

<img src="pictures/phantom-blade-zero.webp" width="640" alt="Phantom Blade Zero in play on the AYN Odin 3: the fight on the moving wagon">

[Video, half a minute of the fight](videos/phantom-blade-zero.mp4), recorded on the device while someone was playing, without sound.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/phantom-blade-zero-speed-dark.svg">
  <img src="pictures/phantom-blade-zero-speed-light.svg" alt="Phantom Blade Zero on the AYN Odin 3, pictures per second over 20 seconds of play: 17 on average, 13 to 19">
</picture>

| Measured in the fight on the wagon | |
|---|---|
| **Pictures per second** | 17 on average, 13 to 19 |
| **Picture** | 1280x720, everything in the game's menu at its lowest |
| **Processor** | 22 % busy with the game |
| **Graphics chip** | 95 % busy with the game: this is the limit |
| **Memory** | 3.1 GB for the game's programs, without what the graphics chip holds |
| **Hottest point of the chip** | 98 °C |
| **Translated by** | Valve's Proton 11 for ARM64, Direct3D 12 over Vulkan |

The training fight before it makes about 25. The device was recording its own picture at the same time, so without that the game may be a little faster.

Not right yet: the fog sometimes lights up bright green for a few seconds, and one film shows a test picture instead. The game also crashed once, before these numbers were taken.

Don't compare this number with the Orange Pi's chart: it is another device, and a much heavier game.

## How much power it takes

The Orange Pi needs little, even in the middle of a game:

| The whole Orange Pi | Power |
|---|---|
| doing nothing | about 5 watts |
| playing Pathogenic | about 9 to 12 watts |
| playing Deep Rock Galactic | about 10 to 15 watts |
| all eight cores busy | about 15 watts |

The board can't measure its own power. The numbers for the two games are our estimates, worked out from how hard the chip was working. The first and the last were [measured by a reviewer](https://taoofmac.com/space/blog/2024/01/20/1800) on the same kind of board. A TV or monitor comes on top.

Cornerstone itself is made to take next to nothing. When nobody presses a button, its menu draws nothing at all. On the Odin 3, a handheld that can read its own battery, the whole device takes about 2 watts then, with the screen on.

## Where it runs

| Device | What it is | |
|---|---|---|
| **Orange Pi 5 Plus** | a small board at a TV | where Cornerstone is built and measured |
| **AYN Odin 3** | an ARM handheld | being tested, [first game measured](#the-ayn-odin-3) |
| **MacBook Air M1** | Apple's ARM laptop, with Linux on it | being tested |

More ARM devices like these will follow, whenever we can get our hands on one.

## Where it stands

Cornerstone is still being built. Not every game works, and some are too slow on a device this small.

---

Cornerstone is made by grimish and xansist, with the help of AI.

Cornerstone is not connected to Valve, GOG, Epic Games, itch.io or the makers of these games. Names, pictures and clips of the games belong to their owners.
