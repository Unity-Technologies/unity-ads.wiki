### SDK 참조
#### Unity Ads SDK 메서드 참조
UnityAds 클래스의 모든 퍼블릭 메서드는 아래에 기술되어 있습니다.

#### + (id)sharedInstance;
##### 매개 변수
없음

##### 반환값
UnityAds sharedInstance

이 메서드는 초기화가 완료된 후에 UnityAds 클래스의 shared 인스턴스를 가져오는 데 사용됩니다. 예:

#### - (void)startWithGameId:(NSString *)gameId;
##### 매개 변수
Unity Ads gameId

##### 반환값
없음

이 메서드는 게임을 위한 UnityAds 라이브러리를 초기화하는 데 사용됩니다. Unity Ads gameId는 [Unity Ads 관리 패널][1]의 'Publisher'(판매자) > 'Games'(게임) 섹션에서 찾을 수 있습니다.

(아래에 제시된 것처럼 뷰 컨트롤러까지 취하는 startWithGameId를 사용하는 대신) 이 메서드를 사용하면 Unity Ads를 출력하기 전에 반드시 `setViewController` 메서드를 호출해야 합니다.

#### - (void)startWithGameId:(NSString *)gameId andWithViewController:(UIVIew *)viewController
##### 매개 변수
Unity Ads가 자신을 나타내는 데 사용해야 하는 Unity Ads gameId와 뷰 컨트롤러

##### 반환값
없음

이 메서드는 게임을 위한 UnityAds 라이브러리를 초기화하는 데 사용됩니다. Unity Ads gameId는 [Unity Ads 관리 패널][1]의 'Publisher' > 'Games' 섹션에서 찾을 수 있습니다.

#### - (BOOL)canShow;
##### 매개 변수
없음

##### 반환값
BOOL은 장치에서 Unity Ads를 지원하며 캠페인의 로딩이 완료되었으며 사용할 수 있는지(즉, Unity Ads를 열 수 있는지)를 결정합니다.

이 메서드는 Unity Ads SDK가 서버에서 캠페인을 불러올 수 있고 사용자에게 출력할 수 있는 광고가 있으면 YES를 반환합니다.

#### - (BOOL)canShowAds;
##### 매개 변수
없음

##### 반환값
BOOL은 장치에서 Unity Ads를 지원하며 캠페인의 로딩이 완료되었으며 사용할 수 있는지(즉, Unity Ads를 열 수 있는지)를 결정합니다.

이 메서드는 Unity Ads SDK가 서버에서 캠페인을 불러올 수 있고 사용자에게 출력할 수 있는 광고가 있으면 YES를 반환합니다.

#### - (BOOL)show;
##### 매개 변수
없음

##### 반환값
BOOL

Unity Ads를 출력합니다. Unity Ads를 출력할 수 없으면 메서드에서 NO를 반환합니다.

#### - (BOOL)hide;
##### 매개 변수
없음

##### 반환값
BOOL

Unity Ads를 감춥니다. 일반적인 상황에서는 Unity Ads가 자동으로 자신을 닫으므로 이 메서드를 호출할 필요가 없습니다.

#### - (void)stopAll;
##### 매개 변수
없음

##### 반환값
없음

Unity Ads SDK가 더 빠른 재생을 위해 장치의 캐시에 비디오를 저장합니다. 캐시에 저장하는 작업을 취소하려면 stopAll을 호출하여 대기 중인 모든 다운로드를 제거할 수 있습니다.

#### - (void)trackInstall
##### 매개 변수
없음

##### 반환값
없음

이 메서드는 Unity Ads SDK를 CPI(Cost-Per-Install, 설치 당 광고 비용 지급) 캠페인 추적 전용으로 사용할 때만 사용해야 합니다. 만약 Unity Ads를 통해서 사용자를 확보하고 SDK를 사용해서 비디오 광고를 출력한다면, 설치 추적은 광고 요청 호출을 통해 자동으로 처리됩니다.

#### - (void)setViewController:(UIViewController *)viewController showImmediatelyInNewController:(BOOL)applyAds;
##### 매개 변수
Unity Ads를 추가해야 하는 UIViewController
Unity Ads가 이 컨트롤러에 즉시 자신을 나타내야 하는지 지정하는 BOOL

##### 반환값
없음

