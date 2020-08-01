/*
Title: Introduction to Unified Auction
Description: Welcome to Unified Auction's documenation hub
Sort: 1
*/

## Getting started with Unified Auction 
Welcome to the Unified Auction documentation hub. Here you’ll find information about the platform and integration documents that allow you to participate in Unity’s real-time bidding exchange. Unified Auction provides demand-side partners (DSPs) access to exclusive inventory, a comprehensive range of advertising formats, and 1.5 billion Unity users across 80,000+ apps globally. 

Unified Auction allows DSPs and advertisers to bid on each ad impression. All Unified Auctions are second-price auctions, meaning the winning bidder pays 1 cent higher than the next highest bid. Unity’s implementation is based off the OpenRTB 2.3 specification, and may require parameters that are optional for the Interactive Advertising Bureau ([IAB](https://www.iab.com/our-story/)). Please read the integration guidelines and [contact](mailto:ads-programmatic@unity3d.com) Unity if you have any questions. 

### Requirements 
In order to participate in Unified Auction, please review the following criteria: 
* **Support for OpenRTB 2.3+**: Unity supports OpenRTB 2.3, and some components of OpenRTB 2.5. Partners should support similar specs as described [here](https://www.iab.com/wp-content/uploads/2015/06/OpenRTB-API-Specification-Version-2-3.pdf). 
* **Implement nURL impression tracking**: ```nURL``` is a field in the bid response’s [```bid``` object](https://unityads.unity3d.com/help/programmatic/bid-responses#bid-objects), or the win notice URL called by the real-time bidding (RTB) exchange. ```nURL``` is one of several unique bid response requirements necessary for Unity integration, which are identified in the attribute description columns. 
* **Development resources**: Partners implementing Unity’s version of OpenRTB should have sufficient development resources to complete the following: 
  * A [pre-Integration questionnaire](https://goo.gl/forms/LOEA8HYrOeweVCbD3) that helps Unity understand how best to support your integration. 
  * Creative asset validation. 
  * Discrepancy check and ramp-up. 

### How it works 
1. Unity receives an ad request from a mobile device. 
2. Unity makes an ```HTTP POST``` request to all bidding partner endpoints (each bidder must respond within 200ms, total roundtrip). Unity passes this value through the bid request ```tmax``` [field](https://unityads.unity3d.com/help/programmatic/bid-requests#request-objects). 
3. Unified Auction runs a second-price auction based on valid bidder responses. 
4. Upon winning the auction, Unity retrieves the winning bid’s HTML and imptrackers to the client for pre-caching. 
5. When the user surfaces the ad, Unity pings the winning bidder’s [```nURL```](https://unityads.unity3d.com/help/programmatic/bid-responses#bid-objects) (required field) to notify the DSP of the impression.
6. The creative renders to the end user, and Unity fires other event trackers along with the creative payload.

## Documentation resources 
* OpenRTB (Real-Time Bidding) specs 
  * [Bid requests](https://unityads.unity3d.com/help/programmatic/bid-requests) 
  * [Bid responses](https://unityads.unity3d.com/help/programmatic/bid-responses) 
* [Data privacy](https://unityads.unity3d.com/help/programmatic/data-privacy)
  * [Endpoint deletion for user opt-out](https://unityads.unity3d.com/help/programmatic/data-privacy#endpoint-deletion-for-user-opt-out)
* [Optimization features](https://unityads.unity3d.com/help/programmatic/optimization) 
  * [Contextual data extensions](https://unityads.unity3d.com/help/programmatic/optimization#contextual-data-extensions) 
  * [Viewability (MRC) data extensions](https://unityads.unity3d.com/help/programmatic/optimization#viewability-data-extensions) 
  * [Loss notifications](https://unityads.unity3d.com/help/programmatic/optimization#loss-notifications) 
* [Creative format specs](https://unityads.unity3d.com/help/programmatic/creative-formats) 
* [FAQs](https://unityads.unity3d.com/help/programmatic/faq)

# ios 14 Support

This section documents important changes to Unity Ads auction logic for its programmatic partners. Please note the specific changes in bid requests and bid responses to ensure readiness in advance of Apple’s launch of iOS 14 in September 2020.

 **Note:** This page will continually be updated with useful information regarding signals and workflows between now and the release of iOS 14. As a result, we encourage you to revisit this documentation periodically to ensure that you have the most up-to-date guidance.

## Bid Request Change

**BidRequest.imp.ext.skadn**

If a DSP has at least one `SKAdNetworkItem` in the publisher app’s `info.plist`, Unity will include this object in the bid request. This provides the information required to create a signature.

<table>
  <tr>
    <td>Field</td>
    <td>Description</td>
    <td>Type</td>
    <td>Example</td>
  </tr>
  <tr>
    <td>version</td>
    <td>Version of skadnetwork supported, which is always "2.0" or higher. Depends on both the OS version and the SDK version.</td>
    <td>string</td>
    <td>"version":"2.0"</td>
  </tr>
  <tr>
    <td>sourceapp</td>
    <td>Publisher app ID in Apple’s App Store. Should match app.bundle value in the bid request.</td>
    <td>string</td>
    <td>"sourceapp":"880047117"
</td>
  </tr>
  <tr>
    <td>skadnetids
</td>
    <td>A list of  DSP-specific SKAdNetworkItem entries that appear in the publisher app’s info.plist.

</td>
    <td>array of string</td>
    <td>"skadnetids": ["dsp1.skadnetwork"]
</td>
  </tr>
</table>


## Bid Response Change

### seatbid.bid.ext.skadn

If a bid request includes a `Bid.Request.imp.ext.skadn`, a DSP can send a `BidResponse.seatbid.bid.ext.skadn` object in response.. If present, Unity will use the signature of this object for attribution. For more information, please refer to [Apple’s API documentation.](https://developer.apple.com/documentation/storekit/skadnetwork) 

<table>
  <tr>
    <td>Field </td>
    <td>Description</td>
    <td>Type</td>
    <td>Example</td>
  </tr>
  <tr>
    <td>signature</td>
    <td>SKAdNetwork signature specified by Apple</td>
    <td>string</td>
    <td>"signature": "WOBQQIRTnAcfYzF..."</td>
  </tr>
  <tr>
    <td>network</td>
    <td>Ad network identifier used in signature. Should match one of the items
in the skadnetids array in the request.</td>
    <td>string</td>
    <td>"network":"5HUO92BLLQ.skadnetwork"</td>
  </tr>
  <tr>
    <td>version</td>
    <td>Version of desired SKAdNetwork. Must be version 2.0 or above.</td>
    <td>string</td>
    <td>"version":"2.0"</td>
  </tr>
  <tr>
    <td>campaign</td>
    <td>Campaign ID compatible with Apple’s spec. As of version 2.0, should be an integer between 1 and 100, expressed as a string.
</td>
    <td>string</td>
    <td>"campaign":"83"</td>
  </tr>
  <tr>
    <td>itunesitem</td>
    <td>Advertiser app ID in Apple’s App Store. Should match bid.bundle in the bid response.</td>
    <td>string</td>
    <td>"itunesitem":"892832198"</td>
  </tr>
  <tr>
    <td>nonce</td>
    <td>An id that is unique to each ad response.</td>
    <td>string</td>
    <td>"nonce":"385c9n44-a9ik-28fd-8247-gjk2efoa56a9"</td>
  </tr>
  <tr>
    <td>sourceapp</td>
    <td>ID of publisher app in Apple’s App Store. Should match imp.ext.skadn.sourceapp in the bid request.</td>
    <td>string</td>
    <td>"sourceapp":"1234567"</td>
  </tr>
  <tr>
    <td>timestamp</td>
    <td>Unix time in millis at the time the signature was generated. </td>
    <td>string</td>
    <td>"timestamp": "1225091839"</td>
  </tr>
</table>


## Device IDs

**_Note_**: Unity will pass IDFA where present. Where IDFA is not present, IDFV will be passed.*

<table>
  <tr>
    <td>Name</td>
    <td>Object</td>
    <td>Description</td>
    <td>Value</td>
    <td>Example Value</td>
  </tr>
  <tr>
    <td>IDFA</td>
    <td>Device.ifa</td>
    <td>Preferred device ID to pass. For iOS, is all zeros unless permission to track has been granted.

</td>
    <td>string</td>
    <td>5CD1D2BF-7958-4955-A964-95DBF9ABF780</td>
  </tr>
  <tr>
    <td>IDFV</td>
    <td>Device.ext.idfv</td>
    <td>Unique identifier across apps from same vendor</td>
    <td>String</td>
    <td>ABCDEFGH-ABCD-1234-1234-ABCDEFGHABCD</td>
  </tr>
</table>


