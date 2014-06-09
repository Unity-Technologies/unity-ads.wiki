Applifier를 사용하는 개발사는 서버 간 통합을 통해 설치 추적 정보를 전달할 수 있으므로 Unity Ads를 통한 CPI(Cost-Per-Install, 설치 당 광고 비용 지급) 캠페인을 시작하는 데 도움을 얻을 수 있습니다. 따라서 광고 대상 응용 프로그램을 업데이트하여 Unity Ads를 위한 설치 추적을 포함하지 않아도 됩니다. 이 문서는 제삼자 설치 추적 서비스 또는 자체 응용 프로그램 서버를 통합하여 iOS 게임의 새 설치를 Applifier에 통지하는 방법을 설명합니다. Android 캠페인에 대해서는 이 문서를 참조하십시오.

> 참고: 서버 간 설치 추적을 사용하려면 먼저 support@applifier.zendesk.com로 이메일을 보내 Applifier에 연락해 주십시오.

Unity Ads에서 외부 설치 추적을 수행하는 데는 다음과 같이 두 가지 방법이 있습니다.

- **승자 유일 전송(Winner-only Transmission)**－Unity Ads에서 비롯된 설치만 보고됩니다. 귀속은 일반적으로 제삼자 설치 추적 서비스를 통해 수행됩니다.
- **블랭킷 전송(Blanket Transmission)**－새 설치는 모두 Unity Ads로 보고되며, Unity Ads는 어떤 설치가 Unity Ads 캠페인에 귀속되는지 결정합니다.

### 승자 유일 전송 설치 추적 설명
이미 *HasOffers*, *Kochava*, *Ad-X*, *MdotM* 등과 같은 외부 모바일 설치 추적 서비스를 사용 중이라면, 귀사에서 선택할 수 있는 설치 추적 방법론은 **승자 유일 전송**입니다. 사용 중인 설치 추적 서비스에 시청(또는 클릭)을 통지하도록 Unity Ads에 Tracking URL(추적 URL)을 설정한 다음, 설치 전환에 대해 Unity Ads로 통지하도록 해당 설치 추적 서비스에 Unity Ads Postback URL(포스트백 URL)을 설정하면 됩니다.

승자 유일 전송 방식이 올바르게 작동하려면, Unity Ads에서 캠페인을 시청 및/또는 클릭한 모든 사용자를 설치 추적 서비스로 보고해야 합니다. 이것은 Tracking URL을 통해 수행됩니다. 캠페인 설정에 따라서, 사용자와 캠페인 간의 상호작용은 **비디오 뷰 광고 노출** 또는 캠페인 시청 완료 후 나타나는 종료 화면 내의 Download(다운로드) 링크 **클릭**을 통해 설치 추적 서비스로 전달됩니다.

사용자가 게임의 설치를 완료하고 처음으로 실행하면, 게임은 설치 추적 서비스로 새 설치에 관해 통지하며, 서비스는 해당 설치 전에 보고된 마지막 캠페인 상호작용을 바탕으로 주 광고 네트워크를 선택합니다. 다음으로, 설치 추적 서비스는 해당 광고 네트워크의 Postback URL을 호출하여 설치를 보고합니다. 해당 광고 네트워크가 종료될 때 올바른 사용자에게 설치를 보고할 수 있도록, 이 Postback 호출은 올바른 사용자 식별을 포함해야 합니다. 다음 그림에 이 절차가 나타나 있습니다.

승자 유일 전송의 절차를 나타내는 그림

