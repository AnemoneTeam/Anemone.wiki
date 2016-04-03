**Note: This feature is currently in development and is only available in the builds on the fast ring repo.**

**Note: This feature is in development and subject to change.**

**Note: As of right now, this feature requires iOS 9 or higher, although it will be backported to iOS 8 in the near future.**

# HTML Loader

Anemone loads HTML wallpapers that are placed behind icons on the home screen. Wallpapers are view only and do not have user interaction.

Theme folders containing wallpapers may not contain Bundles/ IconBundles/ or Folders/. The wallpaper should be exclusive to its theme folder, although the folder itself may be bundled with other theme folders in the same theme package.

Anemone will load this from index.html in the theme's "AnemoneHTML" folder.

E.g. HTMLExample.theme/AnemoneHTML/index.html

All other assets can be placed in AnemoneHTML. 

Note: Without the use of javascript to call Anemone, the wallpaper will only be able to access files in AnemoneHTML.


# Javascript API

To be documented.

# Permissions Info.plist Options

To be documented.