/* 
Title: Statistics API (Korean)
*/

Unity Ads는 판매자와 광고자를 위해 수익화 및 사용자 확보 통계 데이터를 CSV 형식으로 가져올 수 있는 API를 제공합니다. 파트너사는 Unity Ads Statistics API를 사용하여 가져온 게임 및 캠페인 데이터를 주기적으로 자체 보유한 보고 시스템에 불러올 수 있습니다. 실제로 통계 API는 [Unity Ads 관리 패널][1]에서 이용 가능한 것과 같은 통계를 자동으로 가져오기 위한 기계 간 인터페이스입니다.

### 개요
통계 API는 다음의 두 단계로 작동합니다. 먼저, 사용자가 인증 서버로 GET 요청을 수행하며, 인증 서버는 인증이 성공하면 302 HTTP 리다이렉트 메시지로 응답합니다. 이 응답에는 통계 서버로 연결되는 마지막 URL이 포함됩니다.

다음으로, 사용자가 서명된 URL로 GET 요청을 수행하면, 위치한 서버는 다음과 같이 메시지 본문에 CSV 형식으로 된 요청 데이터를 담아 응답합니다.

```csv
Date,Target campaign id,Target name,clicks
2013-02-28 00:00:00,"5065e1f1fdeb285e4d0430ce","Campaign 1",129
2013-02-28 00:00:00,"50ed569d57fe1e324415fbf7","Campaign 2",428
2013-02-28 00:00:00,"50eeb7c39610c9d21c0225cb","Campaign 3",812
2013-02-28 00:00:00,"511e5f7a73452a3363062d5d","Campaign 4",130
...
```

### 인증
Unity Ads Statistics API를 사용하려면 [Unity Ads 관리 패널][1]에서 API 키를 취득해야 합니다. API 키는 [Account Settings(계정 설정)][2] 페이지에 있습니다.

API 키는 `apikey` HTTP GET 매개 변수에 대한 인증 요청 내에 위치해야 합니다.

인증이 성공하면 서버는 302 HTTP 리다이렉트 메시지로 응답하며, 통계 서버로의 데이터 URL은 메시지 내의 `Location` HTTP 헤더 내에 있습니다. 실제 데이터는 주어진 리다이렉트 URL에서 가져온 것입니다. 이것은 표준 HTTP 동작이며 모든 HTTP 클라이언트에서 지원합니다. 예를 들어, `curl -L "http://my.applifier.com/stats/acquisition-api?apikey=APIKEY"`는 파일을 직접 콘솔로 출력합니다.

통계 서버는 항상 서명된 URL을 요청하며 올바른 서명 없이 액세스하면 동작하지 않습니다. 인증이 실패하면 인증 서버는 다음과 같이 몸체에 오류 메시지가 담긴 HTTP/1.1 200 OK 헤더로 응답합니다.

```
{"error":"Authentication error","responseCode":500,"status":"error"}
```

### 요청 형식

#### 수익화
수익화 통계 API는 다음 요청 형식을 지원합니다.

```
http://my.applifier.com/stats/monetization-api?apikey=<apikey>&fields=<fields>[&splitBy=<splitbyfields>][&scale=<scale>][&start=<startDate>][&end=<endDate>][&sourceIds=<sourceIds>]
```
각 매개 변수 설명:

- `<apikey>`는 [Unity Ads 관리 패널][1]에서 가져온 API 인증 키입니다.
- `<fields>`에는 다음의 사용 가능한 필드를 콤마로 구분한 목록이 들어갑니다.
  - adrequests－서버로 전달하는 캠페인 쿼리 개수
  - available－인벤토리가 존재한 횟수
  - offers－제공 화면이 열린 횟수
  - started－사용자가 비디오를 재생 시작한 횟수
  - views－사용자가 비디오 시청을 완료한 횟수
  - closed_before_started－사용자가 Facebook용 Unity Ads에서만 시청 가능한 비디오를 재생하지 않고 제공 화면을 닫은 횟수
  - revenue－“얼마나 많은 수익을 올렸는가.“ Facebook용 Unity Ads에서만 지원
  - callback_success－Facebook용 Unity Ads에서는 Unity Ads 서버가 판매자 서버로 전달한 수여 콜백이 성공한 횟수가 포함되며, iOS 및 Android용 Unity Ads에서는 서버 간 설치 추적 요청이 성공한 횟수가 포함됩니다.
  - callback_failed－Facebook용 Unity Ads에서는 Unity Ads 서버가 판매자 서버로 전달한 수여 콜백이 실패한 횟수가 포함되며, iOS 및 Android용 Unity Ads에서는 서버 간 설치 추적 요청이 실패한 횟수가 포함됩니다.

기본 형식은 `all`입니다.

- `<splitbyfields>`는 다음 항목으로 데이터를 분할하기 위한 차원을 콤마로 구분한 목록을 포함합니다.
 - `<source>`－데이터가 원본 게임으로 분할됨
 - `<country>`－데이터가 사용자의 국가로 분할됨

