
# Getting Started on iOS Sideloading (markdown edition)
This took me so long to START making, maybe like 10000x longer than actually writing and researching for it lol

## Prerequisites
- An apple account
- A Windows/Mac/Linux/Android device [(iOS 26 and below)](#ios-26-and-below)
- [WireGuard from the App Store](https://apps.apple.com/app/id1441195209) (default choice for the loopback VPN)
	>To use WireGuard, download and import [this config](https://sideinstaller.net/assets/Loopback.conf)
	>To import, open WIreGuard, tap the + > “Create from file or archive” > select the downloaded file.
- [a-shell mini from the App Store](https://apps.apple.com/app/id1543537943) [(iOS 27+ ONLY!)](#ios-27)
	>If it doesn't work, download the [full a-shell](https://apps.apple.com/app/id1473805438) instead.  
- Developer mode enabled. [If you don’t know how, click this.](#enabling-developer-mode)

# iOS 27
Remember to have your [loopback VPN](#prerequisites) enabled.
1. Open a-shell and paste this command to download siboot:
``` curl -fsSL https://raw.githubusercontent.com/FrizzleM/siboot/main/ashell/install.sh | sh ```
>After downloading once, you can just type siboot in the terminal to open it again instead of pasting the entire curl command.

### Inside siboot, you can either use it as your sideloader or use it to install SideStore, SideInstaller, or LiveContainer. This guide will use SideStore since it is what’s most commonly used.

3. Once siboot opens, under Install, tap the app picker and select SideStore.
4. Tap “Install SideStore” to get started with actually installing it. MAKE SURE TO INSTALL THE NIGHTLY BECAUSE THE STABLE IS ALWAYS DOGSHIT
5. Follow the instructions titled “Pair this iPhone” in siboot. Tap “Start pairing” to start the process. (dont worry a window will show up telling you what to do)
	> 1.  Tap Start pairing, then open Settings › Privacy & Security › Developer Mode.
	>2.  Tap Pair with siboot at the bottom.
	>3.  Enter your passcode, then siboot's code.
	>4.  Come back to a-Shell.
6. Sign in with your Apple Account. The data is only sent to Apple for authentication so no one gonna steal it from you bro.

# iOS 26 and Below

1.


## SideStore
The tried and tested of the community, SideStore allows you to do the following: 
- Sideload and manage sideloaded apps
- Modify info.plist and bundle id before installing apps
- Import sources from developers for direct download and installs
- Remote pairing for your own device on iOS 27
- Manage development certificates
- Add entitlements to apps

### Setting up SideStore
Follow the onboarding guide, which goes in this order:
1. Setting the pairing file
2. Setting up the loopback VPN
3. Signing in with your Apple Account

When prompted to resign

### Sideloading with SideStore
Remember to have your [loopback VPN](#prerequisites) enabled.
1. Go to “My Apps’
2. Press the + icon and choose which method
	>”Choose from Files” for .ipa files in your Files app
	>”Install from URL” for direct download from a download link

## SideInstaller
Literally just another SideStore with a more compact UI
>siboot is literally just SideInstaller but in a terminal

### Sideloading with SideInstaller and siboot
Remember to have your [loopback VPN](#prerequisites) enabled.
1. Click the Install (app name)

In your very first install, SideInstaller (or siboot) will ask you the following in this order:
1. k

## LiveContainer
*An app launcher that runs iOS apps without actually installing them!*
- "Install" apps without taking up more App IDs, extremely useful for free dev certificates. Most apps work
- Manage internal files of installed apps
- Apply tweaks on installed apps (.deb, .dylib, .framework)
- Multitask mode for launching multiple apps at the same time (launching the same app multiple times needs 1 extra data folder per extra instance)
>Optional Livecontainer+SideStore combo that fuses both LC and SS.


## Enabling Developer Mode

### iOS 27
1. Go to Settings App
2. Privacy & Security > Developer Mode > Enable it, restart device, and confirm by entering the passcode/password.

### iOS 26 and Below
1. Pair with a device or attempt to open a sideloaded app
2. Go to Settings App
3. Privacy & Security > Developer Mode > Enable it, restart device, and confirm by entering the passcode/password.
