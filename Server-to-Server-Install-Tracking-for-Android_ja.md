> 注意：本ドキュメントは、Androidキャンペーン対応のサーバーからサーバーへのインストール追跡方法の作成に関連しています。iOSキャンペーンについては、[本ドキュメントを参照してください][1]。

mobileキャンペーンの起動を手伝うために、Unity Adsは開発者がサーバー間の統合を通してインストール追跡情報を送ることができるようにします。それにより、広告されたアプリケーションにはインストール追跡が必要なくなるので、アップデートする必要もありません。本ドキュメントでは、Applifierの新しいインストールを通知するためにあなたのアプリケーションサーバーを組み込むための手順を説明します。

> 注意：サーバーからサーバーへのインストール追跡を使用するには、まずsupport@applifier.zendesk.com までEメールを送り、Applifierに連絡してください。

### サーバーからサーバーへのインストール追跡の操作方法
サーバーからサーバーへのインストール追跡を使用するには、あなたのゲームがご自身のサーバーに以下のデバイス識別子の一つをすでに送信していなければなりません：

- Android ID
- [Android用OpenUDID][2]
- MAC アドレス

システムが新規ユーザーを獲得するときはいつでも、あなたのサーバーからApplifierサーバーにそのユーザーのデバイス識別子を送信しなければなりません。次にApplifierがあなたのアプリケーションを宣伝している広告を見て、これらとその識別子を比較します。適合が認められれば、ユーザーはApplifierを通してインストールとしてカウントされます。

![](http://docs-uploads.applifier.com/wp-content/uploads/2013/02/android_s2s.png)

### Androidデバイスでのインストール追跡
インストール追跡は、エンドユーザーのデバイスの*OpenUDID*又は*MAC address*、*Android ID*をApplifierサーバーに送信することで実施されます。上記２つの識別子がApplifier*MD5 hashed*に送信しなければなりません。

URLに送信される情報：
```
https://impact.applifier.com/games/[gameID]/install
```
上記のURLで、[gameID] をあなたのゲームIDに変更しなければなりません。[Applifier管理パネル][3]にログインしてアプリケーションまでナビゲートし、獲得ユーザーを選択することでこのIDを確認できます。例えば、あなたのゲームIDが123の場合、URLが読み込まれます：
```
https://impact.applifier.com/games/123/install
```
URLを呼び出す場合、パラメーターとしてAndroid ID又はOpenUDID、MACアドレスのいずれかを渡す必要があります。URＬの呼び込みはHTTP POSTで行われます。その際のパラメーター名：

- **openUdid** ―OpenUDIDを使用するときにこのパラメーターを使う
- **macAddress** ―MACアドレスを使用するときにこのパラメーターを使う
- **androidId** ―Android IDを使用するときにこのパラメーターを使う

例えば、あなたのゲームIDが`123`の場合、`d41d8cd98f00b204e9800998ecf8427e`のハッシュ化されたOpenUDID識別子を用いてユーザーのOpenUDIDを使用することになり、POSTリクエストは以下のようにします：

```
POST https://impact.applifier.com/games/123/install HTTP/1.1
Host: impact.applifier.com
Content-length:41

openUdid=d41d8cd98f00b204e9800998ecf8427e
```
### 応答
Applifierのインストール追跡サーバーからの応答はJSONとして出力します。メッセージが無事に受信されれば、サーバーは*status*フィールドに*ok*の値を返します。またサーバーは そのHTTP 応答コードも出力します。例：
```
{status:'ok', responseCode:200}
```
*status*フィールドがない場合は、*error*の欄にどのようなエラーでも利用することができます。

### 一つのリクエストを複数のデバイスに送る
例えば一日に一回、一つのリクエストを複数のデバイス識別子に送信したい場合もサポートしています。しかし、送信の最長間隔は24時間必要になります。この制限時間を延長する場合、私達は実施のどのキャンペーンも一時休止する権利を有します。

> 注意：この方法は、キャンペーン一日（及び総計）予算が高い場合にのみ使用されます。この方法を使う前にApplifierと交渉してください。

複数のデバイスを送る場合、リクエストURLは[上記][#installios]に記述されている通りです。パラメーターとしてOpenUDID又はAndroid ID を送る代わりに、デバイス識別子を含む JSONドキュメントを送信することが必要です。JSON ドキュメントには、可能な限りのIDを含む配列のフィールド名のデバイスが含まれているべきです。また、 ドキュメントには*openUdid*、*macAddress*又は*AndroidId*の値が必要なフィールド名`identifierType`も含まれるべきです。これらの値がOpenUDIDまたは広告追跡IDとして扱割れる場合、Applifierサーバーに連絡する必要があるためです。

JSONドキュメントの例：
```json
{
 devices:[
  'd41d8cd98f00b204e9800998ecf8427e',
  'c4ca4238a0b923820dcc509a6f75849b',
  'c81e728d9d4c2f636f067f89cc14862c'
 'c81e728d9d4c2f636f067f89cc14862c'
 identifierType:'openUdid'
}
```

 `deviceList`名のパラメーターから、POSTリクエストとしてJSOドキュメントを追跡URLに送信しなければなりません。例：

```
POST https://impact.applifier.com/games/123/install HTTP/1.1
Host: impact.applifier.com
Content-length:181

deviceList=%7B%0Adevices%3A+%5B%27d41d8cd98f00b204e9800998ecf8427e%27%2C%27c4ca4238a0b923820dcc509a6f75849b%27%2C%27c81e728d9d4c2f636f067f89cc14862c%27%5D%2CidentifierType%3A+%27openUdid%27%7D
```

[1]:Server-to-Server-Install-Tracking-for-iOS
[2]: https://github.com/vieux/OpenUDID
[3]: http://my.applifier.com
