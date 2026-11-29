# Install

## What you need

- A **rooted** LG webOS TV with the [Homebrew Channel](https://github.com/webosbrew/webos-homebrew-channel) installed, and the Homebrew Channel saying the system is rooted.  Not rooted yet?  Check your firmware at [CanI.RootMy.TV](https://cani.rootmy.tv/).
- On webOS 26, the Homebrew Channel **0.8.0 or later**.
- A TV that has LG's USB output: see [[Which TVs]].  The app checks this for you before it changes anything.
- A USB headset, USB speaker, USB DAC or USB sound card that works on a computer without a driver.  See [[USB devices]].

## From the Homebrew Channel (easiest)

1. Open the Homebrew Channel, then **Settings**, then **Add repository**, and enter `https://ohmybahgosh.dev/repo`.
2. Back in the app list, install **USB Audio**.
3. Open it and turn on **USB sound**, then press OK to confirm.
4. Plug in your USB device.  The TV switches its sound to it by itself.

## Installing the IPK yourself

Download `org.ohmybahgosh.usbaudio_*_all.ipk` from the [latest release](https://github.com/ohmybahgosh/WEBOS-USB-AUDIO/releases/latest) and install it with [webOS Dev Manager](https://github.com/webosbrew/dev-manager-desktop) or `ares-install`.  Every release file is signed: [SECURITY.md](https://github.com/ohmybahgosh/WEBOS-USB-AUDIO/blob/main/SECURITY.md#signed-releases) has the keys.

## Over SSH, without the app

See [[Over SSH]].

## Updating

The app checks for a newer release each time it opens.  When there is one, **Update to v…** appears at the top of the More tab: choose it, read what's new, and press OK.  The Homebrew Channel installs it and the app opens again.  USB sound stays on the whole time.

## Removing it

Turn **USB sound** off first if you like, then uninstall the app from the Homebrew Channel or the TV's app list.  If you skip turning it off, USB Audio notices at the next start that it's gone and turns off by itself.  See [[Security and what it changes]].
