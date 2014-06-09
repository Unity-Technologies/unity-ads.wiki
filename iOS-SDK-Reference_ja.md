### SDKリファレンス
#### Unity Ads SDKメソッドリファレンス
 UnityAdsクラスの全公式メソッドは下記に記述されています。

#### + (id)sharedInstance;
##### パラメーター
None

##### 戻り値
 UnityAds sharedInstance

このメソッドは、初期化が完了した後に共有したUnityAdsインスタンスを取り込むために使用されます。例：

#### - (void)startWithGameId:(NSString *)gameId;
##### パラメーター
ApplifierゲームID

##### 戻り値
None

このメソッドはあなたのゲームのUnityAdsライブラリを初期化するために使用されます。ApplifierゲームIDは'Publisher'>'Games'部門の [Unity Ads管理パネル][1]を通して利用することができます。

（[下記に表示される]viewcontrollerも取ってstartWithGameIdを使う代わりに）このメソッドを使う場合、Unity Adsを表示する前に忘れずに `setViewController method`を呼び出してください。

#### - (void)startWithGameId:(NSString *)gameId andWithViewController:(UIVIew *)viewController
##### パラメーター
Unity Ads自体が提供するApplifierゲームIDやビューコントローラー

##### 戻り値
None

このメソッドはあなたのゲームのUnityAdsライブラリを初期化するために使用されます。ApplifierゲームIDは'Publisher'>'Games'部門の[Unity Ads管理パネル][1]を通して利用することができます。

#### - (BOOL)canShow;
##### パラメーター
None

##### 戻り値
Unity Adsがこのデバイスでサポートされる場合のブール決定され、キャンペーンがロードされ利用開始できます。つまりUnity Adsが開きます。

このメソッドは、Unity Ads SDKがサーバーからキャンペーンをロードすることができ、ユーザーが利用できる広告があれば、YESを返します。

#### - (BOOL)canShowAds;
##### パラメーター
None

##### 戻り値
 Unity Ads がこのデバイスでサポートされる場合、ブール決定され、キャンペーンがロードされ利用開始できます。つまりUnity Adsが開きます。

このメソッドは、Unity Ads SDKがサーバーからキャンペーンをロードすることができ、ユーザーが利用できる広告があれば、YESを返します。

#### - (BOOL)show;
##### パラメーター
None

##### 戻り値
BOOL

Unity Adsを表示Unity Adsが表示できない場合、このメソッドはNOを返します。

#### - (BOOL)hide;
##### パラメーター
None

##### 戻り値
BOOL

Unity Adsを隠す。通常の環境では、Unity Adsが自動的に閉じたときにこれを呼び出す必要はありません。

#### - (void)stopAll;
##### パラメーター
None

##### 戻り値
None

Unity Ads SDKは最も早い再生のためにデバイス上に広告ビデオをキャッシュに格納します。このキャッシュをキャンセルしたい場合は、あらゆる保留中のダウンロードを中止するためにstopAllを呼び出すことができます。

#### - (void)trackInstall
##### パラメーター
None

##### 戻り値
None

CPIキャンペーンの追跡にUnity Ads SDKを使用する場合にだけこのメソッドを使用してください。Unity Adsを通してユーザーを獲得したり、ビデオ広告を表示したりするためにSDKを使用する場合、インストール追跡が自動的に広告リクエストコールを通して対応します。

#### - (void)setViewController:(UIViewController *)viewController showImmediatelyInNewController:(BOOL)applyAds;
##### パラメーター
Unity Adsが追加すべきUIViewController
Unity Adsがこのコントローラーにすぐに提示される場合特定するBOOL

##### 戻り値
None

setViewController方法を使用すれば、Unity Adsを表示するときにベースとして使用すべきUIViewControllerを提供することも、UIViewControllerの存在を異なるものに変更させることもできます。このメソッドを呼び出すとき、showImmediatelyInNewControllerパラメーターをYESに設定することで、同時に Unity Adsを自動的に表示することを選択することができます。すぐに Unity Ads を表示したくない場合は、NOを設定してください。

UnityAdsデリゲートメソッド
全メソッドの解説を下記に掲載します。

#### -unityAdsVideoCompleted:rewardItemKey:skipped:
必須
Yes

Parameters
(NSString *)rewardItemKey
(BOOL)skipped;

Return values
(void)

ビデオがスキップされなずに、ユーザーがUnity Adsでビデオ視聴を終えるときや、オファーで約束された仮想アイテムを与えられるべきときにこのメソッドが呼び出されます。アイテムID(またはキー）やビデオでスキップされた情報はパラメーターとして渡されます。アイテムキーは、報酬アイテムを定義するときに、[Unity Ads管理パネル][1]で定義されます。

異なるキーを使って複数の報酬アイテムを管理するためにご自身のゲームコードにサポートを作ることをお薦めします。そうすれば、[Unity Ads管理パネル][1]にUnity Adsを設定することでオファーされたアイテムを簡単に変更することができます。

#### -unityAdsWillShow:
必須
No

Parameters
(UnityAds *)unityAds

Return values
(void)

このデリゲートメソッドが呼び出されるのは、リクエストされた視聴を返す[[UnityAds sharedInstance] adView]を呼びだす直前です。この時点で、必要であれば、Unity Ads adViewがスクリーンに残る期間ゲームを一時停止するための準備のために必要なステップをすべて行うべきです。

#### -unityAdsWillHide:
必須
No

Parameters
(UnityAds *)unityAds

Return values
(void)

このデリゲートメソッドは、Unity Ads adView が追加されたViewControllerから広告を削除する前にだけ呼び出されます。現時点で、Unity Ads adViewの表示の前に設定されたどの停止状態からでもゲームを再開することができます。

#### -unityAdsVideoStarted:
必須
No

##### パラメーター
(UnityAds *)unityAds

##### 戻り値
(void)

このデリゲートメソッドは、ユーザーが Unity Adsを使用してビデオを見始めたときに呼び出されます。

#### -unityAdsFetchCompleted:
必須
No

#####パラメーター
(UnityAds *)unityAds

##### 戻り値
(void)

このデリゲートメソッドは、Unity AdsがUnity Adsサーバーからキャンペーンを無事に受け取り、そこにユーザーに見せる広告があった場合に呼び出されます。この後、-canShowはYESを返します。しかし、リフレッシュすべきことがある場合、-refreshが再びこれを呼び出す可能性があるので注意してください。

#### (BOOL)setZone:(NSString *)zoneId (BOOL)setZone:(NSString *)zoneId withRewardItem:(NSString *)rewardItemKey

##### パラメーター
`zoneId`は、Ad-placementを定義するときに、[Unity Ads管理パネル][1]で定義されます。
 Ad-placementは、報酬アイテムを定義するときに、[Unity Ads管理パネル][1]で定義されます。

##### 戻り値
BOOL

ゲーム開発者がゲーム内で表示する広告について複数の異なるオプションを選択することが可能になります。典型的な例では、報酬型の広告（ビデオを見れば100コインをゲットできる）と非報酬型の広告両方を表示するゲームがあります。

この機能により広告ごとに、異なる設定をすることができます。通常、報酬型の広告はスキップできでも、非報酬型の広告はできません。

[1]: http://my.applifier.com
