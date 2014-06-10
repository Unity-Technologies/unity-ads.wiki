Unity Ads is a monetization tool that allows you to display video trailers of other games to your users, earn money with each view, and reward users with a virtual item. To monetize your users with Unity Ads, the product must be integrated into your game. This document will guide you through that process.

Unity Ads Integration consists of the following parts:

- Integrating Unity Ads to your iOS game
- Configuring Unity Ads on the [Unity Ads admin panel][2]

### Integrating Unity Ads to your iOS Game

> ##### Note: If you haven’t done so already, download the Unity Ads iOS SDK by clicking [here][1].

The process of integrating Unity Ads to your iOS game is fairly straightforward and does not require heavy integration. The process of using Unity Ads in your applications is described below in outlined steps:

- Import (drag and drop) ``UnityAds.framework`` to your project, you can find the framework in `ios/build/Release-iphoneos` 
- `Import UnityAds.bundle` to your project, you can find the bundle in `ios/build/Release-iphoneos`
- Initialize the SDK with your Unity Ads gameId
- Verify that there are campaigns available to the user
- Show Unity Ads to user
- When the user interacts with the offer, Unity Ads shows an video to the user
- Wait for the user to complete watching the video, and reward the item to the user

> Note: 
> You also need to include ``StoreKit.framework`` to your project to compile the project. 
> If you are targeting iOS 6, you also need to drag and drop the `AdSupport.framework` to your project as well.
>

The actual code-level integration is described in the sections below. Should you have any problems integrating the product, log a ticket with us by emailing support@applifier.zendesk.com.


#### Initializing UnityAds in your App Delegate
The first step is to add the UnityAds class to your app delegate. Firstly, you need to include the necessary headers:

```objective-c
#import <UnityAds/UnityAds.h>
```

Then, to your `-application:didFinishLaunchingWithOptions: -method`, add the initialization code for Unity Ads by passing your Unity Ads gameId, and your root view controller.

```objective-c
// TEST MODE: Do not use in production apps
[[UnityAds sharedInstance] setDebugMode:YES];
[[UnityAds sharedInstance] setTestMode:YES];

// Initialize Unity Ads
[[UnityAds sharedInstance] startWithGameId:"YOUR_GAME_ID_HERE" andViewController:myViewController];
```

> 
> Note: Replace the YOUR_GAME_ID_HERE section above with your Unity Ads gameId. 
> You can find this in the [Unity Ads Admin Panel][2] under the section ``“Publisher > Games”``.
> 

If for some reason you cannot pass the view controller to Unity Ads at the time whenit is initialised, you can init Unity Ads with just calling ``startWithGameId``, without the view controller. 

Example:

```objective-c
[[UnityAds sharedInstance] startWithGameId:"YOUR_GAME_ID_HERE"];
```

Then you need to, before using Unity Ads, pass the view controller via the ``setViewController`` method:

```objective-c
- (void)setViewController:(UIViewController *)viewController showImmediatelyInNewController:(BOOL)applyAds;
```
Example:

```objective-c
[[UnityAds sharedInstance] startWithGameId:16];

// Other initialisation code
// ...

// Add the view controller
[[UnityAds sharedInstance] setViewController:myViewController showImmediatelyInNewController:NO];
```

#### Configuring your ViewController as a Delegate
Your ViewController needs to act as a delegate for UnityAds. First, you must register your ViewController as the delegate with:

```objective-c
[[UnityAds sharedInstance] setDelegate:self];
```

The delegate must implement the following method at minimum:

```objective-c
- (void)unityAdsVideoCompleted:(UnityAds *)unityAds rewardItemKey:(NSString *)rewardItemKey skipped:(BOOL)skipped
```

This delegate method is called when the user has completed watching a video with Unity Ads, and they should be granted the virtual item offered as a reward if `skipped` is `false`.

A full list of delegate methods are available in the document [Unity Ads iOS SDK Reference](./iOS-SDK-Reference).

#### Showing Video Ads with Unity Ads
When you have initialized the Unity Ads SDK, and have added your ViewController as the Unity Ads delegate, you can now show ads in your application. Prior to showing ads, however, you should always check if there is an ad available for the current user. You can do this using the `canShowAds` method of the `UnityAds class`.

```objective-c
if ([[UnityAds sharedInstance] canShowAds])
{
    // Show an offer somewhere in the game UI
}
```

When you have checked that there is inventory for the user, you can show an offer to the user – for example show a button advertising free items. This part needs to be designed by you, to match the game user experience best. When the user interacts with your offer element, you can launch the Unity Ads offer screen by calling the `show method`:

```objective-c
[[UnityAds sharedInstance] show]
```

