# FAQ

### Is this LG's own feature?

Yes.  The output, its menu entry, its help text, the automatic switching and the lip sync are all LG's, in every LG firmware we read from webOS 22 on.  LG turns it on only for the 42" OLED Flex.  USB Audio turns it on the same way for other TVs.

### Does it install a driver?

No.  LG's kernel already has the USB audio driver (built in, or as LG's own module on a few chips, which it loads).  Nothing is downloaded or installed into the system.

### Will my headset work?

If it works on a computer without a driver, it very likely does.  See [[USB devices]].

### Can I use a USB headset and my soundbar at the same time?

No.  Sound Out is one output at a time, as with LG's other outputs.  Unplugging the headset puts the soundbar back.

### Does it pass Dolby Atmos or Dolby Digital through?

No.  USB carries plain PCM, so the TV decodes everything first.

### Does it work with every app?

Yes.  It's the TV's own sound output, so every app and every input goes through it.

### Does it survive a firmware update?

USB Audio keeps nothing in LG's saved settings, so a firmware update starts clean.  If the update keeps root and the Homebrew Channel, the startup hook turns it on again at the next start, after checking the new firmware still has the output.

### Does it change anything while it's off?

No.  Turned off, nothing of USB Audio runs at a start, and the TV is stock.

### Does it slow the TV down?

No.  At a start it adds one name to a list and finishes.  While it's on, a small background watcher waits for Sound Out to change, so it can put your output back after an unplug.

### Can I use it with TiviBro?

Yes, they share the switch.  See [[With TiviBro]].

### Is it really free?

Yes.  Free and open source under the [MIT License](https://github.com/ohmybahgosh/WEBOS-USB-AUDIO/blob/main/LICENSE), with no ads, tracking or accounts.
