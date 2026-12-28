# PandoryDX Binaries

Games, emulators, game engines and applications for the Pandory DX arcade platform.

This page is the index. Each port has its own repository, with the source on its `pandorydx` branch and the ready-to-use zip on its releases page. The download links below go straight to those zips.

**Jump to:** [Front ends and applications](#front-ends) · [Arcade](#arcade) · [Emulators](#emulators) · [Games and game engines](#games) · [Installation](#install)

<a id="front-ends"></a>

## 🖥️ Front ends and applications

| Package | What it is | What you add | Download | Port |
| --- | --- | --- | --- | --- |
| **EmulationStation** | Front end for the whole card. With the boot edition, run `Scripts > ES_boot_install` once; `ES_boot_remove` undoes it. New in v77: a game or port can start by itself at switch-on (START AT BOOT in its GAME OPTIONS) | Your ROMs | [es-pandory-77.zip](https://github.com/Poligraf/es-pandorydx/releases/download/es-pandorydx-20261228-v77/es-pandory-77.zip)<br>[es-pandory-77-boot.zip (can start at boot)](https://github.com/Poligraf/es-pandorydx/releases/download/es-pandorydx-20261228-v77/es-pandory-77-boot.zip) | [source](https://github.com/Poligraf/es-pandorydx/tree/pandorydx) · [all releases](https://github.com/Poligraf/es-pandorydx/releases) |
| **RetroArch** | RetroArch 1.22.2 with 128 cores; achievements are now off by default. A [CRT TV test version](https://github.com/Poligraf/retroarch-pandorydx-builder/releases/tag/retroarch-crt-20261228-2) is looking for testers. Read the release page for the install steps. Newer prereleases and the kits to build it yourself are under *all releases* | Your ROMs, and BIOS files where a core needs them | [retroarch.zip](https://github.com/Poligraf/retroarch-pandorydx-builder/releases/latest/download/retroarch.zip) | [source](https://github.com/Poligraf/retroarch-pandorydx-builder/tree/pandorydx) · [all releases](https://github.com/Poligraf/retroarch-pandorydx-builder/releases) |
| **mpv** | Media player with a file browser | Your videos and music | [mpv.zip](https://github.com/Poligraf/pandorydx-toolchain/releases/download/pandorydx-mpv-20261216/mpv.zip) | [source](https://github.com/Poligraf/pandorydx-toolchain/tree/pandorydx-mpv) · [all releases](https://github.com/Poligraf/pandorydx-toolchain/releases) |

<a id="arcade"></a>

## 🕹️ Arcade

| Package | What it is | What you add | Download | Port |
| --- | --- | --- | --- | --- |
| **CPS-1 / CPS-2 recomp** | Kit for your PC: point it at your ROM folder and it builds the supported Capcom games for the card. 96 games, with faster drawing and loading | Your own CPS-1 / CPS-2 ROM sets | [Linux kit](https://github.com/Poligraf/cps2recomp/releases/latest/download/pandory-cps2-builder-linux.tar.gz)<br>[Windows kit](https://github.com/Poligraf/cps2recomp/releases/latest/download/pandory-cps2-builder-windows.zip)<br>[Mac kit](https://github.com/Poligraf/cps2recomp/releases/latest/download/pandory-cps2-builder-mac.zip) | [source](https://github.com/Poligraf/cps2recomp/tree/pandorydx) · [all releases](https://github.com/Poligraf/cps2recomp/releases) |
| **Hypseus Singe** | LaserDisc games (Daphne and Singe) | Games in `pandory/hypseus/singe/<name>/` or `vldp/<name>/`, then run `hypseus_scan` once | [hypseus.zip](https://github.com/Poligraf/hypseus-singe-2.12.1/releases/latest/download/hypseus.zip) | [source](https://github.com/Poligraf/hypseus-singe-2.12.1/tree/2.12.1-pandorydx) · [all releases](https://github.com/Poligraf/hypseus-singe-2.12.1/releases) |
| **MAME 0.139 (2010)** | Arcade emulator, about 8,800 sets. Much faster since 28 December | MAME 0.139 ROM zips in `roms/mame2010/` | [mame.zip](https://github.com/Poligraf/mame/releases/latest/download/mame.zip) | [source](https://github.com/Poligraf/mame/tree/pandorydx) · [all releases](https://github.com/Poligraf/mame/releases) |
| **Marvel vs. Capcom 2** | Native port of the matching decompilation, both the arcade game and the Dreamcast version | Arcade: `mvsc2.zip` in `pandory/mvc2/roms/mvsc2/`. Dreamcast: your USA disc (`.chd`, `.gdi`, `.cue` or its unzipped files) in `pandory/mvc2/disc/` | [mvc2.zip](https://github.com/Poligraf/mvc2-naomi-dc/releases/latest/download/mvc2.zip) | [source](https://github.com/Poligraf/mvc2-naomi-dc/tree/pandorydx) · [all releases](https://github.com/Poligraf/mvc2-naomi-dc/releases) |
| **NBA Jam** | NBA Jam, Tournament Edition and Hangtime. **Test build: slower than full speed** | `nbajam.zip`, `nbajamte.zip`, `nbahangt.zip` or `nbamht.zip` in `pandory/nbajam/roms/` | [nbajam.zip](https://github.com/Poligraf/NBA-JAM---Recompiled/releases/download/pandorydx-20261222/nbajam.zip) | [source](https://github.com/Poligraf/NBA-JAM---Recompiled/tree/pandorydx) · [all releases](https://github.com/Poligraf/NBA-JAM---Recompiled/releases) |
| **OutRun (CannonBall)** | Enhanced OutRun engine | OutRun Revision B ROM files, unzipped, in `pandory/cannonball/roms/` | [cannonball.zip](https://github.com/Poligraf/cannonball/releases/latest/download/cannonball.zip) | [source](https://github.com/Poligraf/cannonball/tree/pandorydx) · [all releases](https://github.com/Poligraf/cannonball/releases) |
| **OutRunners** | Native port of the Sega arcade game | `orunners.zip` in `pandory/outrunners/` | [outrunners.zip](https://github.com/Poligraf/outrunners-port/releases/latest/download/outrunners.zip) | [source](https://github.com/Poligraf/outrunners-port/tree/pandorydx) · [all releases](https://github.com/Poligraf/outrunners-port/releases) |
| **The Simpsons** | Arcade game and Mr. Plow Edition | `simpsons.zip` (the ROM set) in `pandory/simpsons/` | [simpsons.zip](https://github.com/Poligraf/simpsons-port/releases/latest/download/simpsons.zip) | [source](https://github.com/Poligraf/simpsons-port/tree/pandorydx) · [all releases](https://github.com/Poligraf/simpsons-port/releases) |
| **Street Fighter III: New Generation** | Native port of the decompiled arcade program. Test build | `sfiiin.zip` (MAME, non-merged) in `pandory/sfiii/roms/` | [sfiii.zip](https://github.com/Poligraf/sfIII-cps3-port/releases/latest/download/sfiii.zip) | [source](https://github.com/Poligraf/sfIII-cps3-port/tree/pandorydx) · [all releases](https://github.com/Poligraf/sfIII-cps3-port/releases) |
| **Teenage Mutant Ninja Turtles** | Arcade game and console version | `tmnt.zip` (the ROM set) in `pandory/tmnt/` | [tmnt.zip](https://github.com/Poligraf/tmnt-port/releases/latest/download/tmnt.zip) | [source](https://github.com/Poligraf/tmnt-port/tree/pandorydx) · [all releases](https://github.com/Poligraf/tmnt-port/releases) |
| **Killer Instinct 1 and 2 (UltraCombo)** | Kit for your PC: it builds both games for the card from your own files (Windows; on Linux build from the source) | `kinst.zip` + `kinst.chd` and/or `kinst2.zip` + `kinst2.chd`, put in the kit's `roms` folder | [Windows kit](https://github.com/Poligraf/UltraCombo/releases/latest/download/UltraCombo-builder-windows.zip) | [source](https://github.com/Poligraf/UltraCombo/tree/pandorydx) · [all releases](https://github.com/Poligraf/UltraCombo/releases) |

<a id="emulators"></a>

## 🎮 Emulators

| Package | What it is | What you add | Download | Port |
| --- | --- | --- | --- | --- |
| **Amiberry** | Amiga (A500, A600, A1200). The sticks can work as mice; press 1 + 2 for the menu | Games in `roms_pandory/amiga/`; your Kickstart ROMs in `roms_pandory/bios/` (the free AROS ROM is included, but some games need a real Kickstart) | [amiberry.zip](https://github.com/Poligraf/amiberry/releases/latest/download/amiberry.zip) | [source](https://github.com/Poligraf/amiberry/tree/pandorydx) · [all releases](https://github.com/Poligraf/amiberry/releases) |
| **DOSBox** | DOS, with a game list and an on-screen keyboard | One folder per game in `pandory/dosbox/games/` | [dosbox.zip](https://github.com/Poligraf/dosbox-pandorydx/releases/latest/download/dosbox.zip) | [source](https://github.com/Poligraf/dosbox-pandorydx/tree/pandorydx) · [all releases](https://github.com/Poligraf/dosbox-pandorydx/releases) |
| **FCEUX** | NES / Famicom | Games in `roms_fc/` | [fceux.zip](https://github.com/Poligraf/fceux/releases/latest/download/fceux.zip) | [source](https://github.com/Poligraf/fceux/tree/pandorydx) · [all releases](https://github.com/Poligraf/fceux/releases) |
| **Geolith** | Neo Geo, the accurate emulator. Hold Start + button 4 to quit | Games as `.neo` files in `roms_pandory/geolith/`; `neogeo.zip` in `roms_pandory/bios/` | [geolith.zip](https://github.com/Poligraf/geolith-pandorydx/releases/latest/download/geolith.zip) | [source](https://github.com/Poligraf/geolith-pandorydx/tree/pandorydx) · [all releases](https://github.com/Poligraf/geolith-pandorydx/releases) |
| **Genesis Plus GX** | Mega Drive, Master System, Game Gear, SG-1000, Sega CD | Games in `roms_md/`; Sega CD BIOS files in `pandory/genesis/` | [genesis.zip](https://github.com/Poligraf/Genesis-Plus-GX/releases/latest/download/genesis.zip) | [source](https://github.com/Poligraf/Genesis-Plus-GX/tree/pandorydx) · [all releases](https://github.com/Poligraf/Genesis-Plus-GX/releases) |
| **Nestopia** | NES / Famicom, the accurate one | Games in `roms_fc/` | [nestopia.zip](https://github.com/Poligraf/nestopia-pandorydx/releases/latest/download/nestopia.zip) | [source](https://github.com/Poligraf/nestopia-pandorydx/tree/pandorydx) · [all releases](https://github.com/Poligraf/nestopia-pandorydx/releases) |
| **Snes9x** | Super Nintendo. Non-commercial use only | Games in `roms_sfc/` | [snes9x.zip](https://github.com/Poligraf/snes9x/releases/latest/download/snes9x.zip) | [source](https://github.com/Poligraf/snes9x/tree/pandorydx) · [all releases](https://github.com/Poligraf/snes9x/releases) |
| **VICE** | Commodore 64. [Controls and tips](c64/README.md) | Games in `roms_pandory/c64/` | [vice_c64.zip](https://github.com/Poligraf/vice-3.10-pandorydx/releases/latest/download/vice_c64.zip) | [source](https://github.com/Poligraf/vice-3.10-pandorydx/tree/pandorydx) · [all releases](https://github.com/Poligraf/vice-3.10-pandorydx/releases) |

<a id="games"></a>

## 🎯 Games and game engines

| Package | What it is | What you add | Download | Port |
| --- | --- | --- | --- | --- |
| **Captain Claw (OpenClaw)** | Platformer from 1997 | `CLAW.REZ` in `pandory/openclaw/` | [openclaw.zip](https://github.com/Poligraf/OpenClaw/releases/latest/download/openclaw.zip) | [source](https://github.com/Poligraf/OpenClaw/tree/pandorydx) · [all releases](https://github.com/Poligraf/OpenClaw/releases) |
| **Commander Keen (Commander Genius)** | Keen 1-6 and Keen Dreams | One folder per game in `pandory/cgenius/games/`. Keen 1-3: version 1.33; Keen 4-6: 1.4 EGA; Keen Dreams: 1.13 EGA | [cgenius.zip](https://github.com/Poligraf/Commander-Genius/releases/latest/download/cgenius.zip) | [source](https://github.com/Poligraf/Commander-Genius/tree/pandorydx) · [all releases](https://github.com/Poligraf/Commander-Genius/releases) |
| **FreeSpace 2 Open** | Space combat. **Needs a USB keyboard and a USB mouse.** Prerelease | All `.vp` files of FreeSpace 2 in `pandory/fs2open/` | [fs2open.zip](https://github.com/Poligraf/fs2open.github.com/releases/download/pandorydx-20261225/fs2open.zip) | [source](https://github.com/Poligraf/fs2open.github.com/tree/pandorydx) · [all releases](https://github.com/Poligraf/fs2open.github.com/releases) |
| **International Superstar Soccer Deluxe** | SNES football, recompiled | `International Superstar Soccer Deluxe (USA).sfc` in `pandory/issd/` | [issd.zip](https://github.com/Poligraf/issd-native/releases/latest/download/issd.zip) | [source](https://github.com/Poligraf/issd-native/tree/pandorydx) · [all releases](https://github.com/Poligraf/issd-native/releases) |
| **Jazz Jackrabbit (OpenJazz)** | The first game | Its data files in `pandory/openjazz/data/` | [openjazz.zip](https://github.com/Poligraf/openjazz/releases/latest/download/openjazz.zip) | [source](https://github.com/Poligraf/openjazz/tree/pandorydx) · [all releases](https://github.com/Poligraf/openjazz/releases) |
| **Jazz Jackrabbit 2 (Jazz² Resurrection)** | The second game | Its files in `pandory/jazz2/Source/` | [jazz2.zip](https://github.com/Poligraf/jazz2-native/releases/latest/download/jazz2.zip) | [source](https://github.com/Poligraf/jazz2-native/tree/pandorydx) · [all releases](https://github.com/Poligraf/jazz2-native/releases) |
| **NHL '94** | Mega Drive hockey, recompiled | Your cartridge dump (US/Europe, 1 MB) in `pandory/nhl94/rom/`; a roster hack (optional) in `pandory/nhl94/hacks/` | [nhl94.zip](https://github.com/Poligraf/ninety-four/releases/latest/download/nhl94.zip) | [source](https://github.com/Poligraf/ninety-four/tree/pandorydx) · [all releases](https://github.com/Poligraf/ninety-four/releases) |
| **OpenBOR 6297** | Beat-'em-up engine. Prerelease | Paks in `pandory/openbor/Paks/` | [openbor6297.zip](https://github.com/Poligraf/openbor-6297/releases/download/pandorydx-20261215/openbor6297.zip) | [source](https://github.com/Poligraf/openbor-6297/tree/6297-pandorydx) · [all releases](https://github.com/Poligraf/openbor-6297/releases) |
| **OpenBOR 6391** | Beat-'em-up engine, newer version. Prerelease | Paks in `pandory/openbor/openbor-6391/Paks/` | [openbor-6391.zip](https://github.com/Poligraf/openbor-6391/releases/download/openbor-6391-pandorydx-20261215/openbor-6391.zip) | [source](https://github.com/Poligraf/openbor-6391/tree/6391-pandorydx) · [all releases](https://github.com/Poligraf/openbor-6391/releases) |
| **Prince of Persia (SDLPoP)** | The DOS game | Nothing | [sdlpop.zip](https://github.com/Poligraf/SDLPoP/releases/latest/download/sdlpop.zip) | [source](https://github.com/Poligraf/SDLPoP/tree/pandorydx) · [all releases](https://github.com/Poligraf/SDLPoP/releases) |
| **Tyrian (OpenTyrian)** | Vertical shooter | Nothing | [opentyrian.zip](https://github.com/Poligraf/opentyrian/releases/latest/download/opentyrian.zip) | [source](https://github.com/Poligraf/opentyrian/tree/pandorydx) · [all releases](https://github.com/Poligraf/opentyrian/releases) |
| **Vulture for NetHack** | NetHack 3.4.3 with isometric graphics. A USB keyboard and mouse help | Nothing | [vulture.zip](https://github.com/Poligraf/vulture-pandorydx/releases/latest/download/vulture.zip) | [source](https://github.com/Poligraf/vulture-pandorydx/tree/pandorydx) · [all releases](https://github.com/Poligraf/vulture-pandorydx/releases) |

## 🔌 Drivers

| Package | What it is | Download |
| --- | --- | --- |
| **USB audio** | Plays the sound through a USB audio adapter. [How to use it](misc/README.md) | [usb_audio_default.zip](https://github.com/Poligraf/pandorydx-binaries/raw/main/misc/usb_audio_default.zip) |

## 🚧 In progress

Source only: these have no release to download yet.

| Port | What it is | Source |
| --- | --- | --- |
| **DOSBox-X** | DOS emulator | [source](https://github.com/Poligraf/dosbox-x/tree/pandorydx) |
| **GemRB** | Baldur's Gate, Icewind Dale and Planescape: Torment engine | [source](https://github.com/Poligraf/gemrb/tree/pandorydx) |
| **Moonlight** | Game streaming from a PC | [source](https://github.com/Poligraf/moonlight-embedded/tree/pandorydx) |
| **Neo Geo Launcher** | Neo Geo games recompiled to native code | [source](https://github.com/Poligraf/neogeo-launcher/tree/pandorydx) |
| **SpaghettiKart** | Mario Kart 64 | [source](https://github.com/Poligraf/SpaghettiKart/tree/pandorydx) |

<a id="install"></a>

## 📥 Installation

1. Download the zip and extract it on your PC.
2. Inside is one folder with the game's name. Open it and copy the `pandory` and `roms_pandory` folders in it to the root of your SD card or USB stick. They merge with the folders already there.
3. Add your own game files where the table says. Paths start at the root of the card.
4. Eject the card properly, put it in the Pandory DX and start the game from the menu.

The CPS-1 / CPS-2 and Killer Instinct kits run on your PC instead; their release pages explain the steps. RetroArch and EmulationStation have extra steps on their release pages.

The controls are in the `README.txt` inside each package, in `pandory/<game>/`.

## ℹ️ Notes

- **No game ROMs or commercial game data are provided.** Use your own copies.
- The zip files stored in this repository are older builds. Use the links above.
- To report a problem, [open an issue here](https://github.com/Poligraf/pandorydx-binaries/issues), name the package and attach the `.log` file from the game's folder.
- Back up your card before you change it.
- The compiler and libraries used for the ports: [pandorydx-toolchain](https://github.com/Poligraf/pandorydx-toolchain).

## 🙏 Credits

Thanks to the developers of the original projects; each port's repository links to its own. Thanks also to [Team Pandory](https://teampandory.com/).

## ⚖️ Disclaimer

This is an independent collection for preservation, experimentation and personal use. All trademarks, game titles and related intellectual property belong to their respective owners.