setViewController 메서드를 사용하여 Unity Ads를 출력하는 기본으로 사용해야 하는 UIViewController를 제공하거나 이미 존재하는 UIViewController를 다른 것으로 변경할 수 있습니다. 이 메서드를 호출할 때는 showImmediatelyInNewController 매개 변수를 YES로 설정하여 Unity Ads가 자동으로 출력되게 할 수도 있습니다. 즉시 Unity Ads를 출력하고 싶지 않다면 NO로 설정하십시오.

#### UnityAds 델리게이트 메서드－
모든 델리게이트 메서드는 아래에 기술되어 있습니다.

#### -unityAdsVideoCompleted:rewardItemKey:skipped:
##### 필수 여부－
예

##### 매개 변수－
(NSString *)rewardItemKey
(BOOL)skipped;

##### 반환값－
(void)

이 메서드는 사용자가 Unity Ads에서 비디오 뷰를 완료할 때 호출되며, 비디오를 건너뛰지 않았다면 제안에서 약속한 대로 가상 아이템을 보상으로 지급해야 합니다. item ID(또는 키)와 비디오 건너뜀 정보는 매개 변수로 전달됩니다. `rewardItemKey`는 보상 아이템을 정의할 때 [Unity Ads 관리 패널][1]에서 정의한 것입니다.

복수의 보상 아이템을 지급하려면 여러 키를 사용해서 게임 코드에 지원을 생성하는 것이 좋습니다. 이렇게 하면 [Unity Ads 관리 패널][1] 사이트에서 Unity Ads 설정을 조정하는 것만으로도 제공 아이템을 변경할 수 있습니다.

#### -unityAdsWillShow:
##### 필수 여부－
아니요

##### 매개 변수－
(UnityAds *)unityAds

##### 반환값－
(void)

이 델리게이트 메서드는 [[UnityAds sharedInstance] adView]가 요청한 뷰를 반환하도록 하는 호출 직전에 호출됩니다. 필요하다면 이 시점에서 필요한 처리를 수행하여 Unity Ads adView가 화면에 남아 있는 동안 게임이 일시 중지되도록 준비해야 합니다.

#### -unityAdsWillHide:
##### 필수 여부－
아니요

##### 매개 변수－
(UnityAds *)unityAds

##### 반환값－
(void)

이 델리게이트 메서드는 Unity Ads adView가 자신이 추가된 ViewController에서 자신을 제거하기 직전에 호출됩니다. Unity Ads adView를 출력하기 전에 설정되었을 수 있는 일시 중지 상태를 이 시점에서 해제하여 게임을 재개해야 합니다.

#### -unityAdsVideoStarted:
##### 필수 여부－
아니요

##### 매개변수
(UnityAds *)unityAds

##### 반환값
(void)

이 델리게이트 메서드는 사용자가 Unity Ads를 사용하여 비디오 재생을 시작했을 때 호출됩니다.

#### -unityAdsFetchCompleted:
##### 필수 여부－
아니요

##### 매개변수
(UnityAds *)unityAds

##### 반환값
(void)

이 델리게이트 메서드는 Unity Ads가 Unity Ads 서버로부터 캠페인의 수신을 완료했으며 사용자에게 보여줄 광고가 있을 때 호출됩니다. 메서드가 호출된 후에 -canShow는 YES를 반환해야 합니다. 하지만 새로 고쳐야 할 내용이 있을 때는 -refresh가 이 메서드를 다시 호출합니다.

#### (BOOL)setZone:(NSString *)zoneId (BOOL)setZone:(NSString *)zoneId withRewardItem:(NSString *)rewardItemKey

##### 매개변수
`zoneId`는 Ad-placement를 정의할 때 [Unity Ads 관리 패널][1]에서 정의한 것입니다.
`rewardItemKey`는 보상 아이템을 정의할 때 [Unity Ads 관리 패널][1]에서 정의한 것입니다.

##### 반환값
BOOL

게임 개발자가 게임에서 보여줄 광고에 대한 다양한 옵션을 가질 수 있습니다. 일반적인 예로는 보상형(예: 비디오를 시청하면 코인 100개 지급)과 비 보상형 광고를 둘 다 보여주는 게임을 들 수 있겠습니다.

이 기능은 여러 광고에 각각 다른 설정을 적용할 수 있게 해줍니다. 일반적으로 보상형 광고는 건너뛸 수 없고 비 보상형 광고는 건너뛸 수 있습니다.

[1]: http://my.applifier.com
