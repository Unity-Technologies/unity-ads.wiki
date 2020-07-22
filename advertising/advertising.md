/*  
Title: Advertising FAQs  
Sort: 100  
*/

# Quick links
### Reach Extension
* [What is reach extension?](#what-is-reach-extension-)
* [Can I convert an existing campaign into a reach extension campaign?](#can-i-convert-an-existing-campaign-into-a-reach-extension-campaign-)
* [What geos are supported?](#what-geos-are-supported-)
* [What targeting is available?](#what-targeting-is-available-)
* [How do we evaluate reach extension performance?](#how-do-we-evaluate-reach-extension-performance-)
* [How can I track the quality of reach extension supply?](#how-can-i-track-the-quality-of-reach-extension-supply-)
* [Which ad formats are supported by reach extension?](#which-ad-formats-are-supported-by-reach-extension-)
* [Can I opt out of including reach extension inventory in my campaign?](#can-i-opt-out-of-including-reach-extension-inventory-in-my-campaign-) 

### Migration to Source App ID FAQs
* [What has changed?](#what-has-changed-)
* [What should I expect after the migration?](#what-should-I-expect-after-the-migration-)
* [How will these new identifiers affect the format?](#how-will-these-new-identifiers-affect-the-format-)
* [Will anything else with my campaign workflow change?](#will-anything-else-with-my-campaign-workflow-change-)
* [How long will I be able to view data from the previous source ID?](#how-long-will-I-be-able-to-view-data-from-the-previous-source-ID-)
* [How does this impact stats API?](#how-does-this-impact-stats-api-)


### Advertising account FAQs
* [Can I access the new dashboard with the same login credentials as before?](#can-i-access-the-new-dashboard-with-the-same-login-credentials-as-before-)
* [How do I add users to my organization?](#how-do-i-add-users-to-my-organization-)
* [Why can’t I see my apps?](#why-can-t-i-see-my-apps-)

### Campaign performance FAQs
* [How can I improve my campaign’s performance?](#how-can-i-improve-my-campaign-s-performance-)
* [Can I configure Campaigns to promote my other games?](#can-i-configure-campaigns-to-promote-my-other-games-)
* [Can I block specific apps from showing my campaign?](#can-i-block-specific-apps-from-showing-my-campaign-)
* [Why did my install volume change?](#why-did-my-install-volume-change-)

# Reach Extension FAQs

Note: Reach extension is currently in beta release. 

### What is reach extension?
[Reach Extension](https://unityads.unity3d.com/help/advertising/getting-started#reach-extension) gives you access to more supply, reaching valuable users from other exchanges while leveraging Unity’s optimization tools and mobile advertising expertise. 

### Can I convert an existing campaign into a reach extension campaign?
You can either recreate your existing campaign to automatically enable reach extension inventory, or contact support with your request.

### What geos are supported?
Reach extension inventory is available for all geographical areas.

### What targeting is available?
You can access the same targeting levers, including [whitelisting](https://unityads.unity3d.com/help/advertising/configuring-campaigns#whitelisting), [blacklisting](https://unityads.unity3d.com/help/advertising/configuring-campaigns#blacklisting) and [source bidding ](https://unityads.unity3d.com/help/advertising/configuring-campaigns#source-bidding).

Reach extension inventory is not available for [Audience Pinpointer](https://unityads.unity3d.com/help/advertising/audience-pinpointer) campaigns or [LAT targeting](https://unityads.unity3d.com/help/advertising/configuring-campaigns#limited-ad-tracking).
 
### Which ad formats are supported by reach extension?
Video with end cards, and playable ads are all supported by reach extension.

### How do we evaluate reach extension performance?
Evaluate reach extension supply sources similarly to any Unity supply source.  Use campaign optimization features like [whitelisting](https://unityads.unity3d.com/help/advertising/configuring-campaigns#whitelisting), [blacklisting](https://unityads.unity3d.com/help/advertising/configuring-campaigns#blacklisting) and [source bidding](https://unityads.unity3d.com/help/advertising/configuring-campaigns#source-bidding) to improve performance. 

### How can I track the quality of reach extension supply?
You can track the quality of reach extension supply the same way you track quality across Unity supply. All supply utilize the same source identifiers (such as source_app_id).

### Can I opt out of including reach extension inventory in my campaign?
Yes, please [contact support](adops-support@unity3d.com) for more information.

# Migration to Source App ID FAQs

Unity has migrated all  campaigns to use a new universal alphanumeric source identifier, `source app ID` as of early May 2020. This new source identifier is a 12-character, alphanumeric, **case-sensitive** string. 

### What has changed? 

The macro `{source_app_id}` has replaced the `{source_game_id}` macro in the attribution URLs of all of your campaigns. Unity has made these changes for you on the backend.

### What should I expect after the migration? 

Identifiers that were previously called `source_game_id` or `souce_id` in the dashboard have changed to `source_app_id`. This has happened in:
* attribution links
* source targeting such as whitelisting, blacklisting or source bidding

There is no longer a  `source_game_id` value in the attribution passback. Now, there is a  `source_app_id` value in the attribution passback.

Attribution providers have changed the default links generated for Unity.

If you use our statistics API please replace anywhere that was using `source ID` or `source game ID` with `source app ID`.

### How will these new identifiers affect the format?
The format is now a 12-character, **case-sensitive** alphanumeric string rather than an integer. Otherwise attribution links should work the same as the previous format.

### Will anything else with my campaign workflow change?
Once the migration is complete the only change will be `source_app_id` in all attribution passbacks, and the fact that you will use this identifier for any source targeting. If you are using our statistics API, just change any fields that currently use `source_ID` or `source_game_id` to `source_app_ID`.

### How long will I be able to view data from the previous source ID?
You can no longer receive source IDs. The information may still be present in your own internal BI tools or through your attribution partner.

### Can I expect any other changes with my reporting in my attribution partner portal or through Unity?
There shouldn’t be any other changes.

### How does this impact stats API? 
If you are using the `source_game_id` or `source_id` field from Stats API to retrieve cost and other data, you can redirect your API to use the new `source_app_id` field post migration.


# Advertising account FAQs
### Can I access the new dashboard with the same login credentials as before?
Yes. Please log in to the new [dashboard](https://acquire.dashboard.unity3d.com) with the same credentials that you used before. 

### How do I add users to my organization?
You must have owner or manager privileges to add new members to an organization. To do so, follow these steps:

1. [Sign in to your Unity account](https://id.unity.com/)
2. Select **Organizations** on the left navigation bar. This displays a list of organizations associated with your account. 
3. Navigate to the organization you wish to add a new member to, then select the **Manage** settings icon. 
4. On the organization profile page, select **Members & Groups** from the left navigation bar.
5. Select **+ Add members**.
6. Enter emails manually or copy paste from a list of emails. To add multiple members, separate email addresses with a space or comma, or enter each email on a new line.
7. Select a role for the new members you’re adding, then select **Next**. Note that you can only assign roles that are equal or less than your role.  
8. Review the settings, then select **Invite members**.

### Why can’t I see my apps?
The most common cause of this is viewing the wrong organization. When you create a new UDN account, it also creates a new organization for you, but does not automatically set that organization as the default for that email. Verify that the correct organization is selected in the top-right corner of the dashboard. If you do not have access to the correct organization, you may request that the organization’s owner adds you. If the problem persists, please [contact Ad Ops](https://unityads.unity3d.com/help/help/contact). 

# Campaign performance FAQs
### How can I improve my campaign’s performance?
Our machine learning algorithm will always work to find the best users for you. However, there are two main factors that contribute to a successful ad campaign: 

* Use engaging creatives that drive conversion rate.
* Make competitive CPI bids. 

The key to success is high user engagement. For more tips, please see documentation on [Optimizing campaigns](https://unityads.unity3d.com/help/advertising/campaign-optimization). We will continue updating this article to help you get the most out of your advertisements!

### Can I configure Campaigns to promote my other games?
Yes! Cross-Promotion is an open beta feature that allows publishers to backfill ad Placements with promotions for their own games. A Cross-Promotion works just like regular advertisements, but drives traffic to your own apps. For more information on setting up a cross-promotional Campaign, click [here](https://unityads.unity3d.com/help/beta/cross-promotions).

### Can I block specific apps from showing my campaign?
Yes. Please [contact the Ad Ops team](https://unityads.unity3d.com/help/help/contact) to inquire about blocking specific apps by their ID.

### Why did my install volume change?
During the course of a campaign, it is natural to see some performance fluctuations. Though the figure may vary from campaign to campaign, a 10-15% variation from week to week is considered normal. However, a greater spike than this might indicate a deeper issue.

Some factors contributing to a decrease in volume include:

* **Underperforming creatives**: A gradual decrease in volume over time can suggest ad fatigue. The introduction of a new creative that resonates less with your audience can also cause decreased conversion rates, and thus a decrease in volume.
* **A change in the competitive advertiser-side landscape**: Our inventory is constantly changing and growing. Occasionally new campaigns vastly outperform the rest of our platform, thus receiving preferential publisher inventory. If this happens, you can raise your bids to compete for this inventory.
* **A change in publishers**: Rarely, a publisher will remove their traffic from the inventory altogether.
* **A tracking issue**: This could be due to an outage in your third-party tracking service, or an uncommunicated change to the postback or tracking URLs.

On the other side of the coin, the inverse reasons can cause increases in volume:

* **The addition of a well-matched publisher**: We constantly add new publishers. If we happen to add a publisher whose users are particularly engaged with your ads, you may see volume suddenly skyrocket.
* **High-performing new creatives**: Advertisers often see noticeable volume increases after conducting a trailer refresh. Rotating in new trailers approximately once per quarter is a best practice if resources permit.

#PLEASE IGNORE: REPORT BUILDER TEST !!!!!!!!!!!!!!!!!!!!
<!-- For testing purposes
To test: If this border will render in our markdown tool:

<img src="r-builder_4.png" border="1">
-->


# Report Builder (beta)

## Overview

Report Builder is an easy-to-use drag and drop reporting tool available from the  [Acquire dashboard](https://acquire.dashboard.unity3d.com/). Use the Report Builder’s data visualizations to: r-builder


* Analyze performance metrics and gain deeper insights into your campaign data.

* Visualize data through your preferred chart options.

* Troubleshoot campaign performance.

* Filter data in ways that provide actionable insights.  

* Compare based on single or multiple dimensions.

Use Report Builder as a standalone tool, or to supplement your own business intelligence tools, including data you collect using Unity’s [Advertiser Statistics API](https://unityads.unity3d.com/help/advertising/stats-api).  

Access Report Builder from the left menu of the  [Acquire dashboard](https://acquire.dashboard.unity3d.com/). The landing page displays two sections: [DATA CUBES](#datacubes) and [DASHBOARDS](#dashboards).

* Data Cubes provide granular report filtering, so that you can drill down and easily modify what is displayed.

* Dashboards provide holistic overviews of campaign performance.

<KBD>![Initial Dashboard](r-builder_0.png)</KBD>

Dashboards give a comprehensive look at your campaigns, while data cubes let you drill down or filter over [35 dimensions](#heading=h.feifwhjwg0u) and over a dozen [metrics](#heading=h.ho3r1t123a3m).

## <a name="dashboards"></a>Working with Dashboards

To start with a big picture view, click **Performance Visualizations **under **DASHBOARDS**. This displays snapshots of important metrics about your various campaigns.

<kbd>![Performance visualizations](r-builder_1.png)</kbd>

The first dashboard you will see is the **O****verview****_._** Under each value, you’ll see a positive or negative value reflecting the difference between this and the last similar period.

### Metrics

The top section provides an overview of your cumulative campaign performance over the specified time period (the default is **Latest 7 days**). The overview tracks the following metrics:

* **Starts: **The** **number of times a user viewed your ad. Starts are commonly called** impressions**.

* **Installs: **The number of times an install was attributed to your ads.

* **Spend: **The total budget spent in this period, based on number of installs and cost per install.

* **eCPM: **Effective cost per mille is the estimated cost per 1,000 impressions shown.

* **CPI: **Cost per install

* **CVR (Installs/Starts): **Conversion rate is** **the total number of installs divided by the number of starts or impressions.  

### Changing the dashboard filters

You can change the dashboard, time period, and other filters.

![Dashboard filters](r-builder_2.png)

1. This is the list of 5 available dashboards for you to choose from. These include:

* Overview (the default)

* Creative Analysis

* Source Analysis

* Audience Pinpointer - ROAS

* Audience Pinpointer - Retention

2. Click **Latest 7 days **to select from a list of choices for filtering the time period shown.

Click the **+ **icon** **to select from a list of [dimensions](#heading=h.agallvaajvr3) to filter by.  

### Setting time zone, caching, and update frequency

Click the settings icon in the upper-right corner to configure time zone, update frequency, and caching options..

![Setting time zone](r-builder_3.png)

1. Set the timezone for the period of the data displayed.

2. Set how often the data refreshes. You can click the refresh icon at any time to manually update the data.

3. Set whether to enable caching.

4. Click **View Essence** to see the programmatic expression of your data filters.

### Switching to Data Cube mode

As you scroll down the performance dashboards, you’ll see tables of useful statistics, Click the double-arrow icon to expand any of the Performance Overview sections and view them in Data Cube mode.  

<KBD>![Data cube mode](r-builder_4.png)</KBD>


### Comparing time periods

The green or red value beneath each metric shows the positive or negative delta (change) from a similar period, as both a total number and a percentage.

For example, the r-builder below shows the number of Starts for your campaigns in the last

7 days, compared to the previous 7-day period.

<KBD>![Comparing time periods](r-builder_5.png)</KBD>

In the last 7 days, your ads were viewed over 3 million times, representing a 646,256 (or 24.1%) increase from the number of times your ads were viewed in the previous 7-day period.

For more information, see the section about [comparisons](#heading=h.blg33ragt9nl)[. ](#heading=h.blg33ragt9nl)

## <a name="datacubes"></a>Working with Data Cubes

To build custom reports, choose the Data Cube you want.

<KBD>![Customizing Reports](r-builder_6.png)</KBD>

Data Cubes allow you to explore and visualize data from different angles, customizing metrics, chart types, dimensions, and displays.

### Using dimensions to customize reports

When you open a Data Cube, a list of [dimensions ](#heading=h.feifwhjwg0u)appears in the left column.


<KBD>![Using dimensions](r-builder_7.png)</KBD>

Add dimensions as building blocks for your reports. Use the **FILTER **field to restrict the range of data that appears in the report, and the **SHOW **field to specify what type of data appears in the report.

**Note**: A dimension can appear in both FILTER and SHOW bar.

To apply dimensions to your report either:

* drag the dimension from the left panel to the **+ **symbol in the FILTER or SHOW bar. If you are showing it, you are done after dragging. If you are filtering it, a popup will ask you to refine it further:

<KBD>![Dragging a dimension](r-builder_8.png)</KBD>

* highlight a dimension in the left panel, then use the context menu to select **Filter** or **Show**. The **Add **button also allows you to sort how the data appears, and limit what appears.

<KBD>![List of dimensions](r-builder_9.png)</KBD>

In the following example, the report will filter data so that only iOS data from the last 30 days appears. Tables will list by  OS version so that you can find how the version impacted metrics.

<KBD>![Filtering choices](r-builder_10.png)</KBD>

#### Dimensions and descriptions

<table>
  <tr>
    <td>Dimension</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>Time</td>
    <td>The time period for which to display data (default is Latest 7 days)</td>
  </tr>
  <tr>
    <td>Country</td>
    <td>The user’s country</td>
  </tr>
  <tr>
    <td>Platform</td>
    <td>The user’s platform (Android or iOS)</td>
  </tr>
  <tr>
    <td>Campaign Set ID</td>
    <td>The unique numerical identifier of the app plus platform combination.</td>
  </tr>
  <tr>
    <td>Campaign Set Name</td>
    <td>The name of the app plus platform combination.</td>
  </tr>
  <tr>
    <td>Campaign ID</td>
    <td>The unique identifier of individual campaigns</td>
  </tr>
  <tr>
    <td>Campaign Name</td>
    <td>The names of included campaigns</td>
  </tr>
  <tr>
    <td>Campaign Type</td>
    <td>The bid type of the campaign (e.g. standard CPI, ROAS, or Retention)</td>
  </tr>
  <tr>
    <td>Creative Pack ID</td>
    <td>The unique identifier of the creative pack (including ad format and end card)</td>
  </tr>
  <tr>
    <td>Creative Pack Name</td>
    <td>The name of the creative pack, which is the content of your ad campaign. </td>
  </tr>
  <tr>
    <td>Creative Type </td>
    <td>The type of creative (video or playable) </td>
  </tr>
  <tr>
    <td>Video Orientation </td>
    <td>The screen orientation of the creative (portrait or landscape)</td>
  </tr>
  <tr>
    <td>Device Language</td>
    <td>The language settings of the device</td>
  </tr>
  <tr>
    <td>Device Orientation </td>
    <td>The screen orientation of the device (portrait or landscape)</td>
  </tr>
  <tr>
    <td>Device Type (Apple)</td>
    <td>The specific device type where the ad serves (iPhone 7, iPhone 9; limited to Apple only)</td>
  </tr>
  <tr>
    <td>Limited Ad Tracking (IOS)</td>
    <td>The LAT setting of the device (enabled or disabled) </td>
  </tr>
  <tr>
    <td>Screen density </td>
    <td>How many pixels appear within a constant area of the display. See Android’s documentation for more information. </td>
  </tr>
  <tr>
    <td>Screen Size (Android)</td>
    <td>Amount of physical space available for displaying an interface. See Android’s documentation for more information. </td>
  </tr>
  <tr>
    <td>OS Version</td>
    <td>The device’s operating system version</td>
  </tr>
  <tr>
    <td>Connection Type</td>
    <td>The way you are connected to the internet ( WIFI or Cellular).</td>
  </tr>
  <tr>
    <td>Source App ID</td>
    <td>The alpha-numeric identifier of the app that displayed your ad</td>
  </tr>
  <tr>
    <td>Source Category</td>
    <td>The app store category of the app that displayed your ad</td>
  </tr>
  <tr>
    <td>COPPA</td>
    <td>Indicates whether the source app’s target audience is under 13 years old in the United States in accordance with COPPA compliance</td>
  </tr>
  <tr>
    <td>Target Store ID</td>
    <td>The identifier of the app listing on the Google Play or Apple App store</td>
  </tr>
  <tr>
    <td>Target Game ID</td>
    <td>The unique identifier of the target (advertised app)</td>
  </tr>
  <tr>
    <td>Target Game Name</td>
    <td>The target (advertised app) name</td>
  </tr>
  <tr>
    <td>Target Game Category </td>
    <td>The app store category of the game or app being advertised</td>
  </tr>
  <tr>
    <td>Source Bids Enabled </td>
    <td>Indicates whether the source bidding feature is enabled</td>
  </tr>
  <tr>
    <td>Start Attribution Enabled </td>
    <td>Start (Impression) is fired when the ad starts</td>
  </tr>
  <tr>
    <td>View Attribution Enabled </td>
    <td>Completed view is fired when the ad ends</td>
  </tr>
  <tr>
    <td>Click Attribution Enabled </td>
    <td>Click event is fired when the user clicks the download button</td>
  </tr>
  <tr>
    <td>Organization ID</td>
    <td>Unique identifier of the account Organization</td>
  </tr>
</table>


### Using filters

Apply filters to your data to gain powerful insight into campaign performance. You can apply filters for any [dimensions](#heading=h.feifwhjwg0u).

To refine a filter, drag a dimension to the **+** symbol on the FILTER field, then click to open its context menu.



Apply parameters using the following operations:

<table>
  <tr>
    <td>Operation</td>
    <td>Description</td>
    <td>Example</td>
  </tr>
  <tr>
    <td>Include</td>
    <td>Use this operation to include the selected dimension parameters in your report. Anything not checked is excluded from the report for the corresponding dimension.</td>
    <td>To isolate campaign data for Android users:

Add the Platform dimension to your filters.
In the operations dropdown, select Include.
Select Android from the dimension parameters, then click Okay.</td>
  </tr>
  <tr>
    <td>Exclude</td>
    <td>Use this operation to exclude the selected dimension parameters from your report. Anything not checked is included in the report for the corresponding dimension.</td>
    <td>To isolate campaign data for users that are not in the U.S.:

Add the Country dimension to your filters.
In the operations dropdown, select Exclude.
Select US from the dimension parameters, then click Okay.</td>
  </tr>
  <tr>
    <td>Contains</td>
    <td>Use this operation to include any dimension parameters containing a partial string.</td>
    <td>To isolate campaign data for users that are running some version of the iOS 13 operating system:

Add the OS Version dimension to your filters.
In the operations dropdown, select Contains.
Type 13 in the dimension parameters search bar, then click Okay.</td>
  </tr>
  <tr>
    <td>Regex </td>
    <td>Use this operation to specify custom or compound parameters to include in your report. Some common examples include fuzzy matches, grouping, and "or" statements.

For more information, see section on regular expressions.</td>
    <td>To isolate campaign data for three specific target games:

Add the Target Game ID dimension to your filters.
In the operations dropdown, select Regex.
Type ^exampleID1$|^exampleID2$|^exampleID3$ in the dimension parameters search bar, then click Okay.</td>
  </tr>
</table>


#### Regular expressions (REGEX)

Report Builder filters support regular expressions, or sequences of characters that define a search pattern.

To apply regex operations to a filter dimension, select **Regex** from the operations dropdown that appears when you click a dimension that has been added as a filter.

<KBD>![Choosing regex](r-builder_11.png)</KBD>

Regex arguments are case- and space-sensitive. For more information about how to use them, read the following example and [regular expressions](https://en.wikipedia.org/wiki/Regular_expression).

##### Regex Example

Suppose you have a default report view, displaying all data from all campaigns within the last 7 days, and you would like to see specific campaigns.


Drag **Campaign Name** from the **DIMENSIONS** panel to the **SHOW** field:

<KBD>![Using show](r-builder_12.png)</KBD>

Now, suppose you want to study only those campaigns with the words Farm or City. Add a filter for Campaign Name, using the **Regex **option, with the text "Farm|City":

<KBD>![Regex example](r-builder_13.png)</KBD>

When you press **OK**, only those campaign names that contain the specified text will appear.

### Working with metrics

The right panel displays the **MEASURE** settings. Click the overflow options icon to compare or filter by individual metrics, and the drop-down menu to select  which  metrics to apply.  

<KBD>![Filter choices](r-builder_14.png)</KBD>

#### **Measure (metrics)**
You can apply the following metrics to your measure panel.

<table>
  <tr>
    <td>Metric</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>Starts</td>
    <td>Start (Impression) is fired when the ad starts</td>
  </tr>
  <tr>
    <td>Views</td>
    <td>The number of times people watched the entire ad </td>
  </tr>
  <tr>
    <td>Clicks</td>
    <td>The number of times people clicked on the button to install a game. </td>
  </tr>
  <tr>
    <td>Installs</td>
    <td>The number of times people actually installed an app. </td>
  </tr>
  <tr>
    <td>Spend</td>
    <td>Budget spent based on number of installs and cost per install </td>
  </tr>
  <tr>
    <td>eCPM (effective cost per mille)</td>
    <td>Estimated cost per 1,000 impressions.  </td>
  </tr>
  <tr>
    <td>CPI ($)</td>
    <td>Cost per Install </td>
  </tr>
  <tr>
    <td>CTR (Clicks Starts)</td>
    <td>Clickthrough rate, or the number of times users clicked the install link divided by the number of impressions.</td>
  </tr>
  <tr>
    <td>CVR (Installs/Starts)</td>
    <td>Conversion rate, or the number of installs divided by the number of impressions. </td>
  </tr>
  <tr>
    <td>View Completion Rate</td>
    <td>The number of views divided by the number of starts. </td>
  </tr>
</table>


#### Using COMPARE to spot trends

Click **COMPARE** to see changes from different timeframes. This can help you drill down and understand performance impact.

<KBD>![Time periods](r-builder_15.png)</KBD>

Use this feature to spot trends. Red and green indicators show if the change is positive (green) or negative (red), so that you can see performance at a glance.

<KBD>![r-builder alt text](r-builder_16.png)</KBD>

<KBD>![r-builder alt text](r-builder_17.png)</KBD>

#### Chart types

As you add or subtract dimensions, Report Builder may automatically change to a chart type that might work better for your data. You can change back, or choose another chart type, by clicking the data visualization indicator. As you change chart types, Report Builder may prompt you to add or subtract dimensions.



To see the different charts available, click the current chart type.

![r-builder alt text](r-builder_18.png)


#### Chart Requirements

When you change chart types, Report Builder guides you to add additional dimensions as needed.

<table>
  <tr>
    <td>Name</td>
    <td>Limitations and rules</td>
  </tr>
  <tr>
    <td>Overall</td>
    <td>This needs a Measure value but can be used with just a time filter and no dimension. </td>
  </tr>
  <tr>
    <td>Table</td>
    <td>At least one Dimension</td>
  </tr>
  <tr>
    <td>Grid</td>
    <td>Exactly two Dimensions</td>
  </tr>
  <tr>
    <td>Line Chart</td>
    <td>Requires a time dimension. </td>
  </tr>
  <tr>
    <td>Area Stack</td>
    <td>Requires a time dimension. </td>
  </tr>
  <tr>
    <td>Bar Chart</td>
    <td>Flexible, but you might want to limit this to dimensions with few types. </td>
  </tr>
  <tr>
    <td>Sunburst</td>
    <td>Flexible, but you might want to limit this to dimensions with few types.</td>
  </tr>
  <tr>
    <td>Heatmap</td>
    <td>Requires two dimensions. </td>
  </tr>
  <tr>
    <td>Treemap</td>
    <td>Flexible.  </td>
  </tr>
  <tr>
    <td>Sankey</td>
    <td>Requires two dimensions. </td>
  </tr>
  <tr>
    <td>Bubble Chart </td>
    <td>Requires two dimensions. </td>
  </tr>
  <tr>
    <td>Cross Tab</td>
    <td>At least two dimensions. </td>
  </tr>
  <tr>
    <td>Geo Marks
Geo Shades </td>
    <td>These are not in use at this time. </td>
  </tr>
</table>


# Examples and Tips

## Questions you can ask your data

#### Which OS versions should I support?

Problem: Keeping your game and creatives backwards-compatible (meaning they work on older levels of operating systems) can be expensive. Is it worth it to keep supporting older systems? Suppose you have this question about ios devices.

Here are two ways you can find out.

The Big Picture Method

1. Using **My Campaigns, **show all OS Versions from the past 30 days by selecting these filters:

<KBD>![r-builder alt text](r-builder_19.png)</KBD>

To narrow this to ios, drag platform over to FILTER, then click to select ios:

<KBD>![r-builder alt text](r-builder_20.png)</KBD>

2. Click the top of the column that you think will help you get your answer. You can sort it up or down:

<KBD>![r-builder alt text](r-builder_21.png)</KBD>

In the table, you can quickly glance to get an idea of the various OS’s in use. This is useful, but doesn’t give you the information you want at a glance.  

<KBD>![r-builder alt text](r-builder_22.png)</KBD>

Click the **Installs** table header.  If Installs shows an up arrow, you will see the data sorted with least used operating systems on the top. <KBD>![r-builder alt text](r-builder_23.png)</KBD>

To see this information in a way that works for you, experiment with different charts and settings, such as Tree Map. Consider limiting results to the top 5.  

#### Where are my ads performing well?

Using the **Filter** and the **Show** settings, you can create a table like this:

<KBD>![r-builder alt text](r-builder_24.png)</KBD>

As you skim through this page, you notice that video ads that are served in Australia are performing especially well:

<KBD>![r-builder alt text](r-builder_25.png)</KBD>

Click on the row labeled **video** to see more information about this, then click **Select**.

<KBD>![r-builder alt text](r-builder_26.png)</KBD>

By narrowing what you are looking at to AU and video, the filters at the top also change.

<KBD>![r-builder alt text](r-builder_27.png)</KBD>

But this doesn’t tell you enough. Drag **Campaign Name** from the DIMENSIONS list to the Show bar.

Click and sort by the heading that you think will give you the insight you need to learn which ad is helping AU perform so well. Then you can apply that knowledge to other campaigns:

<KBD>![r-builder alt text](r-builder_28.png)</KBD>

#### Limiting what is displayed

If you see more than you need to see, you can limit what is displayed. For example, if you only want to see the top 10 countries in a chart, click a **SHOW **dimension and set the **Limit** to narrow the elements shown:

<KBD>![r-builder alt text](r-builder_29.png)</KBD>

#### More about comparing by time

To see what installs and eCPM were the previous quarter, click the ellipsis and select **Compare**.

<KBD>![r-builder alt text](r-builder_30.png)</KBD>

<KBD>![r-builder alt text](r-builder_31.png)</KBD>

To choose the value that matches the current time filter, select **Previous period**.

<KBD>![r-builder alt text](r-builder_32.png)</KBD>

### Removing all filters and dimensions

Click **Reset** to remove all filters except the time period.

## For more information

Report Builder will give you powerful insights. Please reach out to[ support](mailto:ads-support@unity3d.com) if you need help using it or you need more information.

