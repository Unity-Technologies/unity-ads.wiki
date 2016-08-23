/*
Title: Integration Guide for iOS
Description: A guide to integrating the Unity Ads SDK for iOS  
Sort: 12  
*/

> _**NOTICE:**_ We’ve launched the new [Unity Ads 2.0][1000]]!

Unity Ads is a monetization tool that allows you to display video ads to your users, earn money, and reward users with a virtual item. This document will guide you through the integration process.

An iOS quick-start guide and example project can be found here: https://github.com/Applifier/unity-ads-quickstart-ios

> Note: These instructions are meant for non-unity integrations, if you are using Unity please refer to [Unity Specific instructions here](./Integration-Guide-for-Unity-Asset-Store)

### Create a new Game ID
Log into the [Unity Ads Admin Panel][3] using an existing UDN account.

Create a new
iTunes application ID or the iTunes URL for your application. For example:

> #### https://itunes.apple.com/us/app/fatcat-rush/id457251993?mt=8
or
> #### 457251993

To register the game, go to the `Games` page from menu of the [Unity Ads Admin Panel][3] and click Add New Game.

After the game has been successfully added, it will show up in the games listing. Click on the game to access further options. Click 'Monetizing Settings' to open up the game’s integration details. On this page, you will find the Unity Ads gameId that you need to use when calling `startWithGameId`.

Here you may also change the options of the Ad Placements you want to have in your game. You can create additional placements with different settings for e.g. tracking purposes. Each placement's settings are individually adjustable.

### Integrating Unity Ads into your iOS Game

First Download the [Unity Ads SDK from GitHub][1], then:

1. Import (drag and drop) `UnityAds.framework` and `UnityAds.bundle` into your Xcode project
  from the root directory of your SDK folder

Important: Your project will needs to include the following frameworks

``AdSupport.framework``, ``AVFoundation.framework``, ``CFNetwork.framework``, ``CoreFoundation.framework``

``CoreMedia.framework``, ``CoreTelephony.framework``, ``StoreKit.framework``, ``SystemConfiguration.framework``

To add these frameworks:
- Select Project Settings > Build Phases
- Expand "Link Binary with Libraries" section
- For each framework, click "+", and add the framework to the Project

Should you have any problems integrating the product, please contact us at unityads-support@unity3d.com.


#### Initializing Unity Ads

First, add the UnityAds class to your App Delegate

In AppDelegate.h:
```objective-c
#import <UnityAds/UnityAds.h>
```

Then, Initialize Unity Ads by passing your Unity Ads gameId (created in the [Unity Ads Admin Panel][3]), and your root view controller.

```objective-c
// Initialize Unity Ads
UIViewController* vc = self.window.rootViewController;
[[UnityAds sharedInstance] startWithGameId:@"YOUR_GAME_ID_HERE" andViewController:vc];
```

> Note: Replace `YOUR_GAME_ID_HERE` above with your Unity Ads gameId.
> You can find this in the [Unity Ads Admin Panel][3] under the section ``“Publisher > Games”``.

#### Configuring your ViewController as a Delegate
Your ViewController needs to act as a delegate for Unity Ads. First, register your ViewController as the delegate.

```objective-c
[[UnityAds sharedInstance] setDelegate:self];
```

The delegate must implement the following method:

```objective-c
- (void)unityAdsVideoCompleted:(NSString *)rewardItemKey skipped:(BOOL)skipped
```

The above is called when the user has finished watching a video with Unity Ads. More on this below.


#### Showing Video Ads with Unity Ads
When you have initialized the Unity Ads SDK and added your ViewController as the Unity Ads delegate, you can start showing ads in your application. Prior to showing ads, you should always check if there is an ad available for the current user.

To see whether an ad can be shown, use the `(bool)canShow` method to check availability of ads and the `(bool)setZone` method to ensure that your placement ID is valid.

##### Using Ad Placement (Zones)

This functionality allows different configurations for different ads setup in the [Unity Ads Admin Panel][3]. Typical example would be a game that shows both: incentivized (watch video get 100 coins) and non-incentivized ads. Usually ad skipping is disabled for incentivized ads and enabled for non-incentivized ads.

The `zoneId` is defined in the [Unity Ads Admin Panel][3], under "Placements".


```objective-c
if ([[UnityAds sharedInstance] setZone:@"video"] && [[UnityAds sharedInstance]canShow]) {
  //placement is valid, and ads are available!
  [[UnityAds sharedInstance] show]; //Show an ad
}
```

When the ad view is closed, it will automatically remove itself from the ViewController. If you need to close the ad view from your code, you can call the `hide` method:

```objective-c
[[UnityAds sharedInstance] hide]
```

**Note:** The way this API works is that you either don't call `setZone` at all and use the default ad placement settings everywhere, or you explicitly call `setZone` always before calling `show`.

#### Rewarding the User

```
Note: Item key functionality is no longer supported.
It will be deprecated in a future SDK release.
```

Once the user has completed the video ad, the Unity Ads SDK will call the `-unityAdsVideoCompleted:rewardItemKey:skipped: delegate method`. At this point, you should reward the user with the virtual item that was promised to them.

> `unityAdsVideoCompleted:rewardItemKey:skipped:` has a boolean indicating whether user skipped the video or not. If user skips the video he/she _shouldn't_ get the reward.

> Also note: that the call to the `-unityAdsVideoCompleted:rewardItemKey:skipped: method`
> is not a guarantee of the Unity Ads adView being closed, for that, please use the
>  `-unityAdsWillHide: delegate method`.

#### Testing your Integration
To test your integration, you can run Unity Ads in test mode. This can be achieved by calling the setTestMode:(BOOL)testModeEnabled method of the UnityAds class prior to calling `startWithGameId`. Example:
```objective-c
[[UnityAds sharedInstance] setTestMode:YES];
[[UnityAds sharedInstance] setDebugMode:YES];

[[UnityAds sharedInstance] startWithGameId:@"YOUR_GAME_ID_HERE" andWithViewController:myViewController];
```

[1]: https://github.com/Applifier/unity-ads-sdk
[3]: https://dashboard.unityads.unity3d.com/
[1000]: https://github.com/Unity-Technologies/unity-ads-ios
