/*
Title: Understanding Advertising Management API
Sort: 10
*/

The **Unity Advertising Management API** allows advertisers to programmatically manage advertising campaigns through a RESTful API. In this article, we discuss how to: 

* [Access our Advertising Management API documentation](https://unityads.unity3d.com/help/advertising/ads-mgmt-api#api-documentation)
* [Configure API management](https://unityads.unity3d.com/help/advertising/ads-mgmt-api#configuring-api-management)
* [Create a service account](https://unityads.unity3d.com/help/advertising/ads-mgmt-api#creating-a-service-account)
* [Manage apps and campaigns](https://unityads.unity3d.com/help/advertising/ads-mgmt-api#managing-apps-and-campaigns)
* [Manage bids and source bids](https://unityads.unity3d.com/help/advertising/ads-mgmt-api#managing-bids-and-source-bids) 
* [Manage budgets](https://unityads.unity3d.com/help/advertising/ads-mgmt-api#managing-budgets)
* [Manage creatives and creative packs](https://unityads.unity3d.com/help/advertising/ads-mgmt-api#managing-creatives-and-creative-packs)

## API Documentation

While this article is an overview, our Advertising Management [API documentation](https://services.docs.unity.com/advertise/v1/index.html) includes all available API endpoints. In addition, this API documentation also includes:

* How to [get started](https://services.docs.unity.com/advertise/v1/index.html#section/Introduction/Getting-Started) with Advertising Management API.
* An [overview of the different resources in the API ](https://services.docs.unity.com/advertise/v1/index.html#section/General-Information/Entity-Relationships)and how they relate to each other.
* How to [locate resource IDs](https://services.docs.unity.com/advertise/v1/index.html#section/General-Information/Resource-IDs-Used-in-the-API-Calls) used in API calls.
* [Authentication methods](https://services.docs.unity.com/advertise/v1/index.html#section/Authentication) used in the API calls, and how to select [roles and permissions](https://services.docs.unity.com/advertise/v1/index.html#section/Authentication/Roles-and-Permissions).
* Applicable [rate limiting](https://services.docs.unity.com/advertise/v1/index.html#section/General-Information/Rate-Limits).
* [Response compression](https://services.docs.unity.com/advertise/v1/index.html#section/General-Information/Response-Compression).
* Guidance about [how to use the APIs](https://services.docs.unity.com/advertise/v1/index.html#section/Guides).
* A [glossary](https://services.docs.unity.com/advertise/v1/index.html#section/General-Information/Glossary).
* A [change log](https://services.docs.unity.com/advertise/v1/index.html#section/Versions-and-API-Lifecycle). 

Continue reading this article for an overview of Advertising Management API or go to our [API documentation site](https://services.docs.unity.com/advertise/v1/index.html) for more detailed instructions on how to use the API. 

## Configuring API Management

To be able to access the API and to create service accounts, your organization needs to have access granted to the Advertising Management API. Please contact your Unity Client Partner or email us at [unityads-support@unity3d.com](mailto:unityads-support@unity3d.com). 

Once you have access to Advertising Management API,  authenticate your API requests by: 

1. Creating a Service Account.	
2. Adding Service Account credentials to your API requests.

**Note**: You must be an Organization owner to manage service accounts and access your API keys.

![GrowthScreen](https://github.com/Applifier/unity-ads/wiki/advertising/MngAdAPI-Growth.png)

## Creating a service account

### How to create a new service account

To obtain the required API access keys, first create a service account:

1. To obtain the required API access keys, first create a service account:
2. Go to **Growth > User Acquisition > API Management**.
3. Click  **Service Account**.
4. From the Service Accounts panel, click **Create service account**.
5. Add a service account name, a service account description, then click **Create**.

The new service account will appear in the list of service accounts.

![GrowthScreen](https://github.com/Applifier/unity-ads/wiki/advertising/MngAdAPI-ServiceAcct.png)

### How to create an API key

**Note:** You must be an Organization owner to manage service accounts and access your API keys.

1. From the Service Accounts page, select an existing account.
2. Click the three dot menu, then choose **Edit**.
3. Navigate to the **Access** section.  Set the roles you need to **Enabled** to allow access to the corresponding API endpoints. To understand the roles, see the [details](https://services.docs.unity.com/advertise/v1/index.html?_ga=2.35956960.170463141.1624218835-558709887.1616087333&_gl=1*1wqi9os*_ga*NTU4NzA5ODg3LjE2MTYwODczMzM.*_ga_1S78EFL1W5*MTYyNDUxODc5Ny4yMy4wLjE2MjQ1MTg3OTcuNjA.#section/Authentication/Roles-and-Permissions) in the API doc.

**Note:** Unity recommends using the Advertise API Admin role if you do not wish to edit your service account to allow access to new API endpoints in the future.

4. In the **Keys** section, click **Create new key** to generate a **Key ID** and a **Secret key**.
5. When the key is created, copy the Key ID and the Secret key to a safe place, such as a text file for future reference because you won't be able to view them again.

![GrowthScreen](https://github.com/Applifier/unity-ads/wiki/advertising/MngAdAPI-ServiceAcct-Details.png)

# API endpoints overview

## Managing apps and campaigns 

Advertisers may programmatically add an app or  create and configure campaigns via a RESTful API. For more information, view our API documentation to manage [apps](https://services.docs.unity.com/advertise/v1/index.html#tag/Apps) or [campaigns](https://services.docs.unity.com/advertise/v1/index.html#tag/Campaigns). 

### Managing apps 

Manage apps with [the following API endpoints](https://services.docs.unity.com/advertise/v1/index.html#tag/Apps): 

<table>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-createApp">Add a new iOS/Android app</a> 
   </td>
   <td>API endpoint to add a new iOS/Android app with a store URL. 
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-getApp">Get app</a>
   </td>
   <td>API endpoint used to return app information for a given app ID. 
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-listApps">List apps</a>
   </td>
   <td>API endpoint to return all available apps. 
   </td>
  </tr>
</table>

### Managing campaigns 

Manage campaigns with [the following API endpoints](https://services.docs.unity.com/advertise/v1/index.html#tag/Campaigns): 

<table>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-listCampaigns">List campaigns</a>
   </td>
   <td>API endpoint returns campaigns for the given app. 
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-createCampaign">Create campaign</a>
   </td>
   <td>API endpoint used to create a campaign. 
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-createCampaign">Get campaign</a>
   </td>
   <td>API endpoint returns the campaign information for a given campaign ID. 
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-getTargeting">Get targeting options</a>
   </td>
   <td>API endpoints returns the targeting options for a certain campaign. 
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-updateCampaign">Update campaign</a>
   </td>
   <td>API endpoint used to update a campaign. 
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-deleteCampaign">Delete campaign</a>
   </td>
   <td>API endpoint used to delete a campaign.
   </td>
  </tr>
</table>

#### App Targeting 

Advertisers may target (allowlist) or block (blocklist) a specific list of apps or devices on a campaign. Manage app targeting with [the following API endpoints](https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-updateTargeting): 

<table>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-updateTargeting">Allow or block apps on a campaign</a>
   </td>
   <td>API endpoint to target (allowlist) or block (blocklist) a specific list of source app IDs. Use the Update targeting options endpoint and specify the appTargeting body schema. 
   </td>
  </tr>
</table>

#### Device Targeting 

Advertisers may refine targeted devices on a campaign. Manage device targeting with [the following API endpoints](https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-updateTargeting): 

<table>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-updateTargeting">Target devices by operating system</a>
   </td>
   <td>API endpoint to select targeted devices per operating system. Use the Update targeting options endpoint and specify the deviceTargeting body schema. 
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-updateTargeting">Target devices by LAT setting</a> 
   </td>
   <td>API endpoint to select targeted devices per LAT setting. API endpoint to select targeted devices per operating system. Use the Update targeting options endpoint and specify the deviceTargeting body schema. 
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-updateTargeting">Target device by iOS device model.</a>
   </td>
   <td>API endpoints to select targeted devices by iOS device model. API endpoint to select targeted devices per operating system. Use the Update targeting options endpoint and specify the deviceTargeting body schema. 
   </td>
  </tr>
</table>


## Managing bids and source bids

### Managing bids and source bids for installs campaign types

Manage CPI and source bids for install campaigns with [the following API endpoints](https://services.docs.unity.com/advertise/v1/index.html#tag/Bids): 

<table>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-listCpiBids">List CPI bids</a>
   </td>
   <td>API endpoint returns campaign’s CPI bids. 
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-replaceCpiBids">Update CPI bids</a>
   </td>
   <td>API endpoint replaces a campaign’s CPI bids with a new set of bids. 
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-listSourceBids">List source bids</a>
   </td>
   <td>API endpoint returns a campaign’s source bids. 
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-replaceSourceBids">Update source bids</a>
   </td>
   <td>API endpoint used to replace a campaign’s source bids with a new set of source bids. 
   </td>
  </tr>
</table>

### Managing bids and source bids for ROAS and Retention campaigns

Manage bids on Return on Ad Spend (ROAS) and Retention campaign types with [the following API endpoints](https://services.docs.unity.com/advertise/v1/index.html#tag/Bids):

<table>
  <tr>
   <td>[List ROAS campaign eligibility](https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-listRoasInfo)
   </td>
   <td>API endpoint returns information about which countries are currently eligible to be used in the Return on Ad Spend (ROAS) campaigns and additional ROAS-related information. 
   </td>
  </tr>
  <tr>
   <td>[List ROAS campaign bids](https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-listRoasBids)
   </td>
   <td>API endpoint returns ROAS campaign bids. 
   </td>
  </tr>
  <tr>
   <td>[Update ROAS campaign bids](https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-replaceRoasBids)
   </td>
   <td>API endpoint used to replace ROAS campaign bids with a new set of ROAS bids. Note that ROAS bids can be set only for eligible countries. 
   </td>
  </tr>
  <tr>
   <td>[List Retention campaign eligibility](https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-listRetentionInfo)
   </td>
   <td>API endpoint returns information about which countries are currently available to be used in Retention campaigns. 
   </td>
  </tr>
  <tr>
   <td>[List Retention campaign bids](https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-listRetentionBids)
   </td>
   <td>API endpoint returns Retention campaign bids. 
   </td>
  </tr>
  <tr>
   <td>[Update Retention campaign bids](https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-replaceRetentionBids)
   </td>
   <td>API endpoint used to replace Retention campaign bids with a new set of bids. 
   </td>
  </tr>
</table>

## Managing budgets 

Programmatically manage campaign budgets with [the following API endpoints](https://services.docs.unity.com/advertise/v1/index.html#tag/Budgets).

<table>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-listBudgets">List budgets</a>
   </td>
   <td>API endpoint lists campaign budgets for a single app. 
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-createBudget">Create budget</a>
   </td>
   <td>API endpoint used to create a campaign budget. 
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-getBudget">Get budget</a>
   </td>
   <td>API endpoint returns the campaign budget information for a given budget ID.
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-updateBudget">Update budget</a>
   </td>
   <td>API endpoint used to update campaign budget.
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-replaceAssignedBudget">Assign budget</a>
   </td>
   <td>API endpoint used to assign a budget to a campaign. This endpoint can also be used for changing a previously assigned budget to another budget.
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-unassignBudget">Unassign budget</a>
   </td>
   <td>API endpoint used to unassign the current budget of a campaign.
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-getAssignedBudget">Get assigned budget</a>
   </td>
   <td>API endpoint used to return the budget assigned to a given campaign.
   </td>
  </tr>
</table>

#### Notes about budgets
* The Campaign budget dictates how much marketing spend your campaigns could consume.
* A budget has an overall limit for the marketing spend of a campaign. This can also have a daily cap.
* A budget is first created and then assigned to the desired campaigns. If a budget is assigned to multiple campaigns then all of those campaigns consume that same budget.
* By default a campaign does not have a budget assigned to it, meaning that by default a campaign has an unlimited budget.

## Managing creatives and creative packs 

### Managing creatives

Manage creatives with [the following API endpoints](https://services.docs.unity.com/advertise/v1/index.html#tag/Creatives). 

<table>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-listCreatives">List creatives</a>
   </td>
   <td>API endpoint returns all available creatives that are under the given app. 
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-createCreative">Create creatives</a>
   </td>
   <td>API endpoint for uploading an end card or video creative. 
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-getCreative">Get creatives</a>
   </td>
   <td>API endpoint returns a creative by the creative ID and campaign set ID. 
   </td>
  </tr>
</table>

### Managing creative packs

Manage creative packs with [the following API endpoints](https://services.docs.unity.com/advertise/v1/index.html#tag/Creative-Packs).

<table>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-listCreativePacks">List creative packs</a>
   </td>
   <td>API endpoint returns creative packs under the given app. 
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-createCreativePack">Create creative pack</a>
   </td>
   <td>API endpoint to create a video, playable, or video and playable creative pack.
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-getCreativePack">Get creative pack</a>
   </td>
   <td>API endpoint returns a creative pack by the creative pack ID and campaign set ID.
   </td>
  </tr>
  <tr>
   <td><a href="https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-deleteCreativePack">Delete creative pack</a>
   </td>
   <td>API endpoint removes a creative pack by the creative pack ID and campaign set ID. 
   </td>
  </tr>
</table>