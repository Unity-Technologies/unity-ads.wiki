To help launch CPI campaigns in Unity Ads, Applifier allows developers to send install tracking information via a server-to-server integration, so the advertised applications do not need to be updated to include install tracking specifically for Unity Ads. This document instructs you to integrate a third party install tracking service or your own application servers to notify Applifier of new installs in your iOS games. For Android campaigns, refer to this documentation.

> Note: To use server-to-server install tracking, please contact Applifier first by emailing us at support@applifier.zendesk.com.

There are two main ways to perform a external install tracking in Unity Ads:

- **Winner-only Transmission** – only those installs that originated from Unity Ads are reported back – the attribution is usually performed by a third party install tracking service
- **Blanket Transmission** – every new install is reported to Unity Ads and Unity Ads determines which installs are attributed to the Unity Ads campaigns

### Winner-only Transmission Install Tracking Explained
If you already use an external mobile install tracking service, such as *HasOffers*, *Kochava*, *Ad-X*, *MdotM*, etc. the **Winner-only Transmission** is your choice of install tracking methodology. You can easily configure a Tracking URL in Unity Ads to notify your install tracking service the views (or clicks) and then configure an Unity Ads Postback URL in your install tracking service to notify Unity Ads about the install conversions.

In order for the Winner-only Transmission method to work properly, Unity Ads has to report all the users who watched and/or clicked the campaign to the install tracking service. This happens via a Tracking URL. A user’s interaction of the campaign is sent to the install tracking service from either the **video view impression** (i.e. every user who watched the video will be reported) or **click** of the Download link in the end screen after the campaign has been watched, depending on the campaign settings.

After the user has installed the game and starts it up for the first time, the game notifies the install tracking service about a new install and the service selects the winning ad network based on the latest campaign interaction reported before the install. Next, the install tracking service will call the Postback URL of the corresponding ad network to report the install. This Postback call must include a proper user identification in order record the install to the correct user at the ad network’s end. This process is depicted in the following picture.

A diagram showing the sequence of steps in Winner only Transmission

