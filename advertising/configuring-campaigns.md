/*  
Title: Configuring and managing campaigns  
Sort: 4  
*/

## Overview
This article provides a comprehensive look at each setting for your campaigns. Access campaigns through the [Acquire dashboard](https://acquire.dashboard.unity3d.com).

* [Creative packs](#creative-packs) 
* [Bids](#bids)
* [Budgets](#budgets)
* [Scheduling](#scheduling)
* [App targeting](#app-targeting)
* [Device targeting](#device-targeting)
* [Attribution links](#attribution-links)
* [Bulk Campaign Management with Spreadsheets (Beta)](#bulk-campaign-management)
* [SKAdNetwork reporting](#skadnetwork-reporting)

## Creative packs
Creative packs are the content of your ad campaign. For a comprehensive guide about managing your creatives, including creating, assigning, and removing them, see [creative packs](https://unityads.unity3d.com/help/advertising/campaign-design-guide#managing-creative-packs). 

**Note**: All new creative packs undergo a human moderation process when their associated campaigns go live for the first time. A campaign must have at least one assigned and approved creative pack to go live. For more information, see  [moderation](https://unityads.unity3d.com/help/advertising/campaign-design-guide#moderation).

## Managing multiple campaigns 
If you have multiple campaigns and bids to manage, read about the [bulk campaign management](#bulk-campaign-management) beta feature to streamline your work.

## Bids
Unity Ads is a bidding platform. The exposure of your ad campaign depends on its eCPM (effective cost per thousand impressions), which is determined by the CVR (video conversion rate from impression to install) and CPI (cost per install) of your campaign. The higher your campaign’s eCPM, the more exposure it receives. 

Acquire provides a variety of bidding strategies to match your campaign goals:

* Cost per install (CPI) and cost per impression (CPM) bidding optimizes for users who are likely to install your game. 
* Retention bidding optimizes for users who are likely to stay in your game for seven or more days.
* ROAS bidding optimizes for users who are likely to spend money in your game.

### Optimizing for installs

Install campaigns optimize bids for players who install your app. Choose one of two bidding strategies for iOS install campaigns: 

* **Manual** - manually set your CPI bid per country. 
* **Automated** - set the maximum CPI bid per country, where the actual bid can be anywhere between zero and the maximum.

**Note:** Unity does not recommend that you run simultaneous campaigns with different bidding strategies in the same country.

For more information on install campaigns, see the documentation on [CPI bids](https://unityads.unity3d.com/help/advertising/configuring-campaigns#adding-new-bids).

#### Manual bidding
Select a manual bidding strategy to set the CPI bid that you want to pay per install. The system tries to optimize the bids to achieve an average CPI. This means that sometimes the CPI can be higher or lower than the bid amount.

#### Automated
Automated CPI bidding automatically manages and spends your campaign budget. This strategy maximizes installs for budget-constrained campaigns and optimizes budget usage throughout the day.

Instead of always using the maximum specified CPI bid, automated bidding controls spending and optimizes budget usage by focusing on opportunities with a high predicted value. Automated campaigns bid dynamically by discounting the maximum bid according to a machine learning algorithm. If the maximum CPI bid is restrictive enough that the campaign cannot spend its daily budget, thereby limiting campaign delivery, then Unity does not discount the bid and the automated campaign effectively behaves like a normal static CPI campaign.

For example, assume the following: 

* Your campaign wins an impression if it bids $0.01 or more. 
* Your campaign has a daily budget of $1. 
* Your campaign has a CPI bid of $1.
* Your campaign observes 300 opportunities throughout the day.
* The first 100 opportunities have a predicted conversion rate of 1%. 
* The next 200 opportunities have a predicted conversion rate of 2%. 

With a CPI bid of $1, the example campaign would be expected to run out of money after the first 100 impressions, because a 1% conversion rate would yield one install. If you instead lower the bid by a fixed 50% and bid $0.50, the example campaign would lose the first 100 opportunities but win the latter 200 opportunities and yield 2 installs for the same cost.

To use the automated bidding strategy, add the maximum bids for each country you target with the campaign, and the system automatically optimizes delivery against your max bids. Use this strategy to control the maximum that you are willing to pay per install, and the campaign bids at most the maximum bid on an install or lower values whenever it is possible to spend the daily cap with a bid that is lower than the maximum bid. We recommend using relatively high maximum bids even with small budgets, because the actual discounted bid is only slightly more than the next highest competitive bid.

**Note:** We recommend creating a separate campaign for each [tier of countries](https://unityads.unity3d.com/help/advertising/configuring-campaigns#maximum-bids).


Automated bidding requires a daily cap. We recommend that you use the following **minimum** parameters:

<table>
  <tr>
   <td><b>Parameter</b>
   </td>
   <td><b>Value</b>
   </td>
  </tr>
  <tr>
   <td>Daily cap
   </td>
   <td>$50
   </td>
  </tr>
  <tr>
   <td>Campaign budget
   </td>
   <td>$500
   </td>
  </tr>
  <tr>
   <td>Campaign duration
   </td>
   <td>One week minimum
   </td>
  </tr>
</table>

Please note the following feature compatibility notes:

* You can add [source bids](#source-bidding) to campaigns that use automated bidding. The automated bidding algorithm treats each source bid as a maximum bid, which means that the actual discounted bid can fluctuate between zero and the source bid amount.
* Campaigns that use an automated bidding strategy do not use [Reach Extension](https://unityads.unity3d.com/help/advertising/getting-started#reach-extension).
* You cannot use spreadsheets to create a new campaign that uses automated bidding, but you can export, import, and modify existing automated bidding campaigns by using [bulk campaign management with spreadsheets](https://unityads.unity3d.com/help/advertising/configuring-campaigns#bulk-campaign-management). Automated bidding campaigns support the `Bids` and `Source Bids` XLXS exports. Note that when you use this process, you cannot edit some fields for these campaigns, or they might behave differently:
  * You cannot remove Reach Extension from the **Blocklisted exchanges** column.
  * You cannot change the campaign goal.
  * Admin users cannot change the billing type.
  * When duplicating a row for a campaign with automated bidding, the new campaign will have manual bidding instead.

#### Optimizing for retention
A retention campaign goal targets users who are likely to remain in your app for at least seven days after installation. With this type of campaign strategy, the Audience Pinpointer feature uses dynamic pricing based on your base bid price and a user’s expected retention rate so you pay the best price across an entire user base.

For more information on retention campaigns, see the documentation on [Audience Pinpointer](https://unityads.unity3d.com/help/advertising/audience-pinpointer).

#### Optimizing for revenue
A return on ad spend (ROAS) campaign goal targets users who are predicted to generate revenue through in-app purchases or by watching ads. This type of campaign strategy uses dynamic bids to acquire users at the best price. A ROAS campaign goal includes two optimization types: in-app purchases (IAP) and ad revenue.

Whether you specify an ad revenue or in-app purchase optimization type, revenue-based campaigns can help you to achieve your return on ad spend (ROAS) campaign goals. 

Another way to describe this campaign strategy is the revenue a player generates in their first seven days playing your game, divided by the cost to acquire that player.

For more information on ROAS campaigns, see the documentation on [Audience Pinpointer](https://unityads.unity3d.com/help/advertising/audience-pinpointer).

### Adding new bids
To add a bid, scroll to the **Bids** section and select **ADD**.

![Adding a bid to your campaign.](https://github.com/Applifier/unity-ads/wiki/advertising/NewBid.png)

Use the **Search** tool to locate a country, or expand a region from the dropdown list to specify desired bids in each of that region’s countries. Selecting a region adds the default values for every country in that region (you can adjust or exclude these selections later if needed). 

**Note:** Unity provides default values as a baseline, using average bid values for each region. You will likely want to modify them to fit your individual needs, app type, and marketing strategy.

![Specifying bid values by region and country.](https://github.com/Applifier/unity-ads/wiki/advertising/CountryBidSelect.png)

### Editing bids
To edit an existing bid, select **EDIT**, then select the bid(s) to edit. 

![Editing a bid.](https://github.com/Applifier/unity-ads/wiki/advertising/EditBid.png)

Hover over a bid value to display an edit icon (see image below). Select the edit icon to manually enter a new bid value.

![Manually editing a bid value.](https://github.com/Applifier/unity-ads/wiki/advertising/SelectBid.png)

Make bulk edits by selecting the countries or regions to adjust, then selecting the **Increase By Percentage** dropdown to select from the following operations:

* **Increase By Percentage**: increases all selected bids by the specified % (for example, if the value is 25%, a $4.00 bid becomes a $5.00 bid). 
* **Decrease By Percentage**: decreases all selected bids by the specified % (for example, if the value is 25%, a $4.00 bid becomes a $3.00 bid).
* **Increase By Value**: increases all selected bids by the specified dollar value (for example, if the value is 1, a $4.00 bid becomes a $5.00 bid).
* **Decrease By Value**: decreases all selected bids by the specified dollar value (for example, if the value is 1, a $4.00 bid becomes a $3.00 bid).
* **Change To Value**: sets all selected bids to the specified dollar value (for example, if the value is 1, a $4.00 bid becomes a $1.00 bid).

Enter the new value and select **APPLY** to process the operation to all selected bids.

**Tip:**  To manage bids in bulk, explore the [Bulk Campaign Management with Spreadsheets (Beta)](#bulk-campaign-management) beta feature to streamline your work.

![Bulk-editing bids by percentage.](https://github.com/Applifier/unity-ads/wiki/advertising/BulkBidEdit.png)
![
](https://github.com/Applifier/unity-ads/wiki/advertising/DeleteBidSelect.png)Select **SAVE** to apply changes.

### Deleting bids
To delete an existing bid, select **DELETE**, then select the bid(s) to delete. Select bids using the **Search** tool, by country, or in bulk by region. 

![Deleting a bid.](https://github.com/Applifier/unity-ads/wiki/advertising/DeleteBid.png)

Affected bids display strikethrough font. Select **DELETE** to confirm their removal.

![Specifying bids to delete.](https://github.com/Applifier/unity-ads/wiki/advertising/DeleteBidSelect.png)

### Maximum bids

There are maximum bid limits based on the country in which the campaign will appear. This means that your maximum bid in the chosen country cannot be above a certain limit. The table below shows the maximum bids in each country for iOS and Android campaigns. 

#### iOS maximum bids    

Here are the maximum bids according to country for iOS campaigns:               

| **Country**| **CPI Bid limit (iOS)** |
| ---------- | ----------------------- |
|AT, AU, CA, CH, DE, FR, GB, HK, JP, KR, MO, NO, NZ, SE, SG, TW, US | **$40** |
| AF, AR, AZ, BA, BE, BG, BJ, BR, BY, CD, CI, CL, CN, CY, CZ, DK, DO, DZ, EC, EE, EG, ES, FI, GH, GR, GT, GY, HR, HU, ID, IE, IL, IN, IS, IT, JE, KH, KW, LA, LK, LT, LU, LV, ML, MR, MX, MY, NG, NL, PA, PE, PH, PL, PR, PT, QA, RO, RS, RU, SA, SK, SL, SO, TH, TJ, TR, TT, UY, UZ, VE, ZA, ZM, ZW | **$20**| 
| AE, AL, AM, AW, BB, BD, BH, BZ, CM, CO, CR, FJ, GE, IQ, JO, KZ, LB, LC, LI, MA, MG, MM, MN, MU, NC, NE, NI, OM, PK, PS, RE, RW, SN, TZ, UA, UG, VC, VN, YE | **$10**
| Other | **$10** |

#### Android maximum bids

Here are the maximum bids according to country for Android campaigns: 

| **Country** | **CPI bid limit (Android)** |
| ----------- | --------------------------- |
| AU, CH, HK, JP, MO, NO, TW, US | **$40** |
| AT, AW, BB, BE, BZ, CA, CD, CM, CN, CZ, DE, DK, FI, FJ, FR, GB, GH, GR, HR, IE, IL, IS, IT, KR, LC, LI, LT, LU, MG, MU, MY, NC, NE, NG, NI, NL, NZ, PL, QA, RE, RW, SE, SG, SK, TT, TZ, UG, VC, YE, ZA, ZM | **$20**| 
| AE, AF, AL, AM, AR, AZ, BA, BD, BG, BH, BJ, BR, BY, CI, CL, CO, CR, CY, DO, DZ, EC, EE, EG, ES, GE, GT, GY, HU, ID, IN, IQ, JE, JO, KH, KW, KZ, LA, LB, LK, LV, MA, ML, MM, MN, MR, MX, OM, PA, PE, PH, PK, PR, PS, PT, RO, RS, RU, SA, SL, SN, SO, TH, TJ, TR, UA, UY, UZ, VE, VN, ZW| **$10**
| Other |**$10** |

### Source Bidding 
Use Source bidding to granularly target and price apps (sources) within your ad campaign, so that you can bid higher or lower on individual sources per geo.

Source bidding gives you the self-service tools to granularly bid against source app IDs on a per-country basis. Each source app is valued differently based on its geos and quality of users. The ability to bid on sources accordingly, instead of placing a single bid across all sources within a given geo, creates greater efficiency within your ad spend.

* **Granular optimization**: Instead of applying the same price across all sources within a geo or larger app targeting list, make intelligent optimizations with granular bids for individual sources in each geo.
* **Flexibility and targeting control**: Increase control of how much you spend per source, and the flexibility to make changes.
* **Self-service**: It’s easy to set up and optimize campaigns on the dashboard without specialized support. 

#### How it works 
Each source app has an associated source app ID. Source bidding lets you place bids against the source app IDs you want to target, per country, by modifying and uploading a spreadsheet in the [Acquire dashboard](https://acquire.dashboard.unity3d.com/).

**Note**: You can add source bids to campaigns that use [automated bidding](#automated-bidding). The automated bidding algorithm treats each source bid as a maximum bid, which means that the actual discounted bid can fluctuate between zero and the source bid amount.

#### Source bid strategy 
To determine which sources to isolate and target, Unity suggests starting with static CPI campaigns. Use the data from these initial campaigns to analyze the various sources driving traffic, and determine more granular bids based on your own individual return on ad spend (ROAS) and lifetime value (LTV) goals.

Use source bidding as a standalone campaign strategy, or as an additional targeting tactic alongside standard bids. If the **Source Bids** and **Countries & Bids** sections target the same Source App ID(s), the source app bids receive priority. You may also target geos in **Source Bids** that are not targeted in **Countries & Bids**.

#### Creating source bids
To start using source bids, follow these steps:

1. Log in to the [Acquire dashboard](https://acquire.dashboard.unity3d.com/).
2. Find the app that has the campaign that you want to modify, then select it.
3. The campaigns page for this app will appear.
4. Click the **Campaign Name** that you wish to modify, or [create a new campaign](https://unityads.unity3d.com/help/advertising/getting-started#creating-campaigns).
5. On the campaign page, navigate to the **Source bids** section, then click **Export template**.
6. After exporting the template, populate the spreadsheet, as described in the [next section](#source-bid-templates).
7. Return to the **Source bids** section of the campaign menu, then click **Import** to upload your modified spreadsheet.

**Note:** The `source_app_ID` is an alphanumeric, **case-sensitive**, 12-character string. 

![Importing a source bid template.](https://github.com/Applifier/unity-ads/wiki/advertising/SourceBidsImport.png)

Once you have successfully imported your configuration, the **Source bids** section will display a list view of the countries you are targeting, and the bid amounts imported from your spreadsheet. A green icon indicates that source bidding is enabled and active.

![A successfully imported template.](https://github.com/Applifier/unity-ads/wiki/advertising/SourceBidsEnabled.png) 

Select **Clear all** to clear any imported bids and disable source bidding for the campaign. Alternatively, you can [pause or stop the campaign](https://unityads.unity3d.com/help/advertising/getting-started#campaign-status).

**Note**: If this section remains disabled after uploading your spreadsheet, refer to the [errors](#errors) section below. 

#### Source bid templates
To specify your source bids, open the exported template and populate the fields according to the following guidelines: 

| **Column** | **Description** | **Example values** |
| ---------- | --------------- | ------------------ |
|`Country code` | The two-letter (Alpha 2) [ISO country code](https://www.nationsonline.org/oneworld/country_code_list.htm) representing the source’s geo.<br><br>**Note**: Using three-letter country codes will cause an error. | <ul><li>`US`</li><li>`CA`</li><li>`KR`</li></ul> |
|`Source ID` | The Unity Ads identifier for the source app, the source_app_id. <br><br>**Note**: This is a 12-character alphanumeric, **case-sensitive** value.| `9g74cAw7WM1L` |
|`Bid` | The amount you are willing to spend, in U.S. currency. This field supports up to two decimal places.<br><br>**Note**: Values with three or more decimals will cause an error.  | <ul><li>`5`</li><li>`5.1`</li><li>`5.12`</li></ul> |

**Important**: Make sure to save the template as an `xlsx` file.

**Note**: If you’ve already entered standard bids in the **Countries & Bids** section, those bids act as default bids for any sources that are not explicitly defined in your spreadsheet. You may also run a campaign that consists exclusively of source bids. 

#### Errors
Any errors when importing your spreadsheet are detailed on the **Source bids** section of the campaign menu.

![An example of an import error.](https://github.com/Applifier/unity-ads/wiki/advertising/SourceBidsError.png) 

Some examples of potential errors include:

* Missing column headers
* Blank values
* Incorrect values (such as three-character country codes, or bids with the wrong number of decimal places)
* Unpopulated fields from a row
* Mismatch in format. For example, `source_app_ID` is a 12-character alphanumeric **case-sensitive** string.

If there are multiple errors, you will see a detailed explanation of all of them:

![An example of multiple import errors.](https://github.com/Applifier/unity-ads/wiki/advertising/SourceBidsErrors.png) 

Fix the issues in your spreadsheet, and re-import the file.

#### Updating source bids
To update source bids, revise your spreadsheet and re-import it. As a validation check, your previous bids will appear crossed out. 

![A re-imported source bids template.](https://github.com/Applifier/unity-ads/wiki/advertising/SourceBidsNewBids.png) 
 
For additional validation, an alert will appear if a bid changed by a substantial amount.

![Example of a new bid that has changed significantly.](https://github.com/Applifier/unity-ads/wiki/advertising/SourceBidsChangeWarning.png) 

#### App targeting and source bidding 
[Allowlisting](#allowlisting) and source bidding are separate campaign targeting tactics. You must clear any allowlisted apps from a campaign in order to use source bids in that campaign. You can still use app blocking ([blocklisting](#blocklisting)) in tandem with source bidding.

**Note:** The `source_app_ID` is **case-sensitive**. 

## Campaign details
Edit the campaign **Name** and **Bid type**. Currently the only supported bid type is **CPI** (cost per install). 

## Budgets
There are three types of budgets: 
* Organization budget
* Campaign budget
* Daily budget

Read this section to learn how budget settings dictate how much marketing spend your user acquisition campaigns could consume.

**Note:** Campaign budget limits are estimates; Unity does not guarantee that you'll be invoiced according to the budget limit amount.

### Working with an Organization budget

The overall marketing budget your organization has available to spend with Unity’s ad platform is called an Organization budget. If the organization budget reaches zero, all activity within the organization’s ad campaigns will pause until there is an available organization budget to spend from. 

#### Adding budget

To add budget to your advertising account, select **Add** from the bottom left corner of the Growth dashboard. 

![Add Button](https://github.com/Applifier/unity-ads/wiki/advertising/Budget-Add.png)

**Note:** For invoicing options, please contact your account manager at Unity to arrange details. 

#### Viewing the remaining organizational budget

Locate the remaining organization budget in the lower left corner of the Growth dashboard, next to **Add**.
 
![Remaining](https://github.com/Applifier/unity-ads/wiki/advertising/Budget-Remaining.png)

#### Viewing historical spend

Use Report Builder or Statistics API for historical spend reporting to understand how your organization has consumed its budget. 

### Setting email alerts

Use the settings page to enable a personal organization budget email alert if you want to be alerted when your organization budget is running low.

To change a setting:

1. Select **Settings** from the left navigation menu of the Growth dashboard. 
2. Go to the Budget alert setting. 
3. Select **Enable**.

![Alert](https://github.com/Applifier/unity-ads/wiki/advertising/Budget-Alert.png)

### Creating a campaign budget and daily budget
Your organization budget gets consumed by your active ad campaigns. You can specify budget limits to control campaign spend for each ad campaign. 

The available budget limits are:

* Total campaign budget (the maximum amount a specific campaign can spend) 
* Daily budget (the maximum daily amount a specific campaign can spend)

To specify budget limits for a campaign:

1. Go to the configuration details of your campaign
2. Find the Budget section and select **edit**. 
3. Input your desired daily budget and/or campaign budget. 

Both of these values are **optional**. When left empty, the campaign will have **unlimited** budget to spend. 

![Budget Dashboard](https://github.com/Applifier/unity-ads/wiki/advertising/Budget-Card.png)

#### Setting budgets that enable your preferred strategy:
* **Unlimited campaign spend:** Leave daily budget and campaign budget both empty.
* **Limit overall campaign budget but allow unlimited daily spend for the campaign:** Specify the desired campaign budget and leave daily budget empty.
* **Limit daily spend for the campaign but allow unlimited overall campaign budget:** Specify the desired daily budget and add a very high value as the campaign budget to allow unlimited campaign budget. Campaign budget is a required field when daily budget is active for a campaign.
* **Limit overall campaign budget and daily budget:** Specify both daily budget as well as campaign budget

**Note**: When the daily budget is active for a campaign, a campaign budget is required. 

#### Recommendations
* Unity recommends a daily budget of `$50` per country per creative pack. 
* The campaign budget should be at least five times the daily budget to ensure that there is enough scale for optimum campaign performance.
* If you have a low daily cap, this might result in overspend during the first few days, as the system might not be able to accurately predict the performance of your campaign. 

### Editing campaign budgets
Campaign budgets can be edited for both live and paused ad campaigns. To edit the campaign budgets, go to the configuration details of your campaign and select the edit icon in the Budget section. Enter the desired value for your daily budget and/or campaign budget. You can choose to increase or decrease your campaign budget amount. Select **Save** to apply your changes.

#### Editing live campaigns
Budget changes to live campaigns will be taken into account immediately. However, there can be a delay of a couple of minutes before the impressions of your campaign will reflect the applied budgets changes. 

* If the campaign budget is increased significantly, it may begin scaling. 
* If you decrease the budget significantly the campaign may serve fewer ads or stop serving completely if the budget has run out.

### Update: Shared campaigns will be discontinued in Fall 2022

**Important: **Unity’s support for shared campaign budgets will be **removed during Fall 2022.** If you are sharing budgets between any campaigns, consider moving to single budgets (per campaign) early, before support for share budgets is removed.

* Campaigns that are currently sharing budgets will continue to have the possibility to do so through Unity’s old campaign budget management interface until support is removed entirely.
* Note that some features may not be available for campaigns using shared budgets.
* New campaigns, and existing campaigns that haven't been sharing budgets, will automatically see the new campaign budget management interface, which doesn't have an option that allows different campaigns to share budgets.

#### Moving to a single budget per campaign from shared budgets
To move from a shared campaign budget to a single budget per campaign, you'll need to create a new budget for the campaign that isn't shared with any other campaign.

Select the ** Choose budget ** dropdown, then select **ADD BUDGET**.

![New Budget Add](https://github.com/Applifier/unity-ads/wiki/advertising/NewBudget.png)

Next, enter a **Budget name ** and total ** Budget Limit**. If you want to limit the budget amount per day, check **Limit daily budget** and enter the desired amount.

Once your changes are saved and your campaign is no longer sharing a budget with other campaigns, you'll see the new campaign budget management dashboard, which doesn't allow budget sharing.

**Note:** Since multiple campaigns are sometimes set up to draw from the same shared budget, remember that your changes may impact the available budget of other campaigns (that originally shared a budget) until you have converted all of them to single budgets. Also keep in mind that the option to share budgets is being discontinued in Fall 2022. 

## Scheduling
Specify the start and end date parameters for your campaign to run. All dates begin at midnight UTC.

### Runs from 
Defines the start date of the campaign. The default value is the current date. Select the edit icon to specify a different date.

**Note:** Regardless of this date, a campaign must be set to live and meet the necessary criteria in order to run. 

### Runs until 
Defines the end date of the campaign. The default value is Not set (the campaign will run indefinitely, or until out of budget or paused). Select the edit icon to specify a different date.

![Scheduling the run period for a campaign.](https://github.com/Applifier/unity-ads/wiki/advertising/Scheduling.png)

## App Targeting
Use Source App IDs to allow or block apps to bid on. For more information on acquiring Source App IDs, see section on [creating source bids](#creating-source-bids).

**Note:** The `source_app_ID` is **case-sensitive**. 

### Allowlisting
Adding Source App IDs to your allowlist restricts bidding to those specified apps. Note that limiting sources limits the scale of your campaign, so restricting your allowlist too much can negatively impact the campaign's performance.

### Blocklisting
Adding Source App IDs to your blocklist excludes those specified apps from receiving bids.

## Device Targeting
Use this section to refine your targeted devices. You only bid for users that fit specified criteria.

### Internet Connection
Select the edit icon, then check all desired options (**wifi** or **cellular**). We recommend selecting both to broaden the reach of your campaign. Select **SAVE** to apply your preferences. 

### Operating System
Select the edit icon, then select a **Minimum OS version** and a **Maximum OS version** from the dropdowns to define the OS range (note that the platform associated with your app’s store URL determines the list of operating systems). Select **SAVE** to apply your preferences.

![Selecting operating system parameters for audience targeting.](https://github.com/Applifier/unity-ads/wiki/advertising/OSTargeting.png)

### Device (Apple only)
Select the edit icon, then check all desired iOS devices. Select **SAVE** to apply your preferences.

### Device and manufacturer (Android only)

To target and block Android devices and manufacturers: 

1. Select the edit icon.
2. Select whether you wish to target or block ads for specific device models or manufacturers. 
3. To target ads for a model or manufacturer, choose **Allowlist devices...**
4. To block ads for a model or manufacturer, choose **Blocklist devices...**
5. In **Device models**, add Android device models, separating each entry by a comma. 
6. In **Manufacturers**, add Android device manufacturers, separating each entry by a comma. 

For a list of available device model names and manufacturers, select **click here**. 

**Tips**:

* Use Report Builder to observe high or low-performing device models or manufacturers, and alter targeting based on performance. The available dimensions in Report Builder are **Device Model** and **Device Manufacturer**.
* Use manufacturer and device model targeting together. For instance, by selecting Samsung as the allowlisted manufacturer and adding a few specific Huawei device models, you target all of Samsung and your desired Huawei devices. 

As you type the Android device models you wish to target, basic input device validation and  auto-suggestions will help prevent errors. If you see an error, review the model numbers to ensure your campaign is targeting the desired devices before going live with the campaign.

**Note:** You can allow or block any manufacturer, even if it is not auto-suggested.

### Limited ad tracking 
Players with iOS or Android devices can enable the Limited Ad Tracking (LAT) setting on their devices to opt out of interest-based advertising. Use the LAT targeting setting in the dashboard to fine-tune your campaign bidding based on a device’s LAT setting. This allows you to create separate campaigns and bids targeting users with LAT on or off if you value those users differently.

For more information on the LAT setting, see [Apple’s documentation](https://support.apple.com/en-us/HT202074) or [Google’s documentation](https://support.google.com/ads/answer/2662856?co=GENIE.Platform%3DAndroid&hl=en).

#### Attribution partners and LAT

*Important*: In order to use the Limited ad tracking setting, you must provide an attribution link from a provider that supports LAT. If no valid attribution link is detected, the setting will be disabled. 

The following attribution providers support this feature:

- [Adjust](https://www.adjust.com/glossary/fingerprinting/)
- [Appsflyer](https://www.appsflyer.com/mobile-attribution-glossary/fingerprinting/)
- [Kochava](https://www.kochava.com/configurable-attribution-2-fingerprinting/)
- [Branch.io](https://branch.io/glossary/fingerprinting/)
- [Singular](https://support.singular.net/hc/en-us/articles/360002290752-Device-Fingerprinting-Methodology-)
- [Tenjin](https://docs.tenjin.com/en/tracking/test.html)
 
For more about attribution partners and working with attribution links, see the documentation on [server-to-server install tracking](https://unityads.unity3d.com/help/advertising/s2s-install-tracking) and [attribution tracking links](#tracking-links). 
 
If you are using a preferred vendor but you still see an error message on the Limited ad tracking setting, please [contact support](mailto:unityads-support@unity3d.com)

#### Configuring device targeting for LAT

Both LAT-enabled and LAT-disabled segments are included in campaigns by default, meaning you’ll bid on both LAT segments equally. If you value each segment differently, create a targeted campaign by following these steps:

1. From the [Acquire Dashboard](https://acquire.dashboard.unity3d.com), choose the app, then click it. The campaign page appears. Choose the campaign name that you want to modify.
2. Ensure that you’ve entered a valid attribution tracking link from a provider that supports LAT (see [the list](#Attribution-partners-and-LAT) above. 
3. Scroll to **Device Settings > Limited ad tracking** and click the edit icon.
4. Uncheck the segment you want this campaign to ignore. For example: 
<br><ul><li> To target devices with LAT enabled (cannot receive interest-based ads), only check Devices with LAT switched on. <br>![Limited ad tracking set to on.](https://github.com/Applifier/unity-ads/wiki/advertising/LATon.png)</li><li>To target devices with LAT disabled (can receive interest-based ads), only check Devices with LAT switched off.</li></ul>

#### Troubleshooting 
If you see a message when you scroll to the Limited ad tracking setting, refer to this chart: 

| Message  | Cause | Solution |
| ------------- | ------------- | ------------- |
|`Use an attribution provider that supports LAT.` | The [attribution tracking links](#attribution-links) for this campaign do not support LAT. |Switch to an [attribution partner](#attribution-partners-and-LAT) that supports LAT. |
|`Add a supported tracking link.` | There is no attribution tracking link listed.| Add [tracking links](#attribution-links) to the campaign, using an [attribution partner](#attribution-partners-and-LAT) that supports LAT.|

### Screen Size (Google only)
Select the edit icon, then check all desired options:

* **small** (at least 426 x 320 pixels)
* **normal** (at least 470 x 320 pixels)
* **large** (at least 640 x 480 pixels)
* **xlarge** (at least 960 x 720 pixels)

Select **SAVE** to apply your preferences.

### Screen Density (Google only)
Select the edit icon, then check all desired options:

* **Ldpi** (120dpi)
* **mdpi** (160dpi)
* **hdpi** (240dpi)
* **xhdpi** (320dpi)
* **xxhdpi** (480dpi)
* **xxxhdpi** (640dpi)
 
Select **SAVE** to apply your preferences.

## Attribution links
Three events can measure user interactions with your video ad campaign:

* Starts (Impressions)
* Completed views
* Clicks

To accurately report these events, you must [obtain attribution tracking links](https://unityads.unity3d.com/help/advertising/s2s-install-tracking) from a 3rd-party or in-house attribution service. This section explains how to use the Aquire dashboard to tie these links to campaigns.

### Where do I get attribution tracking links?

See [Server to server install tracking](https://unityads.unity3d.com/help/advertising/s2s-install-tracking) to learn where to get the links you will need for this step. 

**Note:** If you wish to differentiate campaigns according to an iOS device's  *Limited ad tracking* (LAT) setting, be sure to choose an [attribution partner that supports LAT](#attribution-partners-and-LAT).

### Setting the links 

Once you have obtained your links:

1. Navigate to the [Acquire dashboard](https://acquire.dashboard.unity3d.com)
2. Click the app you want, then select campaign name that you want to track.
3. Scroll to **Attribution links**.
**Note**: If you are using Adjust or Appsflyer, you will see a question about privacy mode settings. See the [section below about these settings](#ios-appsflyer-or-adjust-privacy-modes) for guidance.
4. Click the edit icon, then copy the appropriate URLs to the appropriate matching fields.

| **Setting** | **Description** | **Requirement** |
| ----------- | --------------- | ------------ |
| `Start (Impression)` | Fired when players start viewing the video. The start link executes right before the ad begins to play, helping you measure reach. |  Recommended |
| `Completed view` |Fired when players finish watching the video.<br><br>**Note**: This field is hidden by default. To display it, click **Show advanced**.| Optional |
| `Click` | Fired when the player clicks the download button. | Required |

**Note:** Campaigns require a **Click** attribution link. However, we recommend assigning **Start (Impression)** and **Completed view** attribution links as well. Collecting these settings will help you compare campaigns. 

**Note:** If you wish to differentiate campaigns according to the Limited ad tracking (LAT) setting, be sure to choose an [attribution partner](#attribution-partners-and-LAT) that supports LAT.

#### iOS Appsflyer or Adjust privacy modes

##### New settings on iOS for Advertisers using Adjust EPM or AppsFlyer APM modes

If you use either of these modes:

* Adjust’s **Extended Privacy Measurement** (EPM)
* AppsFlyer’s **Aggregated Advanced Privacy Mode** (APM) (or their iOS campaigns)
 
use the optimized settings described below to improve campaign performance.  

To ensure optimized settings:

1. Navigate to the [Acquire dashboard](https://acquire.dashboard.unity3d.com)
2. Click the app you want, then select campaign name that you want to track.
3. Scroll to **Attribution links**.

The dialog will change if it detects that you are using Adjust or Appsflyer. 

4. Check **Yes / No** to indicate if you are using Adjust EPM or AppsFlyer APM.
5. Repeat this step for all apps that have used Adjust EPM or Appsflyer APM.
 
Remember to update these settings if you change modes within Adjust or AppsFlyer.

Note: If you have never used either of these modes, then disregard this setting. 

### URL formatting requirements

**IMPORTANT:** Ensure that ALL links comply with the following requirements.  Otherwise the attribution will not work correctly.

* URLs and any redirection uses HTTPS.
* URL contains at least the `{ifa}` dynamic custom token.
* HTTP redirections should be done via HTTP 3XX codes and not via HTML/Javascript.
* URLs cannot redirect to the Apple App Store or Google Play store.

When you save the attribution link, the dashboard checks for errors to validate that the URL is syntactically correct. 

### Troubleshooting
#### Symptoms
You see a zero conversion rate, because Unity stops delivering a campaign, or the attribution partner reporting doesn’t show starts, views, or installs.

#### Cause 
Even if a URL passes validation, it might still be incorrect due to a typographical error or other issue. 

#### Solution
Try the following:

* Check the attributions links carefully and correct typographical errors.
* Ensure that the attribution links follow the URL formatting rules listed above. 
* Be certain you have the appropriate attribution link in the appropriate field. (For example, do not put a **Completed view** link in the **Click** field.)

### Testing your attribution links
Before you go live with a new campaign, use the Attribution Links Tester to ensure that your links are properly configured. The Attribution Links Tester is a feature of Unity’s **Ad Testing** app, which you can download from the Apple App Store for your iOS device, or from the Google Play Store for your Android device.

The Attribution Links Tester:

* Simulates a user installing the advertised game, and checks that the install is attributed properly.
* Reduces your risk of failed attribution, incorrect reporting, misleading campaign performance data, and related issues.

#### Installing Unity’s Ad Testing app
To download and install the Ad Testing app, go to its [Apple App Store](https://apps.apple.com/us/app/ad-testing/id1463016906) or [Google Play](https://play.google.com/store/apps/details?id=com.unity3d.auicreativetestapp&hl=en&gl=US) page. You can also search “Ad Testing” in the app store.

**Important**: Make sure to install version 2.4.1 or higher for iOS, and version 2.4.0 or higher for Android.

#### Prerequisites
Before running your test:

* Make sure you have at least one approved creative pack in the campaign you’re testing. If you don’t, the Attribution Link Tester will not work.
* Make sure you have a budget assigned to the campaign you’re testing. If you don’t, the Attribution Link Tester will not work.
* Make sure the campaign you’re testing has been set live. If it never has, the Attribution Link Tester will not work. If it is a new campaign, turn it on (that is, go live) briefly, then turn it back off to provide Acquire with the required campaign data.
* Make sure the game you’re using to test the install isn’t already installed on your device. This would prevent installing the game as part of the test flow, and validating the attribution links.
* Make sure your device allows apps to request permission to track your data across apps, and that you allow the Ad Testing app specifically to track your data across apps.<br><br>
    For iOS devices, go to **Settings** > **Privacy** > **Allow Apps to Request to Track** and **enable** the setting.<br>

    **Note**: If this setting was already enabled, you must reset your device’s Identifier for Advertisers (IDFA). To do this:<br>

    <ol>
    <li>Toggle the <b>Allow Apps to Request to Track</b> setting <b>off</b>.</li>
    <li>When prompted, select <b>Ask Apps to Stop Tracking</b>.</li>
    <li>Toggle the <b>Allow Apps to Request to Track</b> setting <b>on</b> again.</li>
    </ol>  

    For Android devices:<br>
    <ol>
    <li>Select <b>Settings</b> > <b>Google services</b> > <b>Ads</b>, and <b>disable</b> the <b>Opt out of Ads Personalization</b> setting to ensure that Google can track your device across apps.</li>
    <li>From the ads settings screen, select <b>Reset advertising ID</b> and confirm that you want to reset your Android Advertising ID.</li>
    </ol>

    When you open the Ad Testing app, it will prompt you to allow tracking.

#### Using the Attribution Links Tester
To test your attribution tracking links:

1. From the [Growth dashboard]([dashboard.unity3d.com/acquire](http://dashboard.unity3d.com/acquire)), select the campaign you want to test and scroll to the **Attribution links** section.
2. Click **Test attribution link: Show QR code**. Note that this only appears after you’ve entered and saved your attribution tracking links, and the campaign has at least one approved creative pack.
3. In the Ad Testing app, click **Scan QR**, and allow the app to access your device’s camera.
4. Scan the QR code from the dashboard.  
5. Following the on-screen prompts, initialize the ad.
6. Play the ad and select **CTA** to install the app on your device.
7. Open the advertised app to give it time to send postbacks to the MMP. The MMP will then forward install postbacks to Unity.
8. Return to the test app and select **Check Install Postback Status**.

**Note**: It may take a few minutes before Unity receives install postbacks from MMPs. Unity supports a validation period of up to 12 minutes. Tapping **Check Install Postback Status** on the Attribution Link Tester initiates the first validation attempt. If the first attempt does not yield a positive result, wait a few minutes and try again. If additional attempts continue to fail, the attribution links are either not correct, or the MMP requires more than 12 minutes to return the install attribution data.

**Important**: Unity does not support testing for Android standalone campaign attribution links or cross-promotion campaign attribution links.

#### Where to learn more
To learn more about attribution links, see [Server to server install tracking](https://unityads.unity3d.com/help/advertising/s2s-install-tracking).

To learn about MMP troubleshooting, see this [guide](https://unityads.unity3d.com/help/advertising/s2s-install-tracking#mmp-troubleshooting-and-faq).

## Bulk Campaign Management

Bulk Campaign Management with Spreadsheets is a beta feature designed to save you time when working with large campaigns.

If you have multiple campaigns and bids (country bids or source bids), use this feature to manage each app campaign in its own set of spreadsheets. This is faster and more efficient than separately managing them with the user acquisition platform. 

This feature is an alternative to Unity's [Management API](https://unityads.unity3d.com/help/advertising/ads-mgmt-api) product. Unlike the Management API product, you don't need coding skills to use it. 

**Note**: You cannot use spreadsheets to create a new campaign that uses [automated bidding](#automated-bidding), but you can export, import, and modify existing automated bidding campaigns by using bulk campaign management with spreadsheets. Automated bidding campaigns support the Bids and Source Bids spreadsheet exports.

### What is it?
Bulk Campaign Management with Spreadsheets is a set of three custom spreadsheets that gives you the power to manage the following in bulk:  
* Campaign setups
* Country bids 
* Source bids 

Use this management option on an app/campaign-set level.

#### Campaign setups
Use `app_campaign_setups.xlsx` to do the following in bulk, from a simple spreadsheet interface:
* Add new campaigns
* Edit targeting settings 
* Schedule 
* Add attribution links of several different campaigns
* Assign or unassign new creative packs to campaigns in bulk

#### Bids
Use `app_bids_spreadsheet.xlsx` to:
* Add new countries in bulk as part of campaign targeting
* Manage country bids of several different campaigns
* Remove countries in bulk

#### Source Bids 
Use `app_source_bids_spreadsheet.xlsx` to bulk manage source bids for several different campaigns.

### How to use this feature

1. Navigate to the Campaigns page of your app and locate the **Import** and **Export** buttons.

![Menu callouts](https://github.com/Applifier/unity-ads/wiki/advertising/bulk-first-callouts-fixed-clearer.png)

2. Select **Export** to choose the spreadsheet you wish to download. 

3. Open the spreadsheet in an application such as Microsoft Excel or Google Sheets that can read `.xlsx` files. 

Each column contains a tooltip that appears as you hover over the column title. Use the tooltip guidance to complete the spreadsheet.

![ToolTips](https://github.com/Applifier/unity-ads/wiki/advertising/bulk-tooltips-3.png)

Once you finish modifying the spreadsheet, save the changes and return to the Campaigns page. Select **Import** to upload your changes back to **Acquire**. 

#### Creating new campaigns
1. Export the Campaign Setups spreadsheet. 
2. To add new campaigns, leave the Campaign ID column empty (it is auto-generated by Unity when you import the file). 
3. Configure other columns, such as campaign name, attribution links, and targeting, by directly entering values in the appropriate cells of the spreadsheet.

#### Editing country bids of several campaigns

Download the Bids spreadsheet to modify the country bids of several different campaigns at once. 

#### Adding a new source bid to all campaigns

Download the Source Bids spreadsheet to add new source bids to several different campaigns at once.

#### Bid validation guidelines for Country Bids or Source Bids 

* Unity supports bids with up to two decimal points.
* During the import validation process, Unity considers the formatted value. For instance, if you import a spreadsheet with a **formatted** bid value of `.01` and a **raw value** of `.009`, Unity uses and applies the formatted bid value.

### Importing your completed spreadsheet

After you import the changes, you have the opportunity to preview, then confirm.

#### What if you see an Invalid data error message? 

When you import the spreadsheet, the message `Uploaded document contains invalid data` appears if the spreadsheet doesn't pass validation.
 
![Invalid Data Error](https://github.com/Applifier/unity-ads/wiki/advertising/bulk-invalid-data-5.png)

As prompted, download the spreadsheet again. Find the column containing error messages to guide your corrections. 

Once you have fixed the errors, select **Reupload file** to try again. 

### Limitations

Campaign budgets and daily caps are not bulk-editable by using these spreadsheets, but this functionality may eventually be added.

## SKAdNetwork reporting
When looking at a campaign, you might notice a menu choice that allows you to switch between metrics for Mobile Measurement Partners (MMP) and the [SKAdnetwork](https://developer.apple.com/documentation/storekit/skadnetwork). 

Note: This toggle is only available on iOS campaigns, and will only appear if Unity is receiving SKAdNetwork postbacks. If we are not receiving SKAdNetwork postbacks, then you will not see this feature on the dashboard. 

Use this toggle to update measures such as installs, conversion rate, and average CPI according to your selection.  

![MMP Toggle.](https://github.com/Applifier/unity-ads/wiki/advertising/AcquireCampListMMP.png)

Here is a comparison of two snapshots from the last 24 hours of a test account.  One is showing MMP metrics, and the other is showing SKadNetwork metrics. 

![MMP Campaign.](https://github.com/Applifier/unity-ads/wiki/advertising/MMPMasked.png)

![SKAD Campaign.](https://github.com/Applifier/unity-ads/wiki/advertising/AcquireSkad.png)

Note that the number of installs differs in the examples. This discrepancy will gradually change as SKAdNetworks are adopted. See [this FAQ](https://unityads.unity3d.com/help/advertising/advertising-faq#why-are-the-number-of-skadnetwork-and-mmp-installs-different-) for details. 

### Available Slots Indicator 

The *available slots indicator* provides you with the visibility to track how many combinations of campaigns and creative packs are available for iOS campaigns.

#### Exceeding limits

If you try to exceed the iOS campaign limitations, it will not succeed. You will see a dialogue that helps explain why.

#### 72-Hour Cooldown

Unity has observed that install postbacks received from Apple’s SKAdNetwork are most often received within a 72-hour window. In order to support the correct association of the delayed SKAdNetwork installs to iOS campaigns and creative packs, all paused iOS campaigns and/or unassigned creative packs enter a 72-hour cooldown before they get released as available slots. 

From the Available Slots Indicator, advertisers can see how many slots are in cooldown, and when a next batch of their campaign slots will become available
 

### Displaying Creative Pack details

As you will note, certain details, such as conversion statistics, don't appear for SKAdNetwork selections as we do not receive creative pack granularity on SKAdNetwork postbacks. 

![MMP Campaign1](https://github.com/Applifier/unity-ads/wiki/advertising/AcquireCreativesComparison.png)

### For more information please see: 

* [SKAdnetwork](https://developer.apple.com/documentation/storekit/skadnetwork). 
* [SKAdNetwork fields](https://unityads.unity3d.com/help/advertising/stats-api#fields)
* [iOS 14 Advertiser Guide](https://unityads.unity3d.com/help/advertising/ios14-advertiser-guide)
* [Modifying the properties list](https://unityads.unity3d.com/help/ios/integration-guide-ios#modifying-the-properties-list)
* [SKAdNetwork IDs](https://unityads.unity3d.com/help/ios/skadnetwork-ids)
* [SKAdNetwork postback integration](https://unityads.unity3d.com/help/advertising/post-install-events#purchase-event-example-android)


