# How it works

## The gate

LG's sound daemon, `audiod`, reads a list of feature names from LG's settings service (`configd`): the key `profile.list`.  When the list contains `usbSoundOutput`, audiod offers its `usb_speaker` output, which LG's sound config already defines (volume 0 to 100, no sound processing, LG's lip sync kept).  When it doesn't, audiod logs that `usbSoundOutput is not supported` and the output stays hidden.

LG puts `usbSoundOutput` in that list only in the configd product layer for the OLED Flex (`gamingTV`, picked for toolType `LX3Q`).  Every other TV has the same daemon and the same output, with the name missing from its list.

## Turning it on

1. **Check.**  audiod knows the name, its config has `usb_speaker`, the kernel has USB audio (built in, or LG's own module, loaded with `modprobe`), and configd answers with a list.  It also reads LG's own list from configd's layers (`fullDump`): if LG already ships the name (an OLED Flex), there's nothing to do.
2. **Add the name.**  It reads the live list and writes it back with `usbSoundOutput` added.  About a dozen LG services read this list, so every other entry stays, in order.  audiod picks the change up at once: nothing restarts, nothing playing stops.
3. **Clean the saved copy.**  configd saves every `setConfigs` as a user override in `/var/preferences/configd_factory_db.json`, which would hold the list forever, even after a firmware update changes LG's own list.  So USB Audio takes its entry back out of that file: backed up, checked as JSON, compared so that its entry is the only difference, only when the saved value is exactly what it wrote, and moved into place in one step.  The name lives in memory only.
4. **The startup hook** (`/var/lib/webosbrew/init.d/50-usb-audio`) does steps 1 to 3 at every start, through the Homebrew Channel.  A start without it, or after uninstalling, is a stock TV.

## While it's on

LG does the rest: plugging a device in switches Sound Out to `usb_speaker`, and unplugging switches back.  LG sometimes picks plain TV Speaker at the unplug instead of the output you had (a soundbar on HDMI(ARC), for example).  So while USB sound is on, a small watcher subscribes to Sound Out changes.  When it sees the USB output replaced by plain TV Speaker, it puts back the last output that wasn't USB, which it remembers in `prev-output`.

## Turning it off

The sound moves back to `prev-output` (or TV Speaker) first, so nobody's left in silence.  Then the name comes out of the live list, the saved copy is cleaned again, and the hook and the folder are removed.  If TiviBro or SSH still has a claim, only USB Audio's own claim goes.

## Why not another way?

Other projects capture a Realtek TV's internal sound mix and replay it to a DAC.  That's stereo only, Realtek chips only, and not in LG's menus.  LG's own output works on LG's own chips, from LG's menu, with LG's switching, volume and lip sync.
