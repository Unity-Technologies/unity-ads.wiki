/*
Title: Monetization Stats API  
Sort: 80
*/

> _**NOTICE:**_ We’ve launched the new [Unity Ads SDK 2.0][1000] release!

Unity Ads provides an API for Publishers and Advertisers to retrieve monetization and acquisition statistics data directly in CSV format. The Unity Ads Statistics API can used to retrieve the game and campaign data for loading them up to partner's own reporting system periodically. In practice, the statistics API is a machine-to-machine interface for automatically fetching the same statistics files that have been available in the [Unity Ads Admin Panel][1].

### Overview
The statistics API works in two stages: First, the user performs a GET request to an authentication server which, after a successful authentication, responds with a 302 HTTP redirect message. This response contains the final URL to the statistics server.

Next, when the user performs a GET request to the signed URL, the located server will respond with the requested data in CSV format in the body of the message:

```
Date,Target campaign id,Target name,clicks
2013-02-28 00:00:00,"5065e1f1fdeb285e4d0430ce","Campaign 1",129
2013-02-28 00:00:00,"50ed569d57fe1e324415fbf7","Campaign 2",428
2013-02-28 00:00:00,"50eeb7c39610c9d21c0225cb","Campaign 3",812
2013-02-28 00:00:00,"511e5f7a73452a3363062d5d","Campaign 4",130
...
```

### Authentication
In order to use the Unity Ads Statistics API, you need to get the API key from the [Unity Ads Admin Panel][1]. The API key is located in the [Account Settings][2] page.

The API key needs to be placed in the authentication request to the `apikey` HTTP GET parameter.

After a successful authentication the server will respond with a 302 HTTP-redirect message with the data URL to the statistics server located in the `Location` HTTP-header. The real data is fetched from this given redirect URL. This is a standard HTTP behavior and is supported by all HTTP clients. For example `curl -L "http://gameads-admin.applifier.com/stats/monetization-api?apikey=APIKEY"` will directly output the file to the console.

The statistics server always requires signed URLs and will not work if accessed without a valid signature. If the authentication fails, the authentication server will respond with an HTTP/1.1 200 OK header with an error message in the body:

```
{"error":"Authentication error","responseCode":500,"status":"error"}
```

---

### Request Format

#### Monetization statistics (Use this API to get statistics from your monetising games)
The monetization statistics API supports the following request format:

```
http://gameads-admin.applifier.com/stats/monetization-api?apikey=<apikey>&fields=<fields>[&splitBy=<splitbyfields>][&scale=<scale>][&start=<startDate>][&end=<endDate>][&sourceIds=<sourceIds>]
```
where:

- `<apikey>` is the api authentication key retrieved from the [Unity Ads Admin Panel][1]
- `<fields>` contains a comma separated list of available fields:
  - adrequests – number of campaign queries to the server
  - available – how many times there were inventory
  - offers – how many times the offer screen was opened
  - started – how many times the user started the video
  - views – how many times the user completed the video view
  - revenue – how much money was earned

The default format is `all`.

- `<splitbyfields>` contains a comma-separated list of dimension in which to split the data:
 - `source` – the data is split by source game
 - `zone` – the data is split by source game's zones
 - `country` – the data is split by users’ country

The default split by is `country`. If you don’t want to split by country or source you can write `splitBy=none`. You can split the data in both dimensions.

> Note: Splitting the statistics data across multiple dimensions at the same time grows the data size exponentially. The processing time might end up being too long and cause the request to fail. All the requests taking more than a minute to generate the data will be terminated at 60 seconds.

- `<scale>` – contains the time resolution of the data. Each day is split at 00:00 UTC. The available values for scale are:
 - `all` – removes time resolution completely and provides the total sum of values within the defined period
 - `hour` –
 - `day` –
 - `week` –
 - `month` –
 - `quarter` –
 - `year` –

The default is `day`.

- `<startDate>` & `<endDate>` – contains the start and end times for the data. The dates are accepted in following formats:
 - negative numbers are treated as days relative to the current date. For example: `-7` is a week ago.
 - Date string in ISO format `YYYY-MM-DDTHH:mm:SS:hhhZ`, for example: `2013-02-01T14:00:00.000Z`
The default start date is `-7` and end date is `0` to get the past week’s data.

> Note: The start and end dates will be rounded upwards to next full hour. For example, the `14:00:05.000Z` will be rounded to `15:00:00.000Z`. Also note that if using scale `day`, using non-midnight `<startDate>` & `<endDate>` will still select the range per hour and not the whole day.

`<sourceIds>` – comma separated list of game ids to filter the results. By default, all the games of the developer will be included.

Example:

> NOTE: replace sourceIds parameter with your game ID(s) or remove the parameter from the URL altogether to get statistics for all of your games.

```
curl -L "http://gameads-admin.applifier.com/stats/monetization-api?apikey=c4ca4238a0b923820dcc509a6f75849bc81e728d9d4c2f636f067f89cc14862c&splitBy=zone,country&fields=adrequests,available,offers,views&start=2013-02-01T00:00:00.000Z&end=2013-03-01T00:00:00.000Z&scale=day&sourceIds=7162"
```

---

[1000]: https://blogs.unity3d.com/2016/08/22/unity-ads-platform-update-integration-tutorials/
