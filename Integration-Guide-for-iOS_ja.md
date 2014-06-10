Unity Adsは、ユーザーに他ゲームの予告編映像を表示できるマネタイゼーションツールです。ユーザーは視聴する度に通貨を稼ぐことができ、バーチャルアイテムで報酬を得ます。ユーザーをUnity Adsでマネタイズするには、製品をゲームに組み込む必要があります。本ドキュメントではその手順をご案内します。

Unity Adsの組み込み作業には以下の手順が含まれます：

- iOS向けゲームにUnity Adsを組み込む
- [Applifier管理パネル][2]にUnity Adsを設定する

### iOS向けゲームにUnity Adsを組み込む

> ##### 注意：>注意：まだお済みでない場合は、[こちら][1]をクリックしてUnity Ads iOS SDKをダウンロードします。

 iOS向けゲームにUnity Adsを組み込む手順は、とても簡単で難解なインテグレーションを必要としません。アプリにUnity Adsを使用する方法の概要は下記の通りです：

- プロジェクトに対し``UnityAds.framework``を（ドラッグ及びドロップすること）が重要で、`ios/build/Release-iphoneos`でフレームワークを見つけることができます 
- プロジェクトへの`Import UnityAds.bundle`で、`ios/build/Release-iphoneos`でバンドルを見つけることができます
- 取得したゲームIDでSDKを初期化
- ユーザーが利用可能なキャンペーンがあるか確認
- Unity Adsをユーザーに表示
- ユーザーがオファーに反応すると、Unity Adsはユーザーに映像を表示します
- ユーザーが映像を視聴し終わったら、報酬としてアイテムを付与

> 注意： 
プロジェクトをコンパイルするには、``StoreKit.framework``も含める必要がございます。 
iOS 6を対象とする場合、`AdSupport.framework`も同様にプロジェクトへドラッグ＆ドロップする必要があります。
>

実際のコードレベルでのインテグレーションに関しては下部に説明があります。製品の組み込みに問題がございましたら、support@applifier.zendesk.com にメールを送信しサポートチケットをご利用下さい。


#### アプリデリゲートでUnityAdsを初期化
次のステップでは、アプリのデリゲートにUnityAds classを追加します。まず初めに、必要な下記のヘッダーを加えて下さい：

```objective-c
#import <UnityAds/UnityAds.h>
```

次に、`-application:didFinishLaunchingWithOptions:-method`、ApplifierゲームIDとroot view controllerを通してUnity Adsの初期化コードを追加します。`

```objective-c
// テストモード：製品アプリには使用しないでください
[[UnityAds sharedInstance] setDebugMode:YES];
[[UnityAds sharedInstance] setTestMode:YES];

// Unity Adsを初期化
[[UnityAds sharedInstance] startWithGameId:"YOUR_GAME_ID_HERE" andViewController:myViewController];
```

> 
> 注意：上記のYOUR_GAME_ID_HERE 部分を、取得したUnity AdsゲームIDに置き換えて下さい。 
>Publisher > Games内の[Applifier管理パネル][2]で確認することができます。
> 

なんらかの理由により、初期化したときにUnity Adsの view controllerをパスできない場合は、``startWithGameId``を呼び出すだけでview controllerを使わずにUnity Adsを始めることができます。 

例：

```objective-c
[[UnityAds sharedInstance] startWithGameId:"YOUR_GAME_ID_HERE"];
```

次に、Unity Adsを使う前に``setViewController``メソッドを通してview controllerをわたす必要があります：

```objective-c
- (void)setViewController:(UIViewController *)viewController showImmediatelyInNewController:(BOOL)applyAds;
```
例：

```objective-c
[[UnityAds sharedInstance] startWithGameId:16];

// その他の初期化コード
// ...

