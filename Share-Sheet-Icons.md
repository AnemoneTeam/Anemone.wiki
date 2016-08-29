Share Sheet icons may be themed using IconBundles functionality built into Anemone, just like Home Screen Icons.

For theming share sheet icons, you need 1 icon for each app/button, with a size of at least 180x180.

Simply place the icon at `IconBundles/<app bundle id or extension id>-large.png`. Anemone will automatically scale your icons for each device. There is no need to include multiple copies of share sheet screen icons for different devices.

**Examples:**

* Messages: com.apple.UIKit.activity.Message or com.apple.mobilesms
* Mail: com.apple.UIKit.activity.Mail or com.apple.mobilemail
* Notes: com.apple.mobilenotes.SharingExtension or com.apple.mobilenotes
* Twitter: com.apple.UIKit.activity.PostToTwitter
* Facebook: com.apple.UIKit.activity.PostToFacebook
* Flickr: com.apple.UIKit.activity.PostToFlickr
* Add to Notes: com.apple.mobilenotes.SharingExtension
* Copy: com.apple.UIKit.activity.CopyToPasteboard
* Assign to Contact: com.apple.UIKit.activity.AssignToContact
* Print: com.apple.UIKit.activity.Print
* More: com.apple.UIKit.activity.UserDefaults
* Add To Reading List: com.apple.UIKit.activity.AddToReadingList
* Save Image/Save Multiple: com.apple.UIKit.activity.SaveToCameraRoll
* Duplicate (Photos): PUActivityTypeDuplicate
* Slideshow (Photos): com.apple.Photos.activity.SlideShow
* Hide (Photos): PUActivityTypeHide
* Use as Wallpaper (Photos): PLActivityTypeUseAsWallpaper
* iCloud Photo Sharing: PLActivityTypeAlbumStream
* AirPlay (Photos): com.apple.Photos.actvity.AirPlay
* Add to Favorites (Safari): com.apple.mobilesafari.activity.addToFavorites
* Add Bookmark (Safari): com.apple.mobilesafari.activity.addBookmark
* Add to Home Screen (Safari): com.apple.mobilesafari.activity.addToHomeScreen
* Find on Page (Safari): com.apple.mobilesafari.activity.findOnPage
* Request Desktop (Safari): com.apple.mobilesafari.activity.requestDesktopSite
* Add to Shared Links (Safari): com.apple.mobilesafari.activity.addToSharedLinks
* Gift (App Store): SKUIActivityTypeGift
* Add to Wish List (App Store): SKUIActivityTypeWishlist


### 3rd Party Apps List:

#### Tweetbot (Requires Anemone 1.1-403 or higher)

* Copy Tweet: PTHTweetbotCopyTweetUIActivity 
* Open in Safari: PTHTweetbotOpenInBrowserUIActivity
* Copy Link: PTHTweetbotCopyLinkUIActivity
* (Currently Unknown): PTHTweetbotBookmarkerUIActivity