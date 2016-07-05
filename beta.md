/*  
Title: Unity Ads SDK 2.0 BETA  
Sort: 3  
*/

We’ve launched the new Unity Ads SDK 2.0 BETA release! And with it, comes [brand ads][1] that offer a new way to boost your eCPMs. Now you can get access to a whole new network of advertisers competing for space in your game, and paying top dollar.

Please see the [brand ads signup page][1] for more details.

## Unity Engine

We are currently working to add support for the Unity Ads SDK 2.0 in Unity.

[Signup][1] to be notified when it becomes available.

### Unity Integration Guide

The Unity Ads 2.0 SDK plugin supports the existing Unity Ads 1.x plugin API. To upgrade to the 2.0 SDK plugin, follow the steps below to disable the built in Unity Ads service, or remove any previously imported Unity Ads assets.

> **Please note:** the Unity Ads 2.0 SDK plugin for Unity supports Unity 5.0.1 and later. If you are using Unity 4.x, you will either need to upgrade your version of Unity to use the Unity Ads 2.0 SDK plugin, or continue using the [legacy plugin][2].

**Step 1:** Disable the Ads service (or remove previously imported Unity Ads plugin).

* Disabling the Ads Service in Unity 5.2 or later:

  1. Select **Window > Services** from the menu to view the Services window.
  1. Select the Ads service to view settings for Unity Ads.
  1. Select the toggle switch to turn the Ads service OFF.


* Removing a previously imported Unity Ads plugin:

  * Automatically remove the plugin using the [Package Uninstaller][3],
  * or manually remove the following assets from your project:
    * /Assets/Plugins/Android/unityads/*
    * /Assets/Plugins/iOS/UnityAds.framework
    * /Assets/Plugins/iOS/UnityAds.bundle
    * /Assets/Plugins/iOS/UnityAdsUnityWrapper.h
    * /Assets/Plugins/iOS/UnityAdsUnityWrapper.mm
    * /Assets/Standard Assets/Editor/UnityAds/*
    * /Assets/Standard Assets/UnityAds/*

**Step 2:** Download and import the [Unity Ads 2.0 SDK plugin][4].

**Step 3:** If you were previously using the Ads service, add a script to initialize Unity Ads when your game loads. The initialization API is the same as in the previous version of the Unity Ads API.

1. Open the scene that loads first in your game.
1. Create a new GameObject in the scene.
1. Add the following script to the new GameObject.
1. Replace the example game IDs with your own.

```csharp  
using UnityEngine;
using UnityEngine.Advertisements;

public class UnityAdsInitializer : MonoBehaviour
{
	[SerializeField]
	private string
		androidGameId = "18658",
		iosGameId = "18660";

	[SerializeField]
	private bool testMode;

	void Start ()
	{
		string gameId = null;

		#if UNITY_ANDROID
		gameId = androidGameId;
		#elif UNITY_IOS
		gameId = iosGameId;
		#endif

		if (Advertisement.isSupported && !Advertisement.isInitialized) {
			Advertisement.Initialize(gameId, testMode);
		}
	}
}
```

**Step 4:** Build and run your project. The API for showing an ad is the same as in the previous version of the Unity Ads API.

## Native SDKs (Android and iOS)

Please download the latest Unity Ads SDK 2.0 BETA release:

* [Unity Ads Android SDK Releases](https://github.com/Unity-Technologies/unity-ads-android/releases)
* [Unity Ads iOS SDK Releases](https://github.com/Unity-Technologies/unity-ads-ios/releases)

Then see the following guides to upgrade your existing integration, or to get started with a new integration. There are some API differences between Unity Ads 1.5.x and Unity Ads 2.0. Please see the API references for a detailed outline of the new Unity Ads API.

### Android Integration Guides

* [Upgrade Guide for Android](https://github.com/Unity-Technologies/unity-ads-android/wiki/sdk_android_transition_guide)
* [Integration Guide for Android](https://github.com/Unity-Technologies/unity-ads-android/wiki/sdk_android_integration_guide)
* [Unity Ads Android API reference](https://github.com/Unity-Technologies/unity-ads-android/wiki/sdk_android_api_reference)

### iOS Integration Guides

* [Upgrade Guide for iOS](https://github.com/Unity-Technologies/unity-ads-ios/wiki/sdk_ios_transition_guide)
* [Integration Guide for iOS](https://github.com/Unity-Technologies/unity-ads-ios/wiki/sdk_ios_integration_guide)
* [Unity Ads iOS API reference](https://github.com/Unity-Technologies/unity-ads-ios/wiki/sdk_ios_api_reference)


[1]:http://response.unity3d.com/brand-ads-beta-release-signup
[2]:https://www.assetstore.unity3d.com/en/#!/content/21027
[3]:https://www.assetstore.unity3d.com/en/#!/content/35439
[4]:https://cdn.unityads.unity3d.com/unitypackage/2.0.0-beta4/UnityAds.unitypackage
