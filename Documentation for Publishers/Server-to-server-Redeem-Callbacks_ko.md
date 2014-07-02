/*
Title: Server to server Redeem Callbacks (Korean)
*/

### 가상 아이템 수여 콜백
기본적으로는 서버 간 교환 콜백을 사용할 수 없습니다. 귀사의 게임에 서버 간 콜백을 사용하려면 support@applifier.zendesk.com으로 이메일을 보내 Applifier에 연락해 주십시오.

Unity Ads 서버는 사용자가 비디오 시청을 완료한 다음 판매자가 지정한 가상 아이템의 Callback URL(콜백 URL)로 콜백을 수행합니다. 이것은 비디오가 실제로 종료되기 전에 수행됩니다. 따라서 아이템 증정 절차는 사용자가 게임으로 돌아오기 전에 완료될 수 있습니다. 클라이언트는 Unity Ads 대화 상자 닫기에 대한 콜백을 받기 전에 사용자에게 공지를 노출해서는 안 됩니다. 이것은 비디오가 실제로 종료되기 전에 사용자를 방해하지 않기 위해서입니다.

#### 콜백 발신 위치
콜백은 IP `23.21.107.98` (`callback.applifier.com`)에서 발신됩니다. 판매자는 이외의 발신자가 보내는 콜백을 무시하거나 차단해도 됩니다.

#### 콜백 URL 형식
이 요청은 다음 유형의 URL에 보내는 HTTP/1.1 GET 요청입니다.
> 
> <CALLBACK_URL><SEPARATOR1>sid=<SID><SEPARATOR>oid=<OID><SEPARATOR>hmac=<SIGNATURE>
> 

여기에 들어가는 매개 변수는 다음과 같습니다.

|매개 변수|내용|
|---------|-------|
|CALLBACK_URL|[Unity Ads 관리 패널][1]에서 게임의 Monetization(수익화) 설정에 지정된 기본 URL(예:`http://developer.example.com/award.php?productid=1234`)입니다.|
|SEPARATOR1|`&` 또는 `?`. `?`가 아직 URL에 존재하지 않으면, `?`이 사용되며, 그렇지 않으면 `&`이 사용됩니다.|
|SID|Unity Ads 대화 상자 초기화 시 제공되는 User ID(사용자 ID)입니다(예: `1234567890`).|
|SEPARATOR|`&`|
|OID|원래 초기화 시에 개발사가 Unity Ads로 보냈거나, 또는 지정되지 않았을 때는 Unity Ads 서버가 생성한 고유 Offer ID(제안 ID)입니다(예: `0987654321`).|
|SEPARATOR|`&`|
|SIGNATURE|아래 설명된 대로 매개 변수 문자열을 HDMAC-MD5 해시한 것입니다(예: `106ed4300f91145aff6378a355fced73`).|

예:
https://developer.example.com/award.php?productid=1234&sid=1234567890&oid=0987654321&hmac=106ed4300f91145aff6378a355fced73.


콜백 URL 서명－
Callback URL 요청은 URL 매개 변수에 부착된 서명을 갖게 됩니다. 이러한 서명은 콤마로 구분한 알파벳 순서의 hmac를 제외한 키=값 형태의 모든 URL 매개 변수를 연결하여 생성한 매개 변수 문자열을 HDMAC-MD5 해시한 것입니다.

예를 들어, `https://developer.example.com/award.php?productid=1234&sid=1234567890&oid=0987654321`의 SID와 OID를 가지는 Callback URL은 매개 변수 문자열 `oid=0987654321,productid=1234,sid=1234567890`을 가지게 됩니다. 이 문자열은 `106ed4300f91145aff6378a355fced73`의 해시를 전달하는 해시 키 `xyzKEY`로 해시되어 있습니다. 그 결과 수여 콜백은 다음 URL로 실행됩니다.

`https://developer.example.com/award.php?productid=1234&sid=1234567890&oid=0987654321&hmac=106ed4300f91145aff6378a355fced73`.

#### 콜백으로의 응답
요청이 모든 확인 사항을 전달하고 사용자에게 아이템이 지급되었다면, URL은 반드시 HTTP/1.1 200 OK로 응답해야 하며 HTTP 요청의 몸체에 문자 '1'을 포함해야 합니다. 예는 다음과 같습니다.

```
HTTP/1.1 200 OK
Date: Wed, 22 Feb 2012 23:59:59 GMT
Content-Length: 8

1
```
오류가 발생하면 서버는 인간이 읽을 수 있는 오류 내용과 함께 400 또는 500 범위로 HTTP 오류를 반환해야 합니다(예: OID가 이미 사용되었거나 서명이 일치하지 않는 오류 또는 사용자가 결과적으로 약속한 아이템을 받지 못했을 때의 기타 오류 등).
```
HTTP/1.1 400 ERROR
Date: Wed, 22 Feb 2012 23:59:59 GMT
Content-Length: 12

Duplicate order
```

####콜백 예제(PHP)
다음 예제는 PHP에서 서명을 확인하는 방법을 나타냅니다.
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
$signature = generate_hash($_GET, 'xyzKEY'); // 여기에 Unity Ads 관리 패널에서 취득한 shared 해시 키 삽입
error_log("req hmac".$hash);
error_log("sig hmac".$signature);

// 서명 확인
if($hash != $signature) { header('HTTP/1.1 403 Forbidden'); echo "Signature did not match"; exit; }

// 중복된 명령 확인
if(check_duplicate_orders($_GET['oid']) { header('HTTP/1.1 403 Forbidden'); echo "Duplicate order"; exit; }

// 아니라면 플레이어에게 아이템을 주고 성공함으로 확인합니다.
if(!give_item_to_player($_GET['sid'], $_GET['product']) { header('HTTP/1.1 500 Internal Server Error'); echo "Failed to give item to the player"; exit; }

// 중복된 확인을 위한 명령 ID 저장
if(save_order_number($_GET['oid']) { header('HTTP/1.1 500 Internal Server Error'); echo "Order ID saving failed, user granted item"; exit; }

// 모든 게 문제 없으면 '1'을 반환
header('HTTP/1.1 200 OK');
echo "1";
?>
```

[1]: http://my.applifier.com
