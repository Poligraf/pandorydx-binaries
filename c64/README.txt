VICE 3.10 - Commodore 64 emulator (x64sc) for Pandory DX
Upstream project: https://vice-emu.sourceforge.io/  (VICE, GPL, see LICENSE.txt)

WHAT YOU MUST ADD YOURSELF
(vice-with-roms.zip already contains the ROM files below; with vice.zip you add them.)
The Commodore ROM images are NOT in vice.zip. Copy them into the game folder:
  <card>/pandory/vice/C64/
    kernal-901227-03.bin      (KERNAL)
    basic-901226-01.bin       (BASIC)
    chargen-901225-01.bin     (character ROM)
Needed for disks (.d64): without a drive ROM VICE cannot attach a disk image and the game will not start:
  <card>/pandory/vice/DRIVES/   (the 1541 ROM file, e.g. dos1541-325302-01+901229-05.bin)
If a file is missing, the game log (vice.log) says which name it looked for.
Disks and tapes (.d64, .t64, .prg, .crt) go in <card>/roms_pandory/c64/ (USB or SD card). The launcher
uses the first card that has that folder and creates it if none does; VICE's file browser opens there.

FIRST START
The first start creates the settings folders. Do not switch the cabinet off during the first start.

CABINET CONTROLS
Buttons are numbered 1 to 6 (button 1 = A, button 2 = B, button 3 = C, button 4 = D, button 5 = E,
button 6 = F). Player 1 uses buttons 1-6. Player 2 uses the same six buttons as K, L, M, N, O, P.
Select is never needed to play. Extras sit on Start held down, so a cabinet with no Select works.

Normal (no Start held):
  Directions + button 1   joystick, player 1 (most games read this one; it is on port 2); button 1 = fire
  Button 2                joystick Up (jump), for its own player
  Button 3                Return
  Button 4                on-screen keyboard (directions move, button 1 chooses, button 2 closes)
  Button 5                Run/Stop
  Button 6                CLR/HOME
  Select (if fitted)      on-screen keyboard
  Start 1 tap             Space        Start 2 tap   Return
  Start 1 + Start 2       VICE's menu (button 1 chooses, button 2 goes back, Start 1 + 2 closes).

With Start held (either Start):
  Button 1   Y          Button 2   N   (Fernandez Must Die and other trainer screens)
  Button 3   Run/Stop   Button 4   swap joystick ports (games that read port 1: Bruce Lee, Ghostbusters)
  Button 5   1          Button 6   2
  Directions = F1 / F3 / F5 / F7 (Up / Left / Down / Right)

Start is held back for a quarter of a second before Space/Return reaches the game, so a Start
combination does not also press Space. A quick Start tap still presses Space/Return, a little late.

Switching the joystick from port 2 to port 1: hold Start and press button 4. Press it again to swap
back. The swap resets when the emulator restarts.

