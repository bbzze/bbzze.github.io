
# Getting Started on iOS Sideloading (markdown edition)

This took me so long to START making, maybe like 10000x longer than actually writing and researching for it lol

Before anything, please check if your device + OS version supports TrollStore (iOS 17.0 and below). If they do, just use that instead. It’s infinitely better. This guide is meant for those who can’t get TrollStore. [Click here for the TrollStore guide.](https://ios.cfw.guide/installing-trollstore/)

SideStore is currently broken. There is a fix, but has a chance of getting your account blocked by Apple. Right now I suggest using siboot.
TrollStore is coming soon for iOS 26.

[Looking for apps I recommend? Click here!!] (./apps.md)

## Prerequisites

- An Apple Account
- A Windows/Mac/Linux/Android device [(iOS 26 and below)](#ios-26-and-below)
- [WireGuard from the App Store](https://apps.apple.com/app/id1441195209) (default choice for the loopback VPN)
	>To use WireGuard, download and import [this config](https://sideinstaller.net/assets/Loopback.conf)
	>To import, open WIreGuard, tap the + > “Create from file or archive” > select the downloaded file.
- [a-shell mini from the App Store](https://apps.apple.com/app/id1543537943) [(iOS 27+ ONLY!)](#ios-27)
	>If it doesn't work, download the [full a-shell](https://apps.apple.com/app/id1473805438) instead.  
- Developer mode enabled. [If you don’t know how, click this.](#enabling-developer-mode)

## iOS 27
Remember to have your [loopback VPN](#prerequisites) enabled.
1. Open a-shell and paste this command to download siboot:
``` curl -fsSL https://raw.githubusercontent.com/FrizzleM/siboot/main/ashell/install.sh | sh ```
>After downloading once, you can just type siboot in the terminal to open it again instead of pasting the entire curl command.

### Inside siboot, you can either use it as your sideloader or use it to install [SideStore](./sidestore.md), [SideInstaller](./sideinstaller.md),or [LiveContainer](./livecontainer.md). This guide will use SideStore since it is what’s most commonly used.

3. Once siboot opens, under Install, tap the app picker and select SideStore.
4. Tap “Install SideStore” to get started with actually installing it. MAKE SURE TO INSTALL THE NIGHTLY VERSION TO GET FIXES FOR RECENT BUGS OR ISSUES!!!!
5. Follow the instructions titled “Pair this iPhone” in siboot. Tap “Start pairing” to start the process. (dont worry a window will show up telling you what to do)
	>1.  Tap Start pairing, then open Settings › Privacy & Security › Developer Mode.
	>2.  Tap Pair with siboot at the bottom.
	>3.  Enter your passcode, then siboot's code.
	>4.  Come back to a-Shell.
6. Sign in with your Apple Account. The data is only sent to Apple for authentication so no one gonna steal it from you bro.

After that and some waiting, SideStore should now be in your device. To actually open it and the future apps you sideload, you have to trust your developer account first.

Go to Settings > General > VPN & Device Management > (the email you used to sideload), and tap “Trust.

## iOS 26 and Below

Windows and Linux have some prerequisites:

- Your Windows device requires [iTunes](https://github.com/nab138/iloader/releases/latest/download/iloader-windows-x64.msi) to be installed
- Your Linux device requires usbmuxd to be installed (it’s probably already preinstalled with your distro but just check)

1. Download and install [iloader](https://iloader.app) here.
	>Remember to chmod +x if using the AppImage
2. Open iloader and sign into your Apple Account.
3. Check if your device is found in iloader.
	>Make sure iTunes is open when using Windows
	>Make sure usbmuxd is enabled in when using Linux
	>The device must be connected via cable
4. In iloader, click “SideStore (Nightly)” in the Installers section
5. Create a pairing file and place it into SideStore with iloader by going to “Manage Pairing File” (Ctrl+P)

After that and some waiting, SideStore should now be in your device. To actually open it and the future apps you sideload, you have to trust your developer account first.

Go to Settings > General > VPN & Device Management > (the email you used to sideload), and tap “Trust.

## Things to know

### Enabling Developer Mode

 **iOS 27**
1. Go to Settings App
2. Privacy & Security > Developer Mode > Enable it, restart device, and confirm by entering the passcode/password.

**iOS 26 and Below**
1. Pair with a device or attempt to open a sideloaded app
2. Go to Settings App
3. Privacy & Security > Developer Mode > Enable it, restart device, and confirm by entering the passcode/password.
___

### Why do my apps expire?

Because Apple said so.

SideStore, SideInstaller, and LC+SS have shortcuts to refresh your apps before they expire. It’s best to automate these to connect to your loopback VPN **THEN** refresh the apps at least once every 6 days (personally I make it do every day).

___

### Is there a way to get past the 3 app limit for free dev certs?

Yes.

Technically this is what [LiveContainer](./livecontainer.md) is for. If you are looking for a bypass in the literal sense:

- [SparseBox/SparseRestore (iOS 17 - 18.1b4)](https://github.com/khanhduytran0/SparseBox/releases/)
- [lara (DarkSword) (iOS 17 - 18.7.1, 26.0.x)](https://github.com/rooootdev/lara)
- [lara-f2 (Terminus) (iOS 27.0 - 27.2.1)](https://github.com/Ping-2o/lara-f2)
-  PAYING APPLE 99 USD A YEAR FOR A PAID DEV CERTIFICATE

Do note that darksword and terminus are kernel exploits and may fucking obliterate your device if you decide to go monkey mode with them (happened to my ipad WITHOUT GOING MONKEY MODE)

Remember that free dev certificates have a limit of 10 app IDs. If you wish to go beyond that, it’s time to make alt accounts.
___
🌙
