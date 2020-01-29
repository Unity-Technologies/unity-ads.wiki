/*  
Title: Monetization FAQs  
Sort: 8  
*/

## Integration FAQs
#### [Which version of Unity should I be using?](https://unityads.unity3d.com/help/monetization/getting-started)
#### [Why am I not able to see any ads in game?](https://support.unity3d.com/hc/en-us/articles/217262566-Why-don-t-I-see-ads-in-my-game-)
#### [Why am I only seeing 2 or 3 ads at a time?](https://unityads.unity3d.com/help/resources/statistics#fill-rate)
#### [What are some games that currently use Unity Ads?](https://unityads.unity3d.com/help/resources/best-practices#case-studies-and-references)
#### [Can I use ad Placements to promote my other games?](https://unityads.unity3d.com/help/beta/cross-promotions)
#### [Is it possible to block certain types of ads from my game?](https://unityads.unity3d.com/help/resources/dashboard-guide#ad-content-filters)
#### [Is it possible to block ads from certain developers?](https://unityads.unity3d.com/help/resources/dashboard-guide#ad-content-filters)
#### [Can the daily number of available ads be limited?](https://unityads.unity3d.com/help/resources/statistics#fill-rate)
#### [Can Unity Ads be implemented through mediation?](https://unityads.unity3d.com/help/monetization/getting-started)
#### Why are Personalized Placements and IAP Promo being deprecated?
Unity has deprecated Personalized Placements and IAP Promo in order to reallocate resources for two recent live ops acquisitions, deltaDNA and ChilliConnect. Incorporating these companies will provide a holistic platform with which to engage players, improve user experiences, increase retention, and build robust, profitable businesses. If you've already implemented IAP Promo or Personalized Placements, they will continue to function normally until March 31, 2020. This allows ample time to remove them from your game. After March 31st, these features will be removed from the developer dashboard.

