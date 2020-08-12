/*  
Title: iOS 14 Support
Sort: 2 
*/

## Overview

This guide represents our current proposed changes to Unity Ads auction logic for our programmatic partners. Please note that this proposal is subject to change, as we are working closely with the IAB and other key stakeholders on any necessary modifications leading up to Apple’s release of iOS14 in September 2020. You may start seeing these changes in August on a limited scale, enabling you to test and validate prior to Apple's release of iOS 14. 

 **Note:** This page will continually be updated with useful information regarding signals and workflows between now and the release of iOS 14. As a result, we encourage you to revisit this documentation periodically to ensure that you have the most up-to-date guidance.

**Note:** All fields and names are case-sensitive. 

## Bid Request Change

### BidRequest.imp.ext.skadn

If a DSP has at least one `SKAdNetworkItem` in the publisher app’s `Info.plist`, Unity will include this object in the bid request. This provides the information required to create a signature.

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
    <td>"sourceapp":"123456789"
</td>
  </tr>
  <tr>
    <td>skadnetids
</td>
    <td>A list of  DSP-specific SKAdNetworkItem entries that appear in the publisher app’s Info.plist.

</td>
    <td>array of string</td>
    <td>"skadnetids": ["dsp1.skadnetwork"]
</td>
  </tr>
</table>

### BidRequest.app.ext.trackingAuthStatus

Unity will include the status for app tracking authorization in the `BidRequest.app.ext.trackingAuthStatus` field. For more information about this field, please refer to [Apple’s API documentation.](https://developer.apple.com/documentation/apptrackingtransparency/attrackingmanager/authorizationstatus) 

<table>
  <tr>
    <td>Field </td>
    <td>Description</td>
    <td>Type</td>
    <td>Example</td>
  </tr>
  <tr>
    <td>trackingAuthStatus</td>
    <td>The status value for app tracking authorization. Possible values are:
    <br>
    <br>
    <ol> 
     <ol> 0 = notDetermined </ol>
     <ol> 1 = restricted </ol>
     <ol> 2 = denied </ol>
     <ol> 3 = authorized </ol>
    </ol>
 <td>integer</td>
 <td>"trackingAuthStatus":2
  </table>

## Bid Response Change

### BidResponse.seatbid.bid.ext.skadn

If a bid request includes a `BidRequest.imp.ext.skadn`, a DSP can send a `BidResponse.seatbid.bid.ext.skadn` object in response. If present, Unity will use the signature of this object for attribution. For more information, please refer to [Apple’s API documentation.](https://developer.apple.com/documentation/storekit/skadnetwork) 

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
    <td>"itunesitem":"987654321"</td>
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
    <td>"sourceapp":"123456789"</td>
  </tr>
  <tr>
    <td>timestamp</td>
    <td>Unix time in milliseconds at the time the signature was generated. </td>
    <td>string</td>
    <td>"timestamp": "1225091839"</td>
  </tr>
</table>


## Device IDs

**_Note_**: Unity will pass IDFA where present. Where IDFA is not present, IDFV will be passed.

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
    <td>Preferred device advertising identifier. It has a value of 00000000-0000-0000-0000-000000000000 when permission to track has not been granted.

</td>
    <td>string</td>
    <td>ABC123AB-1234-5678-A1B2-123ABCBCD789</td>
  </tr>
  <tr>
    <td>IDFV</td>
    <td>Device.ext.idfv</td>
    <td>Unique identifier across apps from same vendor</td>
    <td>string</td>
    <td>ABCDEFGH-ABCD-1234-1234-ABCDEFGHABCD</td>
  </tr>
</table>


