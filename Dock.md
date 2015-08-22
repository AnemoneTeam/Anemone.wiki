Anemone supports theming the dock on the Home Screen.

# iOS 7 & 8

ClassicDock is now built into Anemone and its settings are controllable via themes using the following keys in the theme's Info.plist.

### DockMode

This integer controls whether the dock is running in classic or modern mode. If it's set to 0, the dock runs in Classic Mode. If set to 1, the dock runs in Modern Mode. (Default: 1)

### DockReflections

This boolean controls whether the dock shows icon reflections underneath it. If set to true, icon reflections will be displayed. (Default: false)

### DockBlurReflections

Requires DockReflections to be enabled. This boolean controls whether a gaussian blur effect is applied to the dock's reflections. (Default: false)

### DockReflectionOffset

This float adjusts the vertical position of the reflections. Can be combined with SBDockReflectionHeight.png to adjust the reflection's size and position.

### DockBounceIconOnLaunch

This boolean controls whether the dock icons bounce when they're tapped and before the app starts loading. (Default: false)

Note: Some people may find this effect cool while others might think it's rather annoying.

## Running Indicators

Anemone supports showing running indicators in the dock. Simply place an image named SBDockRunningIndicator.png in the com.apple.springboard bundle.

## Modern Mode

Modern Mode works by applying a mask on the stock iOS 7 & 8 dock, and optionally allows applying an image on top of the dock's background. All file names are in SpringBoard's bundle.

### Dock Mask

The dock mask determines the shape of the dock. Anemone checks the following file names based on device:

* iPod touch 5 & iPhone 4 to 5S: ModernDockMask@2x.png
* iPhone 6: ModernDockMask-667h@2x.png
* iPhone 6 upscaled to iPhone 6+: ModernDockMask-736h@2x.png
* iPhone 6+: ModernDockMask-736h@3x.png

* iPad 2 & iPad mini (1st gen) Portrait: ModernDockMask~ipad.png
* iPad 2 & iPad mini (1st gen) Landscape: ModernDockMask-Landscape~ipad.png
* iPad 3 & higher Portrait: ModernDockMask@2x~ipad.png
* iPad 3 & higher Landscape: ModernDockMask-Landscape@2x~ipad.png

### Dock Overlay

The dock overlay is an image that's applied on top of the dock background. Anemone checks the following file names based on device:

* iPod touch 5 & iPhone 4 to 5S: ModernDockOverlay@2x.png
* iPhone 6: ModernDockOverlay-667h@2x.png
* iPhone 6 upscaled to iPhone 6+: ModernDockOverlay-736h@2x.png
* iPhone 6+: ModernDockOverlay-736h@3x.png

* iPad 2 & iPad mini (1st gen) Portrait: ModernDockOverlay~ipad.png
* iPad 2 & iPad mini (1st gen) Landscape: ModernDockOverlay-Landscape~ipad.png
* iPad 3 & higher Portrait: ModernDockOverlay@2x~ipad.png
* iPad 3 & higher Landscape: ModernDockOverlay-Landscape@2x~ipad.png

## Classic Mode

Classic Mode works by replacing the dock background entirely with an image. All file names are in SpringBoard's bundle. Anemone checks the following file names based on device:

* iPod touch 5 & iPhone 4 to 5S: SBDockBG@2x.png
* iPhone 6: SBDockBG-667h@2x.png
* iPhone 6 upscaled to iPhone 6+: SBDockBG-736h@2x.png
* iPhone 6+: SBDockBG-736h@3x.png

* iPad 2 & iPad mini (1st gen) Portrait: SBDockBG-Portrait~ipad.png
* iPad 2 & iPad mini (1st gen) Landscape: SBDockBG-Landscape~ipad.png
* iPad 3 & higher Portrait: SBDockBG-Portrait@2x~ipad.png
* iPad 3 & higher Landscape: SBDockBG-Landscape@2x~ipad.png

# iOS 5 & 6

SpringBoard checks the following images for the dock based on device, simply theme them with Anemone:
* iPod touch 3G & iPhone 3GS: SBDockBG.png
* iPhone 4 to 5: SBDockBG@2x.png
* iPad 1, 2 & iPad mini (1st gen) Portrait: SBDockBG-Portrait~ipad.png
* iPad 1, 2 & iPad mini (1st gen) Landscape: SBDockBG-Landscape~ipad.png
* iPad 3 & higher Portrait: SBDockBG-Portrait@2x~ipad.png
* iPad 3 & higher Landscape: SBDockBG-Landscape@2x~ipad.png