기본 설정은 `country`입니다. country 또는 source로 분할하지 않으려면 `splitBy=none`으로 기재하면 됩니다. 데이터는 양 차원 모두로 분할할 수 있습니다.

> 참고: 통계 데이터를 동시에 여러 개의 차원으로 나누면 데이터 크기가 기하급수적으로 늘어납니다. 처리 시간도 매우 길어질 수 있어 요청을 실패할 수 있습니다. 데이터를 생성하는 데 1분 이상 소요되는 모든 요청은 60초 시점에 종료됩니다.

- `<scale>`－데이터의 시간 해상도를 포함합니다. 각 일자는 00:00 UTC로 분할됩니다. 단위로 사용할 수 있는 값은 다음과 같습니다.
 - `all`－시간 해상도를 완전히 제거하고 정의된 기간 내에서 값의 총합을 제공
 - `hour`－
 - `day`－
 - `week`－
 - `month`－
 - `quarter`－
 - `year`－
 
기본값은 `day`입니다.

- `<startDate>` 및 `<endDate>`－데이터의 시작 및 종료 날짜를 포함합니다. 다음 형식으로 된 데이터를 허용합니다.
 - 음수는 현재 날짜를 기준으로 상대적인 일자로 처리합니다. 예: `-7`은 일주일 전입니다.
 - 날자 문자열은 ISO 형식 `YYYY-MM-DDTHH:mm:SS:hhhZ`입니다. 예: `2013-02-01T14:00:00.000Z`
지난주의 데이터를 얻기 위한 기본 시작 날짜는 `-7`이고 종료 날짜는 `0`입니다.

> 참고: 시작 및 종료 날짜는 현재 해상도에 따라서 이전과 동일한 시간으로 반올림 처리됩니다. 예를 들어, 해상도가 day라면 상기의 `14:00:00.000Z`는 반올림 처리되어 `00:00:00.000Z`가 됩니다.

`<sourceIds>`－결과를 필터링할 gamd ID를 콤마로 구분한 목록입니다. 기본적으로 개발자의 모든 게임이 포함됩니다.

예:

```
curl -L "http://my.applifier.com/stats/acquisition-api?apikey=c4ca4238a0b923820dcc509a6f75849bc81e728d9d4c2f636f067f89cc14862c&splitBy=country&fields=adrequests,available,offers,views&start=2013-02-01T00:00:00.000Z&end=2013-03-01T00:00:00.000Z&scale=day&sourceIds=7162"
```

### 사용자 확보
사용자 확보 통계 API는 수익화 통계 API와 비슷하며, 다음 요청 형식을 지원합니다.

```
http://my.applifier.com/stats/acquisition-api?apikey=<apikey>&fields=<fields>[&splitBy=<splitbyfields>][&scale=<scale>][&start=<startDate>][&end=<endDate>]([&targetIds=<targetIds>]|[&campaigns=<campaignIds>]
```
각 매개 변수 설명:

- `<apikey>`는 [Unity Ads 관리 패널][1]에서 가져온 API 인증 키입니다.
- `<fields>`는 다음의 사용 가능한 필드를 콤마로 구분한 목록을 포함합니다.
 - clicks－기록된 클릭 횟수
 - installs－기록된 설치 횟수
 - spend－사용된 금액
 
필드에는 "`clicks`,`installs`,`spend`"와 같이 기본적으로 위 향목이 모두 설정되어 있습니다.

- `<splitbyfields>`는 다음 항목으로 데이터를 분할하기 위한 차원을 콤마로 구분한 목록을 포함합니다.
 - `<target>`－데이터는 목표 게임으로 분할됨
 - `<campaign>`－데이터는 캠페인으로 분할됨
 - `<country>`－데이터가 사용자의 국가로 분할됨

기본 설정은 `country`입니다. 데이터를 분할하지 않으려면 `splitBy=none`으로 기재하면 됩니다. target 또는 campaign 분할은 동시에 허용됩니다. 양쪽 모두 country 분할과 함께 또는 별도로 사용할 수 있습니다.

> 참고: 통계 데이터를 동시에 여러 개의 차원으로 나누면 데이터 크기가 기하급수적으로 늘어납니다. 처리 시간도 매우 길어질 수 있어 요청을 실패할 수 있습니다. 데이터를 생성하는 데 1분 이상 소요되는 모든 요청은 60초 시점에 종료됩니다.

- `<scale>`－데이터의 시간 해상도를 포함합니다. 각 일자는 `00:00 UTC`로 분할됩니다. 단위로 사용할 수 있는 값은 다음과 같습니다.
 - `all`－시간 해상도를 완전히 제거하고 정의된 기간 내에서 값의 총합을 제공
 - `hour`
 - `day`
 - `week`
 - `month`
 - `quarter`
 - `year`

기본값은 `day`입니다.

- `<startDate>` 및 `<endDate>`－데이터의 시작 및 종료 시간을 포함합니다. 다음 형식으로 된 데이터를 허용합니다.
 - 음수는 현재 날짜를 기준으로 상대적인 일자로 처리합니다. 예: `-7`은 일주일 전입니다.
 - 날자 문자열은 ISO 형식 `YYYY-MM-DDTHH:mm:SS:hhhZ`입니다. 예: `2013-02-01T14:00:00.000Z`

