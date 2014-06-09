Unity AdsでCPIキャンペーンの起動を手伝うために、Applifierは開発者がサーバーからサーバーへの組み込みを通してインストール追跡情報を送ることができるようにします。それにより、広告されたアプリケーションは特にUnity Adsのインストール追跡を含めるためにアップデートする必要がありません。本ドキュメントでは、 iOS ゲーム内でApplifierの新しいインストールを通知するためにサードパーティーインストール追跡サービス、またはご自身のアプリケーションサーバーを組み込む方法を指示します。Androidキャンペーンについては、本ドキュメントを参照ください。

> 注意：サーバーからサーバーへのインストール追跡を使用するには、まずsupport@applifier.zendesk.com までEメールを送り、Applifierに連絡してください。

Unity Adsで外部のインストール追跡を実施するための2つの主な方法：

- **Winner-only Transmission** ―Unity Adsからのインストールのみが折り返し報告されます。属性が通常サードパーティインストール追跡サービスによって実行されます
- **Blanket Transmission** ―新しいインストールはUnity Adsに報告され、Unity AdsはどのインストールがUnity Adsのキャンペーンに起因するかを決定します

### Winner only Transmissionインストール追跡の解説
*HasOffers*や*Kochava*、*Ad-X*、*MdotM*など外部のモバイルインストール追跡サービスをすでにお使いの場合、**Winner-only Transmission**はあなた好みのインストール追跡方法です。インストール追跡サービスが視聴（またはクリック）をあなたに通知するために、Unity Adsで追跡URLを簡単に設定することができます。その後、インストール変換についてUnity Adsに通知するためにインストール追跡サービスでUnity AdsポストバックURLを設定できます。

