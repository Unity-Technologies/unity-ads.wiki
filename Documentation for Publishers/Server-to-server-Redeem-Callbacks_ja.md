/*
Title: Server to server Redeem Callbacks (Japanese)
*/

### 仮想アイテム授与のコールバッグ
注意 デフォルトではサーバー間でのコールバックは利用できません。あなたのゲームのサーバー間コールバッグを可能にするには、ApplifierにEメールsupport@applifier.zendesk.comを送って連絡してください。

ユーザーがビデオを視聴した後、Unity Adsサーバーは発行元によって特定された仮想アイテムコールバックのコールバックを実行します。これは再生中のビデオが終了する前に実行されるため、報酬授与サイクルはユーザーがゲームに戻る前に完了します。クライアントは、Unity Adsダイアログが閉じられたのコールバックを受け取るまでは、ユーザーに通知しないでください。これは、ビデオが終了するまでのユーザーの邪魔をすることを避けるためです。

#### コールバック発信元
コールバックは`23.21.107.98` (`callback.applifier.com`)のIPから送られてきます。これで発行元は、安全に他の場所からのコールバックを無視又はブロックできます。

#### コールバックURLフォーマット
このリクエストは下記のフォーマットのURLに送るHTTP/1.1GETリクエストです：
> 
> <CALLBACK_URL><SEPARATOR1>sid=<SID><SEPARATOR>oid=<OID><SEPARATOR>hmac=<SIGNATURE>
> 

詳細

|パラメーター|コンテンツ|
|---------|-------|
|CALLBACK_URL|[Unity Ads管理パネル][1]からゲームの収益化の設定内で指定された主要URL、例：`http://developer.example.com/award.php?productid=1234`|
|SEPARATOR1|`&`又は`?`：`?`がURLにまだない場合、`?`又は`&`を使ってください。|
|SID|ユーザーIDは、Adsダイアログの初期化時に提供されます：`1234567890`|
|SEPARATOR|`&`|
|OID|開発元から初期化の際のUnity Adsに元々送られていた一意のID、又は指定されなかったものはUnity Adsのサーバーによって生成されます。例：`0987654321`|
|SEPARATOR|`&`|
|SIGNATURE|以下に表示されているのが、パラメーター文字列をHDMAC-MD5ハッシュしたものです。例：`106ed4300f91145aff6378a355fced73`|

例：
https://developer.example.com/award.php?productid=1234&sid=1234567890&oid=0987654321&hmac=106ed4300f91145aff6378a355fced73.


コールバックURLへのサイン
コールバックURLリクエストには、URLパラメーターに付与されたサインがあります。サインはパラメーター文字列をHDMAC-MD5ハッシュしたものであり、キーのURLパラメーターすべてを繋ぐことでつくられます。キーはコンマによって区切られアルファベット順に、HMAC以外の値で形成されます。

たとえば SID と OID のコールバックURL `https://developer.example.com/award.php?productid=1234&sid=1234567890&oid=0987654321` はパラメーター文字列`oid=0987654321,productid=1234,sid=1234567890`をもち、ハッシュキー`xyzKEY`でハッシュ化され、`106ed4300f91145aff6378a355fced73` を渡します。結果、報酬コールバックが URL に渡されます：

`https://developer.example.com/award.php?productid=1234&sid=1234567890&oid=0987654321&hmac=106ed4300f91145aff6378a355fced73`.

#### コールバックへの応答
リクエストがすべてのチェックを渡し、ユーザーが報酬を得ると、URLはHTTP/1.1 200 OKで応答する必要があります。例えばそれには“1″などのHTTP リクエスト内の文字を含みます。

```
HTTP/1.1 200 OK
Date:Wed, 22 Feb 2012 23:59:59 GMT
Content-Length:8

1
```
エラーがあった場合、サーバーは 400～500幅の人が読むことができるHTTPエラーを返します。例えばすでにOIDが使用されていたり、サインが一致しないもしくは何かのエラーがあった場合や、ユーザーが結果的に報酬を受け取れなかった場合などです。
```
HTTP/1.1 400 ERROR
Date:Wed, 22 Feb 2012 23:59:59 GMT
Content-Length:12

Duplicate order
```

#### PHP でのコールバック例
以下の例ではPHPでのサイン変更方法を示しています。
```php
<?php
function generate_hash($params, $secret) {
   ksort($params);
   $s = '';
   foreach ($params as $key => $value) {
     $s .= "$key=$value,";
   }
   $s = substr($s, 0, -1);
   $hash = hash_hmac('md5', $s, $secret);
   return $hash;
}

$hash = $_GET['hmac'];
unset($_GET['hmac']);
$signature = generate_hash($_GET, 'xyzKEY'); // insert here the shared HASH key from the Unity Ads Admin Panel
error_log("req hmac".$hash);
error_log("sig hmac".$signature);

// サインのチェック
if($hash != $signature) { header('HTTP/1.1 403 Forbidden'); echo "Signature did not match"; exit; }

// 重複オーダーのチェック
if(check_duplicate_orders($_GET['oid']) { header('HTTP/1.1 403 Forbidden'); echo "Duplicate order"; exit; }

// 上記チェック後、プレイヤーへアイテムが渡され、それは成功したかチェックする
if(!give_item_to_player($_GET['sid'], $_GET['product']) { header('HTTP/1.1 500 Internal Server Error'); echo "Failed to give item to the player"; exit; }

// 重複チェックのため order ID を保存
if(save_order_number($_GET['oid']) { header('HTTP/1.1 500 Internal Server Error'); echo "Order ID saving failed, user granted item"; exit; }

//すべてのチェックがOKなら "1" を返す
header('HTTP/1.1 200 OK');
echo "1";
?>
```

[1]: http://my.applifier.com
