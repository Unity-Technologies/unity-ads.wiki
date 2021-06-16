/*  
Title: app-ads.txt support  
Sort: 14  
*/

## Overview

The app-ads.txt file consists of a list of authorized digital sellers. This file was created by [IAB](https://www.iab.com/), to combat fraud and to create transparency in the advertising ecosystem. The file verifies the legitimacy of sellers, protecting against fraud and misrepresented domains. 

Developers must host this file in the root of the **developer website**. Brand advertisers and demand-side platforms (DSPs) scrape this file and cross-reference it when they buy ad inventory programmatically via exchanges, supply-side platforms (SSPs), and ad networks. Tip: sometimes the root is not where you expect it; see [this document](https://www.seobility.net/en/wiki/Root_Directory) for details. 

While implementing app-ads.txt is not mandatory in most cases, failing to do so will cause developers to lose significant ad revenue for the following reasons:
* DSPs use this file to understand the supply chain of inventory they are buying. 
* Some DSPs will only buy from developers that have correctly implemented this file. 
* Developers that properly declare their authorized sellers help advertisers greatly reduce the risk of counterfeit inventory, which over time funnels more advertising dollars to quality developers.

**Important:** Implementing app-ads.txt is required if you wish to display banner ads. Not doing so will result in significantly decreased banner demand.

For more information, read the [IAB Teach Lab spec](https://iabtechlab.com/wp-content/uploads/2019/03/app-ads.txt-v1.0-final-.pdf) and Unity's blog on [elevating inventory quality](https://blogs.unity3d.com/2019/09/06/elevating-inventory-quality-app-ads-txt-and-open-measurement/).

## Setting up app-ads.txt for the first time

1. Click **Monetize** from the unity [Dashboard](https://dashboard.unity3d.com).
1. From the **Monetize** menu, select **Setup**, then choose **Organization**.
1. Find **Developer Website** in **Organization info**. 
1. Enter the URL of the website where your game is listed on the App Store. This is usually simple, for example, `https://www.unity3d.com`. This field should contain only the root of the Publisher/Developers website. For example, you can find this website on the Developer page of Google Play, and in settings on the Apple store.  
1. Scroll to the next panel, **App-ads.txt**.
1. The** App-Ads URL** should be filled in. For example, `https://www.unity3d.com/app-ads.txt`. If this field is blank, be sure that the developer website field is populated as described.. 
1. You'll see a list of authorized digital sellers, presented in the format that the file requires. 
1. Open a text editor, then use the copy icon to copy the list to your clipboard. 
1. Create an app-ads.txt file from this list.
1. Copy the app-ads.txt file to the root of the developer website. 

If everything worked correctly, you'll see a message informing you that no action is needed at this time. 

**Important:** This list may change over time. Please check the settings page monthly, or whenever you are notified. 

## Maintaining app-ads.txt

It's important to visit the app-ads.txt setting regularly to see if anything has changed, or to respond to error messages or notifications  that you receive. 

Here are some issues that can happen, and how to fix them.

**Issue: Missing/Incorrect Website/Not implemented app-ads.txt**

`Error message: We could not find your app-ads.txt at the given App-Ads URL. Review your Developer Website field in the Organization Info section above. If you haven't already, please create your app-ads.txt file.`

**Solution: **
Check that the developer website field in the **Monetization\Organization Info* section is accurate. Ensure that app-ads.txt has been copied to the [root](https://www.seobility.net/en/wiki/Root_Directory) of [this website](#setting-up-app-ads.txt-for-the-first-time). 

To solve this, [read the prior section](#setting-up-app-ads.txt-for-the-first-time).

1. Click **Monetize** from the [unity Dashboard](https://dashboard.unity3d.com/landing). 
2. From the Monetize menu, select **Settings**\**Organization Info" , then scroll to the **app-ads.txt** section. 
3. Copy the list of sellers from the dashboard.
4. If you already have an _app-ads.txt_ file, open it, then append the copied list to your existing file. If you don't already have one, create a new file and save it with the name _app-ads.txt, then paste the copied list in the file you created.
5. Place the _app-ads.txt_ file in the root of your developer website (the website you defined in the "developer website" field on the store pages that host your apps).

**Important**: This list may change over time. Please check the settings page monthly, or whenever you are notified.

## Frequently asked questions
#### Is this new? How does it differ from ads.txt?
app-ads.txt is specifically for mobile apps. It provides the same functionality as [ads.txt](https://iabtechlab.com/ads-txt/), but resides on the developer's website.

#### What problem is this intended to solve?
app-ads.txt protects advertisers from buying invalid or fraudulent traffic, and protects publishers from losing revenue to malicious sources intercepting their demand.

#### Why should publishers adopt app-ads.txt?
Moving forward, a number of major Brand advertisers and DSPs will only buy inventory from authorized inventories, creating a strong incentive for publishers to adopt app-ads.txt. To stay ahead of this shift in the industry and avoid missing out on revenue, Unity recommends implementing this as early as possible.

#### What is Unity’s position on app-ads.txt?
Unity strongly supports this initiative because it combats fraud and creates more transparency for mobile advertising. App developers who implement this will, in turn, see more premium advertisers and incremental revenue.

#### Why should advertisers adopt app-ads.txt?
As with ads.txt for web, this file gives advertisers greater assurance that they are buying legitimate impressions from authorized resellers.