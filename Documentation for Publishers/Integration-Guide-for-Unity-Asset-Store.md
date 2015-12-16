/* Title: Integration Guide for Unity Asset Store */

# Integration Guide for Unity Asset Store Package

## Quick Start Guide

* Check that Advertisement.isSupported returns true
* Call Advertisement.Initialize with app id
* When advertisements have been initialized, Advertisement.IsReady returns true
* Call Advertisement.Show whenever you want to show an advertisement

## Sample code

Creates a simple button to show an advertisement when they become available.

```
using System;
using UnityEngine;
using UnityEngine.Advertisements;

public class AdvertisementTest : MonoBehaviour {
	void Awake() {
		if (Advertisement.isSupported) {
			Advertisement.Initialize (<YOUR GAME ID HERE>);
		} else {
			Debug.Log("Platform not supported");
		}
	}

	void OnGUI() {
		if(GUI.Button(new Rect(10, 10, 150, 50), Advertisement.IsReady() ? "Show Ad" : "Waiting...")) {
			// Show with default zone, pause engine and print result to debug log
			Advertisement.Show(null, new ShowOptions {
				resultCallback = result => {
					Debug.Log(result.ToString());
				}
			});
		}
	}
}
```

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