When the ad view is closed, it will automatically remove itself from the ViewController. If you need to close the ad view from your code, you can call the `hide method`:

```objective-c
[[UnityAds sharedInstance] hide]
```

#### Disabling Unity Ads Offer Screen
If you want Unity Ads to skip the offer screen and start showing the ad immediately you can give the following parameter to the `show method`.

```objective-c
[[UnityAds sharedInstance] show:@{kUnityAdsOptionNoOfferscreenKey:@true}];
```
The default value for this is `false`, but in future `true`.

> It is highly recommended to disable the offer screen, because it will increase earnings.

#### Unlock Unity Ads Video Orientation
If you want Unity Ads to rotate the video according to device’s current orientation you can give the following parameter to the `show method`.

```objective-c
[[UnityAds sharedInstance] show:@{kUnityAdsOptionVideoUsesDeviceOrientation:@true}];
```
The default value for this is `false`.

#### Muting trailer sounds by default
If you want Unity Ads to mute the video sounds by default you can give the following parameter to the `show method`.

```objective-c
[[UnityAds sharedInstance] show:@{kUnityAdsOptionMuteVideoSounds:@true}];
```
The default value for this is `false`.


#### Preventing Unity Ads using animations
For integrations without the offer screen it is recommended to also disable the animations between different screens. This can be done by giving the following option to the `show method`.

```objective-c
[[UnityAds sharedInstance] show:@{kUnityAdsOptionOpenAnimatedKey:@false}];
```
The default value for this is `true`.

#### Signaling player SID for Unity Ads
The game can pass a offer or user ID (a string to uniquely identify the offer or the user) to Unity Ads which is later on returned with in the video complete callback. This is given as follows to the `show method`.

```objective-c
[[UnityAds sharedInstance] show:@{kUnityAdsOptionGamerSIDKey:@"offer_1234"}];
```
> This SID is also sent to Unity Ads servers.

#### Rewarding the User
Once the user has completed the video ad, the Unity Ads SDK will call the `-unityAdsVideoCompleted:rewardItemKey:skipped: delegate method`. At this point, you should reward the user with the virtual item that was promised to them. This delegate method passes you the item key of the reward item as a parameter. See section titled “About Item Keys” below to read more about item keys.

> `unityAdsVideoCompleted:rewardItemKey:skipped:` now has a boolean indicating whether user skipped the video or not. If user skips the video he/she _shouldn't_ get the reward, but that is up to developer.

> Also note: that the call to the `-unityAdsVideoCompleted:rewardItemKey:skipped: method` 
> is not a guarantee of the Unity Ads adView being closed, for that, please use the
>  `-unityAdsWillHide: delegate method`.

#### About Item Keys
Item keys are a way to differentiate between different rewards in your game. As the redeeming of the virtual items is done inside your game code, you need a way to change the reward item without updating your game. Therefore, the Unity Ads SDK allows you to configure an item key on the [Unity Ads Admin Panel][2] that will be passed to your code. It is recommended that you add as many reward items as possible to your code, and differentiate between them with different item keys. This allows you to change the item without changing your code.

Example of multiple items

```objective-c

- (void)unityAdsVideoCompleted:(UnityAds *)unityAds rewardItemKey:(NSString *)rewardItemKey skipped:(BOOL)skipped
{
   NSLog(@"unityAdsVideoCompleted:rewardItemKey:skipped: -- key: %@", rewardItemKey);
   if([rewardItemKey isEqualToString:@"item_armor"]) {
      [self awardUserWithArmor]
   } else if([rewardItemKey isEqualToString:@"gold_50k"]) {
      [self awardUserWithGold50]
   } else if([rewardItemKey isEqualToString:@"gold_100k"]) {
      [self awardUserWithGold100]
   }
}
```

#### Using Multiple Reward Items
> Note: Multiple item support is available in SDK version 1.0.3 or newer.

To create a more flexible incentivization for the users, the Unity Ads SDK allows you to configure multiple reward items in the [Unity Ads Admin Panel][2], so your integration can at run-time decide which reward item should be used. This feature is useful is you’re for example providing a free boost in your game, and there are multiple boosts available that you want the user to be able to pick from.

Each integration needs to define a default reward item in the Admin Panel, which will be used if you do not explicitly choose a reward item in your client-side code.

You can change the reward item to be shown to the user by calling the - `(BOOL)setRewardItemKey:(NSString *)rewardItemKey; method` of the UnityAds instance.

