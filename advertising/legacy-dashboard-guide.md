/*  
Title: Legacy dashboard guide  
Sort: 7  
*/


# Overview
This article details how to create and manage campaigns for advertisers whose content hasn't yet been migrated to the new [Campaigns dashboard](https://advertiser.unityads.unity3d.com/). We highly recommend using our new self-service dashboard. Please contact the [Ad Ops team](adops@unity3d.com) if you have questions regarding campaign migration.

# Adding an app
To add an app for campaigns, follow these steps:

1. From the [dashboard](https://advertiser.unityads.unity3d.com/), select **Games** from the left navigation bar.
2. Select Add New Game.

![Adding a new app.](https://cdn.applifier.com/files/add_game.png)
<p align="center"><i>Adding a new app.</i></p>

3. Select your game’s live platform and enter its store URL, then select **Look Up Application**.

![Adding a new app.](https://cdn.applifier.com/files/add_game_2.png)

4. Review your game's information, then select the appropriate COPPA setting for your game and select Continue.

# Adding creative packs
Once you've added your game, add creative assets for your campaigns: 

1. From the [dashboard](https://advertiser.unityads.unity3d.com/), select **Games** from the left navigation bar.
2. Select the game you wish to add assets to. 
3. Select the **Ad Creatives** tab. By default, there are two empty creative packs. Select **Video Creative Packs**.

![Adding new creative assets.](https://cdn.applifier.com/files/add_creative.png)
<p align="center"><i>Adding new creative assets.</i></p>

4. Drag and drop your video and end card assets into their respective fields (for more information on creative specs, see the **[Creative packs](https://unityads.unity3d.com/help/advertising/configuring-campaigns#creative-packs)** section of the **Configuring campaigns** documentation).  
5. Save your creative pack after everything uploads properly.

# Setting up a campaign
Now that you've added your game to the dashboard and creatives to your game, it’s time to set up a new campaign.

1. From the [dashboard](https://advertiser.unityads.unity3d.com/), select **Games** from the left navigation bar.
2. Select the game you wish to add assets to. 
3. Select the **Ad Campaigns** tab, then select **+ Create a Campaign Now** and configure the following:

![Adding a new campaign.](https://cdn.applifier.com/files/add_campaign.png)
<p align="center"><i>Adding a new campaign.</i></p>

### Campaign Name
The name of your campaign (required).

### Ad Type 
The type of ad to run on our network (required; only video ads are available at this time).
### Campaign Type
The payment method to use for this campaign.

* **CPI**: Cost per install. You will only be charged when a user installs your app (recommended).
* **CPV**: Cost per completed view. You will be charged every time a user finishes one of your video ads.

### Budget Type
The type of budget to use for this campaign.

* **Single budget**: This budget will only be used for this campaign.
* **Shared budget**: This budget will be shared between multiple campaigns.

### Scheduling
The start and end dates for your campaign to run. The end date defaults to unspecified.

### Creatives pack
The video that will run on this specific campaign. If you’ve added more than one creative pack, select **Change** to choose which pack to use.

### Countries and prices
Select the countries you want this campaign to target, and set the prices for each region. Select  Change to open the expanded targeting window. 

![Adjusting bids by country.](https://cdn.applifier.com/files/countries_and_prices.png)
<p align="center"><i>Adjusting bids by country.</i></p>

Use the **Search** tool to search for the country you want to target and add it to the targeting list. You can then change the bid by selecting the country code box to open the bid window. Select **OK** to save the bid for that country.

### Targeting
Target devices that meet specified criteria.

### Operating System targeting
Use the minimum and maximum parameters to target a specific range of operating systems.

### Device targeting
Use the device targeting options to target a series of devices (for example, iPad or iPhone), or a specific device (for example, iPhone 6 or iPad Mini 3). This granular targeting is only available on iOS, but will be coming to Android in the near future. Android targeting is broken down by screen size.

### Connection targeting
Target users on **WiFi** or **cellular** connections. If your game is above the download limits (100 MB for iOS or 50 MB for Google Play), we suggest targeting **WiFi** only, as users on **cellular** wouldn't be able to download your game (which lowers conversion rates and makes you less competitive in our network).

![Targeting settings.](https://cdn.applifier.com/files/targeting.png)
<p align="center"><i>Targeting settings.</i></p>

### Third party tracking URL
Input your tracking URL. For more information on setting up tracking links, see documentation on **[Server-to-Server Install Tracking](https://unityads.unity3d.com/help/advertising/s2s-install-tracking)**.

# Submitting for moderation
Once your campaign is completely configured, you can submit it for moderation. Save your campaign, then navigate to the top of the campaign's page to select Submit for Moderation. The Unity Ads team will moderate your campaign within 24-48 hours.

![Submitting campaigns for moderation.](https://cdn.applifier.com/files/moderation.png)
<p align="center"><i>Submitting campaigns for moderation.</i></p>





<!-- OLD DOCUMENTATION MARKDOWN:

# _Self-Service User Acquisition_

This document serves to help marketers quickly get started with user acquisition campaigns through Unity Ads

## Outline
* [Sign Up and Verify Account](#sign-up-and-verify-account)
* [Add a Game](#add-a-game)
* [Add Video Creatives](#add-video-creatives)
* [Set Up a Campaign](#set-up-a-campaign)
* [Submit for Moderation](#submit-for-moderation)

## Sign Up and Verify Account
The first step in getting started with Unity Ads is to create an account. You can do this by following the steps below:

**Step 1:** [Create a Unity Developer Network account](https://accounts.unity3d.com/sign-up)

**Step 2:** Verify your UDN account via email

**Step 3:** [Sign in to the UDN](https://accounts.unity3d.com/sign-in)

**Step 4:** Head over to the [Unity Ads signup page](https://unityads.unity3d.com/admin/#signup) and register for the Unity Ads service


[⇧ Back to top](#getting-started-with-unity-ads-self-service-user-acquisition)

## Add a Game
The next step after creating and verifying your account is to add a game. All campaigns and creatives will be stored at the game level in the Unity Ads dashboard.

![](https://cdn.applifier.com/files/add_game.png)

**Step 1:** Select "Games" from the left-hand side of the dashboard

**Step 2:** Hit "Add New Game" to begin the process of adding your game

**Step 3:** Select which platform your game is live on and input your game's store URL. Then, scrape the app store using the "Look Up Application" button

![](https://cdn.applifier.com/files/add_game_2.png)

**Step 4:** Review your game's information, then select the appropriate COPPA targeting for your game and hit "Continue"

[⇧ Back to top](#getting-started-with-unity-ads-self-service-user-acquisition)

## Add Video Creatives
After you've added your game, the next step in starting a UA campaign will be to add the creative assets. These are the videos and end cards that will be shown when the campaigns have begun.

**Step 1:** Head into the game you just added. To do this, select "Games" from the left-hand side of the dashboard, select the game by clicking on the game name, and then head over to the "Ad Creatives"  

![](https://cdn.applifier.com/files/add_creative.png)

**Step 2:** By default, we create an empty creative pack for you. Select this creative pack by clicking on "Video Creative Packs"

**Step 3:** Once you're inside of the default creative pack, you can drag and drop your video and end cards into their respective field. For more information on our creative specs, check out the [Video Creative Documentation](https://unityads.unity3d.com/help/advertising/campaign-design-guide). Make sure to save your creative pack after everything has uploaded properly (you'll see "Asset uploaded successfully")


[⇧ Back to top](#getting-started-with-unity-ads-self-service-user-acquisition)

## Set Up a Campaign
Now that you've added your game to the dashboard and creatives to your game, its time to set up a new campaign.

![](https://cdn.applifier.com/files/add_campaign.png)

**Step 1:** Head back into your game, but this time select "Ad Campaigns", then select "+ Create a Campaign Now" and go through the campaign set up process:

**Campaign Name:** The name of your campaign (required)

**Ad Type:** The type of ad you'd like to run on our network (required - only video ads available at this time)

**Campaign Type:** The payment method you'd like to use for this campaign

* CPI - Cost per Install. You will only be charged when a user installs your app (recommended)

* CPV - Cost per Completed View. You will be charged every time a user completely watches one of your video ads

**Budget Type:** The type of budget you'd like to use for this campaign

* Single budget - this budget input will only be used for this campaign

* Shared budget - you can use this option if you wanted more than one campaign to share a single budget

**Scheduling:** The start and end date that you want to run your campaign for. By default, there won't be an end date

**Creatives Pack:** This is the video that will run on this specific campaign. You can select "Change" to change to a different creative pack. Keep in mind that you'll only see one creative pack by default, unless you've added more than one creative pack.

**Countries and Prices:** In this section, you can change the countries that you want this campaign to target, as well as set the prices for each of those countries. First, click on "Change", which will open up the expanded targeting window.
![](https://cdn.applifier.com/files/countries_and_prices.png)

Search the country you want to target by using the "Type country to search" box and hit enter to add that country to the targeting list. You can then change the bid by clicking on the country code box. This will bring up a pop-up window where you can change the bid. Hit "OK" to save the bid for that country.

**Targeting:**
![](https://cdn.applifier.com/files/targeting.png)

* Operating System Targeting: The minimum and maximum Operating System targeting parameter allows you to target a specific range of operating systems

* Device Targeting: The device targeting section allows you to target a series of devices (iPad, iPhone, iPad) or a specific device (iPhone 6, iPad Mini 3). This granular targeting is only available on iOS, but will be coming to Android in the near future. Android targeting is broken down by screen size.

* Connection Targeting: This allows you to target users that are connected to WiFi or a cellular connection. If your game is above the download limits (iOS - 100mb/ Google Play - 50mb), then we suggest targeting WiFi only, as users on cellular wouldn't be able to download your game (which lowers conversion rates and makes you less competitive in our network).

**Third Party Tracking Url:** This is where you will input your tracking URL. For more information on how to set up tracking links, please check out our [S2S Install Tracking](https://unityads.unity3d.com/help/Documentation%20for%20Advertisers/Server-to-Server-Install-Tracking).

[⇧ Back to top](#getting-started-with-unity-ads-self-service-user-acquisition)
## Submit For Moderation

Once your campaign has been completely set up, you'll be able to submit it for moderation. Save your campaign, then head to the top of the campaign's page. There you will see a "Submit for Moderation" button. Someone from the Unity Ads team will moderate your campaign within 24-48 hours.
![](https://cdn.applifier.com/files/moderation.png)

[⇧ Back to top](#getting-started-with-unity-ads-self-service-user-acquisition)
