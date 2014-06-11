There are compatibility layers for Android and iOS that wrap new Unity Ads interfaces to work seamlessly
with the old Applifier Impact interfaces. Therefore upgrade process should be very quick and easy.

# Android

It is recommended to start using Unity Ads as an Android library project.
It is also possible to import a jar file in the old way.

* [Unity Ads Integration Guide for Android](./Integration-Guide-for-Android)

## Importing as Android library project

* Remove references to applifier-impact-android.jar from your project
* Import `unity-ads` folder into your IDE from the SDK folder
* Make sure your application project has "manifestmerger.enabled=true" in project.properties file

## Importing as JAR file

* Remove references to applifier-impact-android.jar from your project
* Import `unity-ads/libs/unity-ads.jar` into your IDE from the SDK folder
* Add following lines to project AndroidManifest.xml

```
<activity
android:name="com.unity3d.ads.android.view.UnityAdsFullscreenActivity" 	android:configChanges="fontScale|keyboard|keyboardHidden|locale|mnc|mcc|navigation|orientation|screenLayout|screenSize|smallestScreenSize|uiMode|touchscreen"
android:theme="@android:style/Theme.NoTitleBar.Fullscreen"
android:hardwareAccelerated="true" />
```

# iOS

* Remove ApplifierImpact.framework and ApplifierImpact.bundle from your project
* Add UnityAds.framework and UnityAds.bundle to your project
* Update your #import from `<ApplifierImpact/ApplifierImpact.h>` to `<UnityAds/UnityAds.h>`
* [Unity Ads Integration Guide for iOS](./Integration-Guide-for-iOS)

# Unity plugin

Unity project has been restructured to allow easy and seamless integration. However there is no
Applifier Impact compatibility layer so you need to upgrade to new interfaces.

* There are scripts and UnityAds prefab under Plugins/UnityAds. They are very close to scripts and prefab in
  Applifier Impact and Everyplay GameAds distributions.
* It is recommended that you familiarize yourself with Unity integration instructions to verify all the details
  with new interfaces
* [Unity Ads Integration Guide for Unity](./Integration-Guide-for-Unity)
