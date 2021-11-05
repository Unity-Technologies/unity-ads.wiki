/*
Title: The Unity Dashboard guide  
Sort: 1
*/

## Dashboard redesign
The new [Unity Dashboard](https://dashboard.unity3d.com/) design unifies all your Unity services in a single interface, allowing you to navigate between them with greater ease and convenience. This section guides you through the highlights, new features, and navigation flows of the redesign. 

As you get used to navigating the redesigned dashboard, you may want to switch to the previous version for reference or comparison. During the beta period, you can freely switch between dashboards by selecting your user profile icon, then **Revert to Old Dashboard** from the dropdown (or **Try the new beta dashboard** to switch back).

![](https://github.com/Applifier/unity-ads/wiki/resources/DashboardReturnToOld.png)

For detailed information about each dashboard page, skip to the [Monetize dashboard walkthrough](#monetize-dashboard).

### What’s new?
If you’re wondering what’s new in the Unity Dashboard, take a guided tour to learn about the new layout and navigation. 

To start, select the help icon from the [header menu](#header-menu), then **Dashboard tour**.

![](https://github.com/Applifier/unity-ads/wiki/resources/DashboardTour.png)

#### Home page
The new homepage lets you explore all Unity services available to you, along with a description and link to each service. You can filter which services to display by category, using the ribbon navigation. 

For example, if you select **Backend** from the ribbon, the landing page only displays Unity backend services to explore.

![](https://github.com/Applifier/unity-ads/wiki/resources/DashboardProductRibbon.png)

#### Header menu
The header menu persists throughout the dashboard, so you can access its tools at any time, from anywhere in your workflow.

#### Change History

Have you ever made a series of changes, then noticed a revenue difference, but you weren't sure which change might have led to that? Or, if you are in an organization with multiple users, have you ever needed to learn details about changes made by other members? 

With the new change history setting, you can look through recent activity to confirm or troubleshoot changes so that you can correlate them to different results, leading to useful insights.

To access this feature,  click the clock icon at the top of the Monetization dashboard. 

![Change clock](https://github.com/Applifier/unity-ads/wiki/advertising/ChangeLogClock.png)

After you access **Change history**, you can further refine results by selecting a tab at the top. 

![One row](https://github.com/Applifier/unity-ads/wiki/advertising/ChangeLogOneRow.png)

For example, if you select the tab **Item:Geo collections**, you'll see additions, changes, and edits. 

![Change Log geo](https://github.com/Applifier/unity-ads/wiki/advertising/ChangeLogEdited.png)

#### Navigation menu
The overflow menu (☰) now includes navigation to all services from anywhere in the dashboard, organized by service category. The navigation menu offers more intuitive workflows with project-level navigation to distinguish between Organization- and project-level operations. Select any service to expand its context menu and choose an operation specific to your Organization or desired project.

![](https://github.com/Applifier/unity-ads/wiki/resources/DashboardNav.png)

Menu personalization lets you customize the navigation menu. 

1. Pin frequently-used services to the top of the menu for quick access.
2. Drag to reorder pinned services.
3. Collapse lesser-used services for a cleaner interface.

![](https://github.com/Applifier/unity-ads/wiki/resources/DashboardMenuCustomization.png)

Select **Billing** to manage your Organization’s invoices, or purchase Unity Game Simulation, Cloud Content Delivery, and Unity Simulation services directly from the dashboard.

![](https://github.com/Applifier/unity-ads/wiki/resources/DashboardBilling.png)

The dedicated **Settings** menu item takes you directly to an Organization’s or project’s settings. If you select a project settings option, a selection modal allows you to specify which project you want to configure.

![](https://github.com/Applifier/unity-ads/wiki/resources/DashboardSettings.png)

Switch between projects at any time from any page, directly from the header menu.

![](https://github.com/Applifier/unity-ads/wiki/resources/DashboardProjectSelector.png)

#### Create project
Click Create project at any time from any page, directly from the header menu.

![](https://github.com/Applifier/unity-ads/wiki/resources/DashboardCreateProject.png)

#### Contact support
Click the help icon in the header menu to contact support.

![](https://github.com/Applifier/unity-ads/wiki/resources/DashboardContactSupport.png)

## Monetize dashboard
Access the Monetize dashboard from the navigation menu (☰) by selecting **Monetize**. If you're using the old dashboard interface, click the **Operate** tab. 

### Dashboard home page
The **Dashboard** home page displays your Organization’s at-a-glance revenue report. The overview shows the following performance metrics across your Organization’s entire project portfolio:

* Ad revenue over the last 24 hours
* Ad revenue over the last 30 days
* Average daily active users (DAU)
* Available balance (see documentation on [automated payouts](http://unityads.unity3d.com/help/resources/revenue-and-payment#automated-payouts))

##### iOS Privacy Report
Beginning with iOS 14, Apple will begin phasing in a [requirement](https://developer.apple.com/app-store/user-privacy-and-data-use/) that mobile apps, including games, prompt users to decide if they want to opt out of advertiser tracking. Advertiser tracking means that an app is collecting the IDFA (Identifier for Advertisers) of the user, and that advertisers can follow (or track) that IDFA as they visit different apps. 

This framework is known also as **App Tracking Transparency**, or [ATT](https://developer.apple.com/app-store/user-privacy-and-data-use/). **App Tracking** means that an app is collecting the IDFA (Identifier for Advertisers) of the user, and that advertisers can follow that IDFA as they visit different apps. **Cross-app trackin**g allows advertisers to utilize knowledge of probable preferences and interests across applications for ad targeting. 

Prior to iOS 14, users could opt out of tracking by navigating to a setting called Limited Ad Tracking (LAT) on their phone. With iOS 14, the game or app is required to present a message the first time the user opens the app:

![](https://github.com/Applifier/unity-ads/wiki/resources/DashboardATTPermissions.png)

An _**ATT-enabled**_ user is a user who has clicked **Allow Tracking**. 

SDK 3.5.1 and higher support the new iOS 14 features. Please [check here](https://unity.com/products/monetization) for updates, and [here for more information](https://unityads.unity3d.com/help/monetization/getting-started).

**Discovering the impact of privacy selections**

Use Unity's new privacy dashboard to learn how a user's ATT choices impact revenue. The dashboard displays: 
* The number of users who opt in or opt out of tracking
* How opting in or out of tracking affects revenue

Note: Apple has not yet enforced the App Tracking Transparency framework for iOS 14. The data that you will see is preliminary, based on limited sample sizes, and might not be a true indicator of performance after the release of this framework. 

![](https://github.com/Applifier/unity-ads/wiki/resources/DashboardATTPrivacyPage.png)

1. Displays a chart of your iOS 14 ATT user statuses (see table on app-tracking statuses below).
2. Click** See More** to view the more detailed App Tracking Transparency (ATT) Report.
3. Compare the eCPM of those who have enabled tracking to those who have not. 

| **App Tracking Status** | **Chart Color** | **Description**|**SDK Related Notes**|
| ------------------ | -------------- | --------------- |------|
| Tracking Enabled | Green| User authorizes access.  App-related data can be used for tracking the user or the device.|If the app is not on SDK 3.4.8 or above and the user's IDFA is present, we will infer a user has Allowed Tracking.|
|Tracking Not Enabled| Blue | User denies access. Or, user is restricted (for example, COPPA). Or, user enabled LAT prior to iOS14. In these cases, access to app-related data that can be used for tracking the user or the device is denied. |If an app is not on SDK 3.4.8 or above, we will infer a user has chosen Tracking Not Enabled when their IDFA is not present (if it is all zeros)
| Unavailable | Gray | User has not yet received an authorization request to authorize access to app-related data. Due to the delay in the enforcement of the ATT framework, the majority of users are likely to be in this category since they have not yet received an authorization request. |As apps upgrade to SDK 3.4.8 and later, users may shift from the other statuses to Unavailable.

Also see [App Tracking Transparency Report](#app-tracking-transparency-report).

#### Top 5 Movers and Shakers
This report interface shows the 5 projects with have the largest percentage change in ad revenue over the last 7 days. This includes both revenue increases and decreases. 

#### Favorite projects
Specify Projects to highlight in your Organization dashboard by clicking **Add favorites** (or navigating to the **Projects** menu), then clicking the star icon next to desired Projects. 

You can filter the following metrics by date range and platform:

* **Ad revenue** displays the total revenue from ads.
* **Revenue** displays the total revenue from ads and IAP.
* **New Users** displays the unique users that installed your game.
* **Average DAU** displays the daily active users.
* **ARPDAU** displays the average revenue per daily active user.

#### Ads performance
This report tracks ad performance metrics across your Organization’s portfolio. You can filter the following metrics by date range and platform:

* **Ads Revenue** shows the total revenue from ads.
* **eCPM** (effective cost per mille) shows the average revenue you generate per 1000 impressions.
* **Impressions** shows the number of times a video ad played.
* **Fill Rate** shows the rate of available ads served divided by the number of ad requests. 

To view a more detailed report, click **See more** or navigate to the **Ad Revenue** section.

#### App Health
This report provides a snapshot of your apps' performance over the specified period, compared to the previous equivalent period. You can filter the following metrics by date range and platform:

* **Average DAU** displays the daily active users.
* **New Users** displays the unique users that installed your game.
* **Sessions** displays the number of unique play sessions your users engaged in.
* **MAU** displays the monthly active users.

#### App Tracking Transparency Report

The ATT report compares metrics for iOS 14+ users across all your projects by ATT status over the last 7 days. 
Use the drop-down menu on the left to filter data by metric (Revenue, eCPM, or Impressions). 
Use the drop-down menu on the right to filter projects. 

![](https://github.com/Applifier/unity-ads/wiki/resources/DashboardPrivacyATT.png)

**Tip:** Hover over a section of a report to view more details. 

Click the download button at the bottom of the report to save the report in CSV format. This will automatically download reports for your top 5 games, unless you specify otherwise in the projects filter.

For more about this topic, including how to interpret ATT status, [see this section](#discovering-the-impact-of-privacy-selections). 

### Projects
Select **Projects** from the left navigation bar to view a list of your Organization’s projects. The list view provides at-a-glance information about each project’s **Total Revenue**, **Ad Revenue**, **New Users**, **Average DAU** (average daily active users), and **ARPDAU** (average revenue per daily active user).

Select any Project from the list to manage that project’s monetization settings (see section on [**Project-level navigation**](#project-level-navigation)).

#### Adding projects
Click **New Project** to create a project under your selected Organization. You must have a Manager or Owner role to create new projects for your Organization.

Enter the following information in the **Add new project** prompt:

![](https://github.com/Applifier/unity-ads/wiki/resources/AddNewProject.png)

1. **Project name** is the title that will appear on the dashboard.
2. Click **Copy the settings from an existing project** to copy advertising strategies from an existing project to the new project. This can save you significant time when creating similar projects. After you enable the copy option, select the project you want to duplicate. This will copy all aspects of the original project except the [COPPA](#project-info) setting, [App store compliance](#app-store-compliance) settings, and privacy settings.<br><br>**Note:** You can only duplicate settings from another project during the creation of a new project. 
3. An **Apple App Store ID** is optional, but recommended for published games to maximize access to third-party advertising partners.
4. A **Google Play Store ID** is optional, but recommended for published games to maximize access to third-party advertising partners.<br><br>**Note**: You can always add store IDs later by selecting the project, then **Monetization** > **Platforms** > **ADD STORE DETAILS**. For more information on locating the relative store IDs, see  [store IDs](#store-ids).<br><br>
5. Check the COPPA compliance designation if your game will target an audience under 13 years old in the United States. 

Click **Add Project** to create your project. Creating a project in the Monetize dashboard automatically enables monetization services.

### Enabling an existing project
Projects created in the Unity Editor do not enable monetization services by default. If a project’s monetization services are not enabled, selecting it in the dashboard will prompt you to enable them. 

Click **TURN ON OPERATE**, then set the app store IDs and COPPA compliance designation appropriately to enable services.  

### Editing projects
To edit your project name, transfer it to a different organization, or archive it, select the header menu (☰), then **Settings** > **Project** > **General**.

#### Editing project names
Use the **Rename this project** field to edit the project's name. Your new project name must be unique within your Organization.

#### Transferring projects
Use the **Select an organization** dropdown to transfer the project to another Organization. You can only transfer a project to another Organization where you are also an owner or manager.

#### Archiving projects
Use the **Archive** button to archive old projects that are cluttering your dashboard. To view archived projects, elect the header menu (☰), then **Settings** > **Organization** > **Projects**, and check the **Show archived** box. To unarchive a project, click the **Unarchive** button that appears next to it.

### Ad Revenue
The ad revenue report gives you detailed ad performance metrics for your Organization. Use the filters to isolate data by date range, platform, countries, projects, or [ad format](http://unityads.unity3d.com/help/monetization/content-types). 

The chart provides a visualization of each performance metric. Use the dropdown menu to plot results by date, platform, country, Ad Unit, or project. Click the chart icons to toggle between bar and line graphs.

The table below provides performance metric data as well. Click the tabs to parse results by date, project, platform, country, Ad Unit, or [ad format](http://unityads.unity3d.com/help/monetization/content-types).

### Ads Data Export
#### Email & CSV
Select **Ads Data Export** > **Email & CSV** from the left navigation bar to export a monetization report for your Organization. 

For more information on configuring reports, see documentation on [**Monetization statistics**](https://unityads.unity3d.com/help/resources/statistics).

#### Test Devices
Select **Ads Data Export** > **Test Devices** from the left navigation bar to register an iOS or Android device for testing your Unity Ads or IAP integration without monetizing the device. This is important for testing integration in unpublished games, to avoid being flagged for fraud.  Click **Add New Device** to register a new test device.

Enter your device's name in the first input field, and your IDFA (ID for advertising) in the second input field. For more information on locating your device's IDFA, see documentation on [How to find your mobile device identifiers](https://www.mparticle.com/resources/how-to-find-your-mobile-device-identifiers).

#### API Access
Select **Ads Data Export** > **API Access** from the left navigation bar to locate your Organization’s API key. This key is required for generating reports through the [Monetization statistics API](https://unityads.unity3d.com/help/resources/statistics#using-the-monetization-stats-api).

### Finance
Select **Finance** from the left navigation bar to configure [automated payouts](https://unityads.unity3d.com/help/resources/revenue-and-payment#automated-payouts) and view payout transaction history. For more information, see documentation on [revenue and payment](https://unityads.unity3d.com/help/resources/revenue-and-payment).

#### Revenue transfers
Unity allows you to allocate a portion of your ad revenue into an advertising budget on the [Acquire dashboard](https://acquire.dashboard.unity3d.com/). For more information, see documentation on [transferring revenue](https://unityads.unity3d.com/help/resources/revenue-and-payment#revenue-transfers).   

[Learn more](https://blogs.unity3d.com/2020/01/08/7-steps-to-grow-your-game-with-paid-user-acquisition/) about driving user acquisition with Unity advertising.

### Settings
The Settings menu contains information pertinent to your Organization and related services. Note that these settings are different than those accessed through the navigation (☰) menu.

#### Organization info
* **Organization name** is your Organization’s identifier on the developer dashboard.
* **Organization Core ID** is required to pull data from the [Monetization Statistics API](http://unityads.unity3d.com/help/resources/statistics#using-the-monetization-stats-api).
* **Developer ID** is required for implementing the `app-ads.txt` spec for Unified Auction Exchange’s [Authorized Sellers for Ads](https://unityads.unity3d.com/help/resources/monetization-faq#authorized-sellers-for-apps-faqs) certification. 

#### app-ads.txt
Game Developers should implement `app-ads.txt` as directed in order to optimize potential for revenue from Brand advertising. By the first half of 2020, many DSPs will start to only buy inventory properly authorized in the app-ads.txt. For more information about how to implement `app-ads.txt`, please see this [FAQ](https://unityads.unity3d.com/help/resources/monetization-faq?#authorized-sellers-for-apps-faqs). 

#### Blocking
Blocking allows you to block ad content, ensuring a safe experience for your players. Any content that matches the fields will be blocked from appearing in your game. You can block by app store ID, creative pack ID, Unity Organization, or advertiser domain. You can click **Download** to download a CSV template to bulk-update blocking settings, then **Upload** to the revised template to update the dashboard. Changes to these settings apply to all projects in the Organization.   

## Project-level navigation
Select a project to view that project’s dashboard. Use the left navigation bar to select your desired option.

![](https://github.com/Applifier/unity-ads/wiki/resources/ProjectNav.png)

**Note**: You can use the header navigation to switch between projects at any time, or select **Organization Level** to return to your Organization's dashboard.

### Overview
Select **Overview** from the left navigation bar to display your project’s at-a-glance revenue report. You can view statistics on **Total Revenue**, **Average DAU** (daily active users), or **Day 1 Retention** for the selected project. You can also filter the data by platform or date range.

![](https://github.com/Applifier/unity-ads/wiki/resources/ProjectOverview.png)

### Reporting
#### Ad revenue report
Select **Reporting** > **Ad Revenue** from the left navigation bar to view a breakdown of ad revenue for the selected project. 

![](https://github.com/Applifier/unity-ads/wiki/resources/ProjectAdRevenue.png)

Use the filters to isolate data by date range, platform, country, Ad Unit, or content type. 

* **Ads Revenue** shows the total revenue from ads.
* **Impressions** shows the number of times a video ad played.
* **eCPM** (effective cost per mille) shows the average revenue you generate per 1000 impressions.
* **Fill Rate** shows the rate of available ads served divided by the number of ad requests. 
* **Impressions/DAU** shows the average number of impressions per daily active user. 

The chart (top) provides a visualization of each performance metric. Use the dropdown menu to plot results by date, platform, country, Ad Unit, or project. Click the chart icons to toggle between bar and line graphs.

The table (bottom) provides performance metric data as an exportable CSV file. Click the tabs to parse results by date, project, platform, country, Ad Unit, or content type. Click the download icon to export the data into a CSV file.

#### IAP purchases report
Select **Reporting** > **IAP Purchases** from the left navigation bar to view a breakdown of In-App Purchasing ([IAP](https://docs.unity3d.com/Manual/UnityIAP.html)) revenue for your project. 

![](https://github.com/Applifier/unity-ads/wiki/resources/IAPRevenue.png)

You can filter data by date range, and display it as a spline chart, bar chart, or stacked chart.

### Monetization
#### Ad Units
Select **Monetization** > **Ad Units** from the left navigation bar to create and manage Ad Units for your project. 

For more information, see documentation on [Ad Units](https://unityads.unity3d.com/help/monetization/ad-units-management).

You can also find your project’s [Game IDs](#game-ids) for iOS and Android here. 

#### Placement Management
**Note**: This page only apply to projects using mediation.

Select **Monetization** > **Placement Management** from the left navigation bar to create and manage Placements for your project. Placements define eCPM thresholds for advertisers to bid on [Ad Units](https://unityads.unity3d.com/help/monetization/ad-units-management). eCPM ([effective cost per mille](https://en.wikipedia.org/wiki/Cost_per_mille)) is the average price your game earns from advertisers per thousand impressions. When setting eCPM targets, Unity will target that price and optimize to deliver the maximum demand at the desired eCPM. 

For more information, see documentation on [Placement management and eCPM targets](https://unityads.unity3d.com/help/monetization/placement-management).

#### Geo Collections
Select **Monetization** > **Geo Collections** from the left navigation bar to create and manage Geo Collections for your project. Geo Collections are custom groups of countries to target in bulk. Geo Collections are particularly useful for setting up tiers of countries to use across multiple projects within your Organization, or for a collection of countries you use often for a given project.

For more information, see documentation on [Geo Collections](https://unityads.unity3d.com/help/resources/geo-collections).

#### Ad filters
Select **Monetization** > **Ad Filters** to refine your ad strategy by choosing your specific content and other blocking preferences. 

You can block store ids, bundles, and domains at the account level. If enabled, the account level blocks will take precedence and block content across all games for a publisher. 

**Note**: While ad filters are often advantageous, blocking content categories, blocking domains or specific games, or applying age limits can negatively impact your revenue by creating a smaller pool of bidders. For more information on this trade off, please read our [best practices guide](https://unityads.unity3d.com/help/resources/best-practices).

* **Blocking**: Blocking allows you to block ad content, ensuring a safe experience for your players. Any content that matches the fields will be blocked from appearing in your game. You can block by app store ID, creative pack ID, Unity Organization, or advertiser domain. To bulk-update settings, click **Download** to download a CSV template, then **Upload** to the revised template to update the dashboard. Changes to these settings only apply to the selected project.  Use the tabs at the top to block by Apple App Store ID , Google Play Store ID, or Advertiser Domain. 

![](https://github.com/Applifier/unity-ads/wiki/resources/ContentFilters2.png)

* **Category filtering**: Click the edit icon to edit category exclusions for each platform. Check the categories you wish to include, then click **Save** to confirm your settings.
* **Age limits**: Click the edit icon to specify the appropriate age limit for your game on each platform. Unity rates ad creatives as part of its [moderation](https://unityads.unity3d.com/help/advertising/campaign-design-guide#moderation) process. Advertisements targeting older audiences will not be allowed to bid on your impressions. Click **Save** to confirm your settings.

Both Google and Apple introduced requirements to ensure that apps that are directed at children and serve ads are safe to use. If you serve ads in your app and wish to participate in Google’s [Designed for Families](https://developer.android.com/google-play/guides/families) program or the [Apple Kids Category](https://developer.apple.com/app-store/review/guidelines/#kids-category), you must configure the [**Age designation** setting](https://unityads.unity3d.com/help/resources/dashboard-guide#project-info) to **This app is directed to children under the age of 13**, and set your **Age limits** filter to **Do not show ads rated 13+** or stricter.

**Note**: Configuring the **Age designation** setting to **This app is directed to children under the age of 13** does not automatically set your age filters accordingly. If you wish to participate in these categories, you must also set the age filter manually here in the Age limits field. 

**Important**: Unity does not provide legal advice. Therefore the information on this page is not a substitute for reading the Apple App Store or Google Play guidelines, applicable publisher terms, or seeking your own legal counsel to determine the legal requirements of your business and processes, and how to address them.

If you have additional questions or unique requests regarding ad filtering, [contact Unity Ads support](mailto:unityads-support@unity3d.com).

### Project Settings
From the left navigation bar, select **Project Settings** to view and configure monetization settings for your project.

#### Game IDs
You need the **Game ID** for each platform to [initialize the Unity Ads](https://unityads.unity3d.com/help/unity/integration-guide-unity#initializing-the-sdk) and [Unity IAP](https://docs.unity3d.com/Manual/UnityIAPInitialization.html) SDKs in your code. You cannot edit these IDs.

![](https://github.com/Applifier/unity-ads/wiki/resources/GameID.png)

#### Project info
Find the following properties for your project here:

- **Project name** is the name of your project. Though you cannot edit this setting here, Organization Owners can do so by navigating to the [Develop dashboard tab](https://developer.cloud.unity3d.com/), then selecting **Settings** > **General**, and following the prompts to rename your project. 
- **Project ID** is a unique Unity identifier for your project. 
- **Age designation** indicates whether your project is directed at children under the age of 13 in the United States (required for [COPPA](https://www.ftc.gov/enforcement/rules/rulemaking-regulatory-reform-proceedings/childrens-online-privacy-protection-rule) compliance).<br><br>**Important**: Only the project's [Organization Owner](https://docs.unity3d.com/Manual/OrgsManagingyourOrganization.html) can edit the age designation setting.<br><br>**Note**: Opting in to the Apple Kids Category or Google Designed for Family program will automatically configure the Age designation setting to **This app is directed to children under the age of 13**. For more information, see section on app store compliance, below.

#### App store compliance
Both Google and Apple introduced requirements to ensure that apps that are directed at children and serve ads are safe to use. If you serve ads in your app and wish to participate in Google’s [Designed for Families](https://developer.android.com/google-play/guides/families) program or the [Apple Kids Category](https://developer.apple.com/app-store/review/guidelines/#kids-category), you must set your [age limits filter](#ad-filters) to **Do not show ads rated 13+** or stricter. Selecting one of these programs in your **Project Settings** will automatically configure the **Age designation** setting to **This app is directed to children under the age of 13**, and set your **Age limits** [filter](#ad-filters) to **Do not show ads rated 13+** or stricter. For more information on age rated content, see documentation on [moderation](https://unityads.unity3d.com/help/advertising/campaign-design-guide#moderation).

**Note**: Apple requests documentation links demonstrating that the ad network (Unity) complies with the [requirements](https://developer.apple.com/app-store/review/guidelines/#kids-category) outlined. You may provide a [link to this section](https://unityads.unity3d.com/help/resources/dashboard-guide#app-store-compliance) in the review notes of your submission.  

**Important**: Unity does not provide legal advice. Therefore, the information on this page is not a substitute for reading the Apple App Store or Google Play guidelines, applicable publisher terms, or seeking your own legal counsel to determine the legal requirements of your business and processes, and how to address them.

**Note:** You do not have to change each placement. Formats are set for an ad-unit and then configured within them, placements are assigned to those ad-units and inherit the settings of that ad-unit. This means you can adjust the ad settings of 100 placements with one click vs having to set them individually within each placement.

For more information about Google Designed for Families, navigate to [Ads and Monetization](https://support.google.com/googleplay/android-developer/answer/11190649).

For more information about compliance settings, see this article about [changing ad settings to meet compliance requirements](https://unityads.unity3d.com/help/monetization/ad-units-management#changing-skippable-settings-if-needed-for-compliance).

#### Skippable rewarded ads

By default, rewarded ads are not skippable. However, here is how you can make them skippable if you wish to. 

1. With your project active in the **Monetization** menu, choose **Overview >Ad Units**. 
1. Navigate to **Ad Unit**. Choose the type of ad you want to change. 
 ![editing ad units](https://github.com/Applifier/unity-ads/wiki/monetization/ad-units-placement-edits.png)
1. Select **More** (the three vertical blocks).
 ![editing ad units](https://github.com/Applifier/unity-ads/wiki/monetization/ad-unit-rewarded-video.png)

For more information, see this article about [changing ad settings.](https://unityads.unity3d.com/help/monetization/ad-units-management#changing-skippable-settings-if-needed-for-compliance)

#### Store IDs
Optionally link your project to live Store IDs for the game’s Apple or Google Play app page. 

**Important**: Skipping this step does not prevent you from showing ads, however, some of Unity's advertising partners require this information. In order to maximize revenue opportunities, please make sure you include it when your game is live.

Extract the **Apple App Store ID** from your game’s URL, as shown in the highlighted section of the following URL:

![](https://github.com/Applifier/unity-ads/wiki/resources/AppleStoreID.png)

Extract the **Google Play Store ID** from your game’s URL, as shown in the highlighted section of the following URL:

![](https://github.com/Applifier/unity-ads/wiki/resources/GoogleStoreID.png)

**Note**: If you recently published your app, Unity may be unable to look up its ID. Should you encounter this error, please try again 5-7 days after the publish date.

#### Test mode
Test mode allows you to test your integration without serving live ads. Use this setting to override programmatic settings on a device, by toggling **Override client test mode**, then checking **Force test mode ON (i.e. use test ads) for all devices**. It is important to enable test mode before testing integration to avoid getting flagged for fraud.

![](https://github.com/Applifier/unity-ads/wiki/resources/TestMode.png)

#### Acquire optimization
For publishers that also advertise with Unity, allowing Unity to collect revenue-optimizing data can increase Unified Auction campaign performance. Enabling this setting allows Unity to collect session data that enhances your Acquire campaigns, to better define the value of new users in your game and similar users from other games in Unity’s network.

To do so, ensure that your project has the Ads SDK installed, and an active Acquire campaign. Select **Project Settings** from the left navigation menu, then scroll to **Acquire Optimization** and enable the setting for each platform.

**Note**: Unity recommends including an app-specific shared secret key for games on the Apple app store, so that Unity can verify subscription purchases. To locate your secret key:

1. Sign in to your [Apple developer account](https://developer.apple.com/account/#/welcome) and select **App Store Connect** from the left navigation menu.
2. Click **Go to App Store Connect**.
3. On the App Store Connect page, click **My Apps**. If you don't have an app, click the **+** button to create a new app.
4. Select **In-App Purchases** > **Manage** from the left navigation menu.
5. Click **App-Specific Shared Secret** to display the key.
6. Copy the key and paste it into your Acquire Optimization setting in the Monetize dashboard, in the **App-Specific Shared Secret** field for the Apple App Store.

![](https://github.com/Applifier/unity-ads/wiki/resources/AcquireOptimization.png)

For more information, reach out to your Unity representative.

#### Ad delivery status
The **Enable ad delivery** toggle allows you to temporarily stop serving ads to your application.



