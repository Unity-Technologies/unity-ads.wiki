/*
Title: Install Tracking for iOS (Korean)
*/

Unity Ads for iOS 네트워크를 사용하는 CPI(Cost-Per-Install, 설치 당 광고 비용 지급) 캠페인을 실행하려면, Applifier로 귀사의 응용 프로그램에 설치를 등록하기 위한 설치 추적 메커니즘을 구현해야 합니다.

Applifier는 클라이언트와 서버 양쪽 모두의 설치 추적을 위한 레디메이드 솔루션을 제공하므로 사용 목적에 가장 잘 맞는 쪽을 선택해야 합니다. 서버 측 설치 추적은 앱 업데이트를 App Store로 전송할 것을 요구하지 않으므로 주로 권장되는 방법입니다.

### 사용 가능한 추적 매개 변수
Unity Ads SDK는 설치 추적에 사용될 수 있는 다음 매개 변수를 추적합니다.

- **advertisingTrackingId**－iOS 6.0 이상의 장치에 대해서는 Apple의 advertisingTrackingId를 추적하여 이것을 MD5 형태로 변환한 후 저장합니다.
- **MAC 주소**－또, 장치의 MAC 주소(MD5 해시된 형태)도 수집합니다(참고: iOS 7의 MAC 주소를 장치 인식용으로 사용할 수 없게 된 후에는 광고 추적 ID만 사용 가능).

### 클라이언트 측 설치 추적
서버 측에서 사용자에 관한 어떠한 추적 정보도 수집하지 않을 때는 게임에 직접적으로 설치 추적을 통합할 수 있습니다. 이 작업을 완료하려면 귀사 게임의 game ID가 필요하며, 이 ID는 [Applifier 관리 패널][3]에서 취득할 수 있습니다. game ID는 'Advertiser'(광고자) > 'Campaigns'(캠페인) 섹션에서 확인할 수 있습니다.

설치 추적을 통합하려면 [여기][4]를 클릭하여 Unity Ads iOS SDK를 다운로드하십시오.

SDK의 다운로드가 완료되면 `ios` 디렉터리에서 Unity Ads SDK for iOS 프레임워크를 찾을 수 있습니다. `UnityAds.framework`를 Xcode 프로젝트로 끌어다 놓으십시오.

> 참고: 프로젝트를 컴파일하려면 해당 프로젝트에 `StoreKit.framework`를 포함해야 합니다. iOS 6가 대상일 때는 프로젝트에 `AdSupport.framework`도 함께 끌어다 놓아야 합니다.

다음 절차는 앱 델리게이트에 `UnityAds` 클래스를 추가하는 것입니다. 먼저, 다음과 같이 필수 헤더를 포함해야 합니다.

```objective-c
#import <UnityAds/UnityAds.h>
```
다음으로 `-application:didFinishLaunchingWithOptions: -` 메서드에 Unity Ads gameId와 Root 뷰 컨트롤러를 전달하여 Unity Ads용 초기화 코드를 추가하십시오.

```objective-c
[[UnityAds sharedInstance] startWithGameId:YOUR_GAME_ID_HERE andViewController:myViewController];
```

> 참고: 위 코드에서 YOUR_GAME_ID_HERE 부분을 귀사의 Unity Ads game ID로 교체하십시오. ID는 [Applifier 관리 패널][3]의 'Advertisers > Campaigns' 섹션에서 찾을 수 있습니다.

이것으로 Unity Ads 설치 추적을 게임에 통합하는 작업이 완료되었습니다!

### 서버 측 설치 추적
Applifier에서는 서버 측 설치 추적도 제공합니다. 이에 관해서는 [이 문서][5]에 기술되어 있습니다.

만약 제삼자 설치 기여 서비스(예: HasOffers 등)를 사용하실 때는 support@applifier.zendesk.com으로 연락하여 지원 가능 여부를 확인해 주십시오.

[1]: https://github.com/ylechelle/OpenUDID
[2]: http://code.google.com/p/odinmobile/wiki/ODIN1
[3]: http://my.applifier.com
[4]: https://github.com/Applifier/unity-ads-sdk
[5]: Server-to-Server-Install-Tracking-for-iOS