We encourage you to read about deltaDNA’s robust [CRM and messaging tool](https://deltadna.com/engage/), and are happy to facilitate introductions. For an alternative to Personalized Placement’s machine learning optimization, [GameTune](https://unity.com/unity/features/gametune) offers a more flexible and customizable solution. GameTune is currently in beta and available for anyone to use.

## Stats FAQs
#### [What do the fields in the monetization stat reports mean?](https://unityads.unity3d.com/help/resources/statistics#understanding-unity-ads-metrics)
#### [Is it possible to automatically generate stat reports?](https://unityads.unity3d.com/help/resources/statistics#configuring-an-automated-report)
#### [How often are monetization stats updated?](https://unityads.unity3d.com/help/resources/statistics#understanding-unity-ads-metrics)

## Revenue FAQs
#### [Why am I not seeing any revenue, even with 100 impressions?](https://unityads.unity3d.com/help/resources/revenue-and-payment#analyzing-revenue)
#### [Is revenue earned by completed views, or based on installs?](https://unityads.unity3d.com/help/resources/best-practices#understanding-how-ads-generate-revenue)
#### [How much money can I expect to make with my game?](https://unityads.unity3d.com/help/resources/revenue-and-payment#monetization-factors)

## Payment FAQs
#### [How does the payment process work?](https://unityads.unity3d.com/help/resources/revenue-and-payment#payment)
#### [Do I need to pay taxes on payments as an individual?](https://unityads.unity3d.com/help/resources/revenue-and-payment#requesting-payment-as-an-individual)
#### [Do I need to provide a VAT number?](https://unityads.unity3d.com/help/resources/revenue-and-payment#tax-information)
#### [When can I expect to be paid?](https://unityads.unity3d.com/help/resources/revenue-and-payment#minimum-payout-amount-and-fulfillment)
#### [My earnings balance was deducted by the amount invoiced, but I have yet to receive payment. What is the reason for this?](https://unityads.unity3d.com/help/resources/revenue-and-payment#minimum-payout-amount-and-fulfillment)

## Authorized Sellers for Apps FAQs
#### What is Authorized Sellers for Apps? 
In November 2018, the [IAB](https://www.iab.com/) Technology Laboratory released the Authorized Sellers for Apps (`app-ads.txt`) specifications, an extension of the original [Authorized Digital Sellers](https://iabtechlab.com/ads-txt-about/) (`ads.txt`) standard for protecting web ad inventory. `app-ads.txt` applies this functionality to ads in mobile apps, as well as over-the-top (OTT) video apps, allowing you to increase your pool of authorized digital advertising inventory while reducing fraud. For demand-side platforms (DSPs), it allows buyers to confidently purchase through approved seller accounts. 

#### Is this new? How does it differ from `ads.txt` on web or mobile web? 
`app-ads.txt` provides the same functionality as `ads.txt`, but with a pointer from apps. The `ads.txt` file, which lists exchanges and other content owners that are authorized to sell space on a given site, normally resides in the root folder of a website. The `app-ads.txt` file for a given app also often resides on an associated website, with the app referencing that file location. 

#### What problems are `app-ads.txt` intended to solve? 
`app-ads.txt` is intended to protect advertisers from buying invalid or suspicious traffic, and to protect publishers from losing revenue to malicious sources intercepting their demand. 

#### What is Unity’s position on `app-ads.txt`? 
Unity strongly supports `app-ads.txt`. While it doesn’t solve all instances of wrongdoing in mobile exchanges, it does create a healthier ecosystem with greater accountability and transparency across the supply chain. 

#### What is the publisher benefit of adopting `app-ads.txt`?
Over time, Unity expects mobile DSPs to enable advertisers to buy authorized inventory differently from unauthorized inventory. As this occurs, advertisers might also expect to pay a premium for this inventory, creating a strong incentive for publishers to adopt `app-ads.txt`. 

#### What is the advertiser benefit of adopting `app-ads.txt`? 
As with `ads.txt` on web, advertisers will have greater assurance that they are buying legitimate impressions from authorized re-sellers.

#### As a publisher, how do I adopt `app-ads.txt` for Unity monetization?
Follow the step-by-step process documented in the [IAB app-ads.txt Publisher Advisory](https://iabtechlab.com/wp-content/uploads/2018/11/IABTechLab_-App-ads.txt_publisher_advisory.pdf). The key steps are detailed below for your convenience:

1. If you haven’t done so already, make sure the `"developer website"` field is current in the store pages hosting your apps. Advertising systems use such websites to retrieve the `app-ads.txt` file. 
2. Upload a file named `app-ads.txt` to your website (please see the above specs for full details on file location), containing the list of authorized sellers of your app’s ad inventory per the official guidance. The content of the `app-ads.txt` file follows the same rules as `ads.txt` for web, with the only exception of subdomain directive (see the [spec](https://iabtechlab.com/ads-txt/) for details).
3. Enter the following fields in your hosted `app-ads.txt` file: 

```
unity3d.com, [Developer ID], DIRECT, 96cabb5fbdde37a7
telaria.com, rwd19-[Developer ID], RESELLER, 1a4e959a1b50034a
tremorhub.com, rwd19-[Developer ID], RESELLER, 1a4e959a1b50034a
loopme.com, 9621, RESELLER, 6c8d5f95897a5a3b
```

**Note**: The Developer ID can be found in the [Operate Dashboard](https://operate.dashboard.unity3d.com/), by selecting **Invoicing** for the left navigation menu. For example, if your Developer ID is `12345`, the fields would be entered as follows:

```
unity3d.com, 12345, DIRECT, 96cabb5fbdde37a7
telaria.com, rwd19-12345, RESELLER, 1a4e959a1b50034a
tremorhub.com, rwd19-12345, RESELLER, 1a4e959a1b50034a
loopme.com, 9621, RESELLER, 6c8d5f95897a5a3b
```

**Important**: This list may change over time, but updates will always be reflected in this document.

#### Are there additional resources from the IAB that I can refer to?
Yes. For further reading, see the [Implementation and FAQ](https://iabtechlab.com/ads-txt/) resources from the IAB. 