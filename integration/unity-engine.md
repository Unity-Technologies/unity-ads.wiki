/*  
Title: Integration Guide for Unity  
Sort: 30  
*/

## Outline

* [Initial Setup](#initial-setup)
  * [Using the Services Window](#using-the-services-window)
  * [Using the Asset package](#using-the-asset-package)
* [Showing an Ad Placement](#showing-an-ad-placement)
* [Showing a Rewarded Ad Placement](#showing-a-rewarded-ad-placement)
* [Using Server-to-Server Redeem Callbacks](#using-server-to-server-redeem-callbacks)
* [Scripting API Reference](#scripting-api-reference)
* [Additional Resources](#additional-resources)

## Initial Setup

There are two paths available for integrating Unity Ads in Unity:

* [Using the Services Window (available in Unity 5.2 and Later)](#using-the-services-window)
* [Using the Asset Package (compatible with Unity 4.3 and Later)](#using-the-asset-package)

With the release of Unity 5.2, the Unity Ads API is now included as part of the Unity Engine. One of the benefits of having Unity Ads in-engine is that it significantly simplifies the setup and initialization process, getting you up and running faster.

However, if you decide not to use the Services window, you do still have the option of using the Unity Ads asset package in Unity 5.2 and later. The Unity Ads asset package is compatible with Unity 4.3 and later.

### Using the Services Window

This section covers how to setup and enable Unity Ads using the Services window in Unity 5.2 and later.

> _**Note:** When enabled through the Services window, the in-engine version of Unity Ads will conflict with any assets that have been imported from the Unity Ads asset package._
>
> _If you already have Unity Ads integrated in your project using the Unity Ads asset package, and are upgrading to Unity 5.2 or later, or planning to use Unity Ads through the Services window, you will need to delete any assets that were previously imported from the Unity Ads asset package._
>
> _These assets can be found in the following locations:_
>
> * _Plugins/Android/unityads_
> * _Plugins/iOS/UnityAds.bundle_
> * _Plugins/iOS/UnityAds.framework_
> * _Plugins/iOS/UnityAdsUnityWrapper.h_
> * _Plugins/iOS/UnityAdsUnityWrapper.mm_
> * _StandardAssets/Editor/UnityAds_
> * _StandardAssets/UnityAds_
>
> _One easy solution is to use the [Package Uninstaller][1], available for free through the Asset Store._

To get started with your Unity Ads integration, follow these steps to setup and enable Unity Ads using the Services window.

**Step 1:** Set the **Platform** to either iOS or Android.

1. Select **File > Build Settings...** from the Unity menu.
2. Select iOS or Android from the **Platform** list.
3. Select **Switch Platform**.

**Step 2:** Enable Unity Ads through the Services window.

1. Select **Window > Services** to open the Services window.
2. Select the **Ads** service to configure settings.
3. Select the toggle switch to enable Ads (upper-right of Ads in the Services window).
4. Indicate whether your game is designed specifically for children under the age of 13, or not.
5. Select **Save Changes** to finish the setup.

> _When you indicate whether your game is designed for children under the age of 13, ads will not be behaviorally targeted to users in your game. Behavioral targeting can yield higher eCPMs by showing ads that are more relevant to users, but its use is prohibited with users under the age of 13 due to [COPPA][2] regulations._

With Ads enabled through the Services window, Unity Ads will automatically be initialized when the game starts. You can view the game IDs used to initialize Unity Ads under the Advanced section of Ads in the Services window.

#### Test Mode

Test Mode for Unity Ads is enabled by default through the Services window. While this option is enabled, only test ads will be shown in game. Test ads are not limited to the standard limit of 25 ads per day, and will not affect stats or accidentally generate revenue when clicked on, which is ideal for testing.

When you get ready to publish your game, Test Ads should be disabled. You can either disable it from the Services window under Settings, or you can disable it from the [Unity Ads dashboard][3] for your project under under the Settings tab for each platform.

> _If you're still using the [old Unity Ads admin][4], the Test Mode settings can be found under the Monetization Settings tab of your game profile._

See the [Unity Ads section of the Unity Manual][5] for more details. To continue with the integration, skip ahead to [Showing an Ad Placement](#showing-an-ad-placement).

### Using the Asset Package

This section covers how to setup and initialize Unity Ads using the Unity Ads asset package in Unity 4.3 and later.

> _**Note:** If you are using Unity 5.2 or later, you can still use the Unity Ads asset package for Unity Ads integrations. However, we do strongly recommend using the in-engine version of Unity Ads by enabling Unity Ads through the Services window instead._
>
> _Unity Ads must remain disabled in the Services window if you choose to continue using the Unity Ads asset package in Unity 5.2 or later._

To get started with your Unity Ads integration, follow these steps to setup and initialize Unity Ads using the Unity Ads asset package.

**Step 1:** Set the Platform to either iOS or Android.

1. Select **File > Build Settings...** from the Unity menu.
1. Select iOS or Android from the **Platform** list.
1. Select **Switch Platform**.

**Step 2:** Download and import the [Unity Ads asset package][1].

**Step 3:** Create a new GameObject called _UnityAdsExample_.

1. Select **GameObject > Create Empty** from the Unity menu.
1. Locate the new GameObject in the Hierarchy window.
1. Right-click on the GameObject and select **Rename**.
1. Enter _UnityAdsExample_ and press the return key.

**Step 4:** Create a new C# script called _UnityAdsExample_.

1. Select **Assets > Create > C# Script** from the Unity menu.
1. Enter _UnityAdsExample_ as the name and press the return key.
1. Right-click the script and select **Open** to begin editing it.
1. Copy the following example code into the script:

```csharp
using UnityEngine;
using System.Collections;
using UnityEngine.Advertisements;

public class UnityAdsExample : MonoBehaviour
{
	public string iosGameID;
	public string androidGameID;
	public bool enableTestMode;

#if !UNITY_ADS // If not enabled in Services window.
	void Start ()
	{
		string gameID = null;

	#if UNITY_IOS // If build platform is iOS.
		gameID = iosGameID;
	#elif UNITY_ANDROID // Else if build platform is Android.
		gameID = androidGameID;
	#endif

        if (string.IsNullOrEmpty(gameID)) {
            Debug.LogError("Game ID is null or empty.");
        } else if (Advertisement.isSupported) {
			Advertisement.Initialize(gameID, enableTestMode);
		}
	}
#endif
}
```

**Step 5:** Add the script to the _UnityAdsExample_ GameObject.

1. Select the _UnityAdsExample_ GameObject in the Hierarchy window.
1. Select **Component > Scripts > Unity Ads Example** from the Unity menu.

**Step 6:** Enter your game IDs into the respective fields of the script.

> _If you don't know what your game IDs are, you can find them in the list of platforms for your project in the [Unity Ads dashboard][3]._
>
> _If you are still using the [old Unity Ads admin][4], you can find your game IDs listed under the [Games section][11] of the admin._


[⇧ Back to top](#outline)

## Showing an Ad Placement

This section covers how to simply show an ad placement.

[⇧ Back to top](#outline)

## Showing a Rewarded Ad Placement

This section covers how to show a rewarded ad placement, and handle the show result.

[⇧ Back to top](#outline)

## Using Server-to-Server Redeem Callbacks



[⇧ Back to top](#outline)

## Scripting API Reference

See the Unity Scripting API for Unity Ads:

* Classes
  * [UnityEngine.Advertisements.Advertisement][6]
  * [UnityEngine.Advertisements.ShowOptions][7]
* Enumerations
  * [UnityEngine.Advertisements.Advertisement.DebugLevel][8]
  * [UnityEngine.Advertisements.ShowResult][9]

See the following class to edit the Services window settings for Unity Ads:

* [UnityEditor.Advertisements.AdvertisementSettings][10]

[⇧ Back to top](#outline)

## Additional Resources

See the [Resources page][101] for demos, downloads, support, and more.

[⇧ Back to top](#outline)


[1]: https://www.assetstore.unity3d.com/en/#!/content/35439
[2]: http://www.coppa.org/
[3]: http://dashboard.unityads.unity3d.com
[4]: http://unityads.unity3d.com/admin
[5]: http://docs.unity3d.com/Manual/UnityAdsHowTo.html
[6]: http://docs.unity3d.com/ScriptReference/Advertisements.Advertisement.html
[7]: http://docs.unity3d.com/ScriptReference/Advertisements.ShowOptions.html
[8]: http://docs.unity3d.com/ScriptReference/Advertisements.Advertisement.DebugLevel.html
[9]: http://docs.unity3d.com/ScriptReference/Advertisements.ShowResult.html
[10]: http://docs.unity3d.com/ScriptReference/Advertisements.AdvertisementSettings.html
[11]: https://unityads.unity3d.com/admin/#/games
[101]: ../help/resources
