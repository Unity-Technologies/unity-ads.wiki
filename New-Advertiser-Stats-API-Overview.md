/*
Title: New Advertiser Stats API Overview
Sort: 31
*/

*Note: **The new advertiser stats API should be only used to pull data regarding games/apps migrated to our new Unity Ads advertiser dashboard**. If your game/app is not running in the new dashboard, you should still use the existing [advertiser stats API](https://unityads.unity3d.com/help/advertising/stats-api).*

*Note: The following documentation applies to the API beta version; aspects of the domain and/or functionality are subject to change for general release.* 

The Statistics API is an HTTP interface that allows advertisers to retrieve acquisition statistics data in CSV format. 

## **Authentication**

Using the Unity Ads Statistics API requires an API key token. You can generate an API key token from [https://advertiser.unityads.unity3d.com/](https://advertiser.unityads.unity3d.com/) by clicking on settings on the right menu. Please note that the API key is generated for an specific username. If that username is removed from the organisation, that API key will be automatically revoked. Please make sure you understand this if you are using the API key as part of an integration with a 3rd party or any other business intelligence solution.

You can use the key token in two ways:

1. Place the key token in the GET request URL ‘**apikey**’ parameter. (For example, https://stats.unityads.unity3d.com/organizations/:organization_id/reports/acquisitions?apikey=:APIkey) 

2. Place the key token in the ‘**Authorization**’ header of the GET request, prefixed with ‘**Bearer**’. (For example, curl https://stats.unityads.unity3d.com/organizations/:organization_id/reports/acquisitions -H "Authorization: Bearer :APIkey") 

## **GET Request**

Make a GET request to the following example URL:

* URL: https://stats.unityads.unity3d.com/organizations/:organizationId/reports/acquisitions?splitBy=campaignSet,country&fields=timestamp,campaignSet,country,clicks,installs,spend&apikey=:APIkey

The following parameters define the period and scope of requested data:

* **Start**: start time of the data (required).

start={ISO 8601 timestamp}

* **End**: end time of the data (required).

end={ISO 8601 timestamp}

* **Scale**: time resolution of the data (default is ‘all’).

scale={all|hour|day|week|month|quarter|year}

*Example time format: 2017-06-01T00:00:00.000Z.*

### Filters

You can apply the following list of filters to your request:

* **Campaign set**: a comma-separated list of campaign set IDs to filter.

campaignSets=[:campaign_set_id]

* **Campaign**: a comma-separated list of campaign IDs to filter.

campaigns=[:campaign_id]

* **Target game**: a comma-separated list of target game IDs to filter.

targets=[:target_id]

* **Source game**: a comma-separated list of source game IDs to filter.

sources=[:source_id]

* **Ad type**: a comma-separated list of ad type IDs to filter.

adTypes=[(video|playable|graphic)]

* **Country**: a comma-separated list of country IDs to filter (ex: US, FI, RU).

countries=[:country_code]

* **Store**: a comma-separated list of stores to filter.

stores=[(apple|google|xiaomi)]

* **Platform**: a comma-separated list of platforms to filter.

platforms=[(ios|android)]

* **OS version**: a comma-separated list of operating system versions to filter (ex: 1.0.0, 2.1.0).

osVersions=[:os_version]

* **Creative pack**: a comma-separated list of creative packs to filter.

creativePack=[:creativePack_id]

In addition, you can specify a comma-separated list of dimensions by which to split data:

splitBy=[(campaignSet|creativePack|adType|campaign|target|source|store|country|platform|osVersion)] 

The following allows you to specify comma-separated fields to display in your report: 

fields=[(timestamp|campaignSet|creativePack|adType|campaign|target|source|store|country|platform|osVersion|starts|views|clicks|installs|spend)] (default:all)

*Note: Omitting the **fields **parameter results in all fields being output.* 

## **Response**

The data returns in CSV format, with the following delimiters: 

* Commas (‘,’) separate fields

* Periods (‘.’) indicate decimals

* Double quotes (" “) indicate text fields

* The newline character separates lines within a field

### Split data

Split 'campaignSet' data results in two fields:

* 'campaign set id’

* 'campaign set name’

Split 'target' data results in three fields: 

* 'target id’

* 'target store id’

* 'target name’

Split 'creativePack' data results in two fields: 

* 'creative pack id’

* 'creative pack name’

Split 'campaign' data results in two fields: 

* 'campaign id’

* 'campaign name’

### Example response

$ curl -L "https://stats.unityads.unity3d.com/organizations/:organizationId/reports/acquisitions?splitBy=campaignSet,country&fields=timestamp,campaignSet,country,clicks,installs,spend&apikey=:APIkey"


timestamp,campaign set id,campaign set name,country,clicks,installs,spend
2013-03-01T00:00:00.000Z,50ed569d57fe1f324a15fbf7,"Campaign set #5",AU,71,30,45
2013-03-01T00:00:00.000Z,50ed569d57fe1f324a15fbf7,"Campaign set #5",CA,129,88,132
2013-03-01T00:00:00.000Z,50ed569d57fe1f324a15fbf7,"Campaign set #5",US,1745,855,1282.5
2013-03-01T00:00:00.000Z,50eeb7339e10c9d21c0225cb,"Campaign set #6",AT,39,19,28.5
2013-03-01T00:00:00.000Z,50eeb7339e10c9d21c0225cb,"Campaign set #6",AU,16,10,15
2013-03-01T00:00:00.000Z,50eeb7339e10c9d21c0225cb,"Campaign set #6",BE,209,120,180