Example:
```objective-c
-(void) showToUser
{

   // Get the reward item key the user selected in our game's offer menu
   NSString* reward = [myGameUI getRewardItemElement];
   // Tell Unity Ads to use this reward
   /* Note: The Unity Ads UI is already inited in the background, and this call will cause it to change
      to show the new reward item and if you show the Unity Ads view _immediately_ after calling this,
      there may be some flickering, so make sure to call setRewardItemKey as soon as possible in your code */
   [[UnityAds sharedInstance] setRewardItemKey:reward];
   // Show Unity Ads
   [[UnityAds sharedInstance] show];

   /* Now when the user completes the video, the itemKey passed
      to the unityAdsVideoCompleted:rewardItemKey:skipped: delegate method
      will be the one set in this method using the
      setRewardItemKey method
    */

}
```

You can query the currently set reward item using the `- (NSString *)getCurrentRewardItemKey; method`. All available reward items can be queried using the `- (NSArray *)getRewardItemKeys; method` which returns an `NSArray*` of the item keys. You can query the item details `(name, picture)` using the - `(NSDictionary *)getRewardItemDetailsWithKey:(NSString *)rewardItemKey; method`. This method returns an `NSDictionary*` object that contains two keys that have the following values:
```objective-c
Key kUnityAdsRewardItemPictureKey // contains the URL to the picture as a value
Key kUnityAdsRewardItemNameKey // contains the human readable name (e.g. “100 Coins!”) as a value
```
Example:
```objective-c
NSArray* items = [[UnityAds sharedInstance] getRewardItemKeys];
for (id itemKey in items) {
  NSDictionary* itemDetails = [[UnityAds] sharedInstance] getRewardItemDetailsWithKey:itemKey];
  NSLog(@"Item %@: Picture: %@, Name: %@",
         itemKey,
         [itemDetails objectForKey:kUnityAdsRewardItemPictureKey]
         [itemDetails objectForKey:kUnityAdsRewardItemNameKey]);
}
```
The full reward item method reference can be found in the [Unity Ads iOS SDK reference](./iOS-SDK-Reference).

#### Using Ad-placement
> New Feature

This functionality allows different configurations for different ads setup in the [Unity Ads admin panel][2]. Typical example would be a game that shows both: incentivized (watch video get 100 coins) and non-incentivized ads. Usually ad skipping is disabled for incentivized ads and enabled for non-incentivized ads.

Two new methods have been added to the SDK to allow the game developer to have multiple different options for ads they show on their game.

```objective-c
- (BOOL)setZone:(NSString *)zoneId 
- (BOOL)setZone:(NSString *)zoneId withRewardItem:(NSString *)rewardItemKey 
```

You should call `setZone` just before calling `show`.

The `zoneId` is defined in the [Unity Ads Admin Panel][2] when defining an Ad-placement.
The `rewardItemKey` is defined in the [Unity Ads Admin Panel][2] when defining a reward item.

The method reference can also be found in the [Unity Ads iOS SDK reference](./iOS-SDK-Reference).

#### Testing your Integration
To test your integration, you can run Unity Ads in test mode. This can be achieved by calling the setTestMode:(BOOL)testModeEnabled method of the UnityAds class prior to calling `startWithGameId`. Example:
```objective-c
[[UnityAds sharedInstance] setTestMode:YES]
[[UnityAds sharedInstance] startWithGameId:"YOUR_GAME_ID_HERE" andWithViewController:myViewController];
```
### Configuring Unity Ads on the Unity Ads Admin Panel
To configure Unity Ads for your iOS game, log into the [Unity Ads admin panel][2] at https://my.applifier.com/.

#### Adding Your Game
First, you need to register your game in the [Unity Ads admin panel][2]. For this, you need the iTunes application ID for your application. This can be found, amongst other things, in the iTunes URL for your game. For example, if your game iTunes URL is:

> #### https://itunes.apple.com/us/app/fatcat-rush/id457251993?mt=8

Your iTunes application ID is:
> #### https://itunes.apple.com/us/app/fatcat-rush/id457251993?mt=8 -> 457251993

To register the game, click on the `Games menu` item on the left hand side of the [Unity Ads admin panel][2], under the Publisher section.

In the `Games menu`, you can add a new application by clicking the `Add new application` button.

After the game has been successfully added, it will show up in the `“All Games – Overview”` list. Scroll down to the game and click the Edit button for this game. This will open up the game’s integration details. On this page, you will find the Unity Ads gameId that you need to use when calling `startWithGameId`.

On the bottom of this page you can find the integration settings for the reward item that need to be filled out. These are:

- Item name – The display name of this item, will be shown to the user
- Item key – The key to identify this specific item, will not be shown anywhere, just used in code
- Item picture – The picture of this reward item, a 62×62 image.

When you have entered these details, click `Save` to save the settings.

[1]: https://github.com/Applifier/unity-ads-sdk
[2]: https://my.applifier.com/