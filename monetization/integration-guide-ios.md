/*
Title: Integration Guide for iOS
Description: A guide to integrating the Unity Ads SDK for iOS  
Sort: 12  
*/* *

# Unity Ads Integration Guide for iOS

This is a guide will show you how to integrate Unity Ads into a native iOS project in Objective-C or Swift.

Video tutorials available here
  - ObjC: [YouTube][62] (5:41)
  - Swift: [YouTube][63] (6:34)

<<<<<<< HEAD
> Note: These instructions are meant for non-unity integrations, if you are using Unity please refer to [Unity Specific instructions here](./integration-guide-unity)
=======
<!---
It's possible to "fake" an embedded video by using a screenshot that links to the video:
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/YOUTUBE_VIDEO_ID_HERE/0.jpg)](https://www.youtube.com/watch?v=YOUTUBE_VIDEO_ID_HERE)
-->
>>>>>>> revisions

 Example projects can be found on [GitHub][70].

### Contents:  
- [Quickstart guide](#unity-ads-quickstart-guide-for-ios)
  - [Using the Dashboard](#create-a-game-project-in-the-unity-ads-dashboard)
  - [Integration guides](#integrate-unity-ads-in-swift)
    - [Swift](#integrate-unity-ads-in-swift)
    - [Objective-C](#integrate-unity-ads-in-objective-c)
- [Advanced Guides](#unity-ads-ios-advanced-guides)

[//]: (comments)

----



# Unity Ads Quickstart Guide for iOS
### Create a Game Project in the Unity Ads Dashboard

1. Log into the [Unity Ads Dashboard][50] using your UDN account.
  - If you don't have a UDN account yet, sign up [here][52].

2. From the Dashboard, create a new game project.
 > NOTE: Leave the _"targets children under 13"_ option OFF unless your game is _specifically_ designed for children. Games for all ages are not required to enable [COPPA compliance][100].

3. Locate the (7-digit) **Game ID** by selecting your game project. You will use this number to activate Unity Ads.

4. Locate your *placement IDs* by selecting a game ID (iOS or Android), then clicking the **Placements** tab.
  Initially, each game ID has two placements:
  - `video` (default / skip video after 5 seconds)
  - `rewardedVideo` (no skip option)

5. Enable test mode *for each game ID* under the settings tab.
  > Apple Store > Settings > Test mode: Force ON


### Integrate Unity Ads in Swift
> Scroll down for Objective-C
#### Import Unity Ads

1. [download the latest Unity Ads Framework][31].

2. Drag-and-drop the Framework into your project, and copy it.

<!--- ADD IMAGE OF PROJECT SETTINGS -->

3. In your ViewController, import Unity Ads and set the Unity Ads delegate:

```Swift
import UnityAds

class GameViewController: UIViewController, UnityAdsDelegate {
```

4. Add the UnityAds callbacks to the UnityAdsDelegate:
  -  _unityAdsReady_
  - _unityAdsDidStart_
  - _unityAdsDidError_
  - _unityAdsDidFinish_

```Swift
func unityAdsReady(_ placementId: String) { }

func unityAdsDidStart(_ placementId: String) { }

func unityAdsDidError(_ error: UnityAdsError, withMessage message: String) { }

func unityAdsDidFinish(_ placementId: String, with state: UnityAdsFinishState) { }
```
:white_check_mark: At this point, the project should compile.

#### Initialize Unity Ads & show a video

Initialize the SDK with `UnityAds.initialize()`.

Enter your **7-digit Game ID** from the dashboard, and enter **self** for the UnityAdsDelegate:

```Swift
override func viewDidLoad() {
  super.viewDidLoad()
  UnityAds.initialize("1003843", delegate: self)
}
```

Check that a video is ready, then show a video using a valid placement ID:

```swift
let placement = "rewardedVideo"
if (UnityAds.isReady(placement)) {
  //a video is ready & placement is valid
  UnityAds.show(self, placementId: placement)
}
```
At this point, you should be able to watch video ads in your game.

#### Reward the player for watching an ad

To maximize revenue with Unity Ads, it's important to reward your players in-game for watching an ad. Common rewards include:

- Free in-game currency
- A performance boost for a few minutes
- An opportunity to continue after a game over
- In-game item or unlocks

Use the `unityAdsDidFinish()` callback method to check that the video was not skipped, then reward your player:

```swift
func unityAdsDidFinish(_ placementId: String, with state: UnityAdsFinishState) {
  if state != .skipped{
    //Add code to reward the player here
  }
}
```

### Integrate Unity Ads in Objective-C
#### Import Unity Ads

1. [download the latest Unity Ads Framework][31].

2. Drag-and-drop the Framework into your project, and copy it.

3. In your ViewController header (.h), import Unity Ads and set the Unity Ads delegate:

```
#import "UnityAds/UnityAds.h"

@interface ViewController : UIViewController<UnityAdsDelegate>
```

4. In your Viewcontroller implementation (.m), add the following _@required_ methods:

```
- (void)unityAdsReady:(NSString *)placementId{
}

- (void)unityAdsDidError:(UnityAdsError)error withMessage:(NSString *)message{
}

- (void)unityAdsDidStart:(NSString *)placementId{
}

- (void)unityAdsDidFinish:(NSString *)placementId withFinishState:(UnityAdsFinishState)state{
}
```

:white_check_mark: At this point, the project should compile.

#### Initialize Unity Ads and show a video

Initialize the SDK with `UnityAds.initialize()`:

 > NOTE: Enter your _7-digit Game ID_ as a string.

```Swift
- (void)viewDidLoad {
  [super viewDidLoad];
  [UnityAds initialize:@"1088169" delegate:self];
}
```

> NOTE: Initialization can take 10 seconds or more, so initialize UnityAds early in your game's lifecycle

Check that a video is ready, then show a video using an existing placement ID from the dashboard:

```
if ([UnityAds isReady:@"rewardedVideo"]) {
  [UnityAds show:self placementId:@"rewardedVideo"];
}
```
:white_check_mark: At this point, you should be able to watch video ads in your game.

#### Reward the player for watching an ad

To maximize revenue with Unity Ads, it's important to reward your players for watching an ad. Common rewards include:

- Free in-game currency
- A performance boost for a few minutes
- An opportunity to continue after a game over
- In-game item or level unlocks

To reward a player, use the `unityAdsDidFinish()` callback method, and check that the video was not skipped:

```
func unityAdsDidFinish(_ placementId: String, with state: UnityAdsFinishState) {
  if state != .skipped{
    //reward the player!
  }
}
```

At this point, you should be able to show videos and reward the player.

----
## Unity Ads iOS Advanced Guides

- [API Reference][API ref]
  - [Errors][Errors]
  - [Finish States][Finish States]
  - [Placement States][Placement States]
- [Mediation network guide][Mediation]
- [Server-to-Server callbacks][s2s]

For Additional questions, please contact us at **unityads-support@unity3d.com**

<!--- Internal links -->

[10]: optimize-ad-revenue
[12]: placements


<!--- SDK 2.0 download links -->
[31]: https://github.com/Unity-Technologies/unity-ads-ios

<!--- Dashboards -->
[50]: https://dashboard.unityads.unity3d.com
[52]: https://id.unity.com

<!--- Internal Docs -->
[62]: https://www.youtube.com/watch?v=T6VIC5E_Wt0&p=OBJECTIVEC
[63]: https://www.youtube.com/watch?v=Dhxivc9wWZ8&p=SWIFT

[70]: https://github.com/Unity-Technologies/unity-ads-ios/tree/master/UnityAdsExample

[API ref]: https://github.com/Unity-Technologies/unity-ads-ios/wiki/sdk_ios_api_reference
[Errors]: https://github.com/Unity-Technologies/unity-ads-ios/wiki/sdk_ios_api_errors
[Finish States]: https://github.com/Unity-Technologies/unity-ads-ios/wiki/sdk_ios_api_finishstates
[Placement States]: https://github.com/Unity-Technologies/unity-ads-ios/wiki/sdk_ios_api_placementstates
[Mediation]: https://github.com/Unity-Technologies/unity-ads-ios/wiki/sdk_metadata_mediation
[s2s]: https://github.com/Unity-Technologies/unity-ads-ios/wiki/sdk_metadata_s2s_callbacks