// view controllerを追加
[[UnityAds sharedInstance] setViewController:myViewController showImmediatelyInNewController:NO];
```

####　デリゲートとしてViewControllerを設定
ViewControllerはUnityAds のデリゲートとして動作することが必要です。まず、デリゲートとしてViewControllerを登録しなければなりません：

```objective-c
[[UnityAds sharedInstance] setDelegate:self];
```

デリゲートは少なくとも以下の方法で実装されなければなりません：

```objective-c
- (void)unityAdsVideoCompleted:(UnityAds *)unityAds rewardItemKey:(NSString *)rewardItemKey skipped:(BOOL)skipped
```

このデリゲートメソッドはユーザーがUnity Adsでビデオを見るのを終えたときに呼び出されます。そして`skipped`が`false`の場合の報酬として提供される仮想アイテムをもらうことができます。

デリゲートメソッドの全リストは、ドキュメント[Unity Ads iOS SDK リファレンス](./iOS-SDK-Reference)でご覧になれます。

#### Unity Adsでビデオ広告を表示
 Unity Ads SDKを初期化したときにUnity AdsデリゲートとしてViewControllerが追加されるので、ご自身のアプリケーションで広告を見ることができます。ですが、広告を表示する前に、現在のユーザーに利用可能な広告であるかどうかを常にチェックしなければなりません。`UnityAds class`の`canShowAds`メソッドを使ってこれを行うことができます。

```objective-c
if ([[UnityAds sharedInstance] canShowAds])
{
    // ゲームのユーザーインターフェースのどこかでオファーを表示
}
```

ユーザーためのインベントリがあることをチェックしたら、無料アイテムの広告ボタンを表示するようなオファーをユーザーに見せることができます。この部分は、ユーザーの履歴に最もマッチするようご自身で設計することが必要になります。ユーザーがオファーエレメントを相互作用するとき、`show method`を呼び出すことでUnity Adsのオファースクリーンを起動することができます：

```objective-c
[[UnityAds sharedInstance] show]
```

広告ビューが閉じられたとき、ViewControllerから自動的に広告が取り除かれます。コードから広告ビューを閉じる必要がある場合、`hide method`を呼び出すことができます：

```objective-c
[[UnityAds sharedInstance] hide]
```

#### Unity Ads オファースクリーンの無効化
Unity Adsにオファースクリーンをスキップさせ、すぐに広告表示を始めたい場合は、`show method`に以下のパラメーターを加えることができます。

```objective-c
[[UnityAds sharedInstance] show:@{kUnityAdsOptionNoOfferscreenKey:@true}];
```
このデフォルト値は `false`ですが、今後は`true`になります。

>オファースクリーンの無効化は、稼ぎを増やすことができるので大いに推奨します。

#### Unity Adsビデオオリエンテーションをアンロック
Unity Adsにデバイスの現在のオリエンテーションに従ったビデオを交代させるには、`show method`に以下のパラメーターを加えます。

```objective-c
[[UnityAds sharedInstance] show:@{kUnityAdsOptionVideoUsesDeviceOrientation:@true}];
```
このデフォルト値は `false`です。

#### トレイラーのサウンドをデフォルトでミュートにする
Unity Adsにビデオサウンドをデフォルトでミュートにさせたい場合は、`show method`に以下のパラメーターを加えます。

```objective-c
[[UnityAds sharedInstance] show:@{kUnityAdsOptionMuteVideoSounds:@true}];
```
このデフォルト値は `false`です。


#### Unity Adsのアニメーション使用を防止
オファースクリーンなしで組み込みをするには、異なるスクリーン間でのアニメーションを無効化することもお薦めします。これは`show method`に以下のオプションを加えることでできます。

```objective-c
[[UnityAds sharedInstance] show:@{kUnityAdsOptionOpenAnimatedKey:@false}];
```
このデフォルト値は `true`です。

#### Unity AdsのプレイヤーSIDのシグナル伝達
ゲームは、ビデオ再生が終了するときに後で返されるUnity Adsへのオファー又はユーザーID(オファーやユーザーを独自に特定する文字列）をわたすことができます。`show method`では以下のことができます。

```objective-c
[[UnityAds sharedInstance] show:@{kUnityAdsOptionGamerSIDKey:@"offer_1234"}];
```
>このSIDもUnity Adsサーバーに送られます。

#### ユーザーへの報酬付与
一旦ユーザーがビデオ広告を終了すれば、Unity Ads SDKは`-unityAdsVideoCompleted:rewardItemKey:skipped: delegate method`を呼び出します。この時点で、約束された仮想アイテムをユーザーに与えられるでしょう。デリゲート方法は、パラメーターとして報酬アイテムのアイテムキーを渡します。アイテムキーについては「アイテムキーについて」の項目を参照してください。

> `unityAdsVideoCompleted:rewardItemKey:skipped:`には、ユーザーがビデオをスキップしたかどうかを示すブーリアンがあります。ビデオをスキップしたユーザーには報奨を与えるべきではありませんが、それは開発者次第です。

>さらなる注意事項：`-unityAdsVideoCompleted:rewardItemKey:skipped: method`を呼び出します 
> Unity Ads adViewが閉じる保証はありませんが、それについては使
> `-unityAdsWillHide: delegate method`を使用してください。

####  アイテムキーに関して
アイテムキーはゲームにおける異なる種類の報酬を区別するために使用します。仮想アイテムの補充はゲームコード内で行われるので、ゲームのアップデートをせずに報酬アイテムを変更する方法が必要です。そのため、Unity Ads SDKはあなたのコードにパスする[Applifier管理パネル][1]のアイテムキーを設定する許可を与えます。できるだけ多くの報酬アイテムをコードに追加することを推奨します。そうすれば、異なるアイテムキーでと報酬アイテムを区別することができます。これにより、コードを変更せずにアイテムを変更することができます。

複数アイテムの例

```objective-c
- (void)unityAdsVideoCompleted:(UnityAds *)unityAds rewardItemKey:(NSString *)rewardItemKey skipped:(BOOL)skipped
{
   NSLog(@"unityAdsVideoCompleted:rewardItemKey:skipped: -- key: %@", rewardItemKey);
   if([rewardItemKey isEqualToString:@"item_armor"]) {
      [self awardUserWithArmor]
   } else if([rewardItemKey isEqualToString:@"gold_50k"]) {
      [self awardUserWithGold50]
   } else if([rewardItemKey isEqualToString:@"gold_100k"]) {
      [self awardUserWithGold100]
   }
}
```

#### 複数の報奨アイテムを使用
> 注意：複数アイテムのサポートはSDK バージョン 1.0.3以上のバージョンで利用できます。

ユーザーに対するよりフレキシブルなインセンティヴを作るために、Unity Ads SDKは[Applifier管理パネル][2]で複数の報酬アイテムを設定することを可能にします。それにより、ランタイムの設定でどの報酬アイテムが使われるかを決めることができます。この特性は便利です。例えば、ゲーム内で無料のブーストを提供し、ユーザーが選択できるブーストを複数利用できるようになります。

それぞれの組み込みに、クライアント側コードで報酬アイテムを選ばない場合に使用される管理パネルでデフォルトの報酬アイテムを定義することが必要です。

 UnityAdsインスタンスの - `(BOOL)setRewardItemKey:(NSString *)rewardItemKey; method`を呼び込むことでユーザーに表示される報酬アイテムを変更することができます。

例：
```objective-c
-(void) showToUser
{

   // ユーザーがゲームのオファーメニューで選んだ報酬 アイテムキーを取得
   NSString* reward = [myGameUI getRewardItemElement];
   // Unity Adsにこの報酬を使用することを伝える
   /* 注意：Unity Ads のユーザーインターフェースはすでにバックグラウンドで初期化されており、この呼び出しによりそれを変更することができます
      新しい報酬アイテムを表示する、及びこれを呼んだあとにすぐにUnity Ads viewを表示する場合、
      少し点滅しているかもしれないので、必ず自分のコードでできる限り早くsetRewardItemKeyを呼ぶこと */
   [[UnityAds sharedInstance] setRewardItemKey:reward];
   //Unity Adsを表示
   [[UnityAds sharedInstance] show];

   /*ユーザーがビデオを視聴し終わったら、 アイテムキーが
       unityAdsVideoCompleted:rewardItemKey:skipped: デリゲートメソッドに渡され
      このメソッドはsetRewardItemKeyメソッドを使って一つ設定されます
      
    */

}
```

`- (NSString *)getCurrentRewardItemKey; method`を使用して現在設定されている報酬アイテムを問い合わせることができます。アイテムキーの `NSArray*`を戻す`- (NSArray *)getRewardItemKeys; method` を使用してすべての利用可能な報酬アイテムについて問い合わせすることができます。- `(NSDictionary *)getRewardItemDetailsWithKey:(NSString *)rewardItemKey; method`を使用してアイテムの詳細`(name, picture)`を問い合わせることができます。 `NSDictionary*`オブジェクトを戻すメソッドには以下の値を持つ2つのキーが含まれます：
```objective-c
Key kUnityAdsRewardItemPictureKey //は値としてピクチャーへのURLが含まれます
Key kUnityAdsRewardItemPictureKey //は値として人が読みやすい名前（例　100コイン！）が含まれます
```
例：
```objective-c
NSArray* items = [[UnityAds sharedInstance] getRewardItemKeys];
for (id itemKey in items) {
  NSDictionary* itemDetails = [[UnityAds] sharedInstance] getRewardItemDetailsWithKey:itemKey];
  NSLog(@"Item %@:Picture:%@, Name:%@",
         itemKey,
         [itemDetails objectForKey:kUnityAdsRewardItemPictureKey]
         [itemDetails objectForKey:kUnityAdsRewardItemNameKey]);
}
```
全報酬アイテムメソッドのリファレンスは[Unity Ads iOS SDK reference](./iOS-SDK-Reference).でご覧になれます。

#### Ad-placementの使用
> 新しい特徴

この機能により[Unity Ads Admin Panel][2]の異なる広告ごとに、異なる設定をすることができます。典型的な例では、インセンティブありの広告（ビデオを見れば100コインをゲットできる）となしの広告、の両方を表示するゲームがあります。通常、インセンティブありの広告はスキップできでも、なしの広告はできません。

二つの新しいメソッドは、SDKがゲーム開発者にゲームで表示する広告について様々な異なるオプションを選べるようにするために追加されました。

```objective-c
- (BOOL)setZone:(NSString *)zoneId {
- (BOOL)setZone:(NSString *)zoneId withRewardItem:(NSString *)rewardItemKey {
```
 `zoneId`は、Ad-placementを定義するときに、[Unity Ads管理パネルPanel][2]で定義されます。
 Ad-placementは、報酬アイテムを定義するときに、[Unity Ads管理パネル][2]で定義されます。

メソッドのリファレンスは[Unity Ads iOS SDKリファレンス](./iOS-SDK-Reference).でもご覧になれます。

####　組み込みをテスト
組み込みをテストするために、テストモードでインパクトを動作することができます。これはsetTestMode：(BOOL)`startWithGameId`を呼ぶ前のUnityAdsクラスのtestModeEnabled メソッドを呼び出して行えます。例：
```objective-c
[[UnityAds sharedInstance] setTestMode:YES]
[[UnityAds sharedInstance] startWithGameId:"YOUR_GAME_ID_HERE" andWithViewController:myViewController];
```
### Applifierの管理パネルにUnity Adsを設定する
 iOSゲームにUnity Adsを設定するには、[Unity Ads管理パネル][2]https://my.applifier.com/にログインしてください。

#### ゲームを追加する
まず、[Unity Ads管理パネル][2]にゲームを登録してください。登録には、あなたのアプリケーションのためにiTunesアプリケーションIDが必要となります。ご自身のゲームのiTunes URL内の、他のところからも見ることができます。例えば、あなたのゲームiTunes URLが以下の場合：

> #### https://itunes.apple.com/us/app/fatcat-rush/id457251993?mt=8

あなたの iTunesアプリケーションIDは：
> #### https://itunes.apple.com/us/app/fatcat-rush/id457251993?mt=8 -> 457251993

ゲームを登録するには、発行元部門の下の[Unity Ads管理パネル][2]の左側にある`Games menu`アイテムをクリックしてください。

`Games menu`で、`Add new application`ボタンをクリックすれば新しいアプリケーションを追加することができます。

ゲームが正しく追加されたら、”全ゲームの概要リスト欄”に表示されます。スクロールダウンして、このゲームの編集ボタンをクリックしてください。これにより、ゲームの組み込み詳細を拡大することができます。本ページでは、`startWithGameId`を呼び出すときに使うことになるApplifierゲームIDを確認することができます。

このページの一番下に、報酬アイテムの組み込み設定に必要な入力についての説明があります。以下をご参照下さい：

- Item name　―このアイテムの表示名はユーザーに表示されます
- Item key ―この特定のアイテムを確認するためのキーはどこでも表示されるわけではなく、コードにのみ使用されます
- Item picture ―この報酬アイテムの写真、62x62 画像。

上記の詳細を入力した後に、設定を保存するために`Save`をクリックしてください。

[1]: https://github.com/Applifier/unity-ads-sdk
[2]: https://my.applifier.com/