지난주의 데이터를 얻기 위한 기본 시작 날짜는 `-7`이고 종료 날짜는 `0`입니다.

> 참고: 시작 및 종료 날짜는 현재 해상도에 따라서 이전과 동일한 시간으로 반올림 처리됩니다. 예를 들어, 해상도가 day라면 상기의 `14:00:00.000Z`는 반올림 처리되어 `00:00:00.000Z`가 됩니다.

- `<targetIds>`－결과를 필터링할 목표 게임의 game ID를 콤마로 구분한 목록입니다. 기본적으로 광고자의 모든 게임이 포함됩니다.
- `<campaigns>`－결과를 필터링할 캠페인 ID를 콤마로 구분한 목록입니다. 기본적으로 광고자의 모든 캠페인이 포함됩니다.
> 참고: 결과는 목표 게임 또는 캠페인으로 필터링 될 수 있지만, 양쪽을 동시에 사용할 수는 없습니다.

예:
```
curl -L "http://my.applifier.com/stats/acquisition-api?apikey=c4ca4238a0b923820dcc509a6f75849bc81e728d9d4c2f636f067f89cc14862c&splitBy=campaign,country&fields=views,clicks&start=-31&scale=all&targetIds=8234,7432"
```

### 응답 형식
#### 일반적인 CSV 형식
통계 서버는 요청한 통계 데이터를 HTTP 응답의 본문에 출력하지 않습니다. 데이터는 CSV 형식이며, 필드 구분자로 콤마(,)가 사용되고 소수점 구분 기호로 마침표(.)가 사용됩니다. 텍스트 필드는 큰따옴표(")로 둘러쌉니다. 순수 정수 필드에는 큰따옴표를 사용하지 않지만, 십진수(예: 수익 및 사용 금액)는 큰따옴표로 둘러쌉니다. 또, Unix 줄바꿈 문자(`0x0D`)는 줄 구분자로 사용됩니다. 출력 내용의 첫 줄에는 필드 이름이 포함됩니다.

#### 필드
가장 왼쪽의 필드는 항상 `Date`(날짜)입니다. 날짜는 ISO 형식 `YYYY-MM-DD HH:mm:SS`입니다.

다음 필드는 분할 차원(선택했을 경우)이며 다음 순서로 되어 있습니다.

- `source`로 분할된 데이터에 대해서는 `"원본 게임의 game ID"`와 `"원본 게임 이름"`이 출력됩니다. game ID는 정수입니다.
- `target`으로 분할된 데이터에 대해서는 `"대상 게임의 game ID"`와 `"대상 이름"`이 출력됩니다.
- `campaign`으로 분할된 데이터에 대해서는 두 개의 필드(`"대상 캠페인 ID"`와 `"대상 이름"`)가 출력됩니다.
- `country`로 분할된 데이터에 대해서는 두 개의 필드(`"국가 코드"`와 `"국가 단계"`)가 출력됩니다. 국가 코드는 사용자의 GeoIP 데이터를 기반으로 하는 `ISO 3166-1` alpha-2 국가 코드(대문자 표시)입니다. `"--"`는 사용자 IP의 GeoIP 지역을 알 수 없을 때 출력됩니다. - - 국가 단계는 Applifier의 단계 구조에서 국가 분류를 표시하는 정수입니다.

가장 오른쪽의 필드는 요청에서와 같은 순서로 구성된 요청 데이터 필드입니다.

예:
```
$ curl -L "http://my.applifier.com/stats/acquisition-api?apikey=c4ca4238a0b923820dcc509a6f75849bc81e728d9d4c2f636f067f89cc14862c&splitBy=country,campaign"
Date,Target campaign id,Target name,Country code,Country tier,clicks,installs,spend
2013-03-01 00:00:00,"50ed569d57fe1f324a15fbf7","Campaign #5","AU",2,71,30,"45.00"
2013-03-01 00:00:00,"50ed569d57fe1f324a15fbf7","Campaign #5","CA",2,129,88,"132.00"
2013-03-01 00:00:00,"50ed569d57fe1f324a15fbf7","Campaign #5","US",1,1745,855,1282.50
2013-03-01 00:00:00,"50eeb7339e10c9d21c0225cb","Campaign #6","AT",3,39,19,"28.50"
2013-03-01 00:00:00,"50eeb7339e10c9d21c0225cb","Campaign #6","AU",2,16,10,"15.00"
2013-03-01 00:00:00,"50eeb7339e10c9d21c0225cb","Campaign #6","BE",3,209,120,"180.00"
2013-03-01 00:00:00,"50eeb7339e10c9d21c0225cb","Campaign #6","CA",2,284,179,"268.50"
2013-03-01 00:00:00,"50eeb7339e10c9d21c0225cb","Campaign #6","CH",3,15,7,"10.50"
...

```

[1]: http://my.applifier.com
[2]: https://my.applifier.com/#/account/settings
