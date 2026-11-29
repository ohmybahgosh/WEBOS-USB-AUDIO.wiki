# Where it shows up

With USB sound on, LG's own menu has the output:

**Settings > Sound > Sound Out > Use Wired Speaker > USB Device**

<img src="https://raw.githubusercontent.com/ohmybahgosh/WEBOS-USB-AUDIO/main/assets/screenshots/lg-menu.png" width="360" alt="LG's Use Wired Speaker menu: Optical Out Device, HDMI(ARC) Device, USB Device">

LG's help text for it: "Enjoy TV sound through USB headset and USB speaker.  It may not work properly depending on the connected device because of compatibility issues."

It's in Quick Settings' Sound Out too, like any other output.

## How LG switches

- **Plugging a device in** switches the sound to it.  LG shows "Sound Out Settings will be changed automatically."
- **Unplugging it** goes back to what you had before.  LG sometimes picks plain TV Speaker there instead of your soundbar; USB Audio notices within the second and puts your output back.
- **Picking it by hand** works like any other output.

## Greyed out?

A device that was already plugged in when USB sound was turned on shows greyed out until it's plugged in again.  Unplug it and plug it back in, or choose **Use the USB device now** in the app.

## What LG doesn't offer on this output

Sound Mode and the equalizer show "Not Supported", the same as on the OLED Flex, because LG sends this output's sound without its sound processing.
