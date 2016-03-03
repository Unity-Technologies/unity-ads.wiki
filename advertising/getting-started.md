/*  
Title: Getting Started  
Sort: 1  
*/

* [Getting started with advertising](# _Self-Service User Acquisition_)
* [Campaign design guide](https://unityads.unity3d.com/help/advertising/campaign-design-guide)
* [Campaign optimization](https://unityads.unity3d.com/help/advertising/campaign-optimization)
* [SDK install tracking](https://unityads.unity3d.com/help/advertising/sdk-install-tracking)
* [Server-to-Server (S2S) Install Tracking](https://unityads.unity3d.com/help/advertising/s2s-install-tracking)
* [Advertising Stats API](https://unityads.unity3d.com/help/advertising/stats-api)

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

![](http://cdn.applifier.com/files/add_game.png)

**Step 1:** Select "Games" from the left-hand side of the dashboard

**Step 2:** Hit "Add New Game" to begin the process of adding your game

**Step 3:** Select which platform your game is live on and input your game's store URL. Then, scrape the app store using the "Look Up Application" button

![](http://cdn.applifier.com/files/add_game_2.png)

**Step 4:** Review your game's information, then select the appropriate COPPA targeting for your game and hit "Continue"

[⇧ Back to top](#getting-started-with-unity-ads-self-service-user-acquisition)

## Add Video Creatives
After you've added your game, the next step in starting a UA campaign will be to add the creative assets. These are the videos and end cards that will be shown when the campaigns have begun.

**Step 1:** Head into the game you just added. To do this, select "Games" from the left-hand side of the dashboard, select the game by clicking on the game name, and then head over to the "Ad Creatives"  

![](http://cdn.applifier.com/files/add_creative.png)

**Step 2:** By default, we create an empty creative pack for you. Select this creative pack by clicking on "Video Creative Packs"

**Step 3:** Once you're inside of the default creative pack, you can drag and drop your video and end cards into their respective field. For more information on our creative specs, check out the [Video Creative Documentation](https://github.com/Applifier/unity-ads/wiki/Campaign-Creatives-for-video-ads). Make sure to save your creative pack after everything has uploaded properly (you'll see "Asset uploaded successfully")



[⇧ Back to top](#getting-started-with-unity-ads-self-service-user-acquisition)

## Set Up a Campaign
Now that you've added your game to the dashboard and creatives to your game, its time to set up a new campaign.

![](http://cdn.applifier.com/files/add_campaign.png)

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
![](http://cdn.applifier.com/files/countries_and_prices.png)

Search the country you want to target by using the "Type country to search" box and hit enter to add that country to the targeting list. You can then change the bid by clicking on the country code box. This will bring up a pop-up window where you can change the bid. Hit "OK" to save the bid for that country.

**Targeting:**
![](http://cdn.applifier.com/files/targeting.png)

* Operating System Targeting: The minimum and maximum Operating System targeting parameter allows you to target a specific range of operating systems

* Device Targeting: The device targeting section allows you to target a series of devices (iPad, iPhone, iPad) or a specific device (iPhone 6, iPad Mini 3). This granular targeting is only available on iOS, but will be coming to Android in the near future. Android targeting is broken down by screen size.

* Connection Targeting: This allows you to target users that are connected to WiFi or a cellular connection. If your game is above the download limits (iOS - 100mb/ Google Play - 50mb), then we suggest targeting WiFi only, as users on cellular wouldn't be able to download your game (which lowers conversion rates and makes you less competitive in our network).

**Third Party Tracking Url:** This is where you will input your tracking URL. This is required for all campaigns that do not have the Unity Ads SDK integrated. For more information on how to set up tracking links, please check out our [S2S Install Tracking](http://unityads.unity3d.com/help/Documentation%20for%20Advertisers/Server-to-Server-Install-Tracking).

[⇧ Back to top](#getting-started-with-unity-ads-self-service-user-acquisition)
## Submit For Moderation

Once your campaign has been completely set up, you'll be able to submit it for moderation. Save your campaign, then head to the top of the campaign's page. There you will see a "Submit for Moderation" button. Someone from the Unity Ads team will moderate your campaign within 24-48 hours.
![](http://cdn.applifier.com/files/moderation.png)

[⇧ Back to top](#getting-started-with-unity-ads-self-service-user-acquisition)
