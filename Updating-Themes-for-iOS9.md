# iOS 9 Theming, What's changed?
 Basically Apple just moved some files around, the usual.

***
## App Icons

### These are the apps that got new names for their png files
* Camera         (com.apple.camera)        AppIcon60x60@2x.png, AppIcon60x60@3x.png, AppIcon29x29@2x.png, AppIcon29x29@3x.png, AppIcon40x40@2x.png, AppIcon40x40@3x.png
* App Store      (com.apple.AppStore)      AppIcon60x60@2x.png, AppIcon60x60@3x.png, AppIcon29x29@2x.png, AppIcon29x29@3x.png, AppIcon40x40@2x.png, AppIcon40x40@3x.png
* Mail           (com.apple.mobilemail)    AppIcon60x60@2x.png, AppIcon60x60@3x.png, AppIcon29x29@2x.png, AppIcon29x29@3x.png, AppIcon40x40@2x.png, AppIcon40x40@3x.png
* Safari         (com.apple.mobilesafari)  AppIcon60x60@2x.png, AppIcon60x60@3x.png, AppIcon29x29@2x.png, AppIcon29x29@3x.png, AppIcon40x40@2x.png, AppIcon40x40@3x.png
* iTunes Store   (com.apple.MobileStore)   iTunesStore-120.png, iTunesStore-180.png
* Notes          (com.apple.mobilenotes)   AppIcon29x29@3x.png
* Reminders      (com.apple.reminders)     settingsIcon@3x.png

### iPad Icon Changes
* App Store (com.apple.AppStore)  AppIcon76x76@2x~ipad.png, AppIcon40x40@2x~ipad.png, AppIcon29x29@2x~ipad.png
* Camera (com.apple.camera)  AppIcon76x76@2x~ipad.png, AppIcon40x40@2x~ipad.png, AppIcon29x29@2x~ipad.png
* Mail (com.applemobilemail) AppIcon76x76@2x~ipad.png, AppIcon40x40@2x~ipad.png, AppIcon29x29@2x~ipad.png
* Safari (com.apple.mobilesafari) AppIcon76x76@2x~ipad.png, AppIcon40x40@2x~ipad.png, AppIcon29x29@2x~ipad.png
* iTunes Store (com.apple.MobileStore) iTunesStore-152.png, iTunesStore-76.png

***
## Settings App's Icons

### This is where they are, this time.
All you have to do to fix your settings icons is duplicate your "com.apple.Preferences" folder inside Example.theme/Bundles, and rename the new folder "com.apple.preferences-ui-framework".

The new folder must contain all these icons (picture below), they are the same as in iOS 8 except for the addition of 2 new icons: 
* Battery (BatteryUsage@2x.png, BatteryUsage@3x.png)
* Wallet (Wallet@2x.png, Wallet@3x.png)

![](http://i.imgur.com/EoCmfGG.png) [full size image](http://i.imgur.com/EoCmfGG.png)