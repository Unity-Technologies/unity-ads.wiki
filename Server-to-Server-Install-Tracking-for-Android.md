> Note: This document pertains to creating an server-to-server install tracking method for Android campaigns. For iOS campaigns, [refer to this documentation][1].

To help launch mobile campaigns, Unity Ads allows developers to send install tracking information via a server-to-server integration, so advertised applications do not require install tracking and therefore don’t need to be updated. This document instructs you to integrate your application servers to notify Applifier of new installs.

> Note: To use server-to-server install tracking, please contact Applifier first by emailing us at support@applifier.zendesk.com.

### How Server-to-Server Install Tracking Works
To be able to use server-to-server install tracking, your game must already be sending one of the following device identifiers to your own servers:

- Android ID
- Google Advertising ID

Whenever your system gets a new user, that user’s device identifier must be sent from your servers to Applifier servers. Applifier then compares these identifiers to those that have seen ads promoting your application. If a match is found, that user is counted as an install via Applifier.

![](http://docs-uploads.applifier.com/wp-content/uploads/2013/02/android_s2s.png)

### Install Tracking on Android Devices
The install tracking is performed by sending Applifier servers the *Android ID* or *Google Advertising ID* of the end user’s device. The Android ID must be MD5 hashed, but Google Advertising ID can be either plain text (lowercase with hyphens) or MD5 hashed version of the lowercase with hyphens version.

This information must be sent to the URL:
```
https://impact.applifier.com/games/[gameID]/install
```
In the URL above, you must replace the [gameID] with your game’s ID. You can find this ID by logging into the [Applifier Admin Panel][3] and navigating to your application and then selecting Acquire Users. For example, if your game ID is 123, the URL should read:
```
https://impact.applifier.com/games/123/install
```
When calling the URL, you need to pass either the Android ID, OpenUDID or the MAC address as a parameter. The call to the URL should be done with HTTP POST, and the parameter names are:

- **androidId** – Use this parameter when you’re using the Android ID MD5 hash
- **advertisingTrackingId** – Use this parameter when you’re using the Google Advertising ID
- **advertisingTrackingIdMD5** – Use this parameter when you’re using the Google Advertising ID MD5 hash

For example, if your game ID is `123`, and you’re using OpenUDID for a user with a hashed OpenUDID identifier of `d41d8cd98f00b204e9800998ecf8427e`, your POST request should look something like:

```
POST https://impact.applifier.com/games/123/install HTTP/1.1
Host: impact.applifier.com
Content-length: 41

openUdid=d41d8cd98f00b204e9800998ecf8427e
```
### Responses
Responses from Applifier’s install tracking server are output as JSON. If the message was received successfully, the server will respond with a *status* field, with the value of *ok*. The server also always outputs it’s HTTP response code. Example:
```
{status: 'ok', responseCode: 200}
```
If the *status* field is not present, any available errors are available in the field *error*.

[1]: Server-to-Server-Install-Tracking-for-iOS
[2]: https://github.com/vieux/OpenUDID
[3]: http://my.applifier.com
