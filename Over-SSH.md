# Over SSH

`usb-audio.sh` does everything the app does.  It's inside the app at `/media/developer/apps/usr/palm/applications/org.ohmybahgosh.usbaudio/assets/usb-audio.sh`, and while USB sound is on a copy lives in `/var/lib/webosbrew/usb-audio/`.

## Without the app

```sh
wget -O /tmp/usb-audio.sh https://github.com/ohmybahgosh/WEBOS-USB-AUDIO/releases/latest/download/usb-audio.sh
wget -O /tmp/ua.js https://github.com/ohmybahgosh/WEBOS-USB-AUDIO/releases/latest/download/ua.js
sh /tmp/usb-audio.sh check
sh /tmp/usb-audio.sh on
```

`ua.js` must sit next to the script.  `on` copies both to `/var/lib/webosbrew/usb-audio/` for the startup hook, so `/tmp` is fine.

## Commands

| Command | What it does |
|---|---|
| `status` | On?  Who turned it on?  The USB device, Sound Out, the last start.  `status --json` for scripts |
| `check` | Read-only: would `on` work on this TV, and if not, why |
| `on` | Turn on now and at every start |
| `off` | Sound back to the previous output, then off and back to stock (stays on while another app uses it) |
| `use` | Switch the sound to the plugged-in USB device now |
| `test`, `test left`, `test right` | A 3 second tone through the current output |
| `report` | A short report for asking for help |
| `update-check`, `update-install` | A newer signed release, installed through the Homebrew Channel |
| `changes` | What changed in this version |
| `version` | The script's version |

`on` and `off` take `--owner APP_ID`, for another app sharing the switch (see [[With TiviBro]]).  Turned on over SSH, the claim is `ssh`.

## What "check" can say

| Message | Means |
|---|---|
| It isn't running as root | Run it as root, through the Homebrew Channel's root or `ssh root@` |
| This TV has no node | It needs the TV's Node.js to read LG's settings safely |
| This TV's sound daemon (audiod) doesn't know the USB sound output | The firmware predates the output: see [[Which TVs]] |
| This TV's audiod config has no usb_speaker output | Same |
| This TV's kernel has no USB audio driver, and LG didn't ship one as a module | The kernel can't talk to USB sound devices |
| configd didn't answer with profile.list as a list of names | LG's settings service didn't answer as expected |
| configd's layers don't say what LG ships in profile.list | It can't tell LG's own list apart from a change |

## Files

Everything it keeps is in `/var/lib/webosbrew/usb-audio/`: who turned it on (`owners`), your previous output (`prev-output`), the copy the startup hook runs, backups of LG's settings file (the last 3), a change log and the last start's result.  The startup hook is `/var/lib/webosbrew/init.d/50-usb-audio`.  Per-start files go in `/tmp/usb-audio/`.
