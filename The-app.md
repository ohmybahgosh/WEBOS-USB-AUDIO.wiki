# The app

The app has a status panel on the left and three tabs on the right.  **Left and right** switch tabs, **up and down** move, **OK** chooses and **BACK** closes a panel or exits.

![The Sound tab with a USB device playing](https://raw.githubusercontent.com/ohmybahgosh/WEBOS-USB-AUDIO/main/assets/screenshots/tv-playing.png)

## The status panel

The big line says where things stand:

| Line | Means |
|---|---|
| **Sound goes to USB** (green) | USB sound is on and the TV's sound plays through the USB device |
| **USB sound is on** (green) | On, with no device plugged in, or with one plugged in that isn't the output (amber dot) |
| **USB sound is off** (grey) | This TV has the output, switched off |
| **Not available on this TV** (red) | Something it needs is missing; the line under it says what |

Under it: the current **Sound Out**, the **USB device** (name, format and sound card), **Sound to it** (whether the TV's sound goes there), **At every start** (whether the startup hook is there), **Turned on by** (USB Audio, TiviBro, SSH) and **Last start** (what happened at the TV's last start).

## Sound tab

- **USB sound:** the switch.  On asks first and says how to undo it.  Off moves the sound back to your previous output first.  If TiviBro also uses it, the app says it stays on until TiviBro turns it off too.
- **Use the USB device now:** active when a device is plugged in but isn't the output, for example one plugged in before USB sound was on.
- **Where to find it:** the path in LG's menu, and LG's help text.  See [[Where it shows up]].
- **What works:** devices, codecs, volume and lip sync.  See [[USB devices]].

## Test tab

- **Test sound:** a 3 second tone through the current output, both sides.
- **Left only** and **Right only:** checks the channels aren't swapped.
- **Device details:** the name, card, channels and sample rates the TV sees.

![The Test tab](https://raw.githubusercontent.com/ohmybahgosh/WEBOS-USB-AUDIO/main/assets/screenshots/tv-test.png)

## More tab

- **Updates:** whether a newer release is out.  When one is, **Update to v…** sits at the top of this tab.
- **Help and report:** a short report to paste into an issue: the TV's model and versions, the status, LG's list, the sound cards and the last changes.  No IP addresses or account details.
- **Language** and **About**.
