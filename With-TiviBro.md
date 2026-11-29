# With TiviBro

[TiviBro](https://github.com/ohmybahgosh/TiviBro), the IPTV player, is getting a USB sound switch of its own.  It's the same switch on the TV, so the two apps share it, and neither one undoes the other.

| You do | What happens |
|---|---|
| Turn it on in either app | It's on, and **Turned on by** lists that app |
| Turn it on in both | **Turned on by** lists both |
| Turn it off in one, while the other still uses it | Only that app's claim goes.  USB sound stays on, and the app says so before you confirm |
| Turn it off in the last one | The sound moves back to your previous output, then the TV is stock again |
| Uninstall one | At the next start its claim is dropped.  If nobody's left, it turns off |

Turning it on over SSH counts as a third claim, **SSH**, removed only by `sh usb-audio.sh off` over SSH or the app's switch.

Both apps carry the same script, and the startup hook always runs the newest version either one has, so a fix shipped in either app reaches the hook.

The full contract, for anyone building another app that shares it: [docs/shared-switch.md](https://github.com/ohmybahgosh/WEBOS-USB-AUDIO/blob/main/docs/shared-switch.md).
