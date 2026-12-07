# drivers: USB audio for the Pandory DX

Linux kernel modules for the Pandora's kernel (4.4.159, ARMv7), which was built without USB audio, plus a launcher that makes a USB audio adapter the sound output and mutes the cabinet speakers.

Tested with a Creative adapter, USB id `041e:30d3`. Other USB audio adapters should work but have not been tried.

## Install

Extract `drivers.zip` onto the root of the card (USB stick or SD card). It merges with the folders already there:

```
pandory/drivers/                      the modules, README.txt, licences, source notes
roms_pandory/scripts/
    usb_audio_default.sh              the launcher
    usb_audio_test.sh                 diagnosis: plays silence on the adapter and logs the result
```

## Use

1. Plug the adapter in, with the headphones in it.
2. Start `usb_audio_default` from the front end. It takes about 5 seconds.
3. Start a game. The sound comes out of the headphones, and the cabinet is silent.
4. Start `usb_audio_default` again to switch back, or reboot.

The drivers are gone after every reboot, so run the launcher again each time.

## What it does

- Loads `snd_rawmidi`, `snd_hwdep`, `snd_usbmidi_lib` and `snd_usb_audio` into the running kernel.
- Sets card 0 (the cabinet's codec) `Playback Path` to OFF, and the games' volume controls to 70.
- Bind-mounts `pandory/drivers/usb_asound.conf` over `/etc/asound.conf`, so `default`, `internal` and `hdmi` play on the adapter. Nothing is written to the Pandora's own storage.

The adapter's volume (60%) and the games' starting volume (70) are `USB_VOL` and `GAME_VOL` at the top of the launcher.

## Files it creates in `pandory/drivers`

| File | What it is |
|---|---|
| `usb_audio_default.log` | what the last run did; send this if something does not work |
| `usb_asound.conf` | the sound config that gets mounted |
| `asound.conf.pandory-orig` | a copy of the original `/etc/asound.conf`, made once; keep it |

## Limits

- The modules fit this kernel only. A different kernel needs different modules.
- The adapter plays stereo at 44.1 or 48 kHz only; the sound system converts the rest.
- A game that opens the cabinet's sound card directly cannot be redirected.

## Source and licence

The modules are GPL-2.0, built unchanged from Rockchip's kernel ([rockchip-linux/kernel](https://github.com/rockchip-linux/kernel), commit `8f3cd5ef`) with the Pandora's config and Linaro GCC 6.3.1. Build steps are in `pandory/drivers/source/SOURCE.txt`.
