/*
Title: Understanding Advertising Management API
Sort: 10
*/

## Introduction

The Unity *Advertising Management API* allows advertisers to programmatically manage advertising campaigns through a RESTful API. The API currently offers endpoints to:
* List [apps](https://services.docs.unity.com/advertise/v1/index.html#tag/Apps) and [campaigns](https://services.docs.unity.com/advertise/v1/index.html#tag/Campaigns)
* Manage [bids and source Bids](https://services.docs.unity.com/advertise/v1/index.html#tag/Bids) for Installs campaign type.
* Manage [budgets](https://services.docs.unity.com/advertise/v1/index.html#tag/Budgets)
* Manage [creatives](https://services.docs.unity.com/advertise/v1/index.html#tag/Creatives) and [Creative Packs](https://services.docs.unity.com/advertise/v1/index.html#tag/Creative-Packs).
* Manage [bids and source bids for ROAS and Retention](#managing-bids-and-source-bids-for-roas-and-retention) to learn about managing bids and source bids for ROAS and retention.  

## API Documentation

The Advertising Management [API documentation](https://services.docs.unity.com/advertise/v1/index.html) includes all available API endpoints, and previews upcoming new API endpoints.  

In addition, it includes:
* An overview of the different resources in the API and how they relate to each other.
* How to locate resource IDs used in API calls (for example, `organizationId`, `campaignSetId`, `campaignId`).
* Authentication methods used in the API calls, and how to select roles and permissions.
* Applicable rate limiting.
* Response compression.
* Guidance about how to use the APIs.
* A glossary.

## Configuring the API Management page

To authenticate your API requests, you need to:

1. Create a Service Account
2. Add Service Account Credentials to your API requests

**Note:** You must be an Organization Owner to manage service accounts and access your API keys.

![GrowthScreen](https://github.com/Applifier/unity-ads/wiki/advertising/MngAdAPI-Growth.png)

## Creating a service account

### How to create a new service account

1. To obtain the required API access keys, first create a service account:
2. Go to **Growth > User Acquisition > API Management**.
3. Click  **Service Account**.
4. From the Service Accounts panel, click **Create service account**.
5. Add a service account name, a service account description, then click **Create**.

The new service account will appear in the list of service accounts.

![GrowthScreen](https://github.com/Applifier/unity-ads/wiki/advertising/MngAdAPI-ServiceAcct.png)

### How to create an API key

**Note:** You must be an Organization Owner to manage service accounts and access your API keys.

1. From the Service Accounts page, select an existing account.
2. Click the three dot menu, then choose **Edit**.
3. Navigate to the **Access** section.  Set the roles you need to **Enabled** to allow access to the corresponding API endpoints. To understand the roles, see the [details](https://services.docs.unity.com/advertise/v1/index.html?_ga=2.35956960.170463141.1624218835-558709887.1616087333&_gl=1*1wqi9os*_ga*NTU4NzA5ODg3LjE2MTYwODczMzM.*_ga_1S78EFL1W5*MTYyNDUxODc5Ny4yMy4wLjE2MjQ1MTg3OTcuNjA.#section/Authentication/Roles-and-Permissions) in the API doc.

**Note:** Unity recommends using the Advertise API Admin role if you do not wish to edit your service account to allow access to new API endpoints in the future.

4. In the **Keys** section, click **Create new key** to generate a **Key ID** and a **Secret key**.
5. When the key is created, copy the Key ID and the Secret key to a safe place, such as a text file for future reference because you won't be able to view them again.

![GrowthScreen](https://github.com/Applifier/unity-ads/wiki/advertising/MngAdAPI-ServiceAcct-Details.png)

# API Overview

## Managing bids and source bids

### Managing bids and source bids for installs campaign types

To programmatically manage bids and source bids for `installs` [campaign types](https://services.docs.unity.com/advertise/v1/index.html#tag/Bids), use [these APIs](https://services.docs.unity.com/advertise/v1/index.html#tag/Bids).

All iOS campaigns are now billed by **Cost per Impression** (**CPM**).
In this billing method, you are charged based on the total number of impressions your campaign receives. You can learn more about this billing type [here](https://unityads.unity3d.com/help/advertising/advertising#what-is-cost-per-impression-billing-).

Bids are now **Target CPI** (**tCPI**) bids, the average amount you wish to pay per install. Target CPI is a bidding strategy that sets bids to help you get as many installs  (conversions) as possible within a tight range of the target cost-per-install you set.

This strategy automatically optimizes bidding for your ad each time it is eligible to appear. Use APIs to set target CPI (tCPI) bids.  The goal is to optimize your campaign to [maximize installs](https://unityads.unity3d.com/help/advertising/getting-started#creating-campaigns).

### Managing bids and source bids for ROAS and Retention

Manage bids on the campaign types with the following new APIs:

<table>
  <tr>
    <td>List ROAS eligibility</td>
    <td>Return eligible countries that can be used in the ROAS campaigns; along with country specific suggestions like suggestedIapGoal and suggestedAdRevenueGoal</td>
  </tr>
  <tr>
    <td>List ROAS bids</td>
    <td>View applied D7 ROAS Goal & Max Bid per country for a ROAS campaign.</td>
  </tr>
  <tr>
    <td>Update ROAS bids</td>
    <td>Update campaign's bids with a new set of values. Note: Bids can be set only for eligible countries. </td>
  </tr>
  <tr>
    <td>List retention eligibility</td>
    <td>Return eligible countries that can be used in the Retention campaigns.</td>
 <tr>
    <td>List retention bids</td>
    <td>View applied Base Bid & Max Bid per country for a Retention campaign.</td>
  </tr>
 <tr>
    <td>Update retention bids</td>
    <td>Update campaign's bids with a new set of values. Note: Bids can be set only for eligible countries</td>
  </tr>
</table>


Note: Bids can be set only for eligible countries

For more information, see the [API doc](https://services.docs.unity.com/advertise/v1/index.html#operation/advertise-listRoasInfo)

## Managing budgets with APIs

Programmatically manage campaign budgets with [these APIs](https://services.docs.unity.com/advertise/v1/index.html#tag/Budgets).

<table>
  <tr>
    <td>Update Budget</td>
    <td>API endpoint to update campaign budget.</td>
  </tr>
  <tr>
    <td>Assign Budget</td>
    <td>API endpoint used to assign a budget to a campaign. This endpoint can also be used for changing a previously assigned budget to another budget.</td>
  </tr>
  <tr>
    <td>Unassign Budget</td>
    <td>API endpoint to unassign the current budget of a campaign.</td>
  </tr>
  <tr>
    <td>Get Assigned Budget</td>
    <td>API endpoint to return budget assigned to a given campaign.</td>
</table>

### Notes about budgets

* The **Campaign budget** dictates how much marketing spend your campaigns could consume.
* A budget has an overall limit for the marketing spend of a campaign. This can also have a daily cap.
* A budget is first created and then assigned to the desired campaigns. If a budget is assigned to multiple campaigns then all of those campaigns consume that same budget.
* By default a campaign does not have a budget assigned to it, meaning that by default a campaign has an unlimited budget.

## Managing Creatives and Creative Packs with APIs

Manage your [creative packs](https://services.docs.unity.com/advertise/v1/index.html#tag/Creative-Packs) and [creatives](https://services.docs.unity.com/advertise/v1/index.html#tag/Creatives), such as videos and end cards, with these [APIs](https://services.docs.unity.com/advertise/v1/index.html#tag/Creatives).

* Upload creative assets with the Create Creative endpoint, only available for video and end card assets - square, landscape and portrait images and videos.
* Build creative packs and assign or unassign creative packs from campaigns among others.

### For more information aboutthe Unity Ads API

See the [Unity Services API doc](https://services.docs.unity.com/advertise/v1/index.html#section/Introduction).
