/*
Title: Intro to Ad Placements  
Sort: 60
*/

## What are ad placements
Ad placements allow you to have better control on where and how your ads are shown in the game.

The default placements for your game are:

* default placement: Skipping enabled after 5 seconds
* Rewarded placement: No skipping allowed

## When should I use the different placements?

You can use any placement to show monetized videos. By default, there are two placements:

- "video" (skip after 5 seconds)
- "rewardedVideo" (skip disabled - 30 second video)

If you wish to show rewarded ads - where a user gets a coin/gem/extra life for watching a video, we recommend using "rewardedVideo" to diable skipping.

You can create new placements and modify placement settings in the [Ads dashboard](https://dashboard.unityads.unity3d.com/), by selecting Project -> Game ID -> Settings

## How to select which placement to show?

You can use the placements by calling them from your game's code. You can also edit or create new placements in the [dashboard](https://dashboard.unityads.unity3d.com/).

It's up to you when to actually show the ads, but to get an idea about using different placements, take a look at our [guide to video ads](https://blogs.unity3d.com/2015/04/15/a-designers-guide-to-using-video-ads).

https://github.com/Applifier/unity-ads-demo


## Code examples for Unity Ads package and the Unity Services window -based integration

Using different placements in Unity Ads inside Unity C# code is simple. Just add the placement ID in the call parameter
```
    if(Advertisement.IsReady("PLACEMENT ID")) {
        Advertisement.Show("PLACEMENT ID");
    }
```

If you want to use the default placement, you can omit (or pass null) the parameter
```
    if(Advertisement.IsReady()) {
        Advertisement.Show();
    }
```

## Code examples for native iOS

```
if ([UnityAds isReady]) {
    [UnityAds show:self placementId:@"rewardedVideo"];
}
```
## Code examples for Android

```
if (UnityAds.isReady()) {
    UnityAds.show(this, "rewardedVideo");
}
```
[1000]: https://blogs.unity3d.com/2016/08/22/unity-ads-platform-update-integration-tutorials/