![A diagram showing the sequence of steps in Winner only Transmission](http://docs-uploads.applifier.com/wp-content/uploads/2013/04/install_tracking.png "A diagram showing the sequence of steps in Winner only Transmission")

As described above, there are two important configuration parameters in the Winners-only Transmission: the *Tracking URL* and the Postback URL.

### <a name="trackingurl"></a>Tracking URL
The [Applifier Admin Panel][2] lets you define a Custom Tracking URL for your campaigns. This URL reports the user’s impressions (or clicks) of the campaign to your install tracking service. This information is then used by the service to attribute any subsequent installs to the correct ad network and make a callback to that network with the proper user details.

#### Dynamic Custom Tracking URL Tokens
The following dynamically replaced tokens are available in the Tracking URL:

|Token|Description|
|-----|-----------|
|`{mac_address_md5}`|MAC address of the WiFi adapter MD5 hashed from the uppercase, colon separated hex format string: “XX:XX:XX:XX:XX:XX”. This is the primary identification currently on iOS. From iOS7 on, the primary identification will be Identifier for Advertising.|
|`{android_id_md5}`|MD5 hashed Android ID of the Android devices. This is the primary identification currently on Android, but will be soon be replaced with Google Advertising ID as the primary identification method.|
|`{ifa_md5}`|in iOS: iOS6 Identifier for Advertising MD5 hashed from the ID from its original (upper case) form: “XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX”. in Android: Google Advertising ID hashed from its original (lower case) form. |
|`{ifa}`|in iOS: iOS6 Identifier for Advertising in plain text in upper case form: “XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX”. In Android Google Advertising ID in its original (lower case) form.|
|`{ip}`|IP number of the user in the format “123.123.123.123″. This is provided as informational purposes only – not suitable for user identification in install tracking.|
|`{country_code}`|User’s ISO 3166-1 alpha-2 country code in lower case (note: GB for the United Kingdom of Great Britain and Northern Ireland.)|
|`{campaign_id}`|Unity Ads campaign ID, for example “516b9257365339e0031572bd”|
|`{campaign_name}`|Unity Ads campaign name|
|`{game_id}`|Unity Ads gameId for of the advertised game, for example “11004″|

For example for a Has Offers Tracking URL:

```
http://hastrk1.com/serve?action=click&publisher_id=XYZ&site_id=XYZ&offer_id=XYZ&mac_address_md5={mac_address_md5}&response_format=json
```
will be appear as:

```
http://hastrk1.com/serve?action=click&publisher_id=XYZ&site_id=XYZ&offer_id=XYZ&mac_address_md5=1dbc03e1ffb3f62977849b3c9d79e2c9&response_format=json
```

#### Responding to Impressions or Clicks
The Tracking URL can be fired either from an impression (i.e. when the user watched the campaign) or a click (when the user clicks the download link at the end screen after the video has ended). A different responses to the call to the Tracking URL are needed:

1. **API mode(recommended)** – The tracking service registers the interaction (impression or click) and responds with a HTTP 200 OK and a brief OK message.
1. **Redirect mode** – The tracking service registers the interaction (click) and responds with a HTTP 302 Redirect message which sends the user to the correct App Store address.

In the API mode the tracking service should respond with a HTTP 200 OK status and a brief success message. The message will not be displayed to the user. In the Redirect mode the service will respond with an HTTP 302 Redirect status with a Location header pointing to the App Store address (or some other tracking URL, which eventually will redirect to the App Store).

The API mode is **strongly recommended** since the iOS6 Appsheet does not work with the Redirect mode as the OS immediately starts the Store application when discovering an iTunes URL in the WebView, even if it would be hidden to the user.

The response format for the tracking service is selected by the checkbox “This url redirects to App Store” in the Campaign Edit page.

### Postback URL Request
Reporting the converted users, i.e. the new installs of the campaign is done via a Postback URL. The installs can be reported with either HTTP GET or POST requests. The Base URL in both cases is the same:
```
https://impact.applifier.com/games/GAME_ID/install
```
where `GAME_ID` is your Unity Ads gameId. You can find this ID by logging into the [Applifier Admin Panel][2] and navigating to your application and then selecting Acquire Users. For example, if your game ID is 123, the URL should read:

```
https://impact.applifier.com/games/123/install
```

This ID is currently an integer between 1000 and 20000. Note that, the iTunes ID of your game should not be used in the place of the Unity Ads gameId.

#### Identification Keys
Next, the user identification must be relayed in the Postback URL request. The supported identification keys are:

|Key|Description|
|---|-----------|
|`macAddress`|MAC address of the WiFi adapter in MD5 hashed from the UPPERCASE, colon separated hex format string: “AB:CD:EF:98:76:54″. (MD5 (“AB:CD:EF:98:76:54″) = c07d419d9b8cf4f6286a6271aeb1d963) This is the **preferred** method of identification. Compulsory for all iOS5 installs|
|`advertisingTrackingId`|In iOS: Identifier for Advertising in the UPPERCASE form: “XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX”. Compulsory for all iOS6 and later installs. In Android, Google Advertising ID in the lower-case form. |
|`advertisingTrackingIdMD5`|In iOS: Identifier for Advertising MD5 hashed from the ID in upper case form: “XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX”. Compulsory for all iOS6 and later installs. In Android, Google Advertising ID in the lower case form hashed with MD5 hash.|
|`androidId`|. MD5 hash of Android ID (from its original lower case form). Compulsory for all Android installs.|

#### Postback with an HTTP GET Request
If you prefer to send the Postback request as HTTP GET, you’ll just append them after the base URL and ? and separate the key=value pairs with & if you are sending multiple identifications. For example:

```
https://impact.applifier.com/games/123/install?macAddress=1dbc03e1ffb3f62977849b3c9d79e2c9
```
```
https://impact.applifier.com/games/123/install?macAddress=1dbc03e1ffb3f62977849b3c9d79e2c9&advertisingTrackingIdMD5=8ae8591557253fccdc0f76ca7224cbf2
```
```
https://impact.applifier.com/games/123/install?advertisingTrackingId=921DBFDE-5191-4892-9355-51876EFB29A9
```
#### Postback with an HTTP POST Request
An alternative way for delivering the Postback call to report the conversions is via a HTTP POST request, where the user identification parameters’ key=value pairs will be included in the body of the HTTP request. This is the preferred way of reporting installs, however, many install tracking services do not support HTTP POST in postback URLs.

For example, if your game ID is `123`, and you’re using Android ID for a user with a hashed Android ID identifier of `d41d8cd98f00b204e9800998ecf8427e`, your POST request should look something like:
```
POST https://impact.applifier.com/games/123/install HTTP/1.1
Host: impact.applifier.com
Content-length: 41

androidId=d41d8cd98f00b204e9800998ecf8427e
```

### Postback URL Response Format
Responses from Applifier’s install tracking server are output as JSON. If the message was received successfully, the server will respond with a *status* field, with the value of *ok*. The server also always outputs it’s HTTP response code.

The response includes a parameter `"install":true` if the postback initiated a successful conversion, i.e. a chargeable install. If this was not a valid conversion, for instance, the user had already installed the game or the lookback window has passed, the response will read `"install":false`.

In addition, in case the conversion was successful the source game id is displayed in a sourceGame parameter. Advertiser can use this parameter to block certain source games or publishers based on the quality of traffic they produce. If the conversion was not successful, the sourceGame parameter is omitted.

Example:
```
{"install":true,"sourceGame":"11007","responseCode":200,"status":"ok"}
```
If the *status* field is not present, any available errors are available in the field error.

> Note: the status code does not indicate whether this postback call was actually recorded as a chargeable install in the Unity Ads. It onlys states that the message was successfully received and processed. For the chargeable install, use the "install":true instead.

### Instructions for 3rd party install tracking services

#### HasOffers
To configure your Unity Ads campaign tracking via [HasOffers / MobileAppTracking][3]:

1. Select Applifier from the available Ad Networks list from the HasOffers panel
1. Select the offer from your offer’s list. Leave the destination at Default
1. Hit Generate Link button
1. Hit the Copy button to copy the link to your clipboard
1. Paste the link to the Unity Ads Tracking URL field
1. Enable sending the postback call to Applifier’s Postback URL

The HasOffers postback URL will be configured automatically and your game ID is sent with the link automatically to HasOffers. You just need to enable sending the postback call.

> Note: If you edit the tracking URL, **DO NOT** edit or remove the existing parameters.

The following images show how the Tracking Link is generated from the HasOffers panel:
![](http://docs-uploads.applifier.com/wp-content/uploads/2013/05/select_applifier_ad_network.png)
![](http://docs-uploads.applifier.com/wp-content/uploads/2013/05/configure_offer_and_generate_link.png)

#### Kochava
To configure Unity Ads campaign tracking via [Kochava][4], please repeat the following steps:

Tracking URL:

1. Insert `&device_id={ifa_md5}&site_id=1&device_id_hash_method=MD5&device_id_is_hashed=true&device_id_type=idfa&mac_md5={mac_address_md5}` after your tracking URL without the device identification, for example: 			
```
http://control.kochava.com/v1/cpi/click?campaign_id=YOUR_KOCHAVA_CAMPAIGN_ID&network_id=KOCHAVA_NETWORK_ID&creative_id=1&device_id={ifa_md5}&site_id=1&device_id_hash_method=MD5&device_id_is_hashed=true&device_id_type=idfa&mac_md5={mac_address_md5}
```
to the Custom Tracking URL field.
1. Request Kochava to turn off the redirection from your Tracking URL
1. Uncheck the box: This URL redirects to AppStore

##### Postback URL:
1. Request Kochava to add your Unity Ads gameId in their system
1. Select Applifier from the list of integration partners in the Postback Conversion report

#### Ad-X
To configure your Unity Ads campaign tracking via [Ad-X][5], please repeat the following steps:

Tracking URL:

1. Append the Ad-X Tracking URL after the “NET/” part with: `{mac_address_md5}/Applifier?ma={mac_address_md5}`, for example:
```
http://ad-x.co.uk/API/click/abc1234/abc9876/NET/{mac_address_md5}/Applifier?ma={mac_address_md5}&redirect=off
```
and insert it to the Custom Tracking URL field.
1. Uncheck the box: This URL redirects to AppStore

##### Postback URL:
Insert `https://impact.applifier.com/games/GAME_ID/install?macAddress={ma}`, where GAME_ID is your Unity Ads gameId to the Postback URL in the Ad-X admin panel.


#### MdotM
To configure your Unity Ads campaign tracking via [MdotM][6], perform the following steps:

Tracking URL:

1. Insert your Tracking URL for the Applifier channel, for example: `http://ads.mdotm.com/ads/c.php?uc=1234&c=54321ab&utm_source=applifier` directly to the Custom Tracking URL field.
1. Check the box: This URL redirects to AppStore

##### Postback URL:

1. Insert this URL: `https://impact.applifier.com/games/GAME_ID/install?advertisingTrackingId={AID}`, where GAME_ID is your Unity Ads gameId, to the Postback URL field in the MdotM control panel.

### Blanket Transmission Install Tracking Explained
If you do not use any third party install tracking services already, a good alternative for the Winner-only Transmission is the Blanket Transmission install tracking method. In this, you will report all of your new installs to the Unity Ads postback URL and let Unity Ads to determine which Install came through Unity Ads. Specifically, a user, who has never installed your application before, watched an Unity Ads campaign video and installed and started up your game within 72 hours from the video view, will be counted as a chargeable install for your campaign.

To be able to use server-to-server install tracking, your game must already be sending either the MAC address, or the [iOS advertising ID][7] address to your own servers. Whenever your system gets a new user, that user’s advertising ID must be sent from your servers to Applifier servers. Applifier then compares these identifiers to those that have seen ads promoting your application. If a match is found, that user is counted as an install via Applifier.

![](http://docs-uploads.applifier.com/wp-content/uploads/2012/11/ov.png)

### Install Tracking on iOS Devices
The install tracking is performed by sending Applifier servers the *MAC address*, or *advertising ID* of the end user’s device depending on the iOS version: MAC address for iOS5 and older and advertising tracking ID for iOS6 and later. Either of these identifiers must be sent to Applifier *MD5* hashed.

> Note: Due to Apple’s policies, the deprecated UDID cannot be used for install tracking.

This information must be sent to the URL:
```
https://impact.applifier.com/games/[gameID]/install
```

In the URL above, you must replace the [gameID] with your game’s ID. You can find this ID by logging into the [Applifier Admin Panel][2] and navigating to your application and then selecting Acquire Users. For example, if your game ID is 123, the URL should read:
```
https://impact.applifier.com/games/123/install
```
When calling the URL, you need to pass either the the advertising tracking ID (recommended whenever available) or MAC address as a parameter. The call to the URL should be done with HTTP POST, and the parameter names are:

- **macAddress** – Use this parameter when you’re using MAC addresses
- **advertisingTrackingId** – Use this parameter when you’re using the advertising ID

For example, if your game ID is 123, and you’re using Advertising Tracking ID for a user with a hashed Advertising Tracking ID of `d41d8cd98f00b204e9800998ecf8427e`, your POST request should look something like:
```
POST https://impact.applifier.com/games/123/install HTTP/1.1
Host: impact.applifier.com
Content-length: 41

advertisingTrackingIdMD5=d41d8cd98f00b204e9800998ecf8427e
```

#### Responses
Responses from Applifier’s install tracking server are output as JSON. If the message was received successfully, the server will respond with a status field, with the value of ok. The server also always outputs it’s HTTP response code. Example:

```
{status: 'ok', responseCode: 200}
```

If the *status* field is not present, any available errors are available in the field *error*.

[1]: http://zencoder.com/en/formats
[2]: http://my.applifier.com
[3]: http://www.hasoffers.com/
[4]: http://www.kochava.com/
[5]: http://www.ad-x.co.uk/
[6]: http://mdotm.com/
[7]: http://developer.apple.com/library/ios/#documentation/AdSupport/Reference/ASIdentifierManager_Ref/ASIdentifierManager.html