/*
Title: Monetization content types
Description: An overview of the various content types you can show through Placements  
Sort: 3 
*/


## Overview
Unity’s [Personalized Placements](https://unityads.unity3d.com/help/monetization/placements#personalized-placements) optimize revenue by intelligently serving a mix of engaging content to the right player at the right time. Get to know the various content types, and learn how to deploy them in your monetization strategy.   

### Augmented Reality (AR) ads
AR ads offer players a fully immersive and interactive experience, by incorporating digital content directly into their physical world. Players can make new, memorable experiences, while feeling a sense of agency by creating their own narratives.

![Example of an AR ad](https://github.com/Applifier/unity-ads/wiki/monetization/ARexample.png)

To implement AR ads in your game, see the [integration guide](#ar-ads-integration) below.

### Banner ads
Banners remain a consistent source of ad revenue within mobile ad spend. Unity Ads now supports Banner Placements for all publishers looking to integrate them into their games. 

* [Implement Banner ads (Unity developers)](https://unityads.unity3d.com/help/unity/integration-guide-unity#implementing-banner-ads)
* [Implement Banner ads (native iOS developers)](https://unityads.unity3d.com/help/ios/integration-guide-ios#implementing-banner-ads)
* [Implement Banner ads (native Android developers)](https://unityads.unity3d.com/help/android/integration-guide-android#implementing-banner-ads)

![Example of a banner ad](https://github.com/Applifier/unity-ads/wiki/monetization/BannerExample.png)

### Display ads
Display ads are the basic full-screen interstitials that persist until the player dismisses them. These are most effectively implemented strategically at natural pauses or breaks in gameplay, such as a load or level change.

* [Implement Unity Ads (Unity developers)](https://unityads.unity3d.com/help/unity/integration-guide-unity)
* [Implement Unity Ads (native iOS developers)](https://unityads.unity3d.com/help/ios/integration-guide-ios)
* [Implement Unity Ads (native Android developers)](https://unityads.unity3d.com/help/android/integration-guide-android)
* [Read about best practices for ad implementation](https://unityads.unity3d.com/help/resources/best-practices)

![Example of a Display ad](https://github.com/Applifier/unity-ads/wiki/monetization/DisplayAd.png)

### IAP Promos
IAP Promos surface promotional assets for in-app purchase opportunities throughout your game. They generate revenue by driving traffic to your in-game store, and calling attention to attractive offers. Simply set up your Placements and configure your Product Catalog, then let Unity’s machine learning data model do the heavy lifting of delivering the right offer to the right player at the right time. 

* [Learn about Promo](https://docs.unity3d.com/2018.1/Documentation/Manual/IAPPromo.html)
* [Integrate Promo (Unity IAP developers)](https://docs.unity3d.com/2018.1/Documentation/Manual/IAPPromoIntegration.html)
* [Integrate Promo (Unity developers using a custom IAP solution)](https://unityads.unity3d.com/help/unity/purchasing-integration-unity)
* [Integrate Promo (native iOS developers)](https://unityads.unity3d.com/help/ios/purchasing-integration-ios)
* [Integrate Promo (native Android developers)](https://unityads.unity3d.com/help/android/purchasing-integration-android)
* [Promo tips and tricks](https://unityads.unity3d.com/help/resources/iapPromo)

![Example of an IAP Promo ad in-game](https://github.com/Applifier/unity-ads/wiki/monetization/SeasonalPromo.png)

### Playable ads
Playable ads are ad units that enable the player to engage with the ad content through interaction. You can implement Playable ads through both rewarded and non-rewarded Placements.

* [Implement Unity Ads (Unity developers)](https://unityads.unity3d.com/help/unity/integration-guide-unity)
* [Implement Unity Ads (native iOS developers)](https://unityads.unity3d.com/help/ios/integration-guide-ios)
* [Implement Unity Ads (native Android developers)](https://unityads.unity3d.com/help/android/integration-guide-android)
* [Learn about Placements](https://unityads.unity3d.com/help/monetization/placements)

![Example of a Playable ad](https://github.com/Applifier/unity-ads/wiki/monetization/PlayableAd.png)

### Video ads
Video ads are the most common form of advertising, and recommended in our best practices guide. They create opportunities to implement rewarded ads, where players receive incentives for viewing the ad in its entirety. 

* [Implement Unity Ads (Unity developers)](https://unityads.unity3d.com/help/unity/integration-guide-unity#implementing-rewarded-ads)
* [Implement Unity Ads (native iOS developers)](https://unityads.unity3d.com/help/ios/integration-guide-ios#implementing-rewarded-ads)
* [Implement Unity Ads (native Android developers)](https://unityads.unity3d.com/help/android/integration-guide-android#implementing-rewarded-ads)
* [Learn how to optimize your rewarded video ads strategy](https://unityads.unity3d.com/help/resources/best-practices)

[![Watch an example Video ad](https://github.com/Applifier/unity-ads/wiki/monetization/VideoAdCapture.png)](https://www.youtube.com/embed/6KUos_LjcbY?autoplay=1&disablekb=1&html5=1&iv_load_policy=3&modestbranding=1&showinfo=0)

### Cross-Promotions (beta)
Cross-Promotion is an open beta feature that allows publishers to backfill their ad Placements with promotions for their own games. A Cross-Promotion works just like regular advertisements, but drives traffic to your own apps. There are several advantages to using them:

- Introduce users to your other apps.
- There is no opportunity cost, because Cross-Promotions only appear when there are no other ads available to fill.
- Boost your impressions and ad requests, which can lead to additional installs.

See the [Cross-Promotion setup guide](#cross-promotion-guide) below for more information.

## Setup guides
### AR ads integration
AR (Augmented Reality) ads offer players a fully immersive and interactive experience by incorporating digital content directly into their physical world. Players have the opportunity to make new and memorable experiences and can feel a sense of ownership by creating their own narrative. To integrate AR Ads into your Project, follow the steps detailed below:

1. Download and install the latest SDK ([Unity](https://assetstore.unity.com/packages/add-ons/services/unity-ads-66123) | [iOS](https://github.com/Unity-Technologies/unity-ads-ios) | [Android](https://github.com/Unity-Technologies/unity-ads-android/releases)).
2. [Configure your Project](#configuring-a-unity-project) to access device camera permission settings.
3. [Create a Placement](#implementing-a-dedicated-placement) and associated script to receive and display AR content.
4. [Contact the Unity Ads team](#enabling-ar-content-through-unity) to enable AR ads for your Project. 

#### Requirements
Before implementing AR ads in your Unity Project, you must meet the following requirements:

* iOS versions 11+, and iPhone versions 6s+ and Android versions 7+ ([ARCore supported devices](https://developers.google.com/ar/discover/supported-devices))
* Unity Ads Monetization SDK version 3.0.1 or higher ([Unity](https://assetstore.unity.com/packages/add-ons/services/unity-ads-66123) | [iOS](https://github.com/Unity-Technologies/unity-ads-ios) | [Android](https://github.com/Unity-Technologies/unity-ads-android/releases)) 

**Warning**: Games directed at children under 13 are currently not eligible to enable AR ads.

#### Configuring a Unity Project 
This section details setting your Project up for Unity integration. If your game already uses AR functionality, skip to the [**Implementation**](#implementation) section.

##### Setting camera permissions
AR ads require access to the device’s camera. When configured, the Unity Ads SDK can handle this permission query.

**iOS**
1. In the Unity Editor, select **Edit** > **Project Settings** > **Player**. 
2. Select the iOS icon in the platform tab menu and scroll to the **Other Settings **section**.**
3. Find the **Camera Usage Description** field and enter a description of why the game needs to access the device’s camera. Unity recommends "For AR ads display". For more information on this setting, see the [iOS Player Settings](https://docs.unity3d.com/2018.2/Documentation/Manual/class-PlayerSettingsiOS.html) documentation. 

**Android**
1. To download the Google AR core library: 

    * Access the Maven repository [here](https://mvnrepository.com/artifact/com.google.ar/core). 
    * Click the most current version
    * Select the **.aar** button listed under **Files**.

2. Place the *.aar* file in your Project’s *Assets/Plugins/Android* directory.
3. Contact Unity requesting a custom [Android Manifest](https://developer.android.com/guide/topics/manifest/manifest-intro) (*AndroidManifest.xml*) with the modifications required for AR ads to work in your Project, and a *project.properties* file that enables loading the Android Manifest.
4. Unzip the provided *UnityAdsARConfigManifest.zip* file, and place the resulting folder in your Project’s *Assets/Plugins/Android* directory. 

**Important**: Google requires end-users to explicitly grant camera permissions. By default, Unity AR ads-enabled games on Android request that permission when the game starts. If you choose to postpone the permissions query, you may do so by changing the **unityplayer.SkipPermissionsDialog** value in the Android Manifest to true. However, this setting controls all of your game’s permission queries, not just the camera. While Unity Ads will handle the camera query, you must ensure that any other permission requests (for example, accessing the microphone) occur prior to accessing the relevant component. If one of your Project’s plugins does not support this, you may experience crashes. Unity recommends thoroughly testing your implementation if you enable this option.

#### Configuring a Non-Unity game
This section details setting your game up for iOS or Android integration. If your game already uses AR functionality, skip to the [**Implementation**](#implementation) section.

##### Setting camera permissions
AR ads requires access to the device’s camera. Once configured, the Unity Ads SDK can handle this permission query. 

**iOS**
Add the **Privacy - Camera Usage Description** key to your game's [Property List](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/AboutInformationPropertyListFiles.html) (*Info.plist*). For example, you can set the string value to "AR ads would like to access the camera". 

![Configuring the Camera Usage Description key in the Properties List](https://github.com/Applifier/unity-ads/wiki/monetization/PropertiesList.png)

**Android**
1. Add the following to your game’s [Android Manifest](https://developer.android.com/guide/topics/manifest/manifest-intro) (see the *AndroidManifest.xml* file included in *UnityAdsARConfigManifest.zip* for reference):

```
// Manifest level
<uses-permission android:name="android.permission.CAMERA" />
// Application level
<meta-data android:name="com.google.ar.core" android:value="optional" />
```

2. Add the ARCore library as a dependency in your game’s [build configuration file](https://developer.android.com/studio/build/) (*build.gradle*):

```
dependencies {
    ...
    implementation 'com.google.ar:core:1.4.0'
}
```

If you get an error when trying to build, ensure that your Project's build configuration file references Google's Maven repository:

```
allprojects {
    repositories {
        google ()
        …
    }
}
```

#### Implementation
##### Implementing a dedicated Placement
Implement a Placement that is dedicated for AR content. The Dashboard does not currently support enabling AR content. Instead, [configure a Placement](https://unityads.unity3d.com/help/monetization/placements) that you will not use for other content, using an easily identifiable Placement ID (Unity recommends ‘arPlacement’). In the final setup step, you will [contact Unity to enable AR content](#enabling-ar-content-through-unity) for that Placement.

##### Modifying your Placement script
In the script for the dedicated AR Placement, configure your Placement logic as follows:

* Check for available AR content to fill your dedicated AR Placement.
    * If yes, show content from the AR Placement.
    * If no, show ad or Promo content from another Placement.

See the following code examples.

**Unity developers (C#)**
The following example uses the [```Monetization``` API](https://unityads.unity3d.com/help/unity/integration-guide-unity#monetization) (recommended) to retrieve a ```PlacementContent``` object and show an AR ad:

```
using UnityEngine;
using UnityEngine.Monetization;

public class ARTest : MonoBehaviour {
    private PlacementContent MyPlacementContent;

    void Start () {
        Monetization.Initialize ("1234567", false);
        Monetization.onPlacementContentReady += PlacementContentReady;
    }

    public void ShowAd () {
        if (MyPlacementContent != null) {
            ShowAdPlacementContent ad = MyPlacementContent as ShowAdPlacementContent;
            ad.Show (myAdCallbackHandler); // See note on callback handlers, below
        }
    }

    public void PlacementContentReady (object sender, PlacementContentReadyEventArgs e) {
        Debug.LogFormat ("PlacementID: {0}, Object: {1}", e.placementId, e.placementContent.GetType ());
        if (e.placementId == "arPlacement") {
            MyPlacementContent = e.placementContent;
        }
    }
}
```

**Note**: For more information on implementing a callback handler, see [documentation](https://unityads.unity3d.com/help/unity/integration-guide-unity#adding-a-callback-method-to-your-script) on C# Ads integration.

Alternatively, the following example uses the [```Advertisement```](https://docs.unity3d.com/2018.1/Documentation/ScriptReference/Advertisements.Advertisement.html) API to show an AR ad:

```
if (Advertisement.IsReady ("arPlacement")) {
   ShowOptions so = new ShowOptions ();
   so.resultCallback = MyARAdCallbackHandler;
   Advertisement.Show ("arPlacement", so);
} else if (Advertisement.IsReady ()) {
   ShowOptions so = new ShowOptions ();
   so.resultCallback = MyAdCallbackHandler; 
   // Replace MyAdCallbackHandler with the one you are already using
   Advertisement.Show (so);
}
```

**Note**: If your script already decides between multiple Placements, ensure that the dedicated AR Placement handling executes first.

Rebuild your game. Your game should now be ready to receive AR content upon [enabling it](#enabling-ar-content-through-unity).

**iOS developers (Objective-C)**
The following example uses the [```UnityMonetization``` API](https://unityads.unity3d.com/help/ios/integration-guide-ios#unitymonetization) (recommended) to retrieve a ```UMONPlacementContent``` object and show an AR ad. The code should be implemented as a delegate class for the [```UMONShowAdDelegate```](https://unityads.unity3d.com/help/ios/integration-guide-ios#umonshowaddelegate) delegate.

```
-(void) showAdIfReady: {
    UMONShowAdPlacementContent * arPlacement = (UMONShowAdPlacementContent *) [UnityMonetization getPlacementContent: @"arPlacement"];
    if ([arPlacement isReady]) {
        [arPlacement show: self withDelegate: self];
    } else {
        UMONShowAdPlacementContent * interstitialPlacement = (UMONShowAdPlacementContent *) [UnityMonetization getPlacementContent: @"video"];
        if ([interstitialPlacement isReady]) {
            [interstitialPlacement show: self withDelegate: self];
        }
    }
}
```

Alternatively, the following example uses the [```UnityAds```](https://unityads.unity3d.com/help/ios/legacy-integration-ios)) API to show an AR ad:

```
if ([UnityAds isReady: @"arPlacement"]) {
    [UnityAds show: self placementId: @"arPlacement"];
} else if ([UnityAds isReady: @"video"]) {
    [UnityAds show: self placementId: @"video"];
}
```

**Note**: If your script already decides between multiple Placements, ensure that the dedicated AR Placement handling executes first.

Rebuild your game. Your game should now be ready to receive AR content upon [enabling it](#enabling-ar-content-through-unity).

**Android developers (Java)**
The following example uses the [```UnityMonetization``` API](https://unityads.unity3d.com/help/android/integration-guide-android#unitymonetization) (recommended) to retrieve a ```PlacementContent``` object and show an AR ad:

```
protected void showAdIfReady() {
    PlacementContent arPlacement = UnityMonetization.getPlacementContent ("arPlacement");

    if (arPlacement instanceof ShowAdPlacementContent && arPlacement.isReady ()) {
        ((ShowAdPlacementContent) arPlacement).show (thisActivity, new ShowAdListenerAdapter () {
            @Override
            public void onAdStarted (String placementId) {
                Log.d ("UnityAds", "Starting AR ad!");
            }

            @Override
            public void onAdFinished (String placementId, UnityAds.FinishState withState) {
                Log.d ("UnityAds", "Finished an AR ad with state - " + withState);
            }
        });
    } else {
        PlacementContent interstitialPlacement = UnityMonetization.getPlacementContent ("video");


        if (interstitialPlacement instanceof ShowAdPlacementContent && interstitialPlacement.isReady ()) {
            ((ShowAdPlacementContent) interstitialPlacement).show (thisActivity, new ShowAdListenerAdapter () {
                @Override
                public void onAdStarted (String placementId) {
                    Log.d ("UnityAds", "Starting an interstitial ad!");
                }

                @Override
                public void onAdFinished (String placementId, UnityAds.FinishState withState) {
                    Log.d ("UnityAds", "Finished an interstitial ad with state - " + withState);
                }
            });
        }
    }
}
```

Alternatively, the following example uses the [```UnityAds```](https://unityads.unity3d.com/help/android/legacy-integration-android) API to show an AR ad:

```
String arPlacementId = "arPlacement";
String interstitialPlacementId = "video";

if (UnityAds.isReady (arPlacementId)) {
    UnityAds.show (self, arPlacementId);
} else if (UnityAds.isReady (interstitialPlacementId)) { 
    UnityAds.show (self, interstitialPlacementId);
}
```

**Note**: If your script already decides between multiple Placements, ensure that the dedicated AR Placement handling executes first.

Rebuild your game. Your game should now be ready to receive AR content upon [enabling it](#enabling-ar-content-through-unity).

**(Optional) Adjust surface tracking**
Depending on the user's behavior while engaged with AR ad content, your game's surface tracking may be off. This can result in objects floating in mid-air or inside surfaces. As such, we recommend adding a custom handler for AR ads. For example (C#):

```
void MyARAdCallbackHandler (ShowResult result) {
   Debug.Log ("AR ad successfully finished with result " + result.ToString ());
   // Implement any custom logic related to returning from an AR ad.
}
```

##### Enabling AR content through Unity
[Contact](mailto:ads-ar-support@unity3d.com) Unity Ads to enable AR content, providing the following information:

* Your Project ID
* The ID for the dedicated Placement to display AR content 

#### Testing
Please note that because AR content is loaded directly from our servers, AR ads only work in production mode, not test mode. The AR campaigns for integration testing may not reflect the final quality of the AR content. 

For testing purposes, use the following Game ID and Placement ID combinations:

| Platform  | Game ID | Placement ID |
| ------------- | ------------- | ------------- |
| **iOS**  | 1767349  | ```arPlacement``` |
| **Android**  | 2085042  | ```arPlacement``` |

Remember to revert the test Game ID and Placement IDs to real production IDs before publishing your game.

### Cross-Promotion guide
Cross-Promotion is an open beta feature that allows publishers to backfill their ad Placements with promotions for their own games. A Cross-Promotion works just like regular advertisements, but drives traffic to your own apps. There are several advantages to using them:

- Introduce users to your other apps.
- There is no opportunity cost, because Cross-Promotions only appear when there are no other ads available to fill.
- Boost your impressions and ad requests, which can lead to additional installs.

#### Implementation
To get started, log in to the **Acquire** section of the [Developer Dashboard](https://acquire.dashboard.unity3d.com/) and select the Organization that owns the Projects you wish to promote your app in. 

**Note**: If you wish to use Cross-Promotion but use more than one Organization for user acquisition and monetization, please [contact Ads support](mailto:ads-support@unity3d.com) for assistance.

##### Starting a Campaign
Each Organization may create up to two Campaigns.

##### Selecting an app to cross-promote
Select **Cross promotion** from the left navigation bar, then click **CROSS-PROMOTE APP** to choose a target Project. 

![Navigating to Cross-Promotions on the dashboard.](https://github.com/Applifier/unity-ads/wiki/monetization/xPromoHome.png)

Select a target app to promote using a store URL lookup. The target Project must be published in an app store, so that users can click the ad to install the app.

![Selecting a target Project to cross-promote.](https://github.com/Applifier/unity-ads/wiki/monetization/SelectTarget.png)

Click **CROSS PROMOTE APP** to verify the selection. 

##### Adding a promotional campaign
Your selected app should now appear on the **Cross promotion** page. Click **ADD PROMOTION** to configure a new cross-promotion campaign.

![Creating a cross-promotional Campaign.](https://github.com/Applifier/unity-ads/wiki/monetization/AddPromotion.png)

Name the campaign (for naming convention guidelines, see the **Creating Campaigns** section of the [**Configuring Campaigns**](https://unityads.unity3d.com/help/advertising/getting-started#creating-campaigns) documentation), then click **CREATE** to create the campaign.

![Creating a new Campaign.](https://github.com/Applifier/unity-ads/wiki/monetization/NewCampaign.png)

##### Configuring cross-promotion campaigns 
The process for setting up cross-promotion campaigns is similar to [setting up normal ad campaigns](https://unityads.unity3d.com/help/advertising/configuring-campaigns). However, because cross-promotions use your own backfilled ad space, you do not enter [bids](https://unityads.unity3d.com/help/advertising/configuring-campaigns#bids) or draw from an advertising [budget](https://unityads.unity3d.com/help/advertising/configuring-campaigns#budgets). 

The following four components are required for your cross-promotion to go live:

- One or more [**Projects**](#adding-projects) to run the ad in
- One or more [**creative packs**](#adding-creative-packs)
- One or more [**countries**](#adding-countries) to advertise in
- Install [**Tracking links**](#tracking-links)

**Adding Projects**
Add Projects in which you’d like to advertise your target app:

1. Navigate to the **Promoting in** section of the campaign configuration page, then click **ASSIGN**. 
2. Select as many published, Unity Ads-enabled Projects that you’d like to promote the target app. 

**Note**: Projects that do not meet this required are listed as unsupported. Remember that you must be logged in as a Project’s owner to select it as a cross-promotional option.

3. Click **SAVE** to apply your selections.
 
![Adding apps to promote your game in.](https://github.com/Applifier/unity-ads/wiki/monetization/AddProjects.png)

**Adding creative packs**
Creative packs are the content of your cross-promotional campaign. Creative packs are covered in depth, including specs and setup instructions, in the [**Configuring Campaigns**](https://unityads.unity3d.com/help/advertising/configuring-campaigns) documentation.

**Note**: While most advertising campaigns share creative assets from the same pool, cross-promotion campaigns draw from a separate resource. This means that even if you already created an ad campaign for the target app, you’ll still have to upload its creative assets to the cross-promotion configuration interface. 

**Adding countries**
Add countries in which you’d like to advertise your target app:

1. Navigate to the **Countries** section of the campaign configuration page, then click **ADD** to bulk select countries, or use the search tool to find a specific country. 
2. Select as many countries as you’d like, then click **ADD COUNTRIES** to apply your selections. 

![Adding countries to your Campaign.](https://github.com/Applifier/unity-ads/wiki/monetization/AddCountries.png)

For more information on countries, see the **Bids** section of the [**Configuring Campaigns**](https://unityads.unity3d.com/help/advertising/configuring-campaigns#bids) documentation. Note however that Cross-Promotions do not currently use bids, as you do not need to bid on your own ad space when you deliver Cross-Promotion as backfill.

**Schedule**
A valid **Start date** is required for your cross-promotional campaign. This field defaults to the current date. An **End date** is optional. Click [here](https://unityads.unity3d.com/help/advertising/configuring-campaigns#scheduling) for more information on Scheduling settings. 

**Tracking links**
These URLs gauge campaign performance by tracking user interactions with your ad through this campaign:

- **Start** fires when the ad starts
- **View** fires when the ad ends
- **Click** fires when user clicks the download button

**Click** attribution is required, however Unity recommends using **Start** and **Click** attribution links in tandem to support higher conversion rates.

**Note**: If you use multiple Organizations to cross-promote, please be sure to [contact Ads support](mailto:unityads-support@unity3d.com) so they may ensure there are no complications with install tracking for your Campaigns.  

Click [here](https://unityads.unity3d.com/help/advertising/configuring-campaigns#tracking-links) for more information on Tracking links.

**Miscellaneous settings**
Other settings are optional but recommended:

- Click [here](https://unityads.unity3d.com/help/advertising/configuring-campaigns#campaign-details) for more information on **Campaign details** settings.
- Click [here](https://unityads.unity3d.com/help/advertising/configuring-campaigns#targeting) for more information on **Targeting** settings.
