Unity Ads is a monetization tool that allows you to display video trailers of other games to your users, earn money with each view, and reward users with a virtual item. To monetize your users with Unity Ads, the product must be integrated into your game. This document will guide you through that process.

Unity Ads Integration consists of the following parts:
- Integrating Unity Ads to your Android game
- Configuring Unity Ads on the [Applifier Admin Panel][1]

### Integrating Unity Ads to your Android Game
> 
> Note:If you haven’t done so already, download the Unity Ads Android SDK by clicking [here][2].
> 

The process of integrating Unity Ads to your Android game is fairly straightforward and does not require heavy integration. The process of using Unity Ads in your applications is described below in outlined steps:

- Add the `unity-ads-android.jar` to your project
- Edit your `AndroidManifest.xml`
- Initialize the SDK with your game ID
- Verify that there are campaigns available to the user
- Show Unity Ads to user
- When the user interacts with the offer, Unity Ads shows an video to the user
- Wait for the user to complete watching the video, and reward the item to the user

The actual code-level integration is described in the sections below. Should you have any problems integrating the product, log a ticket with us by emailing support@applifier.zendesk.com.

#### Add the Unity Ads SDK to Your Project
To add the SDK to your project, right-click on your project in Eclipse, select `“Project Properties”`. This brings up the project properties dialog, from which you can select `“Java Build Path”` on the left-hand side.

In the Java Build Path section, select the Libraries tab and click on `Add External JARs…`. Find the `unity-ads-android.jar` in the SDK distribution directory `android/sources/jar/`. `Click OK` to close the settings.

#### Edit the AndroidManifest.xml File
To properly use Unity Ads, you need to add the following permissions to your `AndroidManifest.xml` file, if they aren’t included already:
```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.INTERNET" />
```
After you have added the permission, you need to add the required activity information to the manifest:
```xml
<activity
   android:name="com.unity3d.ads.android.view.UnityAdsFullscreenActivity"
   android:configChanges="keyboardHidden|orientation|screenLayout|screenSize|smallestScreenSize"
   android:theme="@android:style/Theme.NoTitleBar.Fullscreen"
   android:hardwareAccelerated="true"
/>
```
The options above option depend on your `targetSdkVersion` and these are just ALL the possible options you might encounter.

> Note: If you are getting errors regarding the `hardwareAccelerated` property in the activity parameters, you should define your `targetSdk` as `level 11`. This will not affect your minimum Android SDK requirement. If you cannot change the `targetSdk version`, you can remove the hardwareAccelerated property, but this will adversely affect the UX of the Unity Ads.

#### ProGuard compatibility
There have been some reports on ProGuard obfuscating class names in a way which breaks the SDK. To prevent this from happening you should add the following lines to your `proguard.cfg` config file:
```java
-keep public class com.unity3d.ads.android.webapp.UnityAdsWebBridge
-keepclassmembers class com.unity3d.ads.android.webapp.UnityAdsWebBridge {
    public boolean handleWebEvent (java.lang.String, java.lang.String);
}
```
#### Integrate Unity Ads to Your Codebase

##### Initialize UnityAds
The functionality of Unity Ads is offered through the `UnityAds class`. When initialising the `UnityAds-class`, you need to pass it: the parent Activity (in most cases the current class), your game ID, and an `UnityAdsListener`. Note that the debug and test modes must be set on before the creating your instance of the Unity Ads. Remember to disable them before going to production.
```java
UnityAds.setDebugMode(true);
UnityAds.setTestMode(true);
UnityAds unityAds = new UnityAds((Activity)this, "11001", (UnityAdsListener)this);
```
Once Unity Ads has been initialized, the class instance can be accessed through the `UnityAds.instance` property, as the class implements the singleton design pattern.

##### Integrate With the Activity Lifecycle
The Unity Ads SDK needs to be notified of changes in the activity lifecycle so it can keep track of the current activity. This can be easily achieved by calling the `changeActivity(Activity) method` in your `onResume method`.

Example:
```java
@Override
public void onResume() {
  super.onResume();
  UnityAds.instance.changeActivity(this);
}
```
In most cases, this is sufficient, but if you are seeing sporadic behaviour in your application when launching Unity Ads, we recommend that you call `changeActivity(this)` in the `onCreate() method` of the Activity as well.

#### The UnityAdsListener Interface
The Unity Ads SDK notifies your game of important events through the `UnityAdsListener interface`, which you must pass to `UnityAds` upon initialisation. You can also configure alternate listeners via the `setListener(UnityAdsListener) method`.The most important methods of the interface are `onFetchCompleted` and `onFetchFailed` which notify your game of the availability of ads for the current user.

