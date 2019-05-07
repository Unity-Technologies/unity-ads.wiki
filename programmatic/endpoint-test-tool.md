/*
Title: Endpoint test tool
Description: A guide to using Unified Auction's integration test tool
Sort: 6
*/

Unity’s OpenRTB [validation tool](https://dsp-tool.adsx.unityads.unity3d.com/#/) helps new partners test integration with the Unity ad exchange. This article details how to use each of the tool’s three tests:  

* [Endpoint](#endpoint-validation) 
* [Bid Response](#response-validation) 
* [Pixel](#pixel-validation) 

## Endpoint validation 
Use the **DSP Endpoint** tab to verify that your endpoint is ready to receive a Unified Auction bid request and respond accordingly.  
 
1. Enter your endpoint in the **Endpoint URL** field. 
2. Select which ad type you wish to test (**Video**, **MRAID**, or **Display**) from the **Ad Type** dropdown. 
3. Select the device type you wish to test (**iOS** or **Android**). 
4. The **Request** field generates a test [bid request](https://unityads.unity3d.com/help/programmatic/bid-requests). Click **Send Request** to test the endpoint. 

![Validating that your endpoint is ready to receive a Unified Auction bid request.](https://github.com/Applifier/unity-ads/wiki/programmatic/EndpointValidator.png) 

The tool generates one of the following results: 

* If the test succeeds, the tool returns ```"200 OK"```, along with the valid bid response. 
* If the test fails, the tool returns an error code and reason for failure. 

**Note**: If there is anything missing in the request, please [contact](mailto:ads-programmatic@unity3d.com) Unity. 

## Response validation 
Use the **Bid Response** tab to validate your bid response and check if there are any missing required fields. 

The bid response from your successful [endpoint test](#endpoint-validation) appears in the **Sample Bid Responses** text field. Click **Validate** and review the resulting log to verify that the response passes all required fields. 

![Validating your bid response.](https://github.com/Applifier/unity-ads/wiki/programmatic/ResponseValidator.png) 

## Pixel validation 
Use the **Pixel** tab to validate that the [impression pixel](https://en.wikipedia.org/wiki/Web_beacon) from your [nURL](https://unityads.unity3d.com/help/programmatic/bid-responses#bid-objects) fires correctly. Enter the nURL and click **Test Pixel** to validate.  

![Validating your impression pixel.](https://github.com/Applifier/unity-ads/wiki/programmatic/PixelValidator.png) 