![승자 유일 전송의 절차를 나타내는 그림](http://docs-uploads.applifier.com/wp-content/uploads/2013/04/install_tracking.png "승자 유일 전송의 절차를 나타내는 그림")

앞서 설명한 대로 승자 유일 전송에는 두 개의 중요한 설정 매개 변수(*Tracking URL* 및 Postback URL)가 있습니다.

### Tracking URL
[Applifier 관리 패널][2]에서 캠페인에 맞는 Custom Tracking URL(사용자 정의 추적 URL)을 정의할 수 있습니다. 이 URL은 사용 중인 설치 추적 서비스로 캠페인에 대한 사용자의 광고 노출(또는 클릭)을 보고합니다. 해당 서비스는 이 정보를 사용하여 이후의 모든 설치를 올바른 광고 네트워크에 귀속시키고, 올바른 사용자 정보를 사용하여 해당 네트워크에 콜백을 수행합니다.

#### 동적 사용자 정의 Tracking URL 토큰
Tracking URL에서 다음의 동적으로 교체된 토큰을 사용할 수 있습니다.

|토큰|설명|
|-----|-----------|
|`{mac_address_md5}`|콜론으로 구분한 16진수 형식의 대문자 문자열('XX:XX:XX:XX:XX:XX')을 MD5 해시 처리한 WiFi 어댑터의 MAC 주소입니다. 이것은 현재 iOS에서 사용되는 주 식별입니다. iOS 7부터 주 식별은 광고용 식별자로 사용됩니다.|
|`{android_id_md5}`|Android 장치의 MD5 해시된 Android ID입니다. 이것은 현재 Android에서 사용되는 주 식별입니다.|
|`{ifa_md5}`|대문자 형식의 ID('XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX')를 MD5 해시 처리한 광고용 iOS 6 식별자입니다.|
|`{ifa}`|대문자 형식의 일반 텍스트('XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX')에 담긴 광고용 iOS 6 식별자입니다.|
|`{android_id_md5}`|(Android 전용)|
|`{telephony_id_md5}`|(Android 전용)|
|`{ip}`|'123.123.123.123' 형식으로 된 사용자 IP 숫자입니다. 이 숫자는 정보 목적으로만 제공되며, 설치 추적에서 사용자 식별로 사용하기에 적합하지 않습니다.|
|`{country_code}`|소문자로 된 사용자의 ISO 3166-1 alpha-2 국가 코드입니다(참고: GB는 그레이트브리튼 북아일랜드 연합왕국을 뜻함).|
|`{campaign_id}`|Unity Ads 캠페인 ID(예: '516b9257365339e0031572bd')|
|`{campaign_name}`|Unity Ads 캠페인 이름|
|`{game_id}`|광고 대상 게임의 Unity Ads gameId(예: '11004')|

예를 들어서, Has Offers의 Tracking URL:

```
http://hastrk1.com/serve?action=click&publisher_id=XYZ&site_id=XYZ&offer_id=XYZ&mac_address_md5={mac_address_md5}&response_format=json
```
은 다음과 같이 나타납니다.

```
http://hastrk1.com/serve?action=click&publisher_id=XYZ&site_id=XYZ&offer_id=XYZ&mac_address_md5=1dbc03e1ffb3f62977849b3c9d79e2c9&response_format=json
```

#### 광고 노출 또는 클릭에의 응답
Tracking URL은 광고 노출(즉, 사용자가 캠페인을 시청함) 또는 클릭(즉, 사용자가 비디오 시청이 완료된 후에 완료 페이지에서 다운로드 링크를 클릭함) 중 하나를 통해 실행될 수 있습니다. 다음과 같이 Tracking URL 호출에 대해 여러 가지 응답이 필요합니다.

1. **API 모드(권장)**－추적 서비스는 상호작용(광고 노출 또는 클릭)을 등록하고 HTTP 200 OK 및 간단한 OK 메시지로 응답합니다.
2. **리다이렉트 모드**－추적 서비스는 상호작용(클릭)을 등록하고 사용자에게 올바른 App Store 주소를 전달하는 HTTP 302 Redirect 메시지로 응답합니다.

API 모드에서는 추적 서비스가 HTTP 200 OK 상태와 간단한 성공 메시지로 응답해야 하며, 메시지는 사용자에게 노출되지 않습니다. 리다이렉트 모드에서는 추적 서비스가 App Store의 주소(또는 최종적으로 App Store로 리디렉션하는 다른 추적 URL)를 가리키는 Location(위치) 헤더가 담긴 HTTP 302 Redirect 상태로 응답해야 합니다.

iOS 6의 Appsheet(앱 시트)는 리다이렉트 모드에서 작동하지 않으므로 API 모드의 사용이 **강력하게 권장**됩니다. 이것은 아무리 사용자가 볼 수 없다고 하더라도 WebView에서 iTunes URL이 발견되면 OS가 즉시 Store 응용 프로그램을 시작하기 때문입니다.

추적 서비스의 응답 형식은 Campaign Edit(캠페인 편집) 페이지의 'This url redirects to App Store(이 url을 App Store로 리디렉션)' 확인란에서 선택한 대로 결정됩니다.

### Postback URL 요청
전환한 사용자(즉, 캠페인의 새 설치)는 Postback URL을 통해서 보고됩니다. 설치는 HTTP GET 또는 POST 요청 중 하나로 보고될 수 있습니다. 양쪽 모두 Base URL(기본 URL)은 다음과 같이 동일하며
```
https://impact.applifier.com/games/GAME_ID/install
```
`GAME_ID`에는 Unity Ads gameId가 들어갑니다. 이 ID는 [Applifier 관리 패널][2]에 로그인하고 대상 응용 프로그램을 탐색한 다음 Acquire Users(사용자 확보)를 선택하여 찾을 수 있습니다. 예를 들어 game ID가 123이라면 URL은 다음과 같아야 합니다.

```
https://impact.applifier.com/games/123/install
```

이 ID는 현재 1000에서 20000 사이의 정수입니다. Unity Ads gameId 대신 해당 게임의 iTunes ID를 사용하지 않도록 하십시오.

#### 식별 키
다음으로, 사용자 식별은 Postback URL 요청에서 중계되어야 합니다. 지원되는 식별 키는 다음과 같습니다.

|키|설명|
|---|-----------|
|`macAddress`|콜론으로 구분한 16진수 형식 대문자 문자열('AB:CD:EF:98:76:54')을 MD5 해시 처리한 WiFi 어댑터의 MAC 주소입니다(MD5 ('AB:CD:EF:98:76:54') = c07d419d9b8cf4f6286a6271aeb1d963). 이것은 **기본적인** 식별 방법이며, 모든 iOS 5 설치에 대해 필수적인 키입니다.|
|`advertisingTrackingId`|대문자 형식으로 된 광고용 iOS 6 식별자('XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX')입니다. 모든 iOS 6 이후 버전 설치에 대해 필수적인 키입니다.|
|`advertisingTrackingIdMD5`|대문자 형식의 ID('XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX')를 MD5 해시 처리한 광고용 iOS 6 식별자입니다. 모든 iOS 6 이후 버전 설치에 대해 필수적인 키입니다.|
|`androidId`|MD5 해시된 Android ID입니다. 모든 Android 설치에 대해 필수적인 키입니다.|

#### HTTP GET 요청으로 Postback
HTTP GET으로 Postback 요청을 보내는 것을 선호한다면 기본 URL과 ? 뒤에 해당 요청을 덧붙이면 됩니다. 그리고 복수의 식별을 보내려면 &로 키=값 짝을 나누면 됩니다. 다음은 예입니다.

```
https://impact.applifier.com/games/123/install?macAddress=1dbc03e1ffb3f62977849b3c9d79e2c9
```
```
https://impact.applifier.com/games/123/install?macAddress=1dbc03e1ffb3f62977849b3c9d79e2c9&advertisingTrackingIdMD5=8ae8591557253fccdc0f76ca7224cbf2
```
```
https://impact.applifier.com/games/123/install?advertisingTrackingId=921DBFDE-5191-4892-9355-51876EFB29A9
```
#### HTTP POST 요청으로 Postback
Postback 호출을 전달하여 변환을 보고하는 다른 방법은 HTTP POST 요청을 통하는 것입니다. 여기서는 사용자 식별 매개 변수의 키=값 짝이 HTTP 요청의 본문에 포함됩니다. 이것은 설치를 보고하는 기본적인 방법이지만, 여러 설치 추적 서비스는 포스트백 URL에서 HTTP POST를 지원하지 않습니다.

예를 들어 game ID가 `123`이며 해시된 Android ID 식별자 `d41d8cd98f00b204e9800998ecf8427e`를 가진 사용자를 위해 Android ID를 사용한다면 POST 요청은 다음과 같아야 합니다.
```
POST https://impact.applifier.com/games/123/install HTTP/1.1
Host: impact.applifier.com
Content-length: 41

androidId=d41d8cd98f00b204e9800998ecf8427e
```

### Postback URL 응답 형식
Applifier 설치 추적 서버에서 보내는 응답은 JSON 형식입니다. 메시지 수신이 완료되면 서버는 *ok* 값을 가진 *status* 필드로 응답합니다. 또, 서버는 항상 자신의 HTTP 응답 코드를 출력합니다.

해당 포스트백이 성공적인 변환(즉, 청구 대상 변환)을 시작했다면 응답에 `"install":true` 매개 변수가 포함됩니다. 예를 들어, 이 변환이 올바르지 않았고 사용자가 이미 해당 게임을 설치했거나 룩백 창이 지나갔다면, 응답은 `"install":false`가 될 것입니다.

또, 변환이 성공적이었다면 원본 game ID가 sourceGame 매개 변수에 표시됩니다. 광고자는 이 매개 변수를 사용하여 특정한 원본 게임 또는 판매자를 이들이 생산한 트래픽의 품질에 따라 차단할 수 있습니다. 변환이 성공적이지 않았다면, sourceGame 매개 변수는 생략됩니다.

예:
```
{"install":true,"sourceGame":"11007","responseCode":200,"status":"ok"}
```
*status* 필드가 보이지 않으면 발생 가능한 모든 오류를 error 필드에서 확인할 수 있습니다.

> 참고: 상태 코드는 이 포스트백 호출이 실제로 청구 대상 설치로 Unity Ads에 기록되었는지는 포함하지 않으며, 메시지의 수신 완료 및 처리 여부만 기록합니다. 청구 대상 설치에 대해서는 대신 "install":true를 사용합니다.

### 제삼자 설치 추적 서비스를 위한 지시 사항

#### HasOffers
[HasOffers / MobileAppTracking][3]을 통해서 Unity Ads 캠페인 추적을 설정하려면 다음과 같이 합니다.

1. HasOffers 패널의 사용 가능한 Ad Networks(광고 네트워크) 목록에서 Applifier를 선택합니다.
2. 제안 목록에서 해당 제안을 선택합니다. Destination(대상)을 Default(기본)로 남겨 둡니다.
3. Generate Link(링크 생성) 단추를 클릭합니다.
4. Copy(복사) 단추를 클릭하여 링크를 클립보드로 복사합니다.
5. 복사한 링크를 Unity Ads Tracking URL 필드에 붙입니다.
6. Applifier의 Postback URL로 포스트백 호출을 보낼 수 있게 합니다.

HasOffers의 포스트백 URL은 자동으로 설정되며, game ID는 해당 링크와 함께 자동으로 HasOffers로 전송됩니다. 따라서, 포스트백 호출을 보낼 수 있게 허용하기만 하면 됩니다.

> 참고: 추적 URL을 편집할 때는 **절대로** 기존 매개 변수를 편집하거나 제거하지 마십시오.

다음 이미지는 HasOffers 패널에서 Tracking Link(추적 링크)를 생성하는 방법을 나타냅니다.
![](http://docs-uploads.applifier.com/wp-content/uploads/2013/05/select_applifier_ad_network.png)
![](http://docs-uploads.applifier.com/wp-content/uploads/2013/05/configure_offer_and_generate_link.png)

#### Kochava
[Kochava][4]를 통해서 Unity Ads 캠페인 추적을 설정하려면 다음 절차를 반복하십시오.

추적 URL:

1. 다음과 같이 장치 식별 없이 추적 URL 뒤에 `&device_id={ifa_md5}&site_id=1&device_id_hash_method=MD5&device_id_is_hashed=true&device_id_type=idfa&mac_md5={mac_address_md5}`를 덧붙인 다음 			
```
http://control.kochava.com/v1/cpi/click?campaign_id=YOUR_KOCHAVA_CAMPAIGN_ID&network_id=KOCHAVA_NETWORK_ID&creative_id=1&device_id={ifa_md5}&site_id=1&device_id_hash_method=MD5&device_id_is_hashed=true&device_id_type=idfa&mac_md5={mac_address_md5}
```
Custom Tracking URL 필드에 삽입합니다.
2. Kochava에 Tracking URL로부터의 리디렉션을 끄도록 요청합니다.
3. This URL redirects to AppStore(이 URL을 AppStore로 리디렉션) 확인란을 선택 해제합니다.

##### 포스트백 URL:
1. Kochava에 요청하여 해당 시스템에 Unity Ads gameId를 추가하게 합니다.
2. Postback Conversion(포스트백 변환) 보고서 내의 통합 파트너 목록에서 Applifier를 선택합니다.

#### Ad-X
[Ad-X][5]를 통해서 Unity Ads 캠페인 추적을 설정하려면 다음 절차를 반복하십시오.

추적 URL:

1. 다음과 같이 Ad-X Tracking URL의 NET 부분 뒤에 `{mac_address_md5}/Applifier?ma={mac_address_md5}`를 덧붙인 다음
```
http://ad-x.co.uk/API/click/abc1234/abc9876/NET/{mac_address_md5}/Applifier?ma={mac_address_md5}&redirect=off
```
Custom Tracking URL 필드에 삽입합니다.
2. This URL redirects to AppStore(이 URL을 AppStore로 리디렉션) 확인란을 선택 해제합니다.

##### 포스트백 URL:
Ad-X 관리 패널의 Postback URL에 `https://impact.applifier.com/games/GAME_ID/install?macAddress={ma}`를 삽입합니다. 여기서 GAME_ID는 Unity Ads gameId입니다.


#### MdotM
[MdotM][6]를 통해서 Unity Ads 캠페인 추적을 설정하려면 다음 절차를 수행하십시오.

추적 URL:

1. Applifier 채널용 Tracking URL(예: `http://ads.mdotm.com/ads/c.php?uc=1234&c=54321ab&utm_source=applifier`)을 곧바로 Custom Tracking URL 필드에 삽입합니다.
2. This URL redirects to AppStore(이 URL을 AppStore로 리디렉션) 확인란을 선택합니다.

##### 포스트백 URL:

1. MdotM 제어판의 Postback URL 필드에 `https://impact.applifier.com/games/GAME_ID/install?advertisingTrackingId={AID}`를 삽입합니다. 여기서 GAME_ID는 Unity Ads gameId입니다.

### 블랭킷 전송 설치 추적 설명
어떠한 제삼자 설치 추적 서비스도 사용 중이 아니라면, 승자 유일 추적의 좋은 대안으로 블랭킷 전송 설치 추적 방법이 있습니다. 이 방법을 사용하면 새 설치를 모두 Unity Ads 포스트백 URL로 보고하여 Unity Ads에서 어떤 설치가 Unity Ads를 통해 이루어졌는지 결정할 수 있게 합니다. 특히, 과거에 귀사의 응용 프로그램을 설치한 적이 없으며 Unity Ads 캠페인 비디오 시청 후 72시간 이내에 게임을 설치하고 시작한 사용자는 해당 캠페인의 청구 대상 설치로 계산됩니다.

서버 간 설치 추적을 사용할 수 있게 하려면, 이미 게임에서 MAC 주소 또는 [iOS 광고 ID][7] 주소 중 하나를 귀사의 서버로 보내고 있어야 합니다. 시스템에서 새 사용자를 얻을 때마다 귀사의 서버에서 Applifier 서버로 사용자의 광고 ID가 전송되어야 합니다. 다음으로, Applifier는 이러한 식별자와 귀사의 응용 프로그램 홍보 광고를 시청한 사용자를 비교합니다. 일치가 판명되면 Applifier를 통해서 설치한 사용자로 계산됩니다.

![](http://docs-uploads.applifier.com/wp-content/uploads/2012/11/ov.png)

### iOS 장치의 설치 추적
설치 추적은 iOS 버전에 따라 Applifier 서버에 최종 사용자 장치의 *MAC 주소* 또는 *광고 ID*를 전달하여 수행됩니다. iOS 5 이후 버전은 MAC 주소, iOS 6 이후 버전은 광고 추적 ID를 사용합니다. 이러한 식별자 중 하나가 *M5* 해시된 상태로 Applifier에 전달되어야 합니다.

> 참고: 사용되지 않는 UDID는 Apple의 정책상 설치 추적에 사용할 수 없습니다.

이 정보는 다음 URL로 전달되어야 합니다.
```
https://impact.applifier.com/games/[gameID]/install
```

상기 URL에서 [gameID] 부분을 반드시 실제 game ID로 변경하십시오. 이 ID는 [Applifier 관리 패널][2]에 로그인하고 대상 응용 프로그램을 탐색한 다음 Acquire Users를 선택하여 찾을 수 있습니다. 예를 들어 game ID가 123이라면 URL은 다음과 같아야 합니다.
```
https://impact.applifier.com/games/123/install
```
URL을 호출할 때, 광고 추적 ID(가능할 경우 항상 권장) 또는 MAC 주소 중 하나를 매개 변수로 전달해야 합니다. URL 호출은 HTTP POST로 수행해야 하며, 매개 변수 이름은 다음과 같습니다.

- **macAddress**－MAC 주소를 사용할 때 이 매개 변수를 사용합니다.
- **advertisingTrackingId**－광고 ID를 사용할 때 이 매개 변수를 사용합니다.

예를 들어 game ID가 123이며 해시된 광고 추적 ID `d41d8cd98f00b204e9800998ecf8427e`를 가진 사용자를 위해 광고 추적 ID를 사용한다면 POST 요청은 다음과 같아야 합니다.
```
POST https://impact.applifier.com/games/123/install HTTP/1.1
Host: impact.applifier.com
Content-length: 41

advertisingTrackingIdMD5=d41d8cd98f00b204e9800998ecf8427e
```

#### 응답
Applifier 설치 추적 서버에서 보내는 응답은 JSON 형식입니다. 메시지 수신이 완료되면 서버는 ok 값을 가진 status 필드로 응답합니다. 또, 서버는 항상 자신의 HTTP 응답 코드를 출력합니다. 예:

```
{status: 'ok', responseCode: 200}
```

*status* 필드가 보이지 않으면 발생 가능한 모든 오류를 *error* 필드에서 확인할 수 있습니다.

[1]: http://zencoder.com/en/formats
[2]: http://my.applifier.com
[3]: http://www.hasoffers.com/
[4]: http://www.kochava.com/
[5]: http://www.ad-x.co.uk/
[6]: http://mdotm.com/
[7]: http://developer.apple.com/library/ios/#documentation/AdSupport/Reference/ASIdentifierManager_Ref/ASIdentifierManager.html