Winner-only Transmission方法を正しく機能させるために、Unity Adsはインストール追跡サービスのキャンペーンを見たユーザー又はクリックしたユーザー全てに報告しなければなりません。これは追跡URLを通して行われます。キャンペーンのユーザーインタラクションは、**video viewインプレッション** (つまり ビデオを見たことを報告されたユーザー）、又はキャンペーンを見た後スクリーンの終わりのダウロードリンクを**クリック**のどちらもインストール追跡サービスに送信されます。

ユーザーがゲームをインストールし、初めて起動した後、ゲームは新規のインストールについてインストール追跡サービスに通知し、サービスはインストール前に報告された最新のキャンペーンインタラクションに基づく勝つ広告ネットワークを選択します。次に、インストール追跡サービスはインストールを報告するための該当広告ネットワークのポストバック URLを呼び出します。ポストバックコールは、広告ネットワークの終わりに正しいユーザーがインストールしたことを記録するために、適切なユーザー識別コードを含まなければなりません。このプロセスは以下の図に示されています。

Winner only Transmissionの一連ステップの体系図

![Winner only Transmissionの一連ステップの体系図](http://docs-uploads.applifier.com/wp-content/uploads/2013/04/install_tracking.png "A diagramshowing the sequence of steps in Winner only Transmission")

上記に示されているように、Winner only Transmissionには2つの重要な設定パラメーターがあります：*トラッキングURL*及びポストバックURL。

### トラッキングURL
 [Applifier管理パネル][2]が、あなたのキャンペーンについてのカスタムトラッキングURLを定義します。このURLは、キャンペーンに対するユーザー印象（又はクリック）をあなたのインストール追跡サービスに報告します。この情報は、正しい広告ネットワークへの一連のインストールに関連するサービスによって使用され、適切なユーザーの詳細とともにネットワークへのコールバックを作成します。

#### ダイナミックカスタムトラッキングURLトークン
以下の同時に変換されたトークンがトラッキングURLで利用できます：

|トークン|概要|
|-----|-----------|
|`{mac_address_md5}`|大文字からハッシュ化されたWiFiアダプタMD5のMACアドレス、コロンで区別された16進形式の文字列：“XX:XX:XX:XX:XX:XX”。これが現在iOSでの主要識別コードとなります。iOS7からは、主要識別コードは広告に関する識別子になります。|
|`{android_id_md5}` MD5はAndroidデバイスのAndroid IDをハッシュ化しました。これが現在Androidでの主要識別コードとなります。|
|`{ifa_md5}`|大文字形式で IDからハッシュ化された広告MD5 のMACアドレスiOS6識別子： “XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX”|
|`{ifa}`大文字形式で プレーンテキストでの広告対応iOS6識別子：“XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX”|
|`{android_id_md5}`|(Androidのみ)|
|`{telephony_id_md5}`|(Androidのみ)|
|`{ip}`|フォーマットでのユーザーのIP数“123.123.123.123″。これは情報提供のみを目的としているので、インストール追跡でのユーザー識別コードには適していません。|
|`{country_code}`|小文字でのユーザーのISO 3166-1 alpha-2国コード（注意：イギリスと北アイルランドはGB）|
|`{campaign_id}`|Unity AdsキャンペーンID、例 “516b9257365339e0031572bd”|
|`{campaign_name}`|Unity Adsキャンペーン名|
|`{game_id}`|宣伝されたゲームのApplifierゲームID 、例“11004″|

Has OffersトラッキングURLの例：

```
http://hastrk1.com/serve?action=click&publisher_id=XYZ&site_id=XYZ&offer_id=XYZ&mac_address_md5={mac_address_md5}&response_format=json
```
以下のように表示される：

```
http://hastrk1.com/serve?action=click&publisher_id=XYZ&site_id=XYZ&offer_id=XYZ&mac_address_md5=1dbc03e1ffb3f62977849b3c9d79e2c9&response_format=json
```

#### 印象又はクリックへの反応
トラッキングURLは、印象（ユーザーがキャンペーンを見た場合）又はクリック（ユーザーがビデオを見終わった後、スクリーン終わりにダウンロードリンクをクリックした場合）のどちらの場合でも実行されます。トラッキングURLの呼び出しに対して異なる応答が必要です：

1.**API モード(推奨)**追跡サービスはインタラクション（印象又はクリック）を登録し、HTTP 200 OKや短いOKメッセージを返します。
1.**リダイレクトモード**追跡サービスはインタラクション（クリック）を登録し、ユーザーに正しいApp Storeアドレスを送るHTTP 302リダイレクトメッセージを返します。

API モードで、追跡サービスはHTTP 200 OKや短いサクセスメッセージを返します。メッセージはユーザーに表示されます。リダイレクトモードでは、サービスはApp Storeアドレス（又は最終的にはApp Storeにリダイレクトする他のトラッキングURL）を示すLocationヘッダとともにHTTP 302リダイレクトステータスを返します。

ユーザーには表示されていなくても、WebViewでiTunes URLを発見したときに、OSがすぐにストアアプリケーションを起動すると、iOS6 Appsheetはリダイレクトモードで機能しないため、APIモードのご使用を **大いに推奨します**。 

追跡サービスの応答フォーマットはチェックボックスで選択できます。このURLはキャンペーン編集ページでアプリストアにリダイレクトします。

### ポストバックURLリクエスト
変換されたユーザーを報告すること、つまりキャンペーンのインストールは、ポストバックURLを通して行われます。インストールはHTTP GET又はPOST リクエストどちらかと報告されます。どちらの場合もベースURLは同じです：
```
tps://impact.applifier.com/games/GAME_ID/install
```
`GAME_ID`はあなたのApplifierゲームIDです。[Applifier管理パネル][2]にログインしてアプリケーションまでナビゲートし、獲得ユーザーを選択することでこのIDを確認できます。例えば、あなたのゲームIDが123の場合、URLは以下のように読み込まれます：

```
https://impact.applifier.com/games/123/install
```

このIDは現在1000と20000の間の整数になります。ゲームのiTunes IDをApplifierゲームIDに置き換えて使わないように注意してください。

#### 識別キー
次に、ユーザー識別はポストバックURLリクエストに伝えられなければなりません。サポートされた識別キー：

|キー|概要|
|---|-----------|
|`macAddress`|大文字からハッシュ化されたMD5でWiFiアダプタのMACアドレス、コロンで区別化された16進形式の文字列： “AB:CD:EF:98:76:54″。(MD5 (“AB:CD:EF:98:76:54″ = c07d419d9b8cf4f6286a6271aeb1d963) これは**推奨**識別メソッドです。全iOS5インストールにおける必修項目|
|`advertisingTrackingId`|大文字形式で 広告対応iOS6識別子：“XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX”。全iOS6以降のインストールにおける必修項目|
|`advertisingTrackingIdMD5`|大文字形式でIDからハッシュ化された広告MD5 対応iOS6識別子：“XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX”。全iOS6以降のインストールにおける必修項目|
|`androidId`|Android IDのMD5ハッシュ。全Androidのインストールにおける必修項目。|

#### HTTP GETリクエストとポストバック
HTTP GETとしてポストバックリクエストを送りたい場合は、ベースURLと?の後にそれらを付け加え、さらに複数の識別を送信したい場合はkey=valueのペアを別々にしてください。例：

```
https://impact.applifier.com/games/123/install?macAddress=1dbc03e1ffb3f62977849b3c9d79e2c9
```
```
https://impact.applifier.com/games/123/install?macAddress=1dbc03e1ffb3f62977849b3c9d79e2c9&advertisingTrackingIdMD5=8ae8591557253fccdc0f76ca7224cbf2
```
```
https://impact.applifier.com/games/123/install?advertisingTrackingId=921DBFDE-5191-4892-9355-51876EFB29A9
```
#### HTTP POSTリクエストとポストバック
HTTP POSTリクエストを通しての変換を報告するための代替法が、ポストバックコールを実施することであり、ユーザーの識別パラメーターkey=valueのペアにはHTTPリクエストの本文が含まれます。これはインストールを報告する際に好ましい方法ですが、多くのインストール追跡サービスはポストバックURLでHTTP POSTをサポートしていません。

例えば、あなたのゲームIDが`123`の場合、`d41d8cd98f00b204e9800998ecf8427e`のハッシュ化されたAndroidID識別子を用いてユーザーのAndroidIDを使用することになり、POSTリクエストは以下のようになります：
```
POST https://impact.applifier.com/games/123/install HTTP/1.1
Host: impact.applifier.com
Content-length:41

androidId=d41d8cd98f00b204e9800998ecf8427e
```

### ポストバックURL応答フォーマット
Applifier のインストール追跡サーバーからの応答はJSONとして出力します。メッセージが無事に受信されれば、サーバーは*status*フィールドに*ok*の値を返します。またサーバーは そのHTTP応答コードも出力します。

ポストバックが変換を成功させ初期化された場合、つまり課税対象になるインストールがされた場合、応答には`"install":true`のパラメーターが含まれます。もし無効な変換がされた場合、例えば、ユーザーがすでにゲームをインストールしていた、又はlookback windowを通りすぎた場合、応答として`"install":false`が返されます。

もし変換が成功した場合には、ソースゲームIDがsourceGameパラメーターに表示されます。広告主は、一定のソースゲーム、又は彼らが生産するトラフィックの質に基づいた発行元をブロックするためにこのパラメーターを使用することができます。変換が失敗した場合は、sourceGameパラメーターは省略されます。

例：
```
{"install":true,"sourceGame":"11007","responseCode":200,"status":"ok"}
```
 *status*フィールドがない場合は、 *error*の欄にどのようなエラーでも利用することができます。

>注意：ステータスコードは、このポストバックコールが実際にUnity Adsの課税対象のインストールとして記録されたかどうかを示唆しません。ただメッセージが無事受信され、処理されたかどうかのみを示します。変更可能なインスト―ルについては、代わりに"install":trueを使用してください。

### サードパーティインストール追跡サービスについての説明

#### HasOffers
 [HasOffers / MobileAppTracking][3]を通してUnity Adsにキャンペーントラッキングを設定します：

1.HasOffersパネルの利用可能な広告ネットワークリストから Applifierを選びます
1.オファーリストからオファーを選びます。デフォルトのデスティネーションを外します
1.ジェネレートリンクボタンを押します
1.クリップボードにリンクをコピーするにはコピーボタンを押します
1.Unity Ads トラッキングURL欄にリンクを貼付けます
1.ApplifierのポストバックURLにポストバックコールを送ることができます

HasOffersポストバックURLが自動的に設定され、あなたのIDへのリンクが自動的に HasOffersに送信されます。ポストバックコールを送れることが必要なだけです。

> 注意：トラッキングURLを編集するときは、既存のパラメーターを編集又は削除**しないでください**。

次の画像はトラッキングリンクがどのようにHasOffersパネルから生成されるかを表しています：
![](http://docs-uploads.applifier.com/wp-content/uploads/2013/05/select_applifier_ad_network.png)
![](http://docs-uploads.applifier.com/wp-content/uploads/2013/05/configure_offer_and_generate_link.png)

#### Kochava
 [Kochava][4]を通してUnity Adsキャンペーントラッキングを設定するには、次のステップを繰り返してください：

トラッキングURL：

1.Insert `&device_id={ifa_md5}&site_id=1&device_id_hash_method=MD5&device_id_is_hashed=true&device_id_type=idfa&mac_md5={mac_address_md5}` after yourtracking URL without the device identification, for example: 			
```
http://control.kochava.com/v1/cpi/click?campaign_id=YOUR_KOCHAVA_CAMPAIGN_ID&network_id=KOCHAVA_NETWORK_ID&creative_id=1&device_id={ifa_md5}&site_id=1&device_id_hash_method=MD5&device_id_is_hashed=true&device_id_type=idfa&mac_md5={mac_address_md5}
```
カスタムトラッキングURL欄へ。
1.トラッキングURLからのリダイレクションを停止するようKochavaにリクエストします
1.ボックスのチェックを外す：このURLはAppStoreにリダイレクトされます

##### ポストバックURL:
1.彼らのシステムにあなたのApplifier ゲームIDを追加するようKochavaにリクエストします
1.ポストバックコンバージョンの報告で組み込みパートナーのリストからApplifierを選びます

#### Ad-X
 [Ad-X][5]を通してUnity Adsキャンペーントラッキングを設定するには、次のステップを繰り返してください：

トラッキングURL：

1.“NET/” を削除した後、Ad-XトラッキングURLを加えます：`{mac_address_md5}/Applifier?ma={mac_address_md5}`, 例：
```
http://ad-x.co.uk/API/click/abc1234/abc9876/NET/{mac_address_md5}/Applifier?ma={mac_address_md5}&redirect=off
```
そして、カスタムトラッキングURL欄に挿入します。
1.ボックスのチェックを外す：このURLはAppStoreにリダイレクトされます

##### ポストバックURL:
`https://impact.applifier.com/games/GAME_ID/install?macAddress={ma}`を挿入します。GAME_ID は Ad-X 管理パネルのポストバックURLへのApplifierゲームIDです。


#### MdotM
 [MdotM][6]を通してUnity Adsキャンペーントラッキングを設定するには、次のステップを繰り返してください：

トラッキングURL：

1.Applifier チャンネルにトラッキングURLを挿入する、例：`http://ads.mdotm.com/ads/c.php?uc=1234&c=54321ab&utm_source=applifier` を直接カスタムトラッキングURL欄に挿入します。
1.ボックスにチェックを入れる：このURLはAppStoreにリダイレクトされます

##### ポストバックURL:

1.このURLを挿入する：`https://impact.applifier.com/games/GAME_ID/install?advertisingTrackingId={AID}、GAME_ID は MdotM コントロールパネルのポストバックURL欄へのApplifier ゲームIDです。

### ブランケットトランスミッションインストール追跡の説明
サードパーティインストール追跡サービスをまだご利用でない場合は、ブランケットトランスミッションインストール追跡法を勝者のみのトランスミッションの代替法としてご利用できます。これについて、あなたはUnity AdsポストバックURLに新規のインストールを全て報告し、どのインストールが期待に沿うかをUnity Ads に決定させることになります。特に、あなたのアプリケーションを今までインストールしたことがなく、GameAdのキャンペーンビデオを見てインストールし、ビデオの視聴から72時間以内にゲームを起動したユーザーは、キャンペーンの課税対象となるインストールとしてカウントされます。

サーバーからサーバーへのインストール追跡を使用するには、あなたのゲームがMACアドレス、または[iOS 広告 ID][7]アドレスどちらにもご自身のサーバーをすでに送信していなければなりません。システムが新規ユーザーを獲得するときはいつでも、ユーザーの広告IDをあなたのサーバーからApplifierサーバーに送らなければなりません。次にApplifierがあなたのアプリケーションを宣伝している広告を見て、これらとその識別子を比較します。適合が認められれば、ユーザーは Applifierを通してインストールとしてカウントされます。

![](http://docs-uploads.applifier.com/wp-content/uploads/2012/11/ov.png)

### iOS デバイスでのインストール追跡
インストール追跡は、ApplifierサーバーがiOS バージョンに応じてエンドユーザーのデバイスの*MAC address*,又は*広告 ID*を送信することで実施されます：iOS5以前のMACアドレスやiOS6 以降の広告トラッキングID。これらのどちらの識別子もハッシュ化されたApplifier *MD5 *に送信しなければなりません。

> 注意： Appleポリシーのため、廃止予定のUDIDはインストール追跡として使用できません。

URLに送信される情報：
```
https://impact.applifier.com/games/[gameID]/install
```

上記URLで、[gameID]はあなたのゲームIDに置き換える必要があります。[Applifier管理パネル][2]にログインしてアプリケーションまでナビゲートし、獲得ユーザーを選択することでこのIDを確認できます。例えば、あなたのゲームIDが123の場合、URLは以下のように読み込まれます：
```
https://impact.applifier.com/games/123/install
```
URLを呼び出すとき、パラメーターとして広告トラッキングIDを渡す必要があります。URＬの呼び込みはHTTP POSTで行われます。その際のパラメーター名：

- **macAddress** ―MACアドレスを使用するときにこのパラメーターを使う
- **advertisingTrackingId** ―広告IDを使用するときにこのパラメーターを使う

例えば、あなたのゲームIDが 123の場合、`d41d8cd98f00b204e9800998ecf8427e`のハッシュ化された広告トラッキングIDを用いてユーザーの広告トラッキング IDを使用することになり、POSTリクエストは以下のようになります：
```
POST https://impact.applifier.com/games/123/install HTTP/1.1
Host: impact.applifier.com
Content-length:41

advertisingTrackingIdMD5=d41d8cd98f00b204e9800998ecf8427e
```

#### 応答
 Applifierのインストール追跡サーバーからの応答はJSONとして出力します。メッセージが無事に受信されれば、サーバーは*status*フィールドに*ok*の値を返します。またサーバーはそのHTTP応答コードも出力します。例：

```
{status:'ok', responseCode:200}
```

 *status*欄がない場合は、*error*欄にてエラーを利用することができます。

[1]: http://zencoder.com/en/formats
[2]: http://my.applifier.com
[3]: http://www.hasoffers.com/
[4]: http://www.kochava.com/
[5]: http://www.ad-x.co.uk/
[6]: http://mdotm.com/
[7]: http://developer.apple.com/library/ios/#documentation/AdSupport/Reference/ASIdentifierManager_Ref/ASIdentifierManager.html
