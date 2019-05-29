Anemone supports theming the dock on the Home Screen.

**Note: This functionality requires the SpringBoard extension pack for use on Anemone 3**

ClassicDock is built into Anemone and its settings are controllable via themes using the following keys in the theme's Info.plist.

### DockMode

This integer controls whether the dock is running in classic or modern mode. If it's set to 0, the dock runs in [Classic Mode](https://github.com/AnemoneTeam/Anemone/wiki/Dock#classic-mode). If set to 1, the dock runs in [Modern Mode](https://github.com/AnemoneTeam/Anemone/wiki/Dock#modern-mode). (Default: 1)

### DockReflections

This boolean controls whether the dock shows icon reflections underneath it. If set to true, icon reflections will be displayed. (Default: false)

### DockBlurReflections

Requires DockReflections to be enabled. This boolean controls whether a gaussian blur effect is applied to the dock's reflections. (Default: false)

### DockReflectionOffset

This float adjusts the vertical position of the reflections. Can be combined with SBDockReflectionHeight.png to adjust the reflection's size and position.

### DockBounceIconOnLaunch

This boolean controls whether the dock icons bounce when they're tapped and before the app starts loading. (Default: false)

Note: Some people may find this effect cool while others might think it's rather annoying.

### Running Indicators

Anemone supports showing running indicators in the dock. Simply place an image named SBDockRunningIndicator.png in the com.apple.springboard bundle.

### Darken Wallpaper
Anemone can darken the wallpaper under the dock. Simply place an image named CSDockBGOverlay.png in the com.apple.springboard bundle.

## Modern Mode

Modern Mode works by applying a mask on the stock dock, and optionally allows applying an image on top of the dock's background. All file names are in SpringBoard's bundle.

### Dock Mask

The dock mask determines the shape of the dock. Anemone checks the following file names based on device:

* iPod touch 5 & iPhone 4 to 5S: ModernDockMask@2x.png (640x192 px)
* iPhone 6 -> 8: ModernDockMask-667h@2x.png (750x192 px)
* iPhone 6 -> 8 upscaled to iPhone 6+ -> 8+: ModernDockMask-736h@2x.png (828x192 px)
* iPhone 6+ -> 8+: ModernDockMask-736h@3x.png (1242x288 px)
* iPhone X/Xs: ModernDockMask-812h@3x.png (1063x280 px)
* iPhone Xr: ModernDockMask-896h@2x.png (780x204 px)
* iPhone Xs Max: ModernDockMask-896h@2x.png (1170x306 px)

* iPad 2 & iPad mini (1st gen) Portrait: ModernDockMask~ipad.png (768x124 px)
* iPad 2 & iPad mini (1st gen) Landscape: ModernDockMask-Landscape~ipad.png (1024x124 px)
* iPad 3 & higher Portrait (iOS 10 or lower): ModernDockMask@2x~ipad.png (1536x248 px)
* iPad 3 & higher Landscape (iOS 10 or lower): ModernDockMask-Landscape@2x~ipad.png (2048x248 px)

### Dock Overlay

The dock overlay is an image that's applied on top of the dock background. Anemone checks the following file names based on device:

* iPod touch 5 & iPhone 4 to 5S: ModernDockOverlay@2x.png (640x192 px)
* iPhone 6 -> 8: ModernDockOverlay-667h@2x.png (750x192 px)
* iPhone 6 -> 8 upscaled to iPhone 6+ -> 8+: ModernDockOverlay-736h@2x.png (828x192 px)
* iPhone 6+ -> 8+: ModernDockOverlay-736h@3x.png (1242x288 px)
* iPhone X/Xs: ModernDockOverlay-812h@3x.png (1063x280 px)
* iPhone Xr: ModernDockOverlay-896h@2x.png (780x204 px)
* iPhone Xs Max: ModernDockOverlay-896h@2x.png (1170x306 px)

* iPad 2 & iPad mini (1st gen) Portrait: ModernDockOverlay~ipad.png (768x124 px)
* iPad 2 & iPad mini (1st gen) Landscape: ModernDockOverlay-Landscape~ipad.png (1024x124 px)
* iPad 3 & higher Portrait (iOS 10 or lower): ModernDockOverlay@2x~ipad.png (1536x248 px)
* iPad 3 & higher Landscape (iOS 10 or lower): ModernDockOverlay-Landscape@2x~ipad.png (2048x248 px)

## Classic Mode

**Classic Mode is not available on Anemone 3**

Classic Mode is deprecated. Although it is still present to maintain compatibility with older themes, we don't recommend using it. New and updated themes should use Modern Mode. Docks achievable via Classic Mode can be converted to Modern Mode with a blank mask and with the image used as an overlay. **Newer versions of Anemone do this conversion automatically to run Classic Mode docks under Modern Mode, as Classic Mode has been removed.**