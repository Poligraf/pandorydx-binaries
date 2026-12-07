# VICE 3.10 – Commodore 64 Emulator

**x64sc emulator for Pandory DX**

VICE is a Commodore 8-bit computer emulator. This build is configured for the Commodore 64 and optimized for Pandory DX arcade cabinets.

- **Upstream:** https://vice-emu.sourceforge.io/
- **Version:** VICE 3.10
- **Emulator:** x64sc
- **License:** GPL (see `LICENSE.txt`)

---

## Getting Started

1. Copy the VICE files into the appropriate Pandory game folder.
2. Place your C64 games in:

   `roms_pandory/c64/`

3. Supported formats:
   - `.d64` – Disk images
   - `.t64` – Tape images
   - `.prg` – Programs
   - `.crt` – Cartridge images

4. Launch the emulator and select a game.

**First launch:** VICE creates its settings folders automatically. Do not switch off the cabinet during initial startup.

---

## Cabinet Controls

The cabinet buttons are mapped as follows:

| Cabinet button | Keyboard key |
|---|---|
| Button 1 | A |
| Button 2 | B |
| Button 3 | C |
| Button 4 | D |
| Button 5 | E |
| Button 6 | F |

Player 2 uses buttons 1–6 as K, L, M, N, O and P.

### Normal Controls

| Control | Function |
|---|---|
| Directions + Button 1 | Player 1 joystick + Fire |
| Button 2 | Joystick Up / Jump |
| Button 3 | Return |
| Button 4 | On-screen keyboard |
| Button 5 | Run/Stop |
| Button 6 | CLR/HOME |
| Start 1 (tap) | Space |
| Start 2 (tap) | Return |
| Start 1 + Start 2 | VICE menu |

The on-screen keyboard uses directions to move, Button 1 to select and Button 2 to close.

### Start-Held Controls

Hold either Start button to access additional keys:

| Cabinet button | Function |
|---|---|
| Button 1 | Y |
| Button 2 | N |
| Button 3 | Run/Stop |
| Button 4 | Swap joystick ports |
| Button 5 | 1 |
| Button 6 | 2 |

Directions provide function keys:

- Up: F1
- Left: F3
- Down: F5
- Right: F7

### Joystick Port Switching

Some C64 games use joystick port 1 instead of the default port 2.

To switch ports:

1. Hold Start.
2. Press Button 4.
3. Repeat to switch back.

The setting resets when VICE restarts.

---

## VICE Menu

Open the menu by pressing **Start 1 + Start 2**.

- Button 1: Select
- Button 2: Back
- Start 1 + Start 2: Close menu

The menu provides access to emulator settings, drive options, cartridge settings, display and sound configuration.

---

## Disk Loading

The launcher supports automatic loading of disks and programs through VICE's autostart feature.

You can also use the on-screen keyboard to enter commands such as:

`LOAD "*",8,1`

### True Drive Emulation

True drive emulation is disabled by default for better performance.

Enable it for games that use custom loaders, copy protection or special disk operations.

Examples include:
- Sam's Journey
- Maniac Mansion
- Multi-disk games

There are three ways to enable it:

**For one disk:** Create an empty file alongside the disk image with `.truedrive` appended to its name.

Example: `game.d64.truedrive`

**For one game folder:** Create an empty file named `truedrive` inside the game folder.

**For all games:** Create an empty file named `truedrive` in the `pandory/vice/` folder.

You can also enable it through:

`VICE Menu → Drive settings → True drive emulation`

Restart the emulator if enabled through the menu.

True drive loading takes real time, so loading screens may remain unchanged for several seconds.

Use the Drive menu's fliplist to change disks.

---

## Additional Features

### RAM Expansion (REU)

The C64 normally has 64 KB of memory. VICE supports an additional RAM Expansion Unit of up to 16 MB.

To enable a 16 MB REU, place either of these in `pandory/vice/`:

- `reu.img`
- An empty file named `reu`

To specify a different size, put the desired size in KB inside the `reu` file.

Supported sizes:

`128, 256, 512, 1024, 2048, 4096, 8192, 16384`

The REU is useful for compatible games, demos and GEOS.

**Note:** REU memory is separate from normal C64 BASIC memory.

### JiffyDOS

VICE supports optional JiffyDOS ROMs.

If installed, compatible JiffyDOS ROMs are detected automatically. They improve loading speed when used with true drive emulation.

The detected ROMs are listed in `vice.log`.

### USB Keyboard

A USB keyboard can be used for normal typing.

- Press **Scroll Lock** or **Insert** to enable typing mode.
- Press again to return to cabinet controls.
- F12 still opens the VICE menu.

Typing mode disables the cabinet button mapping and VICE keyset joysticks.

---

## Display and Sound

Default settings are optimized for the Pandory DX hardware.

**Video**
- Fullscreen mode
- 320 × 200 C64 resolution
- 640 × 400 scaled output
- Nearest-neighbour scaling
- CRT filter disabled
- Borders disabled

**Audio**
- reSID fast sampling
- Audio processing on a separate CPU core
- Optimized for device performance

Settings can be changed through the VICE menu.

### Volume

The emulator starts at approximately 10% of its internal audio mix.

If the sound is too quiet, increase the volume through the VICE menu.

---

## Logs and Configuration

VICE automatically creates the following files and folders:

| File / Folder | Description |
|---|---|
| `vice.log` | Emulator log and performance information |
| `.cache/` | Cache files |
| `.config/vice/` | VICE configuration |
| `.local/state/vice/` | Logs and state data |
| `.local/share/vice/` | VICE data files |

To reset VICE settings, remove:

- `.config/vice/`
- `.local/`
- `.cache/`

Delete `vice.log` to clear the log.

### Disable Logging

Create an empty file named:

`nolog`

Place it in the game folder to disable `vice.log` creation.

---

## Performance

This build includes several performance optimizations:

- SID audio processing runs on a separate CPU core.
- Graphics rendering uses a dedicated CPU core.
- Frame skipping is used when necessary to maintain performance.
- Audio and emulation are not skipped.
- Accurate x64sc CPU emulation is retained.

Performance can be adjusted through launcher environment settings:

| Setting | Function |
|---|---|
| `VICE_FRAMESKIP=0` | Disable frame skipping |
| `VICE_SOUND_THREAD=0` | Disable separate audio thread |
| `VICE_RENDER_THREAD=0` | Disable separate rendering thread |

The emulator was tested on the target device for loading, controls, joystick, sound and performance.

---

## Build Information

Built using:

- Linaro GCC 6.3.1
- VICE 3.10
- SDL 2.0.7
- SDL2_image
- zlib

The accurate x64sc CPU core is included.

## License

VICE is distributed under the **GNU General Public License (GPL)**.

See `LICENSE.txt` for the full license information.

Upstream project: https://vice-emu.sourceforge.io/