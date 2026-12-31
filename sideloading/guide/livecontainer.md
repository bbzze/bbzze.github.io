# LiveContainer
***An app launcher that runs iOS apps without actually installing them!***

- "Install" apps without taking up more App IDs, extremely useful for free dev accounts. Most apps work (imo like at least 98%).
- Manage internal files of installed apps
- Apply tweaks on installed apps (.deb, .dylib, .framework)
- Multitask mode for launching multiple apps at the same time (launching the same app multiple times needs 1 extra data folder per instance)
- Sideloading multiple LiveContainers… idk what you’d need them for unless for some segregation…
>Optional Livecontainer+SideStore app that fuses both LC and SS.

## Installing with LiveContainer

>[Do note that using SideStore in LiveContainer is exactly the same as just standalone SideStore.](./sidestore.md)

1. Tap the “+” icon at the top left corner of the screen
2. Select your .ipa file

To update apps inside LiveContainer, just install the newer .ipa and let LiveContainer replace the old app.

## Using JIT in LiveContainer
Kinda out of scope of this whole guide so I’m putting less effort in writing this lol  

There are three ways of using JIT in LiveContainer.

1. Manually enabling it in the app’s settings in LiveContainer
2. An app’s own built-in StikJIT.
3. An app directing itself to a JIT enabler.


If the app has built-in StikJIT,
1. Tap and hold on the app and tap “Settings”
2. Enable “Helper Process Support”

Some apps don’t allow their StikJIT to run in LiveContainer, so just manually enable JIT instead if that’s the case.

To manually enable JIT on an app,
(This assumes you are using StikDebug for JIT)

1. Tap and hold on the app and tap “Settings”
2. Enable “Launch with JIT”
3. Assign the script to use to enable JIT. 
	>Usually the app’s own script can be found inside the app bundle or in their repo. If unsure, just select universal.js in StikDebug’s folder.

___
🌙
