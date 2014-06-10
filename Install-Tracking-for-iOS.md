To run a cost-per-install (CPI) campaign using the Unity Ads for iOS network, you need to implement an install tracking mechanism to register installs to your application with Applifier.

Applifier provides ready-made solutions for both client- and server-side install tracking and you should choose the one that suits you best. The recommended method is to use server-side install tracking, as it does not require an app update to be sent to the AppStore.

### Available Tracking Parameters
The Unity Ads SDK tracks the following parameters that can be used for install tracking:

- **advertisingTrackingId** – For iOS6.0 and newer devices, we collect Apple’s advertisingTrackingId and transfer and store it in MD5 form
- **MAC address** – We collect also the device’s MAC address, MD5 hashed (Note: after iOS7 mac addresses cannot be used to identify devices, only advertising tracking id can be used)

### Client-side Install Tracking
If you do not collect any tracking information server-side about your users, you can integrate the install tracking directly to your game. Before you can accomplish this, you need a game ID for your game that you can get from the [Applifier Admin Panel][3]. The game ID’s are available in the “Advertisers” > “Campaigns” view.

To integrate the install tracking, download the Unity Ads iOS SDK by clicking [here][4].

After you have downloaded the SDK, you can find the Unity Ads SDK for iOS framework in the directory `ios/build/Release-iphoneios`. Just drag and drop the `UnityAds.framework` to your Xcode project.

> Note: You also need to include `StoreKit.framework` to your project to compile the project. If you are targeting iOS 6, you also need to drag and drop the `AdSupport.framework` to your project as well.

The next step is to add the `UnityAds class` to your app delegate. Firstly, you need to include the necessary headers:

```objective-c
#import <UnityAds/UnityAds.h>
```
Then, to your `-application:didFinishLaunchingWithOptions: -method`, add the initialization code for Unity Ads by passing your Unity Ads gameId, and your root view controller:

```objective-c
[[UnityAds sharedInstance] startWithGameId:YOUR_GAME_ID_HERE andViewController:myViewController];
```

> Note: Replace the YOUR_GAME_ID_HERE section above with your Unity Ads game ID. You can find this in the [Applifier Admin Panel][3] under the section “Advertisers > Campaigns”.

That’s it, Unity Ads install tracking is now integrated to your game!

### Server-Side Install Tracking
Applifier provides server-side install tracking as well. This is described in [this document][5].

If you use a third-party install attribution service (such as HasOffers), please get in touch with us to see if it is supported, by emailing support@applifier.zendesk.com.

[1]: https://github.com/ylechelle/OpenUDID
[2]: http://code.google.com/p/odinmobile/wiki/ODIN1
[3]: http://my.applifier.com
[4]: https://github.com/Applifier/unity-ads-sdk
[5]: ./Server-to-Server-Install-Tracking-for-iOS