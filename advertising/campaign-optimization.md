/*  
Title: Optimizing campaigns  
Sort: 6  
*/

When launching a user acquisition campaign, you want to be sure you
are utilizing all possible levers at your disposal in order to get the
most performance out of your campaigns. Of course, raising your bids to
competitive levels is the most obvious and one of the most effective
ways of increasing volume. However, there are several other ways to
optimize without touching your campaign spend. In this article, we go over some
of the best practices you can implement in order to achieve such
results. We also discuss the Campaign History and Performance tool, a feature on the Acquire Dashboard which gives an overview on campaign performance so you can better understand key metrics for optimization.

What's in this article?
1. [Best practises for campaign optimization](https://unityads.unity3d.com/help/advertising/campaign-optimization#best-practises-for-campaign-optimization)
2. [Using the Campaign History and Performance tool](https://unityads.unity3d.com/help/advertising/campaign-optimization#using-the-campaign-history-and-performance-tool)

## Best practises for campaign optimization

### Create a strong trailer

Having a trailer that resonates with your target audience is the key
factor in boosting your conversion rate. This is especially important
because conversion rate is one of the most important measures utilized
by our algorithm to determine your ad ranking, and thus your visibility
and performance on our network. 

General characteristics of a strong video trailer include:
-   Meaningful, action-packed gameplay footage
-   Strong calls-to-action
-   References to game dynamics that make your game unique 
-   Localized in geo-specific languages (where applicable)
-   High production value
-   Voiceovers/speaking characters/sound effects


### Rotate trailers

Users eventually experience ad fatigue when exposed to the same video
trailer over and over again. This contributes to a decline in conversion
rate and thus a decline in overall volume.  Combat this effect by
rotating in a new trailer with fresh content approximately once a
quarter, if resources permit.


### Fine-tune campaign targeting

Segmenting your campaigns is a great way to add precision to your user
acquisition efforts. Some factors to consider include:

-   Choose your geo targets carefully. You might already know what
    countries perform best for you, and you can assign each a different
    bid accordingly. If you are just starting out with user acquisition
    and have not gathered enough data to ascertain what performs best,
    we recommend first launching in the US, United Kingdom, Canada, and
    Australia. As you gather data and want to explore more
    opportunities, you might consider expanding to other
    English-speaking countries, countries in Western Europe, and the
    Nordic countries. Conduct periodic reviews of per-country
    performance and adjust bids from time to time.
-   Break out your iOS campaigns to target different bids for iPad and
    iPhone. iPad users generally tend to be higher quality users than
    iPhone, so we recommend a higher bid there.
-   If you are targeting non-English speaking countries, it is best to
    run localized versions of your trailer and static
    thumbnails/endcards.

### Remove underperforming publishers

You have the ability to track which publishers are delivering you the
best and worst quality installs, and target accordingly. By adding a
parameter to your tracking URL, we will pass you an identifier called a `source_app_ID`. It's a 12-digit case-sensitive string.  

The macro for this parameter is “{source\_app\_id}”. Please consult
your tracking service for the corresponding parameter name. 

**Note**: The prior macro `source_game_id` is no longer in use. 

Once this parameter is in place, wait until you have collected a
statistically significant amount of internal data regarding publisher
performance. Then, analyze the user quality data per publisher according
to your key metrics (LTV, ARPU, etc). Send Client Services a list of the
low quality publishers, and we can block these for you.

### Give changes time before expecting results 

When making changes to iOS campaigns or creatives, give them time after launching adjustments before expecting results. For instance, install postbacks from a SKAdNetwork integration typically have a delay of 1-3 days. Algorithms that predict conversion rates generally need 3 days (or more), and Audience Pinpointer D7 Return on Ad Spend or Retention algorithms need 9 days (or more) to digest and optimize campaigns and creatives effectively. This allows accurate comparisons between the effective cost per install (eCPI) and target cost per install (tCPI) of campaigns.

The same cold start challenges that existed for former cost per install (CPI) campaigns will also apply to target cost per install (tCPI) campaigns, and being patient for a few days will help give campaigns their best chance at success. To learn more about CPI and tCPI changes, check out our iOS 14 app readiness guide in the Unity Resource Center.

**Note**: Over time, eCPIs get closer to tCPIs. Unity recommends waiting at least 3 days on install campaigns, and at least 9 days on Audience Pinpointer campaigns for accurate comparisons between eCPIs and tCPIs.



## Using the Campaign History and Performance tool

The Campaign History & Performance tool shows the overall campaign performance in starts over the past 30 days and how these may be associated with any changes you’ve made to a campaign. This feature allows you to verify campaign changes and understand how these changes may impact overall performance, allowing you to better optimize your campaigns.

![HistoryandPerformanceOverview](https://github.com/Applifier/unity-ads/wiki/advertising/HistoryandPerformanceoverview.png)

Access this feature by going to the Unity Dashboard > User Acquisition > Apps > selecting an app > Campaigns > selecting a campaign. After you have selected a particular campaign from the Campaigns page, you will be brought to the Campaign Details page. From the Campaign Details page, select the button on the top right of the page called History & Performance. Note that you will need to have an active campaign in order to view and select this button. After selecting this button, you will be brought to the History and Performance page for the selected campaign. 

### Understanding Campaign History and Performance 

The History and Performance tool automatically updates with data for the selected campaign. Any changes made to the campaign are marked with colors below a performance graph. Selecting a color dot reveals the details of those changes, displaying the correlation between the changes made to the campaign and the campaign performance. Beside the graph is a log form of campaign history. View change details by selecting any day in the log. 

![HistoryandPerformancedetails](https://github.com/Applifier/unity-ads/wiki/advertising/HistoryandPerformancedetails.png)

Typically, if changes made to the selected ad campaign result in visible impacts, those details will only appear on the History and Performance tool within 1-3 days after the change has been made. If several changes were made to an ad campaign in one day, it may be difficult to discern the granular impacts of each impact. For this reason, we recommend limiting significant campaign edits to one change per day so that it is easier to discern the impact on performance these changes may have with the History and Performance tool. 

Note: Due to technical limitations, campaign changes related to running out of a budget or maxing out of a daily cap will not appear on the History & Performance tool. 

Note: Some edits to your campaign, such as changing the name of the campaign, may not have significant (or any) impact on performance. Campaign edits that result in a negligible impact are marked with a grey color but still appear in the change details. 

Note: Some campaign performance changes may not be due to direct edits made to your ad campaign. For example, if there’s an external change to competition for the audiences you are targeting, this may have a significant impact on the performance of your campaign, even if you have not made any direct changes to your campaign. If you see a noticeable change in your campaign performance even if you have not made any changes in the last 3 days, this is likely due to external factors rather than direct ad campaign changes.


