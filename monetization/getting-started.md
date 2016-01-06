/*
Title: Getting Started  
Description: Step-by-step Guide to Getting Started with Unity Ads  
Sort: 1
*/

Unity Ads is a games-only mobile ad network that allows you to easily begin monetizing your existing player base.

Getting started is simple! See the steps below to begin, and don’t forget to review our [Design Guide to Video Ads](Design-Best-Practices) to learn about how to design your game with ads in mind, making the best out of your ads integration.

## Sign Up

If you haven't yet signed up for a Unity Ads account, please sign up now before getting started with the integration. If you already have a Unity Ads account, or have a UDN account and are using Unity 5.2 or later, feel free to skip ahead.


## Unity Ads SDKs

If you are developing your mobile game with a framework or engine other than Unity, follow these steps to get started using the Unity Ads SDK.

**Step 1:** Download the latest [Unity Ads SDK](https://github.com/Applifier/unity-ads-sdk).  
**Step 2:** Select the integration guide for your target platform:

  * [Integration Guide for iOS (using Obj-C in Xcode)](Integration-Guide-for-iOS)
  * [Integration Guide for Android (using Android Studio)](Integration-Guide-for-Android)

## Unity Ads in Unity

There are two paths available for integrating Unity Ads in Unity:

* Using the Asset Package (Unity 5.1 or Earlier)
* Using the Services Window (Unity 5.2 or Later)

With the release of Unity 5.2, the Unity Ads API is now included as part of the Unity Engine. One of the benefits of having Unity Ads in-engine is that it significantly simplifies the setup and initialization process, getting you up and running even faster than before.

However, if you have an issue that prevents you from implementing Unity Ads through the Services window, you can still use the Unity Ads asset package in Unity 5.2 and later. In this case, follow the steps for using the Unity Ads asset package instead.

### Using the Asset Package (Unity 5.1 or Earlier)

**Step 1:** Set the **Platform** to either iOS or Android.

1. Select **File > Build Settings...** from the Unity menu.
2. Select iOS or Android from the **Platform** list.
3. Select **Switch Platform**.

**Step 2:** Download and import the [Unity Ads asset package](https://www.assetstore.unity3d.com/en/#!/content/21027).

1. Select **Window > Asset Store** to open the Asset Store in Unity.
2. In the search bar, search for **Unity Ads**


**Step 3:** Initialize Unity Ads

### Using the Services Window (Unity 5.2 or Later)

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

> _When you indicate whether your game is designed for children under the age of 13, ads will not be behaviorally targeted to users in your game. Behavioral targeting can yield higher eCPMs by showing ads that are more relevant to each user, but cannot be done for users under the age of 13 due to [COPPA](http://www.coppa.org/) regulations._

With Ads enabled through the Services window, Unity Ads will automatically be initialized when the game starts. You can view the game IDs used to initialize Unity Ads under the Advanced section of Ads in the Services window.

Test Mode for Unity Ads is enabled by default through the Services window. While this option is enabled, only test ads will be shown in game. Test ads are not limited to the standard limit of 25 ads per day, and will not affect stats or accidentally generate revenue when clicked on, which is ideal for testing.

When you get ready to publish your game, Test Ads should be disabled. You can either disable it from the Services window, or you can disable it from the [Unity Ads dashboard](http://dashboard.unityads.unity3d.com) for your project under under the Settings tab of either platform.

See the [Unity Ads section of the Unity Manual](http://docs.unity3d.com/Manual/UnityAdsHowTo.html) for more details.

For a scripting reference, see the Unity Scripting APIs for Unity Ads:

* [UnityEngine.Advertisements.Advertisement](http://docs.unity3d.com/ScriptReference/Advertisements.Advertisement.html)
* [UnityEngine.Advertisements.ShowOptions](http://docs.unity3d.com/ScriptReference/Advertisements.ShowOptions.html)

Additionally, there is an editor scripting reference available as well:
* [UnityEditor.Advertisements.AdvertisementSettings](http://docs.unity3d.com/ScriptReference/Advertisements.AdvertisementSettings.html)

##### For Unity 5.1 and earlier:

1. [Download the package](https://www.assetstore.unity3d.com/en/#!/content/21027) from the Unity Asset Store and import into [Unity](www.unity3d.com)
2. Go to http://unityads.unity3d.com and Sign Up for an account
3. Add your game to your profile and get your Game ID
4. Add this line in top of your script:  
    ```using UnityEngine.Advertisements;```
4. Use this command when starting up your game:  
    ```Advertisement.Initialize("<YOUR GAME ID HERE>");```
5. And use this code to actually show the ad:  
    ```if (Advertisement.IsReady()) { Advertisement.Show(); }```
6. For more information read the [Asset store integration guide](Integration-Guide-for-Unity-Asset-Store)


**Still have questions?** Don't hesitate to [contact us](../Contact/contactus).
