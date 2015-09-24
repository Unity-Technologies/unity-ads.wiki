## What are ad placements
Ad placements allows you to have better control on where and how your ads are shown in the game. 

With ad placements you can have different configuration for your ads depending on where in the game you are showing the ads.

The default placements that are created for your game are:

* default placement: Video ads, skipping enabled after 5 seconds
* Rewarded placement: Only videos, no-skipping allowed
* Picture only placement: For places where full video ad-experience would not fit.

## When should I use the different placements?

You can normally just simply show advertisements with just the default placements. And if you have no reason to do otherwise this is perfectly OK.

However if you wish to for example show rewarded videos, where a user gets a coin/gem/extra life for watching a video you can disable skipping for for this placement.


## How to select which placement to show?

You can use the placements that are created in the admin-interface inside your games code. The actual placements have to be designed by you, but to get an idea what possible placements to use, take a look at our example game (Space Ads):

https://github.com/Applifier/unity-ads/wiki/Downloads


## Code examples for Unity Ads package

Using different zones in Unity Ads inside Unity C# code is simple. Just add the zoneId in the call parameter
```
    Advertisement.Show("PLACEMENT ID");
```

If you want to use the default placement, you can omit (or pass null) the parameter
```
    Advertisement.Show();
```


## Code examples for native iOS
With native SDK integration you must either A) always use the default placement or B) remember to call setZone(""); before each show call

```
if ([[UnityAds sharedInstance] canShow]) {
    [[UnityAds sharedInstance] setZone:@"PLACEMENT ID"];
    [[UnityAds sharedInstance] show:....];
}
```
## Code examples for Android
With native SDK integration you must either A) always use the default placement or B) remember to call setZone(""); before each show call

```
if(UnityAds.canShow()){
    UnityAds.setZone("PLACEMENT ID");
    UnityAds.show(options);
}
```


