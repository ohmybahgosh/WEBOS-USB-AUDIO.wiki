# USB devices

## What works

Anything that works on a computer **without installing a driver**: that's the USB Audio Class standard, and nearly every USB headset, USB speaker, USB sound card and USB DAC follows it.  Gaming headsets with a USB dongle count too.

| | |
|---|---|
| Sound | Every app and input.  The TV decodes Dolby Digital, Dolby Digital Plus, AAC, MP3, Opus, FLAC and the rest, then sends plain PCM |
| Format | 48 kHz stereo on the tested headset.  The TV's mix is folded to stereo for a stereo device |
| Volume | The remote, and a headset's own volume and mute buttons |
| Lip sync | LG's own, as on its other outputs |

## What doesn't

- **Dolby passthrough:** USB carries PCM, so no bitstream.
- **Sound Mode and the equalizer:** LG shows "Not Supported" on this output.
- **The headset's microphone:** the TV sees it, but nothing uses it.
- **Bluetooth:** LG already supports Bluetooth headphones under Use Wireless Speaker.  This is for wired USB.

## Not known yet

- Whether a **multichannel USB sound card** gets the TV's surround mix.
- Whether a **96 or 192 kHz DAC** gets more than 48 kHz.

If you have one, please send a [TV report](https://github.com/ohmybahgosh/WEBOS-USB-AUDIO/issues/new?template=tv-report.yml).

## Tips

- Plug the device into the TV directly.  A USB hub without its own power can be too weak for some devices.
- Some devices start quiet: turn the volume up, then run **Test sound**.
- LG warns some devices may not work "because of compatibility issues".  If one doesn't, try it on a computer, and tell us in a TV report.

## Tested devices

| Device | Type | TV | Result |
|---|---|---|---|
| GeneralPlus "USB Audio Device" | USB headset | C2, webOS 25 | Works: 48 kHz stereo, left and right, volume buttons, lip sync |

Add yours with a [TV report](https://github.com/ohmybahgosh/WEBOS-USB-AUDIO/issues/new?template=tv-report.yml).
