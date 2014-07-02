/*
Title: Install Tracking for iOS (Japan)
*/

iOSネットワークにおいてUnity AdsのCPI（cost-per-install）キャンペーンをご利用いただくには、Applifierによるアプリのインストールを登録するためにインストールトラッキング機能を実行する必要があります。

Applifierはクライアント側とサーバー側のインストールトラッキング、両方に対するレディメイドソリューションを提供しておりますので、お客様に合う方をお選び下さい。AppStoreに送信するアプリのアップデートが必要がないため、サーバー側のインストールトラッキングの利用が推奨されています。

### 使用可能なトラッキングパラメータ
Unity AdsのSDKはインストールトラッキングに利用できる以下のパラメータを追跡します：

- **広告トラッキングID** ―iOS6.0以降のデバイスに対し、Appleの広告トラッキングIDを集め転送し、MD5形式で蓄積します
- **MACアドレス** ―MD5ハッシュ値に変換されたデバイスのMACアドレスも収集します（注意：iOS7以降のmacアドレスはデバイスの特定には使用できないため、広告トラッキングIDのみが使用可能です）

### クライアント側 インストールトラッキング
ユーザーに関するサーバ側のトラッキングデータを集めない場合、インストールトラッキングをゲームと直接統合することが可能です。その実施には、[Applifier 管理パネル][3]から取得できるゲームIDが必要です。ゲームIDはAdvertisers > Campaignsから取得可能です。

インストールトラッキングの統合には、[こちら][4]をクリックしてUnity AdsのiOS SDKをダウンローして下さい。

SDKをダウンロード後、`ios`のディレクトリ内にiOSフレームワーク用のUnity Ads SDKが確認できます。あとは`UnityAds.framework` をXcodeプロジェクトにドラッグ＆ドロップするだけです。

> 注意：プロジェクトをコンパイルさせるには、`StoreKit.framework`も含める必要がございます。iOS 6を対象とする場合、`AdSupport.framework`も同様にドラッグ＆ドロップする必要があります。

次のステップでは、アプリのデリゲートに`UnityAds class`を追加します。まず始めに、必要な下記のヘッダーを加えて下さい：

```objective-c
#import <UnityAds/UnityAds.h>
```
次に、`-application:didFinishLaunchingWithOptions:-method`に、ApplifierゲームIDとroot view controllerを通してUnity Adsの初期化コードを追加します：

```objective-c
[[UnityAds sharedInstance] startWithGameId:YOUR_GAME_ID_HERE andViewController:myViewController];
```

> 注意：上記のYOUR_GAME_ID_HERE 部分を、取得したUnity AdsゲームIDに置き換えて下さい。これはAdvertisers > Campaigns内の[Applifier 管理パネル][3]で確認可能です。

以上で、Unity Adsのインストールトラッキングがゲームに統合されます！

### サーバ側 インストールトラッキング
Applifier はサーバ側のインストールトラッキングも提供しております。[こちらのドキュメント][5]に詳細が記載されております。

他社のインストールアトリビューションサービス（HasOffers等）を使用される場合は、support@applifier.zendesk.com までメールでお問い合わせいただき、サポートされているかをご確認下さい。

[1]: https://github.com/ylechelle/OpenUDID
[2]: http://code.google.com/p/odinmobile/wiki/ODIN1
[3]: http://my.applifier.com
[4]: https://github.com/Applifier/unity-ads-sdk
[5]:Server-to-Server-Install-Tracking-for-iOS