Typing a command (LOAD "*",8,1) is possible with the on-screen keyboard; the menu's autostart
loads a disk or program without typing.
Drive: true drive emulation (the 1541's own CPU) is OFF by default; disks load through the C64's
kernal, which is fast and leaves CPU for the game. Games with their own fast loader or copy protection
(Sam's Journey, Maniac Mansion, many multi-disk games) need it ON. Turn it on for one game only:
  - put an empty file next to the disk image named like the image plus ".truedrive", e.g. "1.d64.truedrive"
    next to "1.d64"; or an empty file called "truedrive" in the game's folder (every disk in that folder).
    Starting that disk from the menu (autostart) then turns true drive on; starting any other game turns it
    off again. Swapping to disk 2 in the middle of the game leaves it on.
  - for every game: an empty file "truedrive" in pandory/vice/ (next to this README).
  - or in the menu (Start 1 + 2) Drive settings > True drive emulation, then reset.
Delete the file to turn it off again. On a true drive loading takes real time (the screen may stay black
or still for several seconds). Use the fliplist (menu, Drive) to change disks.

MORE MEMORY (C64 only)
The C64 itself has 64 KB; more memory means a RAM Expansion Unit (REU, up to 16 MB), used by GEOS, some
demos and some games. Put "reu.img" (16 MB, from the download) or an empty file called "reu" in pandory/vice/ and start
again: a 16 MB REU is on. BASIC still says "38911 BASIC BYTES FREE": the REU is not BASIC memory, only programs
that know about it (GEOS, demos) use it. The log (vice.log) shows "REU: 16384 KB" when it is on.
Write a number in the file for another size in KB (128 256 512 1024 2048 4096 8192 16384). With "reu.img" present, what programs store in it (GEOS) is saved when you leave. Delete the "reu" file to turn the REU off. The same REU can be turned on
in the menu (Cartridge settings, RAM Expansion Module).

JIFFYDOS (C64 only)
If you own the JiffyDOS ROMs, put them in pandory/vice/ (or in its C64 and DRIVES folders) and they are used
automatically. Any file name starting with "JiffyDOS" and ending in .bin or .rom works: a name with "C64" is the
kernal; "1541" or "1541-II" a 1541 drive (for example JiffyDOS_1541_5.0.rom); "1571" and "1581" the other
drives. The fast loading needs true drive emulation on (see above). vice.log lists the ROMs it found.
With the JiffyDOS kernal the launcher turns true drive on for every game and puts .prg files straight into
memory (the JiffyDOS kernal breaks the fast virtual drive). The ROMs are not included.

USB KEYBOARD
The cabinet buttons are the keys A-F and K-P (buttons 1-6 for each player), plus 1, 2, I and 9, so a real keyboard cannot type them normally.
Press Scroll Lock (or Insert) once for typing mode: every key types as itself, the cabinet layer and
VICE's keyset joysticks are off. Press it again to go back. F12 still opens VICE's menu in typing mode.
Autostart note: starting a second autostart while the first is loading used to leave warp mode on
for good; this build restores it. If the game runs too fast, open the menu and switch warp off.

SCREEN AND SOUND DEFAULTS
Fullscreen, no CRT filter, no borders: the C64 picture is 320x200 and is scaled by exactly 2 (nearest
neighbour) to 640x400, centred on the 640x480 screen. Square pixels. The CRT filter (VICE's default) was
off the speed budget. Borders can be switched on in the menu (that scale is not a whole number).
The SID sound uses reSID's fast sampling because the full resampler was too slow on this device.
All of it can be changed in the menu.

VOLUME
The emulator starts at 10% of its own mix (the device's mixer starts at full volume, and the
volume knob does not reach it from this launcher). Raise it in the menu if it is too quiet.
The log line "volume: mixer at ..." shows the mixer's level at start.

FILES THIS CREATES
  vice.log                 the game log (also "key:" lines for the first key presses, marked [game] or [menu]); a "profile:" line every 120 frames and a "clk:" line every 5 seconds (CPU, memory and GPU clocks, temperature)
  .cache/                  VICE cache
  .config/vice/            settings (vicerc)
  .local/state/vice/       VICE's own log and state
  .local/share/vice/       VICE's data folder
To reset the settings, delete .config/vice/ and .local/ (and .cache/). Delete vice.log to clear the log.

SWITCHES
  Create an empty file named "nolog" in the game folder to stop writing vice.log.

BUILT WITH
Linaro GCC 6.3.1, VICE 3.10 with the SDL 2 user interface (SDL 2.0.7 on the device),
SDL2_image for the icons, zlib. The emulator's accurate CPU core (x64sc) is the one provided.
Tested on the device: loads, keys, joystick, sound and speed (about 93-100%).

LICENCE
GPL. The full licence text is in LICENSE.txt.

SPEED
The SID (reSID, fast sampling) runs on a second CPU core; the sound is identical to the one-core
version. The launcher logs a profile line every 120 frames (VICE_PROFILE=1). A frame that ends more
than half a frame late leaves the next picture undrawn (VICE_FRAMESKIP=0 turns this off); the
emulation itself and the sound are never skipped. VICE_SOUND_THREAD=0 puts the SID back on one core.
The picture (upload to the GPU and the wait for the screen) runs on a third core; screen sync stays on
and every frame is drawn. VICE_RENDER_THREAD=0 in the launcher draws it on the emulator's core again.
The CPU history feature of the debugger is compiled out (it logged every instruction).
