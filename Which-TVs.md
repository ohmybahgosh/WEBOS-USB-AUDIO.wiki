# Which TVs

| | webOS | TVs |
|---|---|---|
| **Tested** | webOS 25 | 2022 C2 (OLED65C2PUA), firmware 33.31.68 |
| **Should work** | webOS 22 to webOS 26 | 2022 and newer LG TVs, OLED and LCD |
| **Won't work** | webOS 4 to webOS 6 | 2018 to 2021 LG TVs: the output isn't in their firmware |
| **Already on** | | 42" OLED Flex: LG turns it on itself |

## How we know

We read LG's own firmware files: 27 of them, from a 2018 OLED to the 2026 OLEDs and LCDs.  In each, we looked for three things:

1. **The output:** `usb_speaker` in LG's sound daemon config.
2. **The gate:** the sound daemon knowing the name `usbSoundOutput`.
3. **The driver:** the kernel's USB audio driver, built in or as LG's own module.

Every firmware from webOS 22 on has all three, on its launch firmware and every webOS upgrade, including webOS 26.  None from webOS 4 to webOS 6 has the output or the gate.  The full tables: [docs/firmware-audit.md](https://github.com/ohmybahgosh/WEBOS-USB-AUDIO/blob/main/docs/firmware-audit.md).

## Not sure about yours?

Install the app and open it: it checks all of this on your TV before changing anything.  If something's missing, it says **Not available on this TV** and why.

Over SSH, `sh usb-audio.sh check` does the same, read-only.

Either way, a [TV report](https://github.com/ohmybahgosh/WEBOS-USB-AUDIO/issues/new?template=tv-report.yml) helps everyone, whether it worked or not.

## Rooting

Whether your TV can be rooted at all is a separate question: see [CanI.RootMy.TV](https://cani.rootmy.tv/).  On webOS 26, the Homebrew Channel 0.8.0 or later is needed.
