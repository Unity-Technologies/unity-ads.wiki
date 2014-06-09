### SDK Reference
#### Unity Ads SDK Method Reference
All the public methods of the UnityAds class are described below.

#### + (id)sharedInstance;
##### Parameters
None

##### Return values
The UnityAds sharedInstance

This method can be used to retrieve the shared UnityAds instance, after initialization has been completed. Example:

#### - (void)startWithGameId:(NSString *)gameId;
##### Parameters
Your Unity Ads gameId

##### Return values
None

This method is used to initialize the UnityAds library for your game. The Unity Ads gameId is available via the [Unity Ads Admin Panel][1], under the section “Publisher” > “Games”.

If you use this method (instead of using startWithGameId that also takes the viewcontroller [shown below]), you must remember to call the `setViewController method` before showing Unity Ads.

#### - (void)startWithGameId:(NSString *)gameId andWithViewController:(UIVIew *)viewController
##### Parameters
Your Unity Ads gameId and the view controller that Unity Ads should use to present itself with.

##### Return values
None

This method is used to initialize the UnityAds library for your game. The Unity Ads gameId is available via the [Unity Ads Admin Panel][1], under the section “Publisher” > “Games”.

#### - (BOOL)canShow;
##### Parameters
None

##### Return values
BOOL determining if Unity Ads is supported in this device, campaigns have been loaded and are available, i.e. Unity Ads can be opened.

This method returns YES if the Unity Ads SDK has been able to load campaigns from the server and there are ads available to the user.

#### - (BOOL)canShowAds;
##### Parameters
None

##### Return values
BOOL determining if Unity Ads is supported in this device, campaigns have been loaded and are available, i.e. Unity Ads can be opened.

This method returns YES if the Unity Ads SDK has been able to load campaigns from the server and there are ads available to the user.

#### - (BOOL)show;
##### Parameters
None

##### Return values
BOOL

Shows Unity Ads. If Unity Ads cannot be shown, this metohd returns NO.

#### - (BOOL)hide;
##### Parameters
None

##### Return values
BOOL

Hides Unity Ads. In normal circumstances, you do not need to call this as Unity Ads closes itself automatically.

#### - (void)stopAll;
##### Parameters
None

##### Return values
None

The Unity Ads SDK caches ad videos on the device for faster playback. If you want to cancel this cacheing, you can call stopAll to remove any pending downloads.

#### - (void)trackInstall
##### Parameters
None

##### Return values
None

This method should only be used if you are using the Unity Ads SDK only for tracking CPI-campaigns. If you are acquiring users via Unity Ads, and are also using the SDK for showing video ads, the install tracking is automatically handled via the ad request calls.

#### - (void)setViewController:(UIViewController *)viewController showImmediatelyInNewController:(BOOL)applyAds;
##### Parameters
UIViewController that Unity Ads should be added to
BOOL specifying if Unity Ads should then immediately present in this controller

##### Return values
None

You can use the setViewController method to either provide the UIViewController that should be used as the base when showing Unity Ads, or change the existing UIViewController to a different one. When calling this method, you can choose to automatically show Unity Ads as well, by setting the showImmediatelyInNewController parameter to YES. If you do not wish to show Unity Ads immediately, set it to NO.

UnityAds delegate methods
All the delegate methods are described below.

#### -unityAdsVideoCompleted:rewardItemKey:skipped:
##### Mandatory
Yes

##### Parameters
(NSString *)rewardItemKey
(BOOL)skipped;

##### Return values
(void)

This method is called when an user completes a video view with Unity Ads, and should be awarded the virtual item promised in the offer, if the video was not skipped. The item ID (or key) and video skipped info are passed as parameters. The item key is defined in the [Unity Ads Admin Panel][1] when defining a reward item.

It is recommended that you create support in your game code for multiple reward items by using different keys, so you can easily change the offered item by configuring Unity Ads settings in the [Unity Ads Admin Panel][1] site.

#### -unityAdsWillShow:
##### Mandatory
No

##### Parameters
(UnityAds *)unityAds

##### Return values
(void)

This delegate method is called just before a call to [[UnityAds sharedInstance] adView] returns the requested view. At this point, if required, you should do any necessary steps to prepare your game to be paused for the duration that the Unity Ads adView remains on the screen.

#### -unityAdsWillHide:
##### Mandatory
No

##### Parameters
(UnityAds *)unityAds

##### Return values
(void)

This delegate method is called just before the Unity Ads adView removes it from the ViewController that it has been added to. At this point you should resume your game from any possible pause states it has been set to prior to showing the Unity Ads adView.

#### -unityAdsVideoStarted:
##### Mandatory
No

##### Parameters
(UnityAds *)unityAds

#### Return values
(void)

This delegate method is called when the user has started watching a video using Unity Ads.

#### -unityAdsFetchCompleted:
##### Mandatory
No

##### Parameters
(UnityAds *)unityAds

##### Return values
(void)

This delegate method is called when Unity Ads has successfully received campaigns from the Unity Ads server, and there are ads to show to this user. After this, -canShow should return YES. Note, however, that -refresh will call this again if there is something to refresh.

#### (BOOL)setZone:(NSString *)zoneId (BOOL)setZone:(NSString *)zoneId withRewardItem:(NSString *)rewardItemKey

##### Parameters
The `zoneId` is defined in the [Unity Ads Admin Panel][1] when defining an Ad-placement.
The `rewardItemKey` is defined in the [Unity Ads Admin Panel][1] when defining a reward item.

##### Return values
BOOL

Allows game developers to have multiple different options for ads they show on their game. Typical example would be a game that shows both: incentivized (watch video get 100 coins) and non-incentivized ads.

This functionality allows different configurations for different ads. Usually ad skipping is disabled for incentivized ads and enabled for non-incentivized ads.

[1]: http://my.applifier.com