When you instantiate the `UnityAds class`, it will automatically check for inventory asynchronously. When this check is complete, it will call either the `onFetchCompleted method` if there are campaigns available, or `onFetchFailed` if there was no inventory available (or inventory could not be retrieved for example due to limited connectivity). You should not promote any offers to the user prior to receiving the `onFetchCompleted` information.

The interface also provides information about user interaction with the Unity Ads offer view, via the following method:

- `onShow()` – Called when the Unity Ads offer view is shown to the user
- `onHide()` – Called when the Unity Ads offer view is closed by the user
- `onVideoStarted()` – Called when video playback is initiated by the user
- `onVideoCompleted(String itemKey)` – Called when the video playback is completed. This step also notifies you that the user should be rewarded.

##### Showing Unity Ads
Once Unity Ads SDK has been initialized, you can show Unity Ads ads to the user. You need to verify that there is  inventory for the current user with `onFetchCompleted` method. Afterwards you can simply call the `show method` that will open the offer dialog to the user:
```java
if(UnityAds.instance.canShowAds()) {
  UnityAds.instance.show();
}
```
You can, however, control the way Unity Ads is shown by passing the `show method` a `Map object` that defines the requested properties. These are:

- `UnityAds.UNITY_ADS_OPTION_NOOFFERSCREEN_KEY` – If you set this to true, the offer screen that allows the user to see the rewarded item and pick a video will not be shown, but the first video in the available campaigns will automatically play. Defaults to false.
- `UnityAds.UNITY_ADS_OPTION_OPENANIMATED_KEY` – If you set this to true, the offer screen will appear animated. Defaults to false.
- `UnityAds.UNITY_ADS_OPTION_VIDEO_USES_DEVICE_ORIENTATION` – If you set this to true, Unity Ads video view will follow the orientation of the device.
- `UnityAds.UNITY_ADS_OPTION_MUTE_VIDEO_SOUNDS` – If you set this true, the trailer will be started with sounds muted.
- `UnityAds.UNITY_ADS_OPTION_GAMERSID_KEY` – You can give an offer or user ID to Unity Ads through this parameter.

Example:
```java
HashMap<String,Object> properties = new HashMap<String,Object>();
properties.put(UnityAds.UNITY_ADS_OPTION_NOOFFERSCREEN_KEY, true);
UnityAds.instance.show(properties);
```
#### Rewarding the User
Once the user has completed watching the video, they should be provided with the promised reward. The configuration of the rewards and item keys is done on the Applifier Admin Panel at https://my.applifier.com/.

When the video is completed, the `onVideoCompleted(String itemKey) listener method` is called, and the current reward item key is passed as a parameter.

> About Item Keys
> Item keys are a way to differentiate between different rewards in your game. As the redeeming of the virtual items is done inside your game code, you need a way to change the reward item without updating your game. Therefore, the Unity Ads SDK allows you to configure an item key on the [Applifier Admin Panel][1] that will be passed to your code. It is recommended that you add as many reward items as possible to your code, and differentiate between them with different item keys. This allows you to change the item without changing your code.

The currently configured default reward item is available via the `getCurrentRewardItemKey() method` that you can use to check which item should be rewarded to the user. If you want to, you can change the item before calling `show` by invoking the `setRewardItemKey(String) method`, which causes the Unity Ads offer screen to show this item to the user as a reward, instead of the default item. You can always retrieve the item key for the default item by calling `getDefaultRewardItemKey()`.

#### Using Ad-placement
> New Feature

This functionality allows different configurations for different ads setup in the [Applifier Admin Panel][1]. Typical example would be a game that shows both: incentivized (watch video get 100 coins) and non-incentivized ads. Usually ad skipping is disabled for incentivized ads and enabled for non-incentivized ads.

Two new methods have been added to the SDK to allow the game developer to have multiple different options for ads they show on their game.

```java
  public boolean setZone(String zoneId) 
  public boolean setZone(String zoneId, String rewardItemKey) 
```

You should call `setZone` just before calling `show`. Example:
```java
UnityAds.instance.setZone("12540-1392899280");
UnityAds.instance.show();
```

The `zoneId` is defined in the [Unity Ads Admin Panel][1] when defining an Ad-placement.
The `rewardItemKey` is defined in the [Unity Ads Admin Panel][1] when defining a reward item.

#### Integration Support
Should you have any problems integrating the product, log a ticket with us by emailing support@applifier.zendesk.com.

### Feedback

[1]: http://my.applifier.com
[2]: https://github.com/Applifier/unity-ads