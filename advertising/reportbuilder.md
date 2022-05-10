/*  
Title: Using the Report Builder
Sort: 9  
*/

## Overview
This article provides a comprehensive look at each setting for your campaigns.

* [Working with Dashboards](#working-with-dashboards) 
* [Working with Data Cubes](#working-with-data-cubes)
* [Working with dimensions](#dimensions)
* [Working with Measure metrics](#measure-metrics-)
* [Examples and tips](#examples-and-tips)

Report Builder is an easy-to-use drag and drop reporting tool available from the  [Acquire dashboard](https://acquire.dashboard.unity3d.com/). Use the Report Builder’s data visualizations to:

* Analyze performance metrics and gain deeper insights into your campaign data.
* Visualize data through your preferred chart options.
* Troubleshoot campaign performance.
* Filter data in ways that provide actionable insights.  
* Compare based on single or multiple dimensions.

Use Report Builder as a standalone tool, or to supplement your own business intelligence tools, including data you collect using Unity’s [Advertiser Statistics API](https://unityads.unity3d.com/help/advertising/stats-api).  

1. Click **Reporting** from the Acquire dashboard left menu. [Acquire dashboard](https://acquire.dashboard.unity3d.com/).
2. In the **Report Builder** section, play the video for a brief introduction, then click **Go to Report Builder**. 
![reporting page](https://github.com/Applifier/unity-ads/wiki/advertising/report-builder-splash.png)

The Report Builder landing page displays two sections: [Data Cubes](#working-with-data-cubes) and [Dashboards](#working-with-dashboards).

* Data Cubes provide granular report filtering, so that you can drill down and easily modify what is displayed.
* Dashboards provide holistic overviews of campaign performance.

![Initial Dashboard](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_0.png)

Dashboards provide a comprehensive view of your campaigns, while data cubes let you drill down or filter over [35 dimensions](#dimensions) and over a dozen [metrics](#metrics).

## Working with Dashboards
To start with a big picture view, click **Performance Visualizations** under **Dashboards**. 

![Performance visualizations](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_1.png)

The first dashboard you will see is the **Overview**.  Under each value, a positive or negative value reflects the difference between this and the last similar period. To help you spot trends, positive values appear green with an up-arrow, while negative values appear red with a down-arrow. 

### Metrics
The top section provides an overview of your cumulative campaign performance over the specified time period (the default is **Latest 7 days**). The overview tracks the following metrics:

* **Starts:** The number of times a user viewed your ad. Starts are commonly called **impressions**.
* **Installs:** The number of times an install was attributed to your ads.
* **Spend:** The total budget spent in this period, based on number of installs and cost per install.
* **eCPM:** Effective cost per mille is the estimated cost per 1,000 impressions shown.
* **CPI:** Cost per install.
* **CVR (Installs/Starts):** Conversion rate is the total number of installs divided by the number of starts or impressions.  

### Changing the dashboard filters

You can change the dashboard, time period, and other filters.

![Dashboard filters](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_2.png)

1. Use the left menu to choose a performance visualization.
2. Click **Latest 7 days** to select from a list of choices for filtering the time period shown.
3. Click the **+** icon to select from a list of [dimensions](#dimensions) to filter by.  

### Setting time zone, caching, and update frequency

Click the settings icon in the upper-right corner to configure time zone, update frequency, and caching options.

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_3.png" width="300" height="500" style="border: 1px solid black;">

1. Set the timezone for the period of the data displayed.
2. Set how often the data refreshes. You can click the refresh icon at any time to manually update the data.
3. Set whether to enable caching.
4. Click **View Essence** to see the programmatic expression of your data filters.

### Switching to Data Cube

As you scroll through the performance dashboards, you’ll see additional tables. Click the double-arrow icon to expand any of the Performance Overview sections. This will switch you to Data Cube mode, where you can drill down further.    

![Switch to data cube mode](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_4.png) 

### Comparing time periods

The green or red value beneath each metric shows the positive or negative delta (change) from a similar period, as both a total number and a percentage.

For example, the image below shows the number of Starts for your campaigns in the last 7 days, compared to the previous 7-day period.

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_5.png" border="5">

In this case, your ads were viewed over 3 million times, representing a 646,256 (or 24.1%) increase from the number of times your ads were viewed in the previous 7-day period. For more information, see the section about [comparisons](#spotting-trends-with-compare).

## Working with Data Cubes

To build custom reports, choose the Data Cube you want.

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_6.png">

Data Cubes allow you to explore and visualize data from different angles, customizing metrics, chart types, dimensions, and displays.

### Using dimensions to customize reports

When you open a Data Cube, a list of [dimensions ](#dimensions) appears in the left column.

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_7.png">

Add dimensions as building blocks for your reports. Use the **FILTER** field to restrict the range of data that appears in the report, and the **SHOW** field to specify what data fields appears in the report. 

**Note**: A dimension can appear in both the FILTER and SHOW bar.

**Example:** Suppose you want to study a portion of the countries your campaign runs in. Drag the country dimension to the FILTER bar, then select the countries you want to include. Then, to see the countries listed as a column header, and to be able to sort by them, drag "country" to the SHOW bar.
 
To apply dimensions to your report either:

* drag the dimension from the left panel to the **+** symbol in the FILTER or SHOW bar. 

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_8.png">

* highlight a dimension in the left panel, then use the context menu to select **Filter** or **Show**. The **Add** button also allows you to sort how the data appears, and limit what appears. 

#### Working with the FILTER bar

When you drag a dimension to the FILTER bar, a popup appears: 

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_9.png">

This image shows a report that displays only iOS data, and only data from the last 30 days. The table that appears will list results according to OS version.

For more about refining filter results, see [Using filters](#using-filters).

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_10.png">

#### Working with the SHOW bar

* Move dimensions on the SHOW bar into the order in which you want to display results. 
* After you drag a dimension to the SHOW bar, the display will change to reflect this new field.  

#### Dimensions

<table>
  <tr>
    <td>**Dimension**</td>
    <td>**Description**</td>
  </tr>
  <tr>
    <td>Time</td>
    <td>The time period for which to display data.</td>
  </tr>
  <tr>
    <td>Country</td>
    <td>The user’s country.</td>
  </tr>
  <tr>
    <td>Platform</td>
    <td>The user’s platform (Android or iOS).</td>
  </tr>
<tr>
    <td>Reach Extension</td>
    <td>The source of the user. Either Unity or Exchanges.</td>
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
    <td>The unique identifier of individual campaigns.</td>
  </tr>
  <tr>
    <td>Campaign Name</td>
    <td>The names of included campaigns.</td>
  </tr>
  <tr>
    <td>Campaign Billing Type</td>
    <td>Can be either CPI (cost per install) with Android campaigns or CPM (cost per impression) with iOS campaigns.</td>
  </tr>
 <tr>
    <td>Campaign Goal</td>
    <td>The bid type of the campaign (e.g. standard CPI, ROAS, or Retention). This is the same as the Campaign Type.</td>
  </tr>
  <tr>
    <td>Creative Pack ID</td>
    <td>The unique identifier of the creative pack (including ad format and end card).</td>
  </tr>
  <tr>
    <td>Creative Pack Name</td>
    <td>The name of the creative pack, which is the content of your ad campaign.</td>
  </tr>
  <tr>
    <td>Creative Type </td>
    <td>The type of creative (video, playable, or video & playable end card).</td>
  </tr>
  <tr>
    <td>Video Orientation </td>
    <td>The screen orientation of the creative (portrait or landscape).</td>
  </tr>
  <tr>
    <td>Device Language</td>
    <td>The language settings of the device.</td>
  </tr>
  <tr>
    <td>Device Orientation </td>
    <td>The screen orientation of the device (portrait or landscape).</td>
  </tr>
  <tr>
    <td>Device Type</td>
    <td>The specific device type where the ad serves (both Android and iOS). Please note that data for Android devices is available from March 7th, 2022 onwards.</td>
  </tr>
  <tr>
    <td>Device Manufacturer</td>
    <td>The manufacturer of the device.</td>
  </tr>
  <tr>
    <td>Limited Ad Tracking (iOS)</td>
    <td>The LAT setting of the device (enabled or disabled).</td>
  </tr>
  <tr>
    <td>Screen density (Android) </td>
    <td>How many pixels appear within a constant area of the display. See [Android pixel size documentation](https://developer.android.com/training/multiscreen/screendensities) .</td>
  </tr>
  <tr>
    <td>Screen Size (Android)</td>
    <td>Amount of physical space available for displaying an interface. See [Android screen size documentation](https://developer.android.com/training/multiscreen/screensizes) .</td>
  </tr>
  <tr>
    <td>OS Version</td>
    <td>The device’s operating system version.</td>
  </tr>
  <tr>
    <td>Connection Type</td>
    <td>The connection to the internet (WIFI or Cellular).</td>
  </tr>  
  <tr>
    <td>SKAD Conversion Value</td>
    <td>A single number between 0 and 63. This is sent by an app after it is installed, included in the SKAdNetwork postback sent to the advertising network responsible for the app install or app reinstall. </td>
  </tr>
  <tr>
    <td>SKAD Enabled</td>
    <td>True for devices that support Apple's SKAdNetwork. This field will give you better visibility into traffic that is coming from SKAd. </td>
  </tr>
  <tr>
    <td>Source App ID</td>
    <td>The alpha-numeric identifier of the app that displayed your ad.</td>
  </tr>
  <tr>
    <td>Source Category</td>
    <td>The app store category of the app that displayed your ad.</td>
  </tr>
  <tr>
    <td>COPPA</td>
    <td>Indicates whether the source app’s target audience is under 13 years old in the United States in accordance with COPPA compliance.</td>
  </tr>
  <tr>
    <td>Target Store ID</td>
    <td>The identifier of the app listing on the Google Play or Apple App store.</td>
  </tr>
  <tr>
    <td>Target Game ID</td>
    <td>The unique identifier of the target (advertised app).</td>
  </tr>
  <tr>
    <td>Target Game Name</td>
    <td>The target (advertised app) name.</td>
  </tr>
  <tr>
    <td>Target Game Category </td>
    <td>The app store category of the game or app being advertised.</td>
  </tr>
  <tr>
    <td>Source Bids Enabled </td>
    <td>Indicates whether the source bidding feature is enabled.</td>
  </tr>
  <tr>
    <td>Start Attribution Enabled </td>
    <td>Start (Impression) is fired when the ad starts.</td>
  </tr>
  <tr>
    <td>View Attribution Enabled </td>
    <td>Completed view is fired when the ad ends.</td>
  </tr>
  <tr>
    <td>Click Attribution Enabled </td>
    <td>Click event is fired when the user clicks the download button.</td>
  </tr>
  <tr>
    <td>Organization ID</td>
    <td>Unique identifier of the account Organization.</td>
  </tr>
</table>

### Using filters

Apply filters to your data to gain powerful insight into campaign performance. You can apply filters to any [dimensions](#dimensions). To refine a filter, drag a dimension to the **+** symbol on the FILTER field, then click to open its context menu.

Apply parameters using the following operations:

<table>
  <tr>
    <td>**Operation**</td>
    <td>**Description**</td>
    <td>**Example**</td>
  </tr>
  <tr>
    <td>Include</td>
    <td>Use this operation to include the selected dimension parameters in your report. Anything not checked is excluded from the report for the corresponding dimension.</td>
    <td>To isolate campaign data for Android users:
<ol>
<li>Add the **Platform** dimension to your filters.</li>
<li>In the operations dropdown, select **Include**.</li>
<li>Select **Android** from the dimension parameters, then click **Okay**.</li></ol></td>
  </tr>
  <tr>
    <td>Exclude</td>
    <td>Use this operation to exclude the selected dimension parameters from your report. Anything not checked is included in the report for the corresponding dimension.</td>
    <td>To isolate campaign data for users that are not in the U.S.:
<ol>
<li>Add the **Country** dimension to your filters.</li>
<li>In the operations dropdown, select **Exclude**.</li>
<li>Select **US** from the dimension parameters, then click **Okay**.</li></ol></td>
  </tr>
  <tr>
    <td>Contains</td>
    <td>Use this operation to include any dimension parameters containing a partial string.</td>
    <td>To isolate campaign data for users that are running some version of the iOS 13 operating system:
<ol>
<li>Add the **OS Version** dimension to your filters.</li>
<li>In the operations dropdown, select **Contains**.</li>
<li>Type **13** in the dimension parameters search bar, then click **Okay**.</li></ol></td>
  </tr>
  <tr>
    <td>Regex </td>
    <td>Use this operation to specify custom or compound parameters to include in your report. Some common examples include fuzzy matches, grouping, and "or" statements.

For more information, see section on [regular expressions](#regular-expressions-regex-).</td>
    <td>To isolate campaign data for three specific target games:
<ol>
<li>Add the **Target Game ID** dimension to your filters.</li>
<li>In the operations dropdown, select **Regex**.</li>
<li>Type **^exampleID1$|^exampleID2$|^exampleID3$** in the dimension parameters search bar, then click **Okay**.</li></ol></td>
  </tr>
</table>

#### Regular expressions (REGEX)

Report Builder filters support regular expressions, or sequences of characters that define a search pattern. To apply regex operations to a filter dimension, select **Regex** from the operations dropdown that appears when you click a dimension on the FILTER BAR.

![Choosing regex](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_11.png)

Regex arguments are case- and space-sensitive. For more information about how to use them, read the following example and [regular expressions](https://en.wikipedia.org/wiki/Regular_expression).

**Note**: If you see `null`, `00000000`, or similar values in the reporting output, this indicates that Unity cannot show the correct value. 

##### **Regex Example**

Suppose you have a default report view that displays all data from all campaigns within the last 7 days, and you would like to see specific campaigns.

First, drag **Campaign Name** from the **DIMENSIONS** panel to the **SHOW** field:

![Using show](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_12.png)

What if you want to study only those campaigns with the words Farm or City? To do this, add a filter for **Campaign Name**, using the **Regex **option, with the text "Farm|City":

![Regex example](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_13.png)

When you press **OK**, only those campaign names that contain the specified text will appear.

### Working with metrics

The right panel displays the **MEASURE** settings. Click the overflow options icon to compare or filter by individual metrics, and the drop-down menu to select  which  metrics to apply.  

![Filter choices](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_14.png)

#### **Measure (metrics)**
You can apply the following metrics to your measure panel.

<table>
  <tr>
    <td>**Metric**</td>
    <td>**Description**</td>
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
    <td>Install Rate (Installs/Clicks)</td>
    <td>The number of installs divided by the number of clicks.</td>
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
    <td>Cost per Install.</td>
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
  <tr>
    <td>SKAdNetwork CPI</td>
    <td>Cost per install in Apple's SKAdNetwork.</td>
  </tr>
  <tr>
    <td>SKAdNetwork Installs</td>
    <td>The number of times people clicked on the button to install a game in Apple's SKAdNetwork.</td>
  </tr>
  <tr>
    <td>SKAdNetwork CVR</td>
    <td>Conversion rate, or the number of installs divided by the number of impressions in Apple's SKAdNetwork.</td>
  </tr>
  <tr>
    <td>SKAdNetwork Install Rate (SKAd Installs/Clicks)</td>
    <td>The number of installs divided by the number of clicks in Apple's SKAdNetwork.</td>
  </tr>
</table>

#### Spotting trends with COMPARE

Click **COMPARE** to see changes from different timeframes. This can help you drill down and understand performance impact.

![Time periods](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_15.png)

Use this feature to spot trends. Red and green indicators show if the change is positive (green) or negative (red), so that you can see performance at a glance.

![r-builder compare](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_16.png)

![r-builder compare2](https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_17.png)

#### Chart types

As you add or subtract dimensions, Report Builder may automatically change to a chart type that might work better for your data. You can change back, or choose another chart type, by clicking the data visualization indicator. As you change chart types, Report Builder may prompt you to add or subtract dimensions.

To see the different charts available, click the current chart type.

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_18.png" width="300" height="600">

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

Problem: Keeping your game and creatives backwards-compatible (meaning they work on older levels of operating systems) can be expensive. Is it worth it to keep supporting older systems? Suppose you have this question about iOS devices.

Here are two ways you can find out.

**The Big Picture Method**

1. Using **My Campaigns, **show all OS Versions from the past 30 days by selecting these filters:

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_19.png" width="300" height="200">

To narrow this to iOS, drag platform over to FILTER, then click to select iOS:

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_20.png" width="300" height="300">

2. Click the top of the column that you think will help you get your answer. You can sort it up or down:

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_21.png">

In the table, you can quickly glance to see the various OS’s in use. This is useful, but doesn’t give you the information you want at a glance.  

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_22.png">

Click the **Installs** table header.  If Installs shows an up arrow, you will see the data sorted with least used operating systems on the top. 

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_23.png">

To see this information in a way that works for you, experiment with different charts and settings, such as Tree Map. Consider limiting results to the top 5.  

#### Where are my ads performing well?

Using the **Filter** and the **Show** settings, you can create a table like this:

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_24.png">

As you skim through this page, you notice that video ads that are served in Australia are performing especially well:

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_25.png">

Click on the row labeled **video** to see more information about this, then click **Select**.

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_26.png">

By narrowing what you are looking at to AU and video, the filters at the top also change.

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_27.png">

But this doesn’t tell you enough. Drag **Campaign Name** from the DIMENSIONS list to the SHOW bar.

Click and sort by headings to discover which ad is helping AU perform so well. Then you can apply that knowledge to other campaigns:

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_28.png">

#### Limiting what is displayed

If you see more than you need to see, you can limit what is displayed. For example, if you only want to see the top 10 countries in a chart, click a **SHOW **dimension and set the **Limit** to narrow the elements shown:

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_29.png">

#### More about comparing by time

To see what installs and eCPM were the previous quarter, click the ellipsis and select **Compare**.

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_30.png">

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_31.png">

To choose the value that matches the current time filter, select **Previous period**.

<img src="https://github.com/Applifier/unity-ads/wiki/advertising/r-builder_32.png" width="300" height="200">

### Removing all filters and dimensions

Click **Reset** to remove all filters except the time period.

## For more information

Report Builder will give you powerful insights. Please reach out to [support](mailto:ads-support@unity3d.com) if you need help using it or you need more information. 


