/*
Title: Dashboard guide  
Sort: 1
*/

## Dashboard redesign

The new Unity Dashboard design unifies all your Unity services in a single interface, allowing you to navigate between them with greater ease and convenience. This document will guide you through the highlights, new features, and navigation flows of the new dashboard. 
As you get used to navigating the redesigned dashboard, it might be helpful to occasionally switch to the previous version for reference or comparison. During the beta period, you can freely switch between dashboards by selecting your user profile icon, then **Revert to Old Dashboard** from the dropdown (or **Try the new beta dashboard** to switch back).

<img src="https://github.com/Applifier/unity-ads/wiki/monetization/returnToOld.PNG" width="250" height="225" display="inline !important">
<img src="https://github.com/Applifier/unity-ads/wiki/monetization/returnToNew.PNG" width="250" height="225" display="inline !important">

For detailed information about each dashboard page, skip to the dashboard walkthrough.

### What’s new?
If you’re wondering what’s new in the Unity Dashboard, take a guided tour to learn about the new layout and navigation. 

To start, select the help icon, then **Dashboard tour**.

<img src="https://github.com/Applifier/unity-ads/wiki/monetization/newDashboardTour.PNG" width="325" height="138">

#### Home page

The new homepage lets you explore all Unity services available to you, along with a description and link to each service. You can filter which services to display by category, using the ribbon navigation. 

For example, if you select **Backend** from the ribbon, the landing page only displays Unity backend services to explore.

<img src="https://github.com/Applifier/unity-ads/wiki/monetization/backendRibbon.PNG" width="612" height="204">

#### Header menu

The header menu persists throughout the dashboard, so you can access its tools at any time, from anywhere in your workflow.

#### Navigation menu

The overflow menu (☰) now includes navigation to all services from anywhere in the dashboard,  organized by service category.

<img src="https://github.com/Applifier/unity-ads/wiki/monetization/newProductCategorization.PNG" width="550" height="500">

The navigation menu offers more intuitive workflows with project-level navigation to distinguish between Organization- and project-level operations. Select any service to expand its context menu and choose an operation specific to your Organization or desired project.

<img src="https://github.com/Applifier/unity-ads/wiki/monetization/newProjetNav.PNG" width="550" height="600">

Menu personalization lets you customize the navigation menu. Pin, hide, and reorder menu items for a cleaner interface with quick access to frequently used items.

<img src="https://github.com/Applifier/unity-ads/wiki/monetization/newServicePinning.PNG" width="550" height="500">

#### Billing

Select **Billing** to manage your Organization’s invoices, or purchase Unity Game Simulation, Cloud Content Delivery, and Unity Simulation services directly from the Unity Dashboard.

<img src="https://github.com/Applifier/unity-ads/wiki/monetization/newBilling.PNG" width="550" height="575">

#### Modify Settings
The dedicated Settings menu item lets you go directly to an Organization’s or project’s settings.

<img src="https://github.com/Applifier/unity-ads/wiki/monetization/newSettings.PNG" width="550" height="600">

#### Select project 
Switch between projects at any time from any page, directly from the header menu.

<img src="https://github.com/Applifier/unity-ads/wiki/monetization/newSwitchProject.PNG" width="550" height="500">

#### Create project
Click Create project at any time from any page, directly from the header menu.

<img src="https://github.com/Applifier/unity-ads/wiki/monetization/newCreateProjectButton.PNG" width="550" height="500">

#### Contact support
Click the help icon in the header menu to contact support.

<img src="https://github.com/Applifier/unity-ads/wiki/monetization/newSupport.PNG" width="550" height="500">

# Monetize Dashboard

**Note:** In the prior dashboard, you would have reached most of the features described in this section by selecting **Operate**. We are currently updating the documentation to reflect the new changes.  

Select Monetize from the left navigation bar or the unified dashboard to display your Organization’s at-a-glance revenue report. The overview shows the following performance metrics across your Organization’s entire Project portfolio:

