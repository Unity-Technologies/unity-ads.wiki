/*
Title: Guide for Unity 5.2 and Later  
Sort: 31
*/

This Unity Ads integration guide is intended for use with the _built-in_ version of Unity Ads, made available through the Services window in Unity 5.2 and later.

> _**Note:** When enabled, the built-in version of Unity Ads will conflict with assets that have been imported from the Unity Ads asset package._
>
> _If you already have Unity Ads integrated in your project using the Unity Ads asset package, and are upgrading to Unity 5.2 or later, or planning to use Unity Ads through the Services window, you will need to delete any assets that were imported from the Unity Ads asset package._
>
> _These assets can be found in the following locations:_
>
> * Plugins/Android/unityads
> * Plugins/iOS/UnityAds.bundle
> * Plugins/iOS/UnityAds.framework
> * Plugins/iOS/UnityAdsUnityWrapper.h
> * Plugins/iOS/UnityAdsUnityWrapper.mm
> * StandardAssets/Editor/UnityAds
> * StandardAssets/UnityAds
>
> _You can also try using [Package Uninstaller][1], available for free on the Asset Store._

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

[1]: https://www.assetstore.unity3d.com/en/#!/content/35439
