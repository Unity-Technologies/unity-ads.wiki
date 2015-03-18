/* Title: Integration Guide for Unity Asset Store */

# Integration Guide for Unity Asset Store Package

## Quick Start Guide

* Check that Advertisement.isSupported returns true
* Call Advertisement.Initialize with app id
* When advertisements have been initialized, Advertisement.isReady returns true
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
			Advertisement.allowPrecache = true;
			Advertisement.Initialize (<YOUR GAME ID HERE>);
		} else {
			Debug.Log("Platform not supported");
		}
	}

	void OnGUI() {
		if(GUI.Button(new Rect(10, 10, 150, 50), Advertisement.isReady() ? "Show Ad" : "Waiting...")) {
			// Show with default zone, pause engine and print result to debug log
			Advertisement.Show(null, new ShowOptions {
				pause = true,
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

This example code is using the default zone by calling `Advertisement.isReady()` and `Advertisement.Show(null, ...)`. If you are using a different ad placement, you **must** use the correct zoneId for both the `isReady` and the `Show` methods. For example:

```
if(Advertisement.isReady("pictureZone")) {
	Advertisement.Show("pictureZone", ...);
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
  NONE = 0,
  ERROR = 1,
  WARNING = 2,
  INFO = 4,
  DEBUG = 8
}`

Controls the amount of logging Unity Ads does. Defaults to ERROR, WARNING and INFO. For debug builds the default is ERROR, WARNING, INFO and DEBUG.

**static public bool isSupported**

Returns true if platform supports ads, false otherwise.

**static public bool isInitialized**

Returns true if advertisement package has been successfully initialized, false otherwise.

**static public void Initialize(string appId, bool testMode = false)**

Initializes advertisement framework. Initialization may fail due to no network being available. You can initialize the framework only once and currently there is no support for reinitialization after failed initialization. You can use the `testMode` parameter to enable the test mode, which allows you to receive test advertisements regardless of server side filtering.

**static public bool allowPrecache**

This property suggests whether advertisements should be precached before showing them. This property is a suggestion for the advertisement package and it might be ignored. Set true for precaching, false for not precaching.

**static public bool isReady(string zoneId = null)**

Returns true if advertisements are ready. If zoneId is given, then method call applies for that zone.

**static public bool isShowing**

Returns true if advertisement is currently showing, false otherwise.

**static public void Show(string zoneId = null, ShowOptions options = null)**

Shows advertisement. If zoneId is given, then method call applies for that zone. This requires that the advertisement package has been successfully initialized and the zone is ready.

### ShowOptions class

**public bool pause**

This option suggests whether Unity engine should be paused and the audio muted when advertisement is shown. Some forms of advertisements require that engine is paused so those ads will pause engine regardless of this option. Set true to suggest that Unity engine should be paused during advertisement. Set false to suggest that Unity engine should continue running during advertisement.

**public Action&lt;ShowResult&gt; resultCallback**

Method to call after advertisement has been shown. ShowResult values are Failed, Skipped, Finished

### ShowOptionsExtended class

This class is available in the `UnityEngine.Advertisements.Optional` namespace, you can use it as a replacement for the `ShowOptions` class.

**public string gamerSid**

Using this property, you can pass an user identifier for server-to-server item redeem callbacks.