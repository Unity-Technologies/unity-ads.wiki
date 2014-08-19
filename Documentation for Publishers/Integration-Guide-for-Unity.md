####NOTE: THIS METHOD FOR INTEGRATION IS DEPRECATED AND WILL BE REMOVED IN THE FUTURE. PLEASE USE UNITY ADS ASSET STORE PACKAGE INSTEAD. [INSTRUCTIONS FOR ASSET STORE PACKAGE](Integration-Guide-for-Unity-Asset-Store)

Unity Ads is a monetization tool that allows you to display video trailers of other games to your users, earn money with each view, and reward users with a virtual item. To monetize your users with Unity Ads, the product must be integrated into your game. This document will guide you through that process.

Unity Ads Integration consists of the following parts:
- Integrating Unity Ads to your Unity3D game
- Configuring Unity Ads on the [Unity Ads Admin Panel][2]

### Integrating Unity Ads to your Unity3D game
> Note: If you have not done so already, download the [Unity Ads SDK from GitHub][1].

#### Add the Unity Ads UnityPackage
The SDK download contains the `UnityAds.unitypackage` file that enables Unity Ads for Unity. Import this file to your Unity3D project via `Assets > Import Package > Custom Package...` and navigate to the SDK’s folder for `UnityAds.unitypackage`

After you’ve imported the unitypackage, the `UnityAds.prefab` should show up in your assets folder. Drag this to your scene’s hierarchy, and click on the instance in the hierarchy to bring up the inspector for this object.

![](http://docs-uploads.applifier.com/wp-content/uploads/2014/06/UnityAds_prefab-e1402474386404.png)

In the inspector, fill in your Game ID which is available on the Unity Ads Admin Panel at http://my.applifier.com. The other options in the inspector are:

- Debug Mode Enabled – Turns the debug mode on in the Unity Ads SDK which makes it very verbose, and can help you in the case you run into issues integrating the SDK
- Test Mode Enabled – Turns on the test mode which always returns campaigns for the current user. Note: **Remember to turn test mode off before you release your game/app**
- Open Animated – Brings up the Unity Ads offer screen in an animated fashion
- No Offerscreen – Using this option causes Unity Ads to automatically start playing the first available ad when Unity Ads is requested to be shown, skipping the offer screen that displays the reward item to the user and allows them to pick the video they want to watch. Useful when you want to create the offer UX yourself.

#### Using Unity Ads in your Unity3D Game
> Note: Once the Unity Ads SDK is configured in your game, you can now start using it from your scripts. Currently support is provided only for C# scripts.

Once the SDK is properly configured in your game, it will automatically check for ad inventory on startup. What you need to do is to create the proper delegates in a script to get notified of events in the Unity Ads SDK. These events notify you for example when campaigns have been loaded from the server and Unity Ads is ready to be shown to the user.

The two most important delegate functions are:

- `UnityAdsCampaignsAvailable();` – This delegate is called when Unity Ads has succesfully loaded campaigns for the current user. Prior to receiving this call, it’s not advised to show the user anything pertaining to offers.
- `UnityAdsVideoCompleted(string rewardItemKey);` – This delegate is called when the user has completed watching a video on Unity Ads, and should be rewarded an item. The `rewardItemKey` passed as a parameter is the key for the reward item that you should grant, that has been configured in the [Unity Ads Admin Panel][2].

The delegate methods can be registered via the `UnityAds.setVideoCompletedDelegate` and `UnityAds.setCampaignsAvailableDelegate methods`.

Full list of delegate methods is available at the end of this document.

#### Showing Unity Ads
When you’ve received information that there are ads available, you can then show Unity Ads to the user at the time of your choosing by calling `UnityAds.show()`. Prior to calling this, it’s always recommended that you check that everything is in order for Unity Ads to be shown using the `canShow` and `canShowAds methods`. This is especially useful if you allow the user to watch multiple videos in one session.

Example:
```csharp
if(UnityAds.canShowAds() && UnityAds.canShow()) {
   UnityAds.show();
}
```

#### Delegate Reference
Setting of these delegates is via the `UnityAds class`.

|Delegate|Register function|Description|
|--------|-----------------|-----------|
|`UnityAdsCampaignsAvailable();`|`setCampaignsAvailableDelegate`|Called when Unity Ads has successfully loaded campaigns for the current user|
|`UnityAdsCampaignsFetchFailed();`|`setCampaignsFetchFailedDelegate`|Called when Unity Ads was unable to load campaigns for the current user. Reasons could be missing network connectivity, or no inventory available for example.|
|`UnityAdsShow();`|`setShowDelegate`|Called when the Unity Ads offer screen is shown to the user.|
|`UnityAdsHide();`|`setHideDelegate`|Called when the Unity Ads offer screen is closed by the user.|
|`UnityAdsVideoStarted();`|`setVideoStartedDelegate`|Called when the user initiates video playback on the Unity Ads offer view.|
|`UnityAdsVideoCompleted(string rewardKey, bool skipped);`|`setVideoCompletedDelegate`|Called when the user completes watching a video. At this point, the user should be reward with the item that was advertised to the user. The parameter denotes the item key that the user has been shown. This is configured on the [Unity Ads Admin Panel][2].|

[1]: https://github.com/Applifier/unity-ads-sdk
[2]: https://my.applifier.com/
