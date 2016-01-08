/*
Title: Guide for Unity 4.3 and Later  
Sort: 30
*/*

This Unity Ads integration guide is intended for use with the [Unity Ads asset package][1], compatible with Unity 4.3 and later.

> _**Note:** If you are using Unity 5.2 or later, you can still use the Unity Ads asset package for Unity Ads integrations. However, we do strongly recommend using the built in version of Unity Ads by enabling Unity Ads through the Services window instead._
>
> _Unity Ads must remain disabled in the Services window if you choose to continue using the Unity Ads asset package in Unity 5.2 or later._

## Quick Start Guide

Follow these 7 simple steps to get up and running quickly with Unity Ads using the Unity Ads asset package, compatible with Unity 4.3 and later.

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

```
using UnityEngine;
using System.Collections;
using UnityEngine.Advertisements;

public class UnityAdsExample : MonoBehaviour
{
	public string gameID;
	public bool enableTestMode;

	void Start ()
	{
		if (Advertisement.isSupported) {
			Advertisement.Initialize(gameID, enableTestMode);
		}
	}

	void OnGUI ()
	{
		Rect buttonRect = new Rect(10, 10, 150, 50);
		string buttonText = Advertisement.IsReady() ? "Show Ad" : "Waiting...";

		if (GUI.Button(buttonRect, buttonText)) {
			Advertisement.Show();
		}
	}
}
```
**Step 5:** Add the script to the _UnityAdsExample_ GameObject.

1. Select the _UnityAdsExample_ GameObject in the Hierarchy window.
1. Select **Component > Scripts > Unity Ads Example** from the Unity menu.

**Step 6:** Enter your game ID in the **Game ID** field of the _UnityAdsExample_ script.

> _If you don't know what your game ID is, you can find it in the list of platforms for your project in the [Unity Ads dashboard][2]. Use the game ID associated with the build platform you have selected in Unity._
>
> _If you are still using the [old Unity Ads admin][3], you can find your game IDs listed under the [Games section][4] of the admin._

**Step 7:** Press the **Play** button to see this example in action.

## The Example Script

The _UnityAdsExample_ script basically just does 3 simple things:

* Initializes Unity Ads.
* Checks to see if ads are ready.
* Shows an ad when the user chooses.

This script serves as a good test to make sure Unity Ads is working properly within your Unity project. Not much more is really needed, but there are some things to be aware of, things that can help make your Unity Ads implementation be more successful. Here we'll take a look at each section of the script, explain it further, and expand on it.

> _For a more in-depth example, please see the [UnityAdsHelper][5]_.

### Initialization



### Notes

#### Is ready and zones

This example code is using the default zone by calling `Advertisement.IsReady()` and `Advertisement.Show(null, ...)`. If you are using a different ad placement, you **must** use the correct zoneId for both the `IsReady` and the `Show` methods. For example:

```
if(Advertisement.IsReady("rewardedVideo")) {
	Advertisement.Show("rewardedVideo", ...);
}
```

#### Do not use GameObject called "UnityAds"

On Android and iOS the communication between C# and native Android/iOS happens via communication bridge, which is internally called "UnityAds". If one of your scenes includes a GameObject called "UnityAds" this will mess up the communication between your game and the advertisement.


#### More information in Unity forums

You can probably find a lot of answers and questions in Unity forums dedicated to Unity Ads. We also try to answer questions in forums.

http://forum.unity3d.com/forums/unity-ads.67/


## Unity Ads Asset Store Package API reference

All advertisement APIs are available under UnityEngine.Advertisements namespace.

### Advertisement class

**static public DebugLevel debugLevel**

`public enum DebugLevel {
  None = 0,
  Error = 1,
  Warning = 2,
  Info = 4,
  Debug = 8
}`

Controls the amount of logging Unity Ads does. Defaults to Error, Warning and Info. For debug builds the default is Error, Warning, Info and Debug.

**static public bool isSupported**

Returns true if platform supports ads, false otherwise.

**static public bool isInitialized**

Returns true if advertisement package has been successfully initialized, false otherwise.

**static public void Initialize(string appId, bool testMode = false)**

Initializes advertisement framework. Initialization may fail due to no network being available. You can initialize the framework only once and currently there is no support for reinitialization after failed initialization. You can use the `testMode` parameter to enable the test mode, which allows you to receive test advertisements regardless of server side filtering.

**static public bool IsReady(string zoneId = null)**

Returns true if advertisements are ready. If zoneId is given, then method call applies for that zone.

**static public bool isShowing**

Returns true if advertisement is currently showing, false otherwise.

**static public void Show(string zoneId = null, ShowOptions options = null)**

Shows advertisement. If zoneId is given, then method call applies for that zone. This requires that the advertisement package has been successfully initialized and the zone is ready.

### ShowOptions class

**public Action&lt;ShowResult&gt; resultCallback**

Method to call after advertisement has been shown. ShowResult values are Failed, Skipped, Finished

**public string gamerSid**

Using this property, you can pass an user identifier for server-to-server item redeem callbacks.

[1]: https://www.assetstore.unity3d.com/en/#!/content/21027
[2]: https://dashboard.unityads.unity3d.com
[3]: https://unityads.unity3d.com/admin
[4]: https://unityads.unity3d.com/admin/#/games
[5]: https://github.com/Applifier/unity-ads-helper
[6]: unity-services-window
