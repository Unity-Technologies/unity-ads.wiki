/*
Title: Dashboard Settings & Placements
Sort: 60
*/

## What are video placements?

Placements are a setting in the [dashboard](https://dashboard.unityads.unity3d.com) that let you control how your videos are shown.

<!--- Insert dashboard screenshots -->

Newly created game projects will include two two placements:

- "video" (skip after 5 seconds)
- "rewardedVideo" (skip disabled - 30 second video)

> Note: When showing rewarded ads (where users opt-in to watch a video), we recommend using the "rewardedVideo" placement to diable skipping.

You can create new placements and modify placement settings in the [Ads dashboard](https://dashboard.unityads.unity3d.com/), by selecting **Project** -> **Game ID** -> **Settings**

> Placements can be used to gain insights into how users are watching videos. We recommend using a different placement for each way that users interact with your video ads.

## Select a placement in code

If no placement is selected, the game ID's default placement will be selected, for example:

```
	//show a video with the default placement
    if(Advertisement.IsReady()) {
        Advertisement.Show();
    }
```

You can select specific placements by including the placement string as a perameter when calling Show().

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

It's up to you when to actually show the ads, but to get an idea about using different placements, take a look at our [guide to video ads](https://blogs.unity3d.com/2015/04/15/a-designers-guide-to-using-video-ads).
