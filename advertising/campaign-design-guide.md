
/*  
Title: Designing Campaigns  
Sort: 3  
*/


<script type="text/javascript">
	window.location = "https://unityads.unity3d.com/help/advertisement/configuring-campaigns#creative-asset-specs"
</script>

<!--
This design guide outlines the requirements for creating a Unity Ads campaign.

> The following assets must be included with each campaign:
>
> * A video advertising your game (length: min. 15s, max. 30s).
> * One landscape (800×600 pixels) promotional graphic with 100-pixel crop zones on left and right sides.
> * One portrait (600×800 pixels) promotional graphic with 100-pixel crop zones at the top and bottom.

## Video Asset

The video used to promote your game should be between 15 and 30 seconds in length, with a widescreen resolution of 640×360 pixels (16:9 aspect ratio).

We do support a wide range of video formats. However, to help ensure that your video upload is accepted by us, please use one of the recommended formats listed below.

Both landscape and portrait versions of the same video can be added into one creative pack when setting up a campaign. Our SDK tracks the orientation of the device and selects  video based on orientation. Also the valuation algorithm selects campaigns with suitable video orientations to games as the conversion will be higher with full screen video.  

#### Video Specifications

* _**Resolution:**_ 640×360 pixels (16:9) for landscape video and 360x640 pixels (9:16) for portrait.
* _**Length:**_ 15 to 30 seconds.
* _**File Format:**_ H.264-encoded MOV, MP4, or AVI file formats.
* _**File Size:**_ Recommended size is 10MB. Maximum size is 30MB. Videos will be re-encode to be suitable for various bitrates. The final video shown will be optimized for the user's available network speed and cache settings.
* _**For iOS Only:**_ If the video contains more than one store logo, _**App Store logo should always appear in first position.**_

## End Card Asset

When the video ends, the user is presented with an end screen that shows a large graphic of your game, with an call-to-action button prompting the user to download the game.

#### End Card Specifications

* _**Resolution:**_ There are two required end cards. A portrait and landscape version:
  * _**800×600px:**_ The landscape version of the end card. Please include a 100px crop zone on the left and right margins (no important information on left or right side, 100px deep).
  * _**600×800px:**_ The portrait version of the end card. Please include a 100px crop zone on the top and bottom margins (no important information on top or bottom, 100px deep).
* _**File Format:**_ JPG or PNG.
* _**For iOS Only:**_ If the video end card contains more than one store logo (App Store, Google Play, etc...), _**App Store logo should always appear in first position.**_
