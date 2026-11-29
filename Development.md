# Development

The script is POSIX `sh` for busybox, with a small ES5 Node.js helper (`ua.js`) for configd's answers and LG's saved settings file.  The TV app is plain HTML, CSS and ES5 JavaScript for old webOS browsers.

## Testing without a TV

```sh
sh tests/run.sh busybox                 # the script against a fake TV (also dash and bash)
shellcheck -s sh usb-audio.sh tests/run.sh tests/fakebin/* webos-app/build.sh
node tests/check-signing.js             # release signatures, and no private key in the repository
sh webos-app/build.sh                   # the IPK (needs ares-package from @webos-tools/cli)
python3 scripts/screenshots/shoot.py    # the TV screens in a browser (Playwright)
```

The fake TV lives in a temporary folder: a `luna-send` that answers configd's `getConfigs`, `setConfigs` and `fullDump` and the sound settings from files (with a subscription for the watcher), fake `/proc/asound` trees with and without a device, a saved settings file, and fake `modprobe`, `paplay`, `nyx-cmd` and `uname`.  It needs no TV and no root, and changes nothing on your machine.

## Rules

[AGENTS.md](https://github.com/ohmybahgosh/WEBOS-USB-AUDIO/blob/main/AGENTS.md) and [CONTRIBUTING.md](https://github.com/ohmybahgosh/WEBOS-USB-AUDIO/blob/main/CONTRIBUTING.md) have them.  The short version: keep every other entry in `profile.list`, change LG's saved settings file only through `clean_override`, put the sound back before turning off, and never touch another app's claim.

## Translations

The app is in English for now.  Russian and Spanish are on the way; offers to help with others are welcome in [Discussions](https://github.com/ohmybahgosh/WEBOS-USB-AUDIO/discussions).
