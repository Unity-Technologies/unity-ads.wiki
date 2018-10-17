/*
Title: (Legacy) Android integration guide
Description: A guide to integrating the UnityAds API for Android
Sort: 3
*/

**Note**: This legacy guide covers Unity Ads integration in C# using the ```UnityAds``` API, which is still fully supported. However, Unity recommends using the ```UnityMonetization``` API available in SDK versions 3.0+ to take advantage of advanced optimization features. For more information, [click here](https://unityads.unity3d.com/help/android/integration-guide-android). 

This guide will show you how to integrate Unity Ads into an Android Studio project, i.e. when developing native Android apps.

Download the latest Unity Ads [here][2].

Android video tutorial available on [YouTube][5] (6:57)

<!---
It's possible to "fake" an embedded video by using a screenshot that links to the video:
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/YOUTUBE_VIDEO_ID_HERE/0.jpg)](https://www.youtube.com/watch?v=YOUTUBE_VIDEO_ID_HERE)
-->

Example project can be found on [GitHub][3]

### Contents:  
- [Quickstart guide](#quickstart-guide)
  - [Using the Dashboard](#create-a-new-game-project-in-the-unity-ads-dashboard)
  - [Integration guide](#integrate-unity-ads-in-android-studio)
- [Advanced Guides](#unity-ads-android-advanced-guides)

# Quickstart guide

[![Integration Video (6m:57s)](https://img.youtube.com/vi/MNdJ0KWlYPw/0.jpg)](https://www.youtube.com/watch?v=MNdJ0KWlYPw)

### Create a Game Project in the Unity Ads Dashboard

Log into the [Unity Ads Dashboard][50] using your UDN account.
  - If you don't have a UDN account yet, sign up [here][52].

From the Dashboard, create a new game project.
 > NOTE: Leave the _"targets children under 13"_ option OFF unless your game is specifically designed for children in the USA. Games for all ages are not required to enable COPPA compliance.

Locate the (7-digit) **Game ID** by selecting your game project. You will use this number to activate Unity Ads.

Locate your *placement IDs* by selecting a game ID (iOS or Android), then clicking the **Placements** tab.
  Initially, each game ID has two placements:
  - `video` (default / skip video after 5 seconds)
  - `rewardedVideo` (no skip option)

Enable test mode *for each game ID* under the settings tab.
  > Apple/Play Store Game ID > Settings > Test mode: Force ON

### Integrate Unity Ads in Android Studio:

1. Download the [latest release][2] binaries from GitHub, specifically **unity-ads.aar**.
*  Create or open your existing Android project in Android Studio.
*  Add new module and import **unity-ads.aar**. Name the module "unity-ads" for example.
*  Open Module Settings for the app and add "unity-ads" module as a dependency.
*  Add the following imports to your java Activity file:
  * `import com.unity3d.ads.IUnityAdsListener;`
  * `import com.unity3d.ads.UnityAds;`
*  Add `implements IUnityAdsListener` to your class, and have Android Studio generate the required callback methods
*  Within the activity that implements `IUnityAdsListener`, initialize Unity Ads by calling `UnityAds.initialize(this, gameId, this)` where `gameId` is a String value set to the game ID of the Android platform, found under your project in the [Developer Dashboard][1].  
   _**Note:** Unity Ads is only initialized once. SDK 2.0 has a more robust network retry logic. So you can safely initialize even without network connectivity. The SDK will request ads when the network becomes available._
*  The following code will then show an ad for your _default_ placement:  
   `if (UnityAds.isReady()) { UnityAds.show(this); }`

Unity Ads SDK 2.0 takes activity argument in each show method invocation (`this` in the above example).

See [Unity Ads Android API reference][API ref] for more information on the API, e.g. showing ads for different placements and refer to [the example application][4] for an example on how to implement the Unity Ads SDK into your project.

### Integrating without Android Studio

If you can't use the AAR packages with your build system, we also provide the same resources in a ZIP file, **unity-ads.zip** in GitHub releases. You need to do three things to use Unity Ads successfully.

* Include **classes.jar** in your build.
* Manually merge manifest from **AndroidManifest.xml**. Make sure you include both `AdUnitActivity` and `AdUnitSoftwareActivity` activities. You also need to add `INTERNET` and `ACCESS_NETWORK_STATE` permissions.
* If you are using ProGuard, add all lines from **proguard.txt** to your ProGuard configuration.

## Unity Ads Android Advanced Guides

- [API Reference][API ref]
  - [Errors][Errors]
  - [Finish States][Finish States]
  - [Placement States][Placement States]
- [Mediation network guide][Mediation]
- [Server-to-Server callbacks][s2s]

For Additional questions, please contact us at **unityads-support@unity3d.com**

[1]:https://operate.dashboard.unity3d.com/
[2]:https://github.com/Unity-Technologies/unity-ads-android/releases
[3]:https://github.com/Unity-Technologies/unity-ads-android/tree/master/app
[4]:https://github.com/Unity-Technologies/unity-ads-android/blob/master/app/src/main/java/com/unity3d/ads/example/UnityAdsExample.java
[5]:https://www.youtube.com/watch?v=MNdJ0KWlYPw

[API ref]: https://github.com/Unity-Technologies/unity-ads-android/wiki/sdk_android_api_reference
[Errors]: https://github.com/Unity-Technologies/unity-ads-android/wiki/sdk_android_api_errors
[Finish States]: https://github.com/Unity-Technologies/unity-ads-android/wiki/sdk_android_api_finishstates
[Placement States]: https://github.com/Unity-Technologies/unity-ads-android/wiki/sdk_android_api_placementstates
[Mediation]: https://github.com/Unity-Technologies/unity-ads-android/wiki/sdk_metadata_mediation
[s2s]: https://unityads.unity3d.com/help/monetization/s2s-redeem-callbacks

<!--- Dashboards -->
[50]: https://operate.dashboard.unity3d.com/
[52]: https://id.unity.com
