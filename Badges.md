Anemone supports theming badges on the home screen.

## Badge Backgrounds

### iOS 7 & 8

In the SpringBoard bundle (com.apple.springboard), Anemone checks for SBBadgeBG(@2x/@3x).png. If found, Anemone will load that image as the badge background instead of letting iOS render it as a solid red color. 

### iOS 5 & 6

SpringBoard loads badges from SBBadgeBG(@2x/@3x).png. Simply add this image to your theme to theme badges.

## Badge Labels

### iOS 7 & 8

To your Info.plist, add the key "BadgeSettings" (as a dictionary). You may then use the standard [Label Settings Keys](https://github.com/AnemoneTeam/Anemone/wiki/Label-Settings-Keys) to theme the badge labels.

### iOS 5 & 6

To be done.