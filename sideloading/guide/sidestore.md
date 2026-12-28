# SideStore (WIP)

Tried and tested, and my personal favorite simply because I’m used to it. SideStore allows you to:
- Sideload and manage sideloaded apps
- Modify info.plist and bundle id before installing apps
- Import sources from developers for direct download and installs
- Remote pairing for your own device on iOS 27
- Manage development certificates
- Add entitlements to apps

## Setting up SideStore

Follow the onboarding guide, which goes in this order:

1. Setting the pairing file
2. Checking for a loopback VPN
3. Signing in with your Apple Account

When prompted to resign SideStore with its own certificate, just do it. It prevents you from being unable to refresh it.

## Sideloading with SideStore

Remember to have your [loopback VPN](./main-guide.md#prerequisites) enabled.

1. Go to “My Apps’
2. Press the + icon and choose which method
	>”Choose from Files” for .ipa files in your Files app
	>”Install from URL” for direct download from a download link
3. Press “Install”
4. When asked about extensions, press “Use Main Profile” to save up on precious App IDs.
