# Troubleshooting

### "No root access" in the app

Open the Homebrew Channel once and check it says the system is rooted, then open USB Audio again.  On webOS 26, update the Homebrew Channel to 0.8.0 or later.

### "Not available on this TV"

The line under it says which part is missing.  If the sound daemon doesn't know the USB output, the firmware is older than the output: see [[Which TVs]].  Please send a [TV report](https://github.com/ohmybahgosh/WEBOS-USB-AUDIO/issues/new?template=tv-report.yml) with **Help and report** either way: it tells everyone which TVs have it.

### USB Device is greyed out in LG's menu

The device was plugged in before USB sound was turned on.  Unplug it and plug it in again, or choose **Use the USB device now**.

### It says "Sound goes to USB" but I hear nothing

1. Turn the volume up: some devices start quiet.
2. Run **Test sound** in the Test tab.
3. Plug the device into the TV directly, not through a hub without its own power.
4. Try it on a computer.  If it needs a driver there, it won't work on the TV.

### The device isn't listed at all

**Device details** in the Test tab shows what the TV sees.  If it says no USB sound device is plugged in, the TV doesn't see it as a sound device: try another port, another cable, or plug it in directly.

### After unplugging, the sound went to TV Speaker, not my soundbar

USB Audio puts your output back within the second.  If it didn't, check **USB sound** is still on, and send a [bug report](https://github.com/ohmybahgosh/WEBOS-USB-AUDIO/issues/new?template=bug-report.yml) with **Help and report**.

### Sound Mode says "Not Supported"

That's LG's: this output has no sound modes or equalizer.  It isn't a fault.

### The Quick Settings Sound Out tile says "Loading..."

LG's tile does that sometimes with this output.  Close Quick Settings and open it again, or use Settings > Sound > Sound Out.

### It didn't come back on after a restart

The startup hook runs when the Homebrew Channel starts its services, about half a minute after the TV starts.  **Last start** in the status panel says what happened.  If it says configd didn't answer, it tries again at the next start; a bug report with **Help and report** helps.

### Updates says it couldn't check

The TV needs to reach `github.com`.  USB sound works the same without it.

### I want it gone completely

Turn **USB sound** off, then uninstall the app.  See [[Security and what it changes]].
