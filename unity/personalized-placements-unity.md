/*
Title: Personalized Placements guide (Unity)  
Sort: 2
*/

## Introduction to Personalized Placements  
A __Personalized Placement__ is the decision engine that ties together ads and in-app purchase (__IAP__) promotions, determining which format to serve based on player experience and impact to lifetime value (__LTV__). Each player receives the most meaningful engagements to maximize retention and revenue. Simply add __IAP Promos__ to your rewarded or non-rewarded video ad __Placements__ to increase their performance.  

### In this guide: 
* [How it works](#how-it-works) 
* [Pre-integration](#define-your-monetization-strategy) (monetization strategy)
  * [Monetization strategy and game economy](#define-your-monetization-strategy) 
* [Integration](#implementing-personalized-placements) (implementing Personalized Placements) 
  * [Integrate the Unity Monetization SDK](#integrating-the-unity-monetization-sdk) 
  * [Implement Unity Ads](#implementing-unity-ads) 
    * (Optional) Integrate mediation adapters 
  * [Implement in-app purchasing](#implementing-in-app-purchasing) (IAP) 
    * (Optional) Implement a custom purchasing adapter 
  * [Implement Standard Event tracking](#implementing-standard-events) 
  * [Configure Personalized Placements](#configuring-personalized-placements) 
    * (Optional) Add Personalized Placements to your mediation integration  
    * Contact Unity to activate LTV optimization 
  * [Configure IAP Promos in the Developer Dashboard](#configuring-iap-promos)  
* [Post-integration](#scaling-to-maximize-value) (scaling to maximize revenue) 
  * [LTV reporting](#ltv-reporting) 
  * [What to expect in the observation phase](#what-to-expect-in-the-observation-phase) 
  * [What to expect in the scaling phase](#what-to-expect-in-the-scaling-phase) 

### How it works  
__Personalized Placements__ optimize toward __LTV__ for retention and sustainable revenue. Unity calculates the LTV of your users by projecting their total potential value over an infinite amount of time. The data model analyzes many factors to predict the LTV of monetization content relative to your user, not just the bid price. These data points include, but are not limited to, the likelihood of the player returning to the app, and the likelihood of __churn__, app usage, historical ad preference, genre preference, and propensity for in-app purchases. 

![The Personalized Placements machine learning decision engine.](https://github.com/Applifier/unity-ads/wiki/unity/PersonalizedPlacementsML.png) 

The machine learning engine also benefits from being trained on all available data since the inception of the experiment. When a Personalized Placement requests content, its machine learning engine assigns an LTV score to each format, whether it’s an ad bid or IAP Promo. The format with the highest LTV score wins the __impression__.  

### Succeeding with Personalized Placements  
To maximize profits with __Personalized Placements__, you follow a two-phase rollout process:  
1. [**Observation**](#what-to-expect-in-the-observation-phase)<br>In the observation phase, Unity segments your users so that half receive optimized content, while the other half acts as a control group. This allows you to easily determine the optimization effects and make educated decisions about how to proceed.
2. [**Scale**](#what-to-expect-in-the-scaling-phase)<br>When you’ve observed significant results (typically after roughly one month of data), you’ll enter the scaling phase. During this phase, Unity maximizes the number of users experiencing optimization, in order to maximize your revenue. 

Because __Personalized Placements__ work holistically to optimize your revenue, it’s important to ensure that your game’s overall economy and monetization strategy is healthy and effective to begin with. Unity’s machine learning model can dynamically adjust to your user’s preferences, to provide the best experience for each individual user. But if the underlying setup of your app or game is ineffective at driving monetization, the revenue lift will be smaller. This is especially important because the player’s journey, behavior, and creatives they experience directly impact the Personalized Placement’s valuations and choices.  

This guide walks you through the path to success in three phases: 

1. [**Preparation**](#define-your-monetization-strategy)<br>Read the pre-integration section if you’re new to monetization design strategy and looking for guidance on implementing an effective monetization system.
2. [**Implementation**](#implementing-personalized-placements)<br>Read the integration section when you’re confident in your monetization design strategy and ready to execute on it by implementing Personalized Placements in your game.
3. [**Scale for success**](#scaling-to-maximize-value)<br>Read the post-integration section when your game has been published long enough to observe and act on performance results to drive revenue higher. 

If you have any more questions, contact your Unity representative or [review the FAQ](https://unityads.unity3d.com/help/resources/monetization-faq#personalized-placements-faqs). 

## Define your monetization strategy 
Before implementing __Personalized Placements__, it is important to clearly define your monetization strategy. If you need help getting started, Unity recommends these steps: 

1. Identify your game’s __core loop__. 
2. Identify surfacing points that will entice players to enhance their experience. 
3. Identify player archetypes engaging with your game, and create Promos that target them. 

### Define your game’s core loop 
Your __core loop__ is the fundamental sequence of activities a player follows and repeats throughout your game. These vary depending on the game and genre, but usually involve acquiring and spending resources to progress in the game. Your core loop is the mechanic that keeps players engaged with your content and incentivized to play. The steps between each activity in the core loop present the most fertile monetization opportunities.  

Here is an abstract example of a core game loop: 

![Example of a generic core game loop.](https://github.com/Applifier/unity-ads/wiki/unity/SimpleLoop.png)

### Identify surfacing points that will entice players to enhance their experience 
Natural breaks in gameplay or friction points occur between the phases of your __core loop__. These are surfacing points, and excellent locations to implement __Placements__ because they present the player with choices or information without interrupting gameplay. 

When identifying these opportunities, remember that similar surfacing points can occur in multiple locations, so you can use a single Placement in multiple surfacing points throughout your game. For example, you can use the same Placement anywhere a player loses a life, levels up, or defeats a boss. 

You can further augment these surfacing points by implementing [__Standard Events__](https://docs.unity3d.com/2019.1/Documentation/Manual/UnityAnalyticsStandardEvents.html) that provide more context into in-game milestones of the player, which provides better data for machine learning-driven decisions (for more information, see section on [**Implementing Standard Events**](#implementing-standard-events)). These will ultimately be where you implement your __Placements__. 

### Common examples of surfacing points 
__Personalized Placements__ serve both ad and Promo content. Unity strongly recommends using __rewarded ads__ in your implementation, and suggests reviewing the [rewarded video best practices guide](https://unityads.unity3d.com/help/resources/best-practices). Context is important. When considering these examples, think about what incentives make enticing rewards for each surfacing point if an ad wins the __impression__. 

#### Level complete 
Level transitions present a natural pause to display an ad or __Promo__ without disrupting gameplay, and might be a good opportunity to reward or promote items that will help players with the upcoming challenge.  

#### Level failed or player death 
Failing a challenge presents both a break in gameplay and a friction point, where the player might be interested in extra lives or power-ups that improve their chances of success on the next attempt.   

![Example of an augmented core loop using level failure as a surfacing point.](https://github.com/Applifier/unity-ads/wiki/unity/LevelFail.png) 

#### Level-up 
Leveling up often results in access to increased power or resources. This may present an opportunity to entice a non-paying player with a discounted purchase offer, or the option to watch an ad in exchange for a period of double rewards. 

![Example of an augmented core loop using leveling up as a surfacing point.](https://github.com/Applifier/unity-ads/wiki/unity/LevelUp.png) 

#### In-game store menu 
Shops are __resource__ sinks, and therefore good opportunities for rewarded Placements offering __currency__ in exchange for watching an ad, or __Promos__ for currency packs. 

### Create Products and Promos based on player archetypes 
#### Who plays your game? 
Now that you have a strategy for surfacing ads and Promo campaigns, consider the types of players engaged with your game. This helps inform the types of in-app purchases you want to promote. Consider the following example archetypes: 
 
* The "completionist" player desires resources to collect and craft the best items. 
* The "pitstop" player’s most valued resource is time, and therefore wants to speed things up and eliminate waiting. 
* The "conqueror" player enjoys raiding, battling, and competition. They are typically willing to pay for power. 

#### What do they want? 
Understanding your game’s audience helps identify what products they might desire. Remember, you don’t have to worry about matching the right player with the right offer, because the machine learning will do that for you. However, it’s important to account for every play style in your player base when choosing the types of Promos you’ll run. 

For example, using the archetypes listed above, you might end up with a Promo strategy that looks like this: 

| **Player archetypes** | **Products** | **Promos** |
|:---|:---|:---| 
| Completionist | Focus on collectable or crafting items, and unique non-consumables such as vanity items or skins.<br><br><ul><li>Soft currency</li><li>Crafting resources</li><li>Unique skins</li></ul> | <ul><li>100 Gems ($0.99)</li><li>500 Gems ($4.99)</li><li>2000 Gems ($19.99)</li><li>2000 Gem Starter Pack ($9.99 for non-payers only)</li><li>2000 Gem Sale ($14.99 for a limited time only)</li><li>Crafting Pack (500 Gems, 10 Wood, 20 Nails, 1 Hammer, $9.99)</li><li>Crafting Starter Pack (500 Gems, 10 Wood, 20 Nails, 1 Hammer, $4.99 for non-payers only)</li><li>Thor’s Crafting Hammer ($9.99 for a limited time only) |
| Pitstop | Focus on consumable items that speed up ability to progress in the game.<br><br><ul><li>Accelerators</li><li>Energy refills</li><li>XP boosts</li></ul> | <ul><li>Plant Growth Stimulant ($0.99)</li><li>Plant Growth Stimulant x6 ($4.99)</li><li>Plant Growth Stimulant x25 ($19.99)</li><li>Plant Growth Stimulant x25 Starter Pack ($9.99 for non-payers only)</li><li>Plant Growth Stimulant x25 Sale ($14.99 for a limited time only)</li><li>Booster Pack (Double XP Boost, Double Gems Boost, Plant Growth Stimulant x5, Coffee x5, $9.99)</li><li>Booster Starter Pack (Double XP Boost, Double Gems Boost, Plant Growth Stimulant x5, Coffee x5, $4.99 for non-payers only) |
| Conqueror | Focus on items that increase power, or vanity items that distinguish the player from their peers.<br><br><ul><li>Weapons</li><li>Armor</li><li>Consumables | <ul><li>Flame Blade ($4.99)</li><li>Flame Tunic ($4.99)</li><li>Inferno Blade ($9.99)</li><li>Inferno Mail ($9.99)</li><li>Phoenix Blade ($19.99)</li><li>Phoenix Robe ($19.99)</li><li>Phoenix Set (Phoenix Blade and Phoenix Robe, $34.99)</li><li>Phoenix Starter Set (Phoenix Blade and Phoenix Robe, $24.99 for non-payers only)</li><li>Phoenix Set Sale (Phoenix Blade and Phoenix Robe, $29.99 for a limited time only)</li><li>Inferno War Chest (Inferno Blade, Inferno Mail, Stamina Potion x5, Strength Potion x5, $19.99)</li><li>Inferno Starter Pack (Inferno Blade, Inferno Mail, Stamina Potion x5, Strength Potion x5, $9.99 for non-payers only) |

How you choose to organize your Promos is up to you. In this example, the Promos are organized around several campaign types:  
 
* __Evergreen__: Persistent content that is always available at a consistent price point. 
* __Non-payer__: Single-use discounts only available to players who have not spent money in the game. 
* **Limited-time**: Discounted items available to the entire player base, but only between specified dates. 

**Note**: You can configure non-payer and limited-time offers in the final step of the [IAP Promo creation process](https://docs.unity3d.com/2019.1/Documentation/Manual/IAPPromoPromotions.html) (targeting and scheduling). Unity generally discourages including discounted items in Personalized Placement Promos, as it can skew the machine-learning data towards sale items, but non-payer and limited-time offers work well because the model excludes them from consideration when the player is ineligible for those offers.     

For more ideas on how to design effective Promo campaigns, see the [IAP Promo monetization tips](https://unityads.unity3d.com/help/resources/iapPromo). 


[Back to top](#in-this-guide)


### Implement Personalized Placements  
The next section guides you through implementation. You’ll create [__Placements__](https://unityads.unity3d.com/help/monetization/placements) at the surfacing points you identified, then tie your __Promos__ to them. Don’t worry about targeting specific user segments with specific offers. As long as you’ve covered your bases by providing offers that will appeal to different players in different situations, Unity’s data model will determine which offer best resonates with each individual player. 

Unity recommends multiple Personalized Placements in your game, to give the player a consistent experience throughout the game, as opposed to only occasionally receiving optimized content. Benchmarking across the industry suggests that users prefer 1 or 2 impressions per day. When choosing which Promos to associate with each Placement, consider the game event occurring, and what offers might entice players in that situation. 

## Implementing Personalized Placements 
With your monetization strategy set, you’re ready to implement __Personalized Placements__ in your game. 

### Installing Unity Ads
To ensure the latest version of Unity Ads, download it through the Asset store, or through the Unity Package Manager in the Editor. Personalized Placements require version 3.0 of the SDK or higher.

**Important**: You must choose either the Asset or the package. Installing both may lead to build errors.

#### Using the Asset package
[Download](https://assetstore.unity.com/packages/add-ons/services/unity-ads-66123) the latest version of Unity Ads from the Asset store. For information on downloading and installing Asset packages, see [Asset packages documentation](https://docs.unity3d.com/2018.1/Documentation/Manual/AssetPackages.html). 

#### Using Package Manager
Install the latest version of Unity Ads through the [Unity Package Manager](https://docs.unity3d.com/Manual/upm-ui.html), by following these steps:

1. In the Unity Editor, select **Window** > **Package Manager** to open the Package Manager.
2. Select the **Advertisements** package from the list, then select the most recent verified version.
3. Click the **Install** or **Update** button. 

### Implementing Unity Ads 
To implement rewarded or non-rewarded ads in your Unity Project, you must initialize the Unity Monetization SDK, then implement scripts at your surfacing points that access and display content through Placement IDs. For a comprehensive guide, read the [Unity Ads integration](https://unityads.unity3d.com/help/unity/integration-guide-unity#integration-for-personalized-placements) documentation. 

Unity also recommends reviewing the [rewarded ads best practices](https://unityads.unity3d.com/help/resources/best-practices) guide as part of your implementation strategy.  

#### Using mediation 
If you use ads __mediation__, the integration process for Unity Ads differs as dictated by your mediation partner. You can find integration guides and SDK adapters for the following widely-used mediation partners below:
 
* [MoPub](https://developers.mopub.com/docs/mediation/networks/unityads/) 
* [AdMob](https://developers.google.com/admob/unity/mediation/unity) 

For more details, see documentation on [Unity Ads mediation](https://unityads.unity3d.com/help/resources/mediation). If you have questions regarding compatibility with other mediators, please contact your Unity representative.

### Implementing in-app purchasing 
[Unity IAP](https://docs.unity3d.com/2019.1/Documentation/Manual/UnityIAP.html) provides the most streamlined integration with Personalized Placements. However, you may also take advantage of the feature if you use a custom purchasing integration, by implementing a __purchasing adapter__. 

#### Using Unity IAP 
Always use the most current [Unity IAP Asset package](https://assetstore.unity.com/packages/add-ons/services/billing/unity-iap-68207). The IAP Promo feature requires version 1.20 or higher. For detailed setup information, see documentation on configuring [Unity IAP](https://docs.unity3d.com/2019.1/Documentation/Manual/UnityIAP.html). If you’re interested in the simplest implementation, Unity recommends taking advantage of the [Codeless IAP](https://docs.unity3d.com/2019.1/Documentation/Manual/UnityIAPCodelessIAP.html) feature.  

**Important**: Your game must initialize the Unity IAP SDK before initializing the Unity Monetization SDK for IAP Promo to work.  

#### Using a purchasing adapter 
If you use a custom IAP solution, see documentation on [Custom purchase integration](https://unityads.unity3d.com/help/unity/purchasing-integration-unity) for guidelines on implementing a __purchasing adapter__. This adapter is required for Unity to hook into the necessary machine learning data.

#### Using mediation
If you implement Unity Ads through a third party mediator, please [contact](mailto:unityads-support@unity3d.com) Unity for additional assistance. 

### Implementing Standard Events 
[__Standard Events__](https://docs.unity3d.com/2019.1/Documentation/Manual/UnityAnalyticsStandardEvents.html) track user experience and player behavior across your game. Implement a subset of game economy events so that Unity’s machine learning engine can optimize your Placement content. Game economy events help the __Personalized Placements__ data model form a complete picture of each player’s preferences and actions in your game, then determine what actions to take accordingly.  

#### Logging acquire and spend events  
The following events help train __Personalized Placements__ to know when it’s best to show a __Promo__, and which Promos to show.  

Call the ```ItemAcquired``` event when players acquire a __resource__ in-game. 

```public static AnalyticsResult ItemAcquired (AcquisitionType currencyType, string transactionContext, float amount, string itemId, float balance, string itemType = null, string level = null, string transactionId = null, IDictionary<string, object> eventData = null)```      

Call the ```ItemSpent``` event when players consume a __resource__ in-game. 

```public static AnalyticsResult ItemSpent (AcquisitionType currencyType, string transactionContext, float amount, string itemId, float balance, string itemType = null, string level = null, string transactionId = null, IDictionary<string, object> eventData = null)```     
 
| **Parameter** | **Data type** | **Description** | **Examples** |
|:---|:---|:---|:---| 
| ```currencyType``` | ```AcquisitionType``` | (Required) The ```AcquisitionType``` can be either:<br><br><ul><li>```AcquisitionType.Premium``` indicates the item was purchased with real currency.</li><li>```AcquisitionType.Soft``` indicates the item was acquired with virtual currency or resources.</li></ul> | <ul><li>```AcquisitionType.Premium```</li><li>```AcquisitionType.Soft``` |
| ```transactionContext```| string | (Required) The context through which the item was spent or acquired. | <ul><li>```"IAP Store"```</li><li>```"Shop"```</li><li>```"Crafting"```</li></ul> |
| ```amount``` | float | (Required) The unit quantity of the spent or acquired item. | <ul><li>```1```</li><li>```200```</li><li>```5000```</li></ul> |
| ```itemId``` | string | (Required) A name or unique identifier for the spent or acquired item. | <ul><li>```"Mana Potion"```</li><li>```"Hay Bales"```</li><li>```"Tokens"```</li></ul> |
| ```balance``` | float | (Optional) The player’s new (post-transaction) quantity of the spent or acquired item. | <ul><li>```10```</li><li>```50```</li><li>```120```</li></ul> |
| ```itemType``` | string | (Optional) The category of the spent or acquired item. Unity recommends using one of the following categories for proper data modeling:<br><br><ul><li>```"Currency"```</li><li>```"Resource"```</li><li>```"Item"```</li><li>```"Other"``` | <ul><li>```"Currency"```</li><li>```"Resource"```</li><li>```"Item"``` |
| ```level```| string | (Optional) The name or identifier of the player’s progression level when the item was spent or acquired. This value is expressed differently depending on the game (for example, as a numerical level, as a title, or as progress on a map). | A game with traditional player levels:<br><br><ul><li>```"13"```</li><li>```"72"```</li></ul><br> A game that gauges progression with titles:<br><br><ul><li>```"Novice"```</li><li>```"Grand Champion"```</li></ul><br>A game without player levels, that gauges progression through advancing to levels or maps:<br><br><ul><li>```"Pirate Bay"```</li><li>```"Elysian Fields"```</li></ul> |
| ```transactionId``` | string | (Optional) A unique identifier for the specific transaction that occurred. You can use this to group multiple events into a single transaction.<br><br>**Note**: If the acquisition type is premium (meaning the player purchased the commodity with real money), Unity recommends matching the transaction ID logged at the point of purchase with the one sent for ItemAcquired or ItemSpent, so the data model can easily associate the two as part of a single transaction. If you use Unity IAP, the SDK automatically logs the transaction ID, currency code, and amount for each purchase. | <ui><li>```"00001"```</li><li>```"12345"```</li></ui> |
| ```eventData``` | ```IDictionary``` | (Optional) A dictionary of custom parameters. |  |

Consider the following use cases: 

| **Use case** | **Event(s)** | **Example** |
|:---|:---|:---| 
| The player acquires resources through the course of gameplay. | Acquire | A player loots a potion off a defeated enemy:<br><br>```Analytics.ItemAcquired (AcquisitionType.Soft, "PvE Loot", 1, "Health Potion", 5, "Item", "Pirate Bay", "00001");``` |
| The player acquires multiple items bundled through the course of gameplay. | Acquire for each item, sharing the same transaction ID. | A player receives a potion and silver pieces upon completing a quest:<br><br>```Analytics.ItemAcquired (AcquisitionType.Soft, "PC Quest", 1, "Health Potion", 6, "Item", "Pirate Bay", "00002");```<br><br>```Analytics.ItemAcquired (AcquisitionType.Soft, "PC Quest", 50, "Silver", 200, "Currency", "Pirate Bay", "00002");``` |
| The player acquires resources through an in-app purchase. | Acquire (in the purchase handler). | A player purchases a premium currency pack:<br><br>```Analytics.ItemAcquired (AcquisitionType.Premium, "Gold Vendor", 300, "Gold Coin", 300, "Currency", "Pirate Bay", "00003");``` |
| The player acquires multiple items bundled through an in-app purchase. | Acquire for each item (in the purchase handler), sharing the same transaction ID. | A player spends real money to purchase an armor bundle:<br><br>```Analytics.ItemAcquired (AcquisitionType.Premium, "Castle Armory", 1, "Warlord Breastplate", 1, "Item", "75", "00004");```<br><br>```Analytics.ItemAcquired (AcquisitionType.Premium, "Castle Armory", 1, "Warlord Helmet", 1, "Item", "75", "00004");```<br><br>```Analytics.ItemAcquired (AcquisitionType.Premium, "Castle Armory", 1, "Warlord Boots", 1, "Item", "75", "00004");``` |
| The player consumes resources through the course of gameplay. | Spend | A player uses a potion in battle:<br><br>```Analytics.ItemSpent (AcquisitionType.Soft, "Arena Combat", 1, "Health Potion", 5, "Item", "42", "00005");``` |
| The player consumes a resource to acquire another resource. | Spend and acquire, sharing the same transaction ID. | A player spends silver pieces to acquire crafting resources:<br><br>```Analytics.ItemSpent (AcquisitionType.Soft, "Bazaar Trading Post", 50, "Silver", 150, "Currency", "25", "00006");```<br><br>```Analytics.ItemAcquired (AcquisitionType.Soft, "Bazaar Trading Post", 25, "Arrowhead", 25, "Resource", "25", "00006",);``` |
| The player spends premium currency to acquire a virtual good. | Spend and acquire, sharing the same transaction ID. | A player purchases a weapon with premium currency:<br><br>```Analytics.ItemSpent (AcquisitionType.Premium, "Arena Store", 300, "Gold Coin", 0, "Currency", "Grand Champion", "00007");```<br><br>```Analytics.ItemAcquired (AcquisitionType.Soft, "Arena Store", 1, "Vorpal Blade", 1, "Item", "Grand Champion", "00007",);``` |
| The player consumes multiple resources to acquire a virtual good. | Spend for each resource spent, and acquired. | A player gives the blacksmith currency and materials to make them a weapon:<br><br>```Analytics.ItemSpent (AcquisitionType.Soft, "Royal Blacksmith", 100, "Silver", 50, "Currency", "Royal Castle", "00008");```<br><br>```Analytics.ItemSpent (AcquisitionType.Soft, "Royal Blacksmith", 1, "Iron Ore", 0, "Resource", "Royal Castle", "00008");```<br><br>```Analytics.ItemSpent (AcquisitionType.Soft, "Royal Blacksmith", 1, "Stinging Blade Mold", 0, "Resource", "Royal Castle", "00008");```<br><br>```Analytics.ItemAcquired (AcquisitionType.Soft, "Royal Blacksmith", 1, "Stinging Blade", 1, "Item", "Royal Castle", "00008",);``` |

**Note**: Make sure you implement these events anywhere inventory transactions occur, including in your [callback handler for rewarded ads](https://unityads.unity3d.com/help/unity/integration-guide-unity#implementing-rewarded-ads). 

#### Logging level failure 
Call the ```LevelFail``` event when players fail a level or die in-game. The data model can use this to show a __Promo__ for a __Product__ that will help them pass the level on the next attempt. 

```public static AnalyticsResult LevelFail (string name, IDictionary<string, object> eventData = null)``` 

| **Parameter** | **Data type** | **Description** | **Examples** |
|:---|:---|:---|:---| 
| ```name``` | string | (Required) Either the name of the failed level, or its index. | <ul><li>```"Pirate Bay"```</li><li>```"4"```</li></ul> |
| ```eventData``` | ```IDictionary``` | (Optional) A dictionary of custom parameters. |  |

#### Logging level-ups 
Call the ```LevelUp``` event when players progress or increase in power.  

```public static AnalyticsResult LevelUp (string name, IDictionary<string, object> eventData = null)``` 

| **Parameter** | **Data type** | **Description** | **Examples** |
|:---|:---|:---|:---| 
| ```name``` | string | (Required) The new rank or level name. | <ul><li>```"99"```</li><li>```"Grand Champion"```</li></ul> |
| ```eventData``` | ```IDictionary``` | (Optional) A dictionary of custom parameters. |  |

See the following code sample for an example implementation: 

```
using UnityEngine.Analytics; 

 public class GameEconomyEventManager : Monobehaviour { 

   // Call when a player acquires an item: 
   public void AcquireItem(AcquisitionType currencyType, string transactionContext, float amount, string itemId) { 
     Analytics.ItemAcquired(currencyType, transactionContext, amount, itemId);
     // Add commodity to the player’s inventory. 
   } 

   // Call when a player consumes or sells an item: 
   public void ConsumeItem(AcquisitionType currencyType, string transactionContext, float amount, string itemId) { 
     Analytics.ItemSpent(currencyType, transactionContext, amount, itemId);
     // Deduct commodity from the player’s inventory. 
   } 

   // Call when the player dies or fails a challenge: 
   public void FailMission(string missionName) { 
     Analytics.LevelFail(missionName);
     // Deduct a life. 
     // Respawn the player or display the Game Over menu. 
   } 

   // Call when the player gains a level or similarly upgrades: 
   public void IncreaseLevel(string levelValue) { 
     Analytics.LevelUp(levelValue);
     // Increase the player’s stats. 
     // Unlock new skills. 
   } 
 } 
```

### Configuring Personalized Placements 
[Create Placements](https://unityads.unity3d.com/help/monetization/placements) for your monetization surfacing points (as described in the [pre-integration guide](#identify-surfacing-points-that-will-entice-players-to-enhance-their-experience)), or convert existing ones in your game. To create or convert a Personalized Placement, simply [enable both Ads and IAP Promo content](https://unityads.unity3d.com/help/monetization/placements#placement-settings) in the **Content Settings** menu.  

Unity recommends multiple Personalized Placements in your game, to give the player a consistent experience throughout.  

#### Converting an existing video Placement 
If you already have a live Placement that you wish to convert, simply add IAP Promo offers to your rewarded or non-rewarded video Placement. To do so, navigate to the desired Placement’s settings menu, then select **Content Types** and check **IAP Promo**. Make sure you associate your Promo campaigns with your active Placements. 

#### Activating Placements 
Provide your Unity representative with the [Game ID](https://unityads.unity3d.com/help/resources/dashboard-guide#platform-settings) and Personalized [Placement ID](https://unityads.unity3d.com/help/monetization/placements#placement-settings)(s) you wish to activate in your Project. 

**Important**: Be sure to revisit your [mediation integration](https://unityads.unity3d.com/help/resources/mediation) and update the [Placement ID](https://unityads.unity3d.com/help/monetization/placements#placement-settings)(s) you’re using. 

### Configuring IAP Promos 
The final step is to configure Promos. Begin by [importing the Product Catalog](https://docs.unity3d.com/Manual/IAPPromoProducts.html#ExportCatalog) you created when [implementing IAP](#implementing-in-app-purchasing) to the [Operate dashboard](https://operate.dashboard.unity3d.com). Each **Product** requires an associated [creative](https://docs.unity3d.com/Manual/IAPPromoProducts.html#ConfigureCreatives) in order to be included with Promos. 

Next, [follow the Promo configuration wizard](https://docs.unity3d.com/2019.1/Documentation/Manual/IAPPromoPromotions.html) for each __Promo__ you wish to include in your __Personalized Placements__. The setup consists of the following steps: 
 
* Name the __Promo__. 
* Select __Products__ to include in the Promo. 
* Select the __Personalized Placements__ through which to promote the Promo. 

#### Testing Promos 
To verify that your __Placements__ are configured to receive __Promo__ content as well as ads, follow the [testing steps](https://unityads.unity3d.com/help/unity/integration-guide-unity#testing) detailed in the ads integration guide. If the Placement is configured properly, you will see a custom test ad indicating that Promos are enabled. 

[Back to top](#in-this-guide)

## Scaling to maximize value 
As every game is unique, Unity strives to ensure that you’re comfortable with the performance of __Personalized Placements__ in your game before optimizing the experience of your entire player base. This rollout consists of two phases: [observation](#what-to-expect-in-the-observation-phase) and [scaling](#what-to-expect-in-the-scaling-phase). 

### LTV reporting 
When your __Personalized Placements__ are live, Unity monitors phase one performance and enables an **LTV Reporting** tab on the Operate dashboard when statistically significant data is available. The report will appear on the left navigation bar of your Organization-level menu.   

This report lets you view how Personalized Placements impact your revenue and retention. It includes analytics for __eCPM__ lift, revenue lift, and average revenue per daily active user (__ARPDAU__).

![LTV reporting data in the Developer Dashboard.](https://github.com/Applifier/unity-ads/wiki/unity/LTVreporting.png)

**Note**: During the beta period, the LTV reporting period defaults to performance over the past 30 days, which allows for statistically significant results.  

### What to expect in the observation phase  
* Unity randomly assigns half of your users to an exposed group, while the other half constitutes a control group. The exposed users will experience content optimization, while the control group will not, to clearly demonstrate the difference in performance. 
* As Unity collects data on the preferences of every user in the Unity network (even those who have just entered your game), you will generally see an immediate impact to your game.  
* The observation phase typically lasts about a month, to generate statistically significant results. During this period, you will likely see a revenue impact within the first week of __Placement__ conversion. However, to ensure solid data-driven decisions, Unity refrains from scaling optimized content to all users until the significance of that impact is clear. 

 **Note**: The number of active __Personalized Placements__, size of your game, and complexity of its economy will heavily influence the actual length of the observation period. Unity recommends personalizing as many of your Placements as possible to improve the data sampling. 

### What to expect in the scaling phase  
* Once you’ve accrued sufficient data, Unity adjusts the distribution of users to 90% exposed and 10% control. This allows Unity to maximize your revenue and still demonstrate the effect of optimization on your users. 
* After this change, your revenue lift will be projected by normalizing the data of both groups, so Unity can compare the results from two differently-sized experiment populations correctly.  

During the beta, your account manager will work closely with you to handle the transition between phases. Your dashboards will change automatically, adjusting to the new optimization settings. 

**Note**: If you use ads [mediation](https://unityads.unity3d.com/help/resources/mediation), Unity is working to allow your mediation platform (e.g. Admob and Mopub) to correctly utilize the additional revenue you receive from our optimization in their autoranking of your meditation waterfall. This will be available in the near future, and allow you to correctly rank Unity against other monetization partners automatically. 


[Back to top](#in-this-guide)