/*
Title: Dashboard Settings & Placements
Sort: 60
*/

## Video Placements

Placements are a setting [dashboard](https://dashboard.unityads.unity3d.com) that let you control how your videos are shown.

<!--- Insert dashboard screenshots -->

You can use any placement to show monetized videos. By default, there are two placements:

- "video" (skip after 5 seconds)
- "rewardedVideo" (skip disabled - 30 second video)

When showing rewarded ads (where users opt-in to watch a video), we recommend using the "rewardedVideo" placement to diable skipping.

You can create new placements and modify placement settings in the [Ads dashboard](https://dashboard.unityads.unity3d.com/), by selecting **Project** -> **Game ID** -> **Settings**

## Select a placement

You can select the placements by including the placement string as a perameter when calling Show().

This is the same in C#, Obj-C, Swift, & Java:

### Unity (C#)

```
	//show a video with the "rewardedVideo" placement
    if(Advertisement.IsReady("rewardedVideo")) {
        Advertisement.Show("rewardedVideo");
    }
```

### iOS (Obj-C)

```
	if ([UnityAds isReady]) {
	    [UnityAds show:self placementId:@"rewardedVideo"];
	}
```

### Android (Java)

```
	if (UnityAds.isReady()) {
	    UnityAds.show(this, "rewardedVideo");
	}
```

If no placement is selected, the game ID's *default* placement will be selected. The default can be changed in the [Ads dashboard](https://dashboard.unityads.unity3d.com).

```
	//show a video with the default placement
    if(Advertisement.IsReady()) {
        Advertisement.Show();
    }
```

It's up to you when to actually show the ads, but to get an idea about using different placements, take a look at our [guide to video ads](https://blogs.unity3d.com/2015/04/15/a-designers-guide-to-using-video-ads).
