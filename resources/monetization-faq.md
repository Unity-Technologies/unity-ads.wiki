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

## IAP Promo FAQs
#### [Can I delete Placements in the dashboard?](https://support.unity3d.com/hc/en-us/articles/360000326546-Can-I-delete-Placements-in-the-dashboard-)
#### [How can I cap the frequency of Placements that get called often (e.g. return to lobby)?](https://support.unity3d.com/hc/en-us/articles/360000326526-How-can-I-cap-the-frequency-of-Placements-that-get-called-often-e-g-return-to-lobby-)
#### [How do I set up a limited-time offer?](https://support.unity3d.com/hc/en-us/articles/360000326466-How-do-I-set-up-a-limited-time-offer-)
#### [How are creatives uploaded for different devices and languages handled?](https://support.unity3d.com/hc/en-us/articles/360000326566-How-are-creatives-uploaded-for-different-devices-and-languages-handled-)
#### [Why am I seeing an error when trying to export my IAP Product Catalog to JSON in Unity 2017.3?](https://support.unity3d.com/hc/en-us/articles/360000326303-Why-am-I-seeing-an-error-when-trying-to-export-my-IAP-Product-Catalog-to-JSON-in-Unity-2017-3-)
#### [Why doesn’t the creative I uploaded exactly match what I see on my device?](https://support.unity3d.com/hc/en-us/articles/360000326586-Why-doesn-t-the-creative-I-uploaded-exactly-match-what-I-see-on-my-device-)
#### [Why isn't my Placement showing any Promotions?](https://support.unity3d.com/hc/en-us/articles/360000326446-Why-isn-t-my-Placement-showing-any-Promotions-)

## Personalized Placements FAQs
#### Do Personalized Placements work with mediation?
Yes. To use with __mediation__, you must integrate your __Personalized Placements__ with your mediation partner’s Unity adapter as you would a normal __Placement__. The actual integration will differ by partner. For more information, see documentation on [mediation](https://unityads.unity3d.com/help/resources/mediation). 

#### What ad formats do Personalized Placements support?
__Personalized Placements__ support interstitial or rewarded video, playable, and display ads (for more information, see documentation on [**Monetization content types**](https://unityads.unity3d.com/help/monetization/content-types)). 
 
* Basic (interstitial) ad integration: [Unity (C#)](https://unityads.unity3d.com/help/unity/integration-guide-unity) | [iOS (Objective-C)](https://unityads.unity3d.com/help/ios/integration-guide-ios) | [Android (Java)](https://unityads.unity3d.com/help/android/integration-guide-android) 
* Rewarded video ad integration: [Unity (C#)](https://unityads.unity3d.com/help/unity/integration-guide-unity#implementing-rewarded-ads) | [iOS (Objective-C)](https://unityads.unity3d.com/help/ios/integration-guide-ios#implementing-rewarded-ads) | [Android (Java)](https://unityads.unity3d.com/help/android/integration-guide-android#implementing-rewarded-ads)   

#### How is the control group for my observation phase (phase one) implementation formed?
In the beta, there is an [observation phase](https://unityads.unity3d.com/help/unity/personalized-placements-unity#what-to-expect-in-the-observation-phase) to prove revenue lift by randomly selecting 50% of the player base to experience optimized content, while the other 50% act as a control group. If you have questions about the random selection process, or how users are redistributed for the [scaling phase](https://unityads.unity3d.com/help/unity/personalized-placements-unity#what-to-expect-in-the-scaling-phase) (phase two) expanded exposure, please contact your Unity representative. 

#### When will I see revenue lift from Personalized Placements?
You should see immediate lift, however the machine learning engine usually takes about two weeks to optimize, depending on how many daily active users play your game. This can vary, depending on where you choose to implement your __Placements__ (for example, at the beginning of the game versus the end of the game), which is why Unity recommends multiple __Personalized Placements__ spread throughout the game to deliver a consistent experience. As with any machine learning model, expect performance to improve over time.  

#### How does Unity determine the optimal content to display?
__Personalized Placements__ optimize toward lifetime value (__LTV__) for retention and sustainable revenue. Unity calculates the LTV of a player by projecting their total potential value over an infinite amount of time. This model considers many factors beyond bid value. For more information, see documentation on [how Personalized Placements work](https://unityads.unity3d.com/help/unity/personalized-placements-unity#how-it-works).