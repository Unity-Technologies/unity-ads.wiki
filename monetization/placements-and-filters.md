/*
Title: Placements and filters
Sort: 60
*/


## Overview

Placements are triggered events within your game that display ads from the Unity network. How you choose to implement them is entirely up to you. Our [**Best practices guide**](https://unityads.unity3d.com/help/monetization/best-practices) provides some advice and examples of effective implementation. Settings in the [**Operate** tab](https://operate.dashboard.unity3d.com) of the Developer Dashboard control how those Placements display ad content. 

## Managing Placements
1. From the [**Operate** tab](https://operate.dashboard.unity3d.com) of the Developer Dashboard, select your Project.
2. Select **Monetization** from the left navigation bar to view a list of your Project's monetization options.
3. Select **Placements** to manage and create ad Placements.

![Navigating to Placements on the dashboard.](https://github.com/Applifier/unity-ads/wiki/monetization/Navigation.png)

### Default Placements
The **Placements** menu displays a list of all Placements associated with the Project and its platforms. Newly created Projects include two default Placements:

- **Video**, which allows users to skip the ad after 5 seconds
- **Rewarded Video**, which requires user opt-in to watch a video in exchange for incentives, but does not allow skipping

Rewarded Video Placements are often the most effective implementation of Unity Ads in your game. Learn more about why in our [**Best practices guide**](https://unityads.unity3d.com/help/monetization/design-guide).

### Creating new Placements
To create a new Placement, click **ADD PLACEMENT** to open the **Create new placement** configuration window. 

![Creating a new Placement.](https://github.com/Applifier/unity-ads/wiki/monetization/NewPlacement.png)

Next, populate the following information:
 
- The **Placement name** you specify auto-generates a **Placement ID**, which you call in your code implementation. Note that you can change **Placement name** later, but once you create the Placement, you cannot change the corresponding **Placement ID**.
- Select **Non-skippable (Rewarded ad)** to make the ads displayed through this Placement unskippable. This setting is usually used for a rewarded ad.
- Select **Skippable (Interstitial ad)** to make the ads displayed through this Placement skippable.

![Configuring a new Placement.](https://github.com/Applifier/unity-ads/wiki/monetization/NewPlacementConfig.png)

### Editing existing Placements
From the **Placements** menu on the dashboard, click on the Placement you wish to edit to bring up the **General settings** configuration menu.

![Placement configuration settings.](https://github.com/Applifier/unity-ads/wiki/monetization/PlacementSettings.png)

The available settings are defined below.

#### 1. Platform-specific settings
To configure settings specific to each platform (iOS and Android), click the Options icon in the upper-right corner of the General Settings menu, then click **USE PLATFORM SETTINGS**.  

![Create a new Placement.](https://github.com/Applifier/unity-ads/wiki/monetization/PlatformSpecific.png)

Once you enable platform-specific settings, you must configure separate settings for each platform.

#### 2. Status
By default, a new Placement's status is **Live**. Click the Edit icon, then uncheck **Enable placement** and click **SAVE** to change its status to **Disabled**. Disabled Placements will not show ads or [IAP Promos](https://docs.unity3d.com/2018.1/Documentation/Manual/IAPPromo.html). 

#### 3. Placement Name
Click the Edit icon to change the Placement name. Changing this setting does not impact the Placement ID.

#### 4. Ad Types
By default, a new Placement's ad types are **Video** and **Playable**. Click the Edit icon to check each ad type you wish to include.

- **Video** ads are full screen video advertisements.
- **Display** ads are full screen static images.
- **Playable** ads are full screen interactive advertisements.

**Note**: For rewarded ads, Unity recommends using a mix of Video and Playable ads; for interstitial ads, Unity recommends a mix of Video and Display ads.

#### 5. Muting
By default, a new Placement is not muted. Click the Edit icon, then check **Mute audio** if you want ads in this Placement to default to muted audio. 

#### 6. Allow skip
Click the Edit icon to specify the number of seconds after which users can skip ads in this Placement. 

**Note**: Set this option to **No** (video is not skippable) if you wish to run [rewarded ads](https://unityads.unity3d.com/help/monetization/best-practices#rewarded-ads) in this Placement. 

## Filtering ad content
Unity Ads provides tools to refine your ad strategy by targeting specific demographics with specific content.
 
1. From the [**Operate** tab](https://operate.dashboard.unity3d.com) of the Developer Dashboard, select your Project.
2. Select **Platforms** from the left navigation bar to view a list of your Project's active platforms.
3. Select the platform you wish to filter.
4. Select the **AD FILTERING** tab to bring up the configuration menu. Here you can exclude ad categories to suit your game's target audience, using the following filter criteria:
   - **A)** Check options in the **GAME CATEGORIES** section to filter out ad content for games of a certain genre.
   - **B)** Check options in the **OTHER CATEGORIES** section to filter out ad content for games containing certain content or themes.
   - **C)** Check options in the **EXCLUDE CONTENT** section to filter out ad content for apps targeting specific age ratings. 
5. Select **SAVE** to apply your selected filters.

![Ad content filters](https://github.com/Applifier/unity-ads/wiki/monetization/AdContentFilters.png)

<p align="center"><i>Applying ad content filters in the dashboard.</i></p>

Using a combination of these three sections is the best way to ensure certain content gets excluded. For example, if your game targets users under 13 years old, checking the following would safely  reduce the possibility of them seeing ad content related to gambling:

- [GAME CATEGORIES] Casino
- [OTHER CATEGORIES] Lottery and Gambling 
- [EXCLUDE CONTENT] Do not show ads rated 13+

**Note**: Filtering ad content is often advantageous, but it can negatively impact revenue by creating smaller ad pools to draw from. For more information on this trade off, please read our **[Best practices guide](https://unityads.unity3d.com/help/monetization/best-practices)**.

Please contact [Unity Ads support](mailto:unityads-support@unity3d.com) if you have additional questions or unique requests regarding ad filtering.

## Implementing Placements in-game
### Initialization
Your game must initialize Unity Ads for the service to work properly. If you enable Unity Ads through the Services window (**Window** > **Services**), the service is auto-initialized. If you enable Unity Ads through the dashboard, you must call the initialize function from your Ads Manager class. Please refer to the integration guides for information on executing this for your platform.

### Calling Placements in code
To trigger a Placement in your game, implement the following code, using the desired Placement ID string established on the dashboard:

```
// Display an ad using placementID Placement
if(Advertisement.IsReady(“placementID”))
{
	Advertisement.Show(“placementID”);
}
```

If you do not specify a Placement ID, Unity Ads selects the default Placement specified in your Dashboard settings. For example:

```
// Display an ad using the default Placement
if(Advertisement.IsReady())
{
	Advertisement.Show();
}
```

For a new Project, this code calls the “video” Placement ID, as it is the default setting.

This is the same in C#, Obj-C, Swift, & Java:

#### Unity (C#)
```
if(Advertisement.IsReady("placementID")) 
{
	Advertisement.Show("placementID");
}
```

#### iOS (Obj-C)
```
if ([UnityAds isReady]) 
{
	[UnityAds show:self placementId:@"placementID"];
}
```

#### Android (Java)
```
if (UnityAds.isReady()) 
{
	UnityAds.show(this, "placementID");
}
```

## Fill rate
Unity Ads has a global fill rate of greater than 95%, but some regions outside of America and Europe that might have smaller ad pools won't always have ads available. It's important to check whether ads are available before showing ads to your users.

For more tips on maximizing impressions, see the **[Best practices guide](https://unityads.unity3d.com/help/monetization/best-practices)**. If you are interested in further restricting the maximum number of ads users can view, please contact [Unity Ads support](mailto:unityads-support@unity3d.com). 