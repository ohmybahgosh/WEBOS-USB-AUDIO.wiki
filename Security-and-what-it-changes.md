# Security and what it changes

USB Audio runs as root through the Homebrew Channel.  This is everything it does with that.  [SECURITY.md](https://github.com/ohmybahgosh/WEBOS-USB-AUDIO/blob/main/SECURITY.md) has the same list, and how to report a problem privately.

## What it changes

| What | When | Undone by |
|---|---|---|
| Adds `usbSoundOutput` to LG's `profile.list`, through LG's own `setConfigs`, every other entry kept | Turning on, and at every start | Turning off (and a start without it) |
| Takes that one entry back out of LG's saved settings file (`/var/preferences/configd_factory_db.json`), after a backup | Right after each of the above | Nothing to undo: it leaves the file as LG had it |
| Loads LG's own `snd-usb-audio` module, on TVs where it's a module | Turning on, and at every start | A restart |
| Switches Sound Out | Only **Use the USB device now**, turning off (back to your previous output), and after an unplug when LG picked plain TV Speaker | Your own choice in LG's menu |
| Its own folder `/var/lib/webosbrew/usb-audio/` and the startup hook `/var/lib/webosbrew/init.d/50-usb-audio` | Turning on | Turning off removes both |

## What it never does

- Write a system partition, mount over LG's files, or install a driver.
- Restart a service or stop anything playing.
- Add `gaming` (it would switch on LG's game features), or remove a name LG put in the list itself.
- Touch another app's files or settings.
- Send anything anywhere.  The only network request is the update check, against a signed release, when the app is open.

## Uninstalling

webOS doesn't let an app run anything as it's removed.  At the next start, the startup hook checks whether the app is really gone: twice, a few seconds apart, never while the app is updating, and only when the Homebrew Channel's own app is visible (so storage that isn't mounted yet doesn't look like an uninstall).  Then it turns off exactly like the switch, unless TiviBro or SSH still has a claim.

## Signed updates

The app only offers an update whose Homebrew Channel manifest is signed with the project's Ed25519 release key or its backup key, and only installs that version's own IPK from this project's releases.  The Homebrew Channel then checks the IPK's SHA-256.  The private keys have never been in the repository.
