> 참고: 이 문서는 Android 캠페인의 서버 간 설치 추적 방법의 생성에 대해서 다룹니다. iOS 캠페인에 대해서는 [이 문서를 참조][1]하십시오.

Unity Ads를 사용하는 개발사는 서버 간 통합을 통해 설치 추적 정보를 전달할 수 있으므로 모바일 캠페인을 시작하는 데 도움을 얻을 수 있습니다. 따라서 광고 대상 응용 프로그램에 설치 추적을 추가하고 업데이트할 필요가 없습니다. 이 문서는 응용 프로그램 서버를 통합하여 새 설치를 Applifier에 통지하는 방법을 설명합니다.

> 참고: 서버 간 설치 추적을 사용하려면 먼저 support@applifier.zendesk.com로 이메일을 보내 Applifier에 연락해 주십시오.

### 서버 간 설치 추적이 작동하는 방법
서버 간 설치 추적을 사용할 수 있게 하려면, 게임에서 귀사의 서버에 이미 다음 장치 식별자 중 하나를 보내고 있어야 합니다.

- Android ID
- [Android용 OpenUDID][2]
- MAC 주소

시스템에서 새 사용자를 얻을 때마다 귀사의 서버에서 Applifier 서버로 사용자의 장치 식별자가 전송되어야 합니다. 다음으로, Applifier는 이러한 식별자와 귀사의 응용 프로그램 홍보 광고를 시청한 사용자를 비교합니다. 일치가 판명되면 Applifier를 통해서 설치한 사용자로 계산됩니다.

![](http://docs-uploads.applifier.com/wp-content/uploads/2013/02/android_s2s.png)

### Android 장치의 설치 추적
설치 추적은 Applifier 서버에 최종 사용자 장치의 *OpenUDID*, *MAC 주소* 또는 *Android ID*를 전달하여 수행됩니다. 이러한 식별자 중 하나가 *M5 해시된 상태*로 Applifier에 전달되어야 합니다.

이 정보는 다음 URL로 전달되어야 합니다.
```
https://impact.applifier.com/games/[gameID]/install
```
상기 URL에서 [gameID] 부분을 반드시 실제 game ID로 변경하십시오. 이 ID는 [Applifier 관리 패널][3]에 로그인하고 대상 응용 프로그램을 탐색한 다음 Acquire Users(사용자 확보)를 선택하여 찾을 수 있습니다. 예를 들어 game ID가 123이라면 URL은 다음과 같아야 합니다.
```
https://impact.applifier.com/games/123/install
```
URL을 호출할 때 Android ID, OpenUDID 또는 MAC 주소 중 하나를 매개 변수로 전달해야 합니다. URL 호출은 HTTP POST로 수행해야 하며, 매개 변수 이름은 다음과 같습니다.

- **openUdid**－OpenUDID를 사용할 때 이 매개 변수를 사용합니다.
- **macAddress**－MAC 주소를 사용할 때 이 매개 변수를 사용합니다.
- **androidId**－Android ID를 사용할 때 이 매개 변수를 사용합니다.

예를 들어 game ID가 `123`이며 해시된 OpenUDID 식별자 `d41d8cd98f00b204e9800998ecf8427e`를 가진 사용자를 위해 OpenUDID를 사용한다면 POST 요청은 다음과 같아야 합니다.

```
POST https://impact.applifier.com/games/123/install HTTP/1.1
Host: impact.applifier.com
Content-length: 41

openUdid=d41d8cd98f00b204e9800998ecf8427e
```
### 응답
Applifier 설치 추적 서버에서 보내는 응답은 JSON 형식입니다. 메시지 수신이 완료되면 서버는 *ok* 값을 가진 *status* 필드로 응답합니다. 또, 서버는 항상 자신의 HTTP 응답 코드를 출력합니다. 다음은 응답의 예입니다.
```
{status: 'ok', responseCode: 200}
```
*status* 필드가 보이지 않으면 발생 가능한 모든 오류를 *error* 필드에서 확인할 수 있습니다.

### 하나의 요청에서 복수의 장치 보내기
하나의 요청(예: 하루 한 번)에서 복수 장치의 식별자를 보내는 작업도 지원됩니다. 하지만 전송 간의 최대 시간 간격은 24시간으로 해주십시오. 이 한계를 초과하면, 당사에서는 진행 중인 캠페인을 중지할 수 있습니다.

> 참고: 이러한 접근법은 캠페인의 일간(및 총괄) 예산이 높을 때만 사용할 수 있습니다. 사용하기 전에 Applifier와 협의하시기 바랍니다.

복수의 장치를 보낼 때의 요청 URL은 [위][#installios]에 기술한 것과 같습니다. 하지만 OpenUDID 또는 Android ID를 매개 변수로 보내는 대신, 장치 식별자가 담긴 JSON 문서를 보내야 합니다. JSON 문서에는 장치 이름으로 된 필드가 있어야 하며, 이러한 필드는 사용 가능한 모든 ID를 담은 배열입니다. 또, 문서에는 *openUdid*, *macAddress* 또는 *AndroidId* 값을 가져야 하는 `identifierType` 필드가 반드시 포함되어야 합니다. 이 필드는 이러한 값이 OpenUDID 또는 광고 추적 ID로 처리되어야 하는지를 Applifier 서버에 알려줍니다.

JSON 문서 예제:
```json
{
 devices: [
  'd41d8cd98f00b204e9800998ecf8427e',
  'c4ca4238a0b923820dcc509a6f75849b',
  'c81e728d9d4c2f636f067f89cc14862c'
 ],
 identifierType: 'openUdid'
}
```

이 JSON 문서는 POST 요청과 마찬가지로 `deviceList` 매개 변수 내에서 추적 URL로 전달되어야 합니다. 다음은 예입니다.

```
POST https://impact.applifier.com/games/123/install HTTP/1.1
Host: impact.applifier.com
Content-length: 181

deviceList=%7B%0Adevices%3A+%5B%27d41d8cd98f00b204e9800998ecf8427e%27%2C%27c4ca4238a0b923820dcc509a6f75849b%27%2C%27c81e728d9d4c2f636f067f89cc14862c%27%5D%2CidentifierType%3A+%27openUdid%27%7D
```

[1]: Server-to-Server-Install-Tracking-for-iOS
[2]: https://github.com/vieux/OpenUDID
[3]: http://my.applifier.com
