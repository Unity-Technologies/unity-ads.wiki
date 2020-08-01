/*
Title: Data privacy
Description: Information on data privacy compliance
Sort: 5
*/

## Privacy classes 
The following object classes contain the requesting app’s [COPPA](https://en.wikipedia.org/wiki/Children%27s_Online_Privacy_Protection_Act) compliance flag, [GDPR](https://en.wikipedia.org/wiki/General_Data_Protection_Regulation) compliance flag, [CCPA](https://oag.ca.gov/privacy/ccpa) compliance flag, and user consent flag. 
 
* For more information on Unity’s approach to COPPA, see the Unity Analytics [COPPA documentation](https://docs.unity3d.com/2019.1/Documentation/Manual/UnityAnalyticsCOPPA.html).
* For more information on Unity’s approach to GDPR, see the [GDPR legal documentation](https://unity3d.com/legal/gdpr). 

In order to ingest and act on bid requests based on the user’s GDPR, COPPA, CCPA, and user consent status, Unified Auction provides updated OpenRTB specs to reflect the related changes to the bid request fields: 

### regs objects and extensions 
An object class containing the requesting app’s COPPA, GDPR, and CCPA compliance flags. 

| **Attribute** | **Type** | **Example** | **Description** |
|:---|:---|:---|:---| 
| `regs.coppa` | int | <pre>"regs": {<br>&nbsp;&nbsp;"coppa": 1<br>}</pre> | Flag indicating if the bid request is subject to the COPPA regulations established by the USA FTC. <br><br><ul><li>`0` indicates no.</li><li>`1` indicates yes. This attribute is always passed when set to `1`. |
| `regs.ext.gdpr` | int | <pre>"regs": {<br>&nbsp;&nbsp;"ext": {<br>&nbsp;&nbsp;&nbsp;&nbsp;"gdpr": 1<br>&nbsp;&nbsp;}<br>}</pre> | Upon confirming opt-out from a GDPR-affected user, the request structure for that user’s device sends a flag in the `regs.ext` object with the integer value `1`.<br><br>Unity also strips all personally identifiable information (IDFA, AAID,  IP address, etc.) from the request.<br><br>This attribute is always passed when applicabl;e to affected regions. For more information on the spec, please reach out to your Unity account manager. |
| `regs.ext.us_privacy` | string | <pre>"regs": {<br>&nbsp;&nbsp;"ext": {<br>&nbsp;&nbsp;&nbsp;&nbsp;"us_privacy":"1YN-"<br>&nbsp;&nbsp;}<br>}</pre> | Flag indicating consent for requests subject to [CCPA regulations](https://oag.ca.gov/privacy/ccpa). The string format must adhere to the IAB's [U.S. privacy string spec](https://iabtechlab.com/wp-content/uploads/2019/11/U.S.-Privacy-String-v1.0-IAB-Tech-Lab.pdf).<br><br>This attribute is always passed when applicable to affected regions. |

### user object extension 
An object class containing the requesting app’s user consent flag for data collection. 

| **Attribute** | **Type** | **Example** | **Description** |
|:---|:---|:---|:---| 
| `user.ext.consent` | string | <pre>"user": {<br>&nbsp;&nbsp;"ext": {<br>&nbsp;&nbsp;&nbsp;&nbsp;"consent": "1"<br>&nbsp;&nbsp;}<br>}</pre> | Flag indicating if the end user has consented to data collection.<br><br><ul><li>`"0"` indicates no.</li><li>`"1"` indicates yes.</li></ul> |

## Endpoint deletion for user opt-out 
In order to continue receiving requests for users subject to GDPR, Unity requires readiness compliance from partners to handle opt-out/deletion requests via an endpoint. Unity also must confirm receipt through a 200 OK message (see section on **Protocol**, below).  

Upon receiving an opt-out/deletion request, the partner must complete deletion of said user’s data that was received from Unity Ads. This removal should affect all systems and subsystems within the partner’s ecosystem. Please note that your Data Processing Addendum will require this compliance measure. 

### Protocol 
The opt-out deletion request protocol is described as follows: 

* Unity and the partner communicate through HTTPs, and therefore the partner must set up an accessible HTTPs endpoint. 
* Unity sends opt-out/deletion requests in HTTP ```POST``` requests. 
* The `POST` body follows this structure:<br><br><pre>{<br>&nbsp;&nbsp;"id": "xxx", // version 1 uuid identifies the request<br>&nbsp;&nbsp;"idfa": "xxxxxx", // IDFA of the user<br>&nbsp;&nbsp;"opt-out": true, // boolean flag indicating the user opt out<br>&nbsp;&nbsp;"ts": "1524785925" // unix timestamp<br>}</pre>
* A `200` HTTP status code response indicates that the partner has received the request and will delete the user data with the provided IDFA. 
* If the partner has not yet seen the IDFA, they should still respond with a ```200``` HTTP status code to acknowledge receipt of the message and intent to delete data.  
* If Unity receives a non-`200` HTTP status code, it will retry the request until it receives acknowledgement.  
* Any long-term failure to return a `200` HTTP status code will result in the partner’s designation as non-compliant, at which point Unity will discontinue transmitting any data subject to GDPR. 

Any non-compliance with this requirement will result in the partner not receiving any traffic subject to GDPR. Exceptions from partners using the endpoint solution will only be made on a case-by-case basis. 

### Example of expressed consent 
```
{ 
    "user": { 
        "ext": { 
            "consent": "1" 
        } 
    }, 
    "regs": { 
        "ext": { 
            "gdpr": 1 
        } 
    } 
} 
```
### Example of user opt-out 
```
{ 
    "user": { 
        "ext": { 
            "consent": "0" 
        } 
    },
    "regs": { 
        "ext": { 
            "gdpr": 1,
            "us_privacy":"1YN-"  
        } 
    } 
}
```
# iOS 14 support

This section documents important changes to Unity Ads auction logic for its programmatic partners. Please note the upcoming changes in bid requests and bid responses to ensure readiness for Apple’s launch of iOS 14 in September 2020. You will start seeing these changes in August on a limited scale, enabling you to test and validate in advance of Apple's release. 

 **Note:** This page will continually be updated with useful information regarding signals and workflows between now and the release of iOS 14. As a result, we encourage you to revisit this documentation periodically to ensure that you have the most up-to-date guidance.

## Bid Request change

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


## Bid Response change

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