* Ad revenue over the last 24 hours
* Ad revenue over the last 30 days
* Average daily active users (DAU)
* Total unpaid earnings (see documentation on [automated payouts](http://unityads.unity3d.com/help/resources/revenue-and-payment#automated-payouts))

![An overview of the Organization's performance metrics.](https://github.com/Applifier/unity-ads/wiki/resources/OrgDashOverview.png)

A more detailed dashboard appears below the overview. Here you can filter metrics for favorite Projects, ad revenue, and total revenue by date range and platform.

![A detailed view of the Organization's performance metrics.](https://github.com/Applifier/unity-ads/wiki/resources/OrgDashDetails.png)

#### Favorite projects
Specify Projects to highlight in your Organization dashboard by clicking **Add favorites** (or navigating to the **Projects** menu), then clicking the star icon next to desired Projects.

#### Ads performance
Ads performance tracks the following ad revenue metrics across your Organization’s portfolio:

* Ads Revenue 
* eCPM (effective cost per mille)
* Impressions
* Fill Rate 

Each metric displays the performance delta over the previous reporting period. Positive improvements appear green, while negative changes appear red. 

For more information on each metric, see documentation on [Monetization statistics](http://unityads.unity3d.com/help/resources/statistics#terminology). To view a more detailed report, click **See more** or navigate to the **Ad Revenue** menu.

**Note**: Metrics in this section do not include revenue from IAP or Promotions.

#### Total Revenue
This chart displays your Organization’s total revenue over the course of the specified period, broken down into top performing Projects.

### Projects
Select **Projects** from the left navigation bar to view a list of your Organization’s Projects. The list view provides at-a-glance information about each Project’s **Total Revenue**, **Ad Revenue**, **New Users**, **DAU** (daily active users), and **ARPDAU** (average revenue per daily active user).

![List view of your Organization's Projects](https://github.com/Applifier/unity-ads/wiki/resources/ProjectsList.png)

Select any Project from the list to manage that Project’s operations settings (see section on [**Project-level navigation**](#project-level-navigation)).

For more information, also see section on [**Managing Projects**](#managing-projects).

### Ad Revenue
The Ad Revenue report gives you detailed ad performance metrics for your Organization. 

![Detailed performance metrics for your Organization](https://github.com/Applifier/unity-ads/wiki/resources/OrgAdRevenue.png)

Use the filters to isolate data by date range, platform, country, Project, or [content type](http://unityads.unity3d.com/help/monetization/content-types). 

The chart (top) provides a visualization of each performance metric. Use the dropdown menu to plot results by date, platform, country, Placement, or Project. Click the chart icons to toggle between bar and line graphs.

The table (bottom) provides performance metric data as an exportable CSV file. Click the tabs to parse results by date, Project, platform, country, Placement, or [content type](http://unityads.unity3d.com/help/monetization/content-types). Click the download icon to export the data into a CSV file.

### Ads Data Export
#### Email & CSV
Select **Ads Data Export** > **Email & CSV** from the left navigation bar to export a monetization report for your Organization. 

![Export monetization data for your Organization](https://github.com/Applifier/unity-ads/wiki/resources/ExportCSV.png)

For more information on configuring reports, see documentation on [**Monetization statistics**](https://unityads.unity3d.com/help/resources/statistics).

#### Test Devices
Select **Ads Data Export** > **Test Devices** from the left navigation bar to register an iOS or Android device for testing your Unity Ads or IAP integration without monetizing the device. This is important for testing integration in unpublished games, to avoid being flagged for fraud.  Click **Add New Device** to register a new test device.

![Registering a test device](https://github.com/Applifier/unity-ads/wiki/resources/OrgTestDevices.png)

Enter your device's name in the first input field, and your IDFA (ID for advertising) in the second input field. For more information on locating your device's IDFA, see documentation on [How to find your mobile device identifiers](https://www.mparticle.com/resources/how-to-find-your-mobile-device-identifiers).

#### API Access
Select **Ads Data Export** > **API Access** from the left navigation bar to locate your Organization’s API key. This key is required for generating reports through the [Monetization statistics API](https://unityads.unity3d.com/help/resources/statistics#using-the-monetization-stats-api).

### Finance
Select **Finance** from the left navigation bar to configure [automated payouts](https://unityads.unity3d.com/help/resources/revenue-and-payment#automated-payouts) and view payout transaction history. For more information, see documentation on [revenue and payment](https://unityads.unity3d.com/help/resources/revenue-and-payment).

#### Revenue transfers
Unity allows you to allocate a portion of your ad revenue into an advertising budget on the [Acquire dashboard](https://acquire.dashboard.unity3d.com/). For more information, see documentation on [transferring revenue](https://unityads.unity3d.com/help/resources/revenue-and-payment#revenue-transfers).   

[Learn more](https://blogs.unity3d.com/2020/01/08/7-steps-to-grow-your-game-with-paid-user-acquisition/) about driving user acquisition with Unity advertising.

### Settings
The Settings menu contains information pertinent to your Organization and related services.

#### Organization info

* **Organization name** is your Organization’s identifier on the developer dashboard.
* **Organization Core ID** is required to pull data from the [Monetization Statistics API](http://unityads.unity3d.com/help/resources/statistics#using-the-monetization-stats-api).
* **Developer ID** is required for implementing the `app-ads.txt` spec for Unified Auction Exchange’s [Authorized Sellers for Ads](https://unityads.unity3d.com/help/resources/monetization-faq#authorized-sellers-for-apps-faqs) certification. 

#### app-ads.txt

Game Developers should implement `app-ads.txt` as directed in order to optimize potential for revenue from Brand advertising. By the first half of 2020, many DSPs will start to only buy inventory properly authorized in the app-ads.txt. For more information about how to implement `app-ads.txt`, please see this [FAQ](https://unityads.unity3d.com/help/resources/monetization-faq?#authorized-sellers-for-apps-faqs). 

## Project-level navigation
Select a Project to drill down into that Project’s dashboard settings. 

![Project-level navigation in the Operate dashboard](https://github.com/Applifier/unity-ads/wiki/resources/ProjectNav.png)

Use the left navigation bar to select your desired option.

### Overview
Select **Overview** from the left navigation bar to display your Project’s at-a-glance revenue report. You can view statistics on **Total Revenue**, **Average DAU** (daily active users), or **Day 1 Retention** across all the Organization’s Projects. You can also filter the data by platform or date range.

![Project-level navigation in the Operate dashboard](https://github.com/Applifier/unity-ads/wiki/resources/ProjectOverview.png)

### Reporting
#### Ad Revenue Report
Select **Reporting** > **Ad Revenue** from the left navigation bar to view a breakdown of ad revenue for the selected Project. 

![Ad revenue report for an individual Project](https://github.com/Applifier/unity-ads/wiki/resources/ProjectAdRevenue.png)

Use the filters to isolate data by date range, platform, country, [Placement](http://unityads.unity3d.com/help/monetization/placements), or [content type](http://unityads.unity3d.com/help/monetization/content-types). 

The chart (top) provides a visualization of each performance metric. Use the dropdown menu to plot results by date, platform, country, Placement, or Project. Click the chart icons to toggle between bar and line graphs.

The table (bottom) provides performance metric data as an exportable CSV file. Click the tabs to parse results by date, Project, platform, country, Placement, or [content type](http://unityads.unity3d.com/help/monetization/content-types). Click the download icon to export the data into a CSV file.

#### IAP Purchases
Select **Reporting** > **IAP Purchases** from the left navigation bar to view a breakdown of In-App Purchasing ([IAP](https://docs.unity3d.com/Manual/UnityIAP.html)) revenue for your Project. 

![IAP revenue report for an individual Project](https://github.com/Applifier/unity-ads/wiki/resources/IAPRevenue.png)

You can filter data by date range, and display it as a spline chart, bar chart, or stacked chart.

### Monetization
#### Placements
Select **Monetization** > **Placements** from the left navigation bar to create and manage Placements for your Project. For more information, see documentation on [Placements](https://unityads.unity3d.com/help/monetization/placements).

You can also find your Project’s [Game IDs](#game-ids) for iOS and Android here. 

#### Ad filters
Select **Monetization** > **Ad Filters** to refine your ad strategy by choosing your specific content preferences. 

**Note**: While ad filters are often advantageous, blocking content categories or applying age limits can negatively impact your revenue by creating a smaller pool of bidders. For more information on this trade off, please read our [best practices guide](https://unityads.unity3d.com/help/resources/best-practices).

![Ad content filters](https://github.com/Applifier/unity-ads/wiki/resources/ContentFilters.png)

* **Category filtering**: Click the edit icon to edit category exclusions for each platform. Check the categories you wish to include, then click **Save** to confirm your settings.
* **Age limits**: Click the edit icon to specify the appropriate age limit for your game on each platform. Unity rates ad creatives as part of its [moderation](https://unityads.unity3d.com/help/advertising/campaign-design-guide#moderation) process. Advertisements targeting older audiences will not be allowed to bid on your impressions. Click **Save** to confirm your settings.

Both Google and Apple introduced requirements to ensure that apps that are directed at children and serve ads are safe to use. If you serve ads in your app and wish to participate in Google’s [Designed for Families](https://developer.android.com/google-play/guides/families) program or the [Apple Kids Category](https://developer.apple.com/app-store/review/guidelines/#kids-category), you must configure the [**Age designation** setting](https://unityads.unity3d.com/help/resources/dashboard-guide#project-info) to **This app is directed to children under the age of 13**, and set your **Age limits** filter to **Do not show ads rated 13+** or stricter.

**Note**: Configuring the **Age designation** setting to **This app is directed to children under the age of 13** does not automatically set your age filters accordingly. If you wish to participate in these categories, you must also set the age filter manually. 

**Important**: Unity does not provide legal advice. Therefore the information on this page is not a substitute for reading the Apple App Store or Google Play guidelines, applicable publisher terms, or seeking your own legal counsel to determine the legal requirements of your business and processes, and how to address them.

If you have additional questions or unique requests regarding ad filtering, [contact Unity Ads support](mailto:unityads-support@unity3d.com).

#### In-App Purchases
Select **Monetization** > **In-App Purchases** from the left navigation bar to import and manage IAP Product Catalogs for your Project. For a complete guide, see documentation on [**Product Catalogs**](https://docs.unity3d.com/2018.1/Documentation/Manual/IAPPromoProducts.html). 

### Optimization
Use unique analytics and machine learning features to fine-tune your games. 

#### A/B Testing (Beta)
Conduct A/B tests to improve your game. Choose the best settings based on data. Gain the insight you need to make superior decisions.

For more information, see documentation on [A/B testing](https://docs.unity3d.com/2018.1/Documentation/Manual/UnityAnalyticsABTesting.html).

**Note**: This feature differs from [Unity Remote Config](https://docs.unity3d.com/Packages/com.unity.remote-config@latest/index.html), which can also be used for A/B testing.

#### Remote Settings
Use Remote Settings to control properties in your game from the dashboard. You can change game appearance and behavior without needing to release an application update.

For more information, see documentation on [**Remote Settings**](https://docs.unity3d.com/2018.1/Documentation/Manual/UnityAnalyticsRemoteSettings.html).

**Note**: This feature differs from [Unity Remote Config](https://docs.unity3d.com/Packages/com.unity.remote-config@latest/index.html), which can also be used to dynamically change game settings without requiring an application update.

#### GameTune
[GameTune](https://unity.com/unity/features/gametune) leverages machine learning to automatically optimize and improve elements like game progression speed or monetization opportunities. Read the [documentation](http://docs.gametune.unity3d.com/) to learn more about the beta. 

### Analytics
Use [Unity Analytics](https://docs.unity3d.com/2018.1/Documentation/Manual/UnityAnalytics.html) to evaluate and improve your game through data.

For a detailed breakdown, see documentation on the [Analytics dashboard](https://docs.unity3d.com/2018.1/Documentation/Manual/UnityAnalyticsDashboard.html).

### Project Settings
From the left navigation bar, select **Settings** > **Project Settings** to view and configure operational settings for your Project.

#### Game IDs
You need the __Game ID__ for each platform to [initialize the Unity Ads](https://unityads.unity3d.com/help/unity/integration-guide-unity#initializing-the-sdk) and [Unity IAP](https://docs.unity3d.com/Manual/UnityIAPInitialization.html) SDKs in your code. You cannot edit these IDs.

![Locating your platform-specific Game IDs.](https://github.com/Applifier/unity-ads/wiki/resources/GameID.png)

#### Project info
Find the following properties for your Project here:

- **Project name** is the name of your Project. Though you cannot edit this setting here, Organization __owners__ can do so by navigating to the [Develop dashboard tab](https://developer.cloud.unity3d.com/), then selecting **Settings** > **General**, and following the prompts to rename your Project. 
- **Project ID** is a unique identifier for your Project. 
- **Age designation** indicates whether your Project is directed at children under the age of 13 in the United States (required for [COPPA](https://www.ftc.gov/enforcement/rules/rulemaking-regulatory-reform-proceedings/childrens-online-privacy-protection-rule) compliance).<br><br>**Important**: Only the Project's [Organization owner](https://docs.unity3d.com/Manual/OrgsManagingyourOrganization.html) can edit the Age designation setting.<br><br>**Note**: Opting in to the Apple Kids Category or Google Designed for Family program will automatically configure the Age designation setting to **This app is directed to children under the age of 13**. For more information, see section on app store compliance, below.

![Locating your Project-specific information.](https://github.com/Applifier/unity-ads/wiki/resources/ProjectInfo.png)

#### App store compliance
Both Google and Apple introduced requirements to ensure that apps that are directed at children and serve ads are safe to use. If you serve ads in your app and wish to participate in Google’s [Designed for Families](https://developer.android.com/google-play/guides/families) program or the [Apple Kids Category](https://developer.apple.com/app-store/review/guidelines/#kids-category), you must set your [age limits filter](#ad-filters) to **Do not show ads rated 13+** or stricter. Selecting one of these programs in your **Project Settings** will automatically configure the **Age designation** setting to **This app is directed to children under the age of 13**, and set your **Age limits** [filter](#ad-filters) to **Do not show ads rated 13+** or stricter. For more information on age rated content, see documentation on [moderation](https://unityads.unity3d.com/help/advertising/campaign-design-guide#moderation).

**Note**: Apple requests documentation links demonstrating that the ad network (Unity) complies with the [requirements](https://developer.apple.com/app-store/review/guidelines/#kids-category) outlined. You may provide a [link to this section](https://unityads.unity3d.com/help/resources/dashboard-guide#app-store-compliance) in the review notes of your submission.  

**Important**: Unity does not provide legal advice. Therefore, the information on this page is not a substitute for reading the Apple App Store or Google Play guidelines, applicable publisher terms, or seeking your own legal counsel to determine the legal requirements of your business and processes, and how to address them.

#### Store IDs
Optionally link your Project to live Store IDs for the game’s Apple or Google Play app page. Skipping this step does not prevent you from showing ads, however, some of Unity's advertising partners require this information. In order to maximize revenue opportunities, please make sure you include it when your game is live.

![Linking your Project to live Store IDs.](https://github.com/Applifier/unity-ads/wiki/resources/StoreIDs.png)

Extract the **Apple App Store ID** from your game’s URL, as shown in the highlighted section of the following URL:

![Locating your game's Apple Store ID](https://github.com/Applifier/unity-ads/wiki/resources/AppleStoreID.png)

Extract the **Google Play Store ID** from your game’s URL, as shown in the highlighted section of the following URL:

![Locating your game's Google Store ID](https://github.com/Applifier/unity-ads/wiki/resources/GoogleStoreID.png)

**Note**: If you recently published your app, Unity may be unable to look up its ID. Should you encounter this error, please try again 5-7 days after the publish date.

#### Test mode
Test mode allows you to test your integration without serving live ads. Use this setting to override programmatic settings on a device, by toggling **Override client test mode**, then checking **Force test mode ON (i.e. use test ads) for all devices**. It is important to enable test mode before testing integration to avoid getting flagged for fraud.

![Overriding test mode for your game.](https://github.com/Applifier/unity-ads/wiki/resources/TestMode.png)

#### Unity Analytics Optimization
Toggle whether Unity can collect revenue-optimizing data, including time that users spend in your application, application updates, and transaction events.

#### Ad delivery status
The **Enable ad delivery** toggle allows you to temporarily stop serving ads to your application.

![Temporarily suspending live ads to your game.](https://github.com/Applifier/unity-ads/wiki/resources/AdDeliveryStatus.png)

### Analytics Settings
From the left navigation bar, select **Settings** > **Analytics Settings** to view and configure settings that are specific to managing your Unity Analytics data. 

For more information, see documentation on [Analytics settings](https://docs.unity3d.com/2018.1/Documentation/Manual/UnityAnalyticsDashboardConfigure.html).

## Managing Projects
To manage Projects, navigate to the **Operate** tab of the [Developer Dashboard](https://operate.dashboard.unity3d.com/organizations), and ensure no Projects are selected. Select **Projects** from the left navigation bar to view a list of your organization’s projects.

### Adding Projects
Click **NEW PROJECT** to create a project under your selected organization.

![Creating a new Project in the dashboard](https://github.com/Applifier/unity-ads/wiki/resources/NewProject.png)

Enter the following information in the **Add new project** prompt:

![New Project configuration menu](https://github.com/Applifier/unity-ads/wiki/resources/AddNewProjectDuplicate.png)

1. **Project name** is the title that will appear on the dashboard.
2. Click **Copy the settings from an existing project** to copy advertising strategies from an existing project to the new project. This can save you significant time when creating similar projects. See details [below](#duplicating-an-existing-project).
3. An **Apple App Store ID** is optional, but recommended for published games to maximize access to third-party advertising partners.
4. A **Google Play Store ID** is optional, but recommended for published games to maximize access to third-party advertising partners.<br><br>**Note**: You can always add store IDs later by selecting the Project, then **Monetization** > **Platforms** > **ADD STORE DETAILS**. For more information on locating the relative store IDs, see  [store IDs](#store-ids).<br><br>
5. Check the COPPA compliance designation if your game will target an audience under 13 years old in the United States. 

Click **ADD PROJECT** to create your Project. Projects created in the Developer Dashboard automatically enable the Operate services.

### Duplicating an Existing Project

If you have developed strategies and settings for an existing project that you would like to deploy in a new project, use the new project duplicator option. Follow the steps [above](#adding-projects) to begin adding a new project, then click  **Copy the settings from an existing project**.  

After you enable the copy option, click the picklist to select the project that you want to duplicate.

![Duplicator picklist](https://github.com/Applifier/unity-ads/wiki/resources/Picklist-Duplicator.png)

This will copy all aspects of a project except for the following 3 settings;   

* COPPA
* family settings
* privacy settings

Continue with steps 3, 4, and 5 [above](#adding-projects), then click **Add Project**. 

**Note:** You can only duplicate settings from another project during the creation of a new project.

### Enabling an existing Project
Projects created in the Unity Editor do not enable Operate services by default. If a Project’s Operate services are not enabled, selecting them on the dashboard Projects list will prompt you to do so. 

![Enabling Operate services for an existing Project](https://github.com/Applifier/unity-ads/wiki/resources/EnableServices.png)

Click **TURN ON OPERATE**, then set the app store IDs and COPPA compliance designation appropriately to enable services.  

### Editing Projects
To edit your Project name or [transfer it to a different organization](https://support.unity3d.com/hc/en-us/articles/213524303-How-do-I-transfer-my-Project-to-a-different-Unity-Organization-), navigate to the **Develop** tab of the [Developer Dashboard](https://developer.cloud.unity3d.com/), then select **Settings** > **General** from the left navigation bar.

### Archiving Projects
This [help article](https://support.unity3d.com/hc/en-us/articles/115000075126-How-do-I-archive-a-Project-) details how to archive old Projects that are cluttering your dashboard, and how to view or change the status of archived Projects.