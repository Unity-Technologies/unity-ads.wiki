Unity Ads는 다른 게임의 예고편 영상을 제공하여 사용자가 시청할 때마다 수익을 올리고 시청한 사용자에게 가상 아이템으로 보상해주는 수익 창출 도구입니다. Unity Ads를 통해 귀사 게임의 사용자를 수익화하려면 게임 내부에 제품을 통합해야 합니다. 이 문서에는 해당 작업 과정이 소개되어 있습니다.

Unity Ads 통합은 다음의 두 과정으로 구성됩니다.

- Unity Ads를 iOS 게임에 통합하기
- [Unity Ads 관리 패널][2]에서 Unity Ads 설정하기

### Unity Ads를 iOS 게임에 통합하기

> ##### 참고: 아직 Unity Ads iOS SDK가 없다면 [여기][1]를 클릭하여 다운로드하십시오.

iOS 게임에 Unity Ads를 통합하는 과정은 매우 간단하며 무거운 통합 작업을 요구하지 않습니다. 귀사의 응용 프로그램에서 Unity Ads를 사용하는 과정은 아래에 간단한 절차로 기술되어 있습니다.

- ``UnityAds.framework``를 프로젝트로 가져오기(끌어다 놓기). `ios/build/Release-iphoneos`에서 해당 프레임워크를 찾을 수 있음 
- `UnityAds.bundle`을 프로젝트로 가져오기. `ios/build/Release-iphoneos`에서 해당 번들을 찾을 수 있음
- SDK를 Unity Ads gameId로 초기화
- 사용자에게 제공 가능한 캠페인 존재 여부 확인
- 사용자에게 Unity Ads 출력
- 사용자가 제안과 상호작용하면 Unity Ads에서 비디오 재생
- 사용자가 비디오 시청을 마칠 때까지 대기한 다음, 보상으로 아이템 지급

> 참고: 
프로젝트를 컴파일하려면 해당 프로젝트에 ``StoreKit.framework``를 포함해야 합니다. 
> iOS 6가 대상일 때는 프로젝트에 `AdSupport.framework`도 함께 끌어다 놓아야 합니다.
>

실제 코드 수준의 통합 작업은 아래 섹션에 기술되어 있습니다. 제품 통합 중에 문제가 발생했을 때는 티켓을 기재하여 support@applifier.zendesk.com으로 보내 주십시오.


#### 앱 델리게이트에서 UnityAds 초기화
첫 번째 절차는 앱 델리게이트에 UnityAds 클래스를 추가하는 것입니다. 먼저, 다음과 같이 필수 헤더를 포함해야 합니다.

```objective-c
#import <UnityAds/UnityAds.h>
```

다음으로 `-application:didFinishLaunchingWithOptions:` 메서드에 Unity Ads gameId와 root 뷰 컨트롤러를 전달하여 Unity Ads용 초기화 코드를 추가하십시오. `s

```objective-c
// 테스트 모드: 프로덕션 앱에서 사용하지 말 것
[[UnityAds sharedInstance] setDebugMode:YES];
[[UnityAds sharedInstance] setTestMode:YES];

// Unity Ads 초기화
[[UnityAds sharedInstance] startWithGameId:"YOUR_GAME_ID_HERE" andViewController:myViewController];
```

> 
> 참고: 위 코드에서 YOUR_GAME_ID_HERE 부분을 귀사의 Unity Ads game ID로 교체하십시오. 
> ID는 [Applifier 관리 패널][2]의 'Publisher'(판매자) > 'Games'(게임) 섹션에서 찾을 수 있습니다.
> 

어떤 이유로든 Unity Ads를 초기화할 때 Unity Ads에 뷰 컨트롤러를 전달할 수 없다면, 뷰 컨트롤러를 사용하지 않고 ``startWithGameId``를 호출하여 Unity Ads를 초기화할 수 있습니다. 

예:

```objective-c
[[UnityAds sharedInstance] startWithGameId:"YOUR_GAME_ID_HERE"];
```

다음으로, Unity Ads를 사용하기 전에 다음과 같이 ``setViewController`` 메서드를 통해서 뷰 컨트롤러를 전달해야 합니다.

```objective-c
- (void)setViewController:(UIViewController *)viewController showImmediatelyInNewController:(BOOL)applyAds;
```
예:

```objective-c
[[UnityAds sharedInstance] startWithGameId:16];

// 다른 초기화 코드
// ...

// 뷰 컨트롤러 추가
[[UnityAds sharedInstance] setViewController:myViewController showImmediatelyInNewController:NO];
```

#### ViewController를 델리게이트로 설정
ViewController는 UnityAds의 델리게이트로 동작해야 합니다. 먼저, 다음과 같이 ViewController를 델리게이트로 등록해야 합니다.

```objective-c
[[UnityAds sharedInstance] setDelegate:self];
```

델리게이트는 최소한 다음 메서드를 구현해야 합니다.

```objective-c
- (void)unityAdsVideoCompleted:(UnityAds *)unityAds rewardItemKey:(NSString *)rewardItemKey skipped:(BOOL)skipped
```

이 델리게이트 메서드는 사용자가 Unity Ads에서 비디오 시청을 완료했을 때 호출되며, `skipped`가 `false`이면 사용자에게 보상으로 가상 아이템이 지급됩니다.

델리게이트 메서드의 전체 목록은 [Unity Ads iOS SDK 참조](./iOS-SDK-Reference) 문서에 실려 있습니다.

#### Unity Ads로 비디오 광고 출력
Unity Ads SDK 초기화를 완료하고 ViewController를 Unity Ads의 델리게이트로 추가하고 나면, 이제 응용 프로그램에서 광고를 출력할 수 있습니다. 하지만 광고를 출력하기 전에 항상 현재 사용자가 시청할 수 있는 광고가 있는지 확인해야 합니다. `UnityAds` 클래스의 `canShowAds` 메서드를 사용해서 확인할 수 있습니다.

```objective-c
if ([[UnityAds sharedInstance] canShowAds])
{
    // 게임 UI의 어딘가에 제안 화면 출력
}
```

사용자를 위한 인벤토리의 존재 여부를 확인한 다음 사용자에게 제안 화면을 보여줄 수 있습니다. 예를 들어, 무료 아이템을 광고하는 단추를 출력할 수 있는데, 이런 부분은 사용자에게 최고의 경험을 제공할 수 있도록 귀사에서 직접 디자인해야 합니다. 사용자가 제공 요소와 상호작용하면 `show` 메서드를 호출하여 Unity Ads 제안 화면의 작동을 시작할 수 있습니다.

```objective-c
[[UnityAds sharedInstance] show]
```

광고 뷰는 닫힐 때 자동으로 ViewController에서 자신을 제거합니다. 코드에서 광고 뷰를 닫아야 할 때는 다음과 같이 `hide` 메서드를 호출하면 됩니다.

```objective-c
[[UnityAds sharedInstance] hide]
```

#### Unity Ads 제안 화면 비활성화
Unity Ads가 제안 화면을 건너뛰고 즉시 광고 재생을 시작하게 하려면 `show` 메서드에 다음 매개 변수를 전달하면 됩니다.

```objective-c
[[UnityAds sharedInstance] show:@{kUnityAdsOptionNoOfferscreenKey:@true}];
```
기본값은 `false`이지만, 나중에는 `true`입니다.

> 수익이 증대되므로 제안 화면을 비활성화할 것을 매우 추천합니다.

#### Unity Ads 비디오 방향 잠금 해제
Unity Ads에서 장치의 현재 방향에 따라 비디오를 회전시키려면 `show` 메서드에 다음 매개 변수를 전달하면 됩니다.

```objective-c
[[UnityAds sharedInstance] show:@{kUnityAdsOptionVideoUsesDeviceOrientation:@true}];
```
기본값은 `false`입니다.

#### 예고편을 기본으로 무음 처리
Unity Ads에서 비디오를 기본적으로 무음 처리하려면 `show` 메서드에 다음 매개 변수를 전달하면 됩니다.

```objective-c
[[UnityAds sharedInstance] show:@{kUnityAdsOptionMuteVideoSounds:@true}];
```
기본값은 `false`입니다.


#### 애니메이션을 사용하는 Unity Ads 금지
제안 화면 없이 통합할 때는 화면 전환 시의 애니메이션도 비활성화하는 것이 좋습니다. `show` 메서드에 다음 옵션을 전달하면 됩니다.

```objective-c
[[UnityAds sharedInstance] show:@{kUnityAdsOptionOpenAnimatedKey:@false}];
```
기본값은 `true`입니다.

#### Unity Ads용 플레이어 SID 신호
게임은 제안이나 user ID(제안 또는 사용자를 특별한 방법으로 확인하는 문자열)를 Unity Ads로 전달할 수 있으며, 이러한 값은 나중에 비디오 완료 콜백 내부에서 함께 반환됩니다. 다음과 같이 `show` 메서드로 전달됩니다.

```objective-c
[[UnityAds sharedInstance] show:@{kUnityAdsOptionGamerSIDKey:@"offer_1234"}];
```
> 이 SID는 Unity Ads 서버로도 전달됩니다.

#### 사용자에게 보상
사용자가 비디오 광고 시청을 완료하면 Unity Ads SDK는 `-unityAdsVideoCompleted:rewardItemKey:skipped:` 델리게이트 메서드를 호출합니다. 이 시점에서 약속한 대로 사용자에게 가상 아이템을 보상으로 지급해야 합니다. 이 델리게이트 메서드는 보상 아이템의 아이템 키를 매개 변수로 전달합니다. 아이템 키에 관한 자세한 내용은 아래의 '아이템 키에 대해서' 항목을 참조하십시오.

> `unityAdsVideoCompleted:rewardItemKey:skipped:`는 이제 사용자가 비디오를 건너뛰었는지를 알려주는 부울 값을 가집니다. 비디오를 건너뛴 사용자는 보상을 받으면 _안_ 되지만, 실제 보상 여부는 개발사의 몫입니다.

> 참고: `-unityAdsVideoCompleted:rewardItemKey:skipped:` 메서드의 호출은 
> Unity Ads adView가 닫히는 것을 보장하지 않습니다. 그럴 때는
> `-unityAdsWillHide:` 델리게이트 메서드를 사용하십시오..

#### 아이템 키에 대해서
아이템 키는 게임 내의 다양한 보상을 구분하기 위한 것입니다. 게임 코드 내부에서 가상 아이템의 지급을 완료하려면 게임을 업데이트하지 않고 보상 아이템을 변경할 방법이 필요합니다. 따라서 Unity Ads SDK에서는 코드로 전달되는 아이템 키를 [Applifier 관리 패널][2]상에서 설정할 수 있게 해줍니다. 코드에 가능한 한 많은 아이템을 추가하고 여러 아이템 키를 사용하여 각 아이템을 구분하는 것이 좋습니다. 이렇게 하면 코드를 변경하지 않고도 아이템을 변경할 수 있습니다.

복수 아이템 예제

```objective-c
- (void)unityAdsVideoCompleted:(UnityAds *)unityAds rewardItemKey:(NSString *)rewardItemKey skipped:(BOOL)skipped
{
   NSLog(@"unityAdsVideoCompleted:rewardItemKey:skipped: -- key: %@", rewardItemKey);
   if([rewardItemKey isEqualToString:@"item_armor"]) {
      [self awardUserWithArmor]
   } else if([rewardItemKey isEqualToString:@"gold_50k"]) {
      [self awardUserWithGold50]
   } else if([rewardItemKey isEqualToString:@"gold_100k"]) {
      [self awardUserWithGold100]
   }
}
```

#### 여러 개의 보상 아이템 사용
> 참고: 복수 아이템 지원은 SDK 버전 1.0.3 이후에서 가능합니다.

Unity Ads SDK는 사용자에 대한 보상 지급을 좀 더 유연화할 수 있도록 [Applifier 관리 패널][2]에서 복수의 보상 아이템을 설정할 수 있게 합니다. 이렇게 하여 통합은 런타임 시에 어떤 보상 아이템을 사용할지 결정할 수 있습니다. 이 기능은 예를 들어 게임에서 무료 부스트를 제공하려고 하며 다양한 부스트 중에서 사용자가 직접 선택할 수 있도록 하고자 할 때 유용합니다.

각 통합은 관리 패널에서 기본 보상 아이템을 정의해야 하는데, 이러한 기본 보상 아이템은 클라이언트 측 코드에서 보상 아이템을 명확히 설정하지 않았을 때 사용됩니다.

UnityAds 인스턴스의 `(BOOL)setRewardItemKey:(NSString *)rewardItemKey;` 메서드를 호출하여 사용자에게 보여줄 보상 아이템을 변경할 수 있습니다.

예:
```objective-c
-(void) showToUser
{

   // 사용자가 게임의 제공 메뉴에서 선택한 보상 아이템 키 취득
   NSString* reward = [myGameUI getRewardItemElement];
   // 이 보상을 사용한다고 Unity Ads에 말함
   /* 참고: Unity Ads UI는 이미 백그라운드에서 실행되었으며, 이 호출을 통해 해당 UI에서
      새 보상 아이템을 보여주도록 변경됩니다. 만약 호출 후에 _곧바로_ Unity Ads 뷰를 출력하면
      깜빡거림이 발생할 수도 있으므로 가능한 한 빨리 코드에서 setRewardItemKey를 호출하십시오.*/
   [[UnityAds sharedInstance] setRewardItemKey:reward];
   // Unity Ads 출력
   [[UnityAds sharedInstance] show];

   /* 이제 사용자가 비디오 시청을 완료하면 unityAdsVideoCompleted:rewardItemKey:skipped: 델리게이트
      메서드로 전달된 itemKey는 setRewardItemKey
      메서드를 사용하여 이 메서드에
      설정된 값으로 변합니다.
    */

}
```

`- (NSString *)getCurrentRewardItemKey;` 메서드를 사용하여 현재 설정된 보상 아이템을 쿼리할 수 있습니다. 사용 가능한 모든 보상 아이템은 아이템 키의 `NSArray*`를 반환하는 `- (NSArray *)getRewardItemKeys;` 메서드를 사용하여 쿼리할 수 있습니다. `- (NSDictionary *)getRewardItemDetailsWithKey:(NSString *)rewardItemKey;` 메서드를 사용해서 아이템의 상세 사항`(이름, 그림)`을 쿼리할 수 있습니다. 이 메서드는 다음과 같은 값을 가진 두 키를 포함하는 `NSDictionary*` 객체를 반환합니다.
```objective-c
Key kUnityAdsRewardItemPictureKey // 그림에 대한 URL을 값으로 포함
Key kUnityAdsRewardItemNameKey // 사람이 읽을 수 있는 이름(예: '코인 100개')을 값으로 포함
```
예:
```objective-c
NSArray* items = [[UnityAds sharedInstance] getRewardItemKeys];
for (id itemKey in items) {
  NSDictionary* itemDetails = [[UnityAds] sharedInstance] getRewardItemDetailsWithKey:itemKey];
  NSLog(@"Item %@: Picture: %@, Name: %@",
         itemKey,
         [itemDetails objectForKey:kUnityAdsRewardItemPictureKey]
         [itemDetails objectForKey:kUnityAdsRewardItemNameKey]);
}
```
전체 보상 아이템에 관한 참조는 [Unity Ads iOS SDK 참조](./iOS-SDK-Reference)에 있습니다.

#### Ad-placement 사용
> 새 기능

이 기능은 [Applifier 관리 패널][2]에서 별개의 광고 설정을 다르게 구성할 수 있게 해줍니다. 일반적인 예로는 보상형(예: 비디오를 시청하면 코인 100개 지급)과 비 보상형 광고를 둘 다 보여주는 게임을 들 수 있겠습니다. 일반적으로 보상형 광고는 건너뛸 수 없고 비 보상형 광고는 건너뛸 수 있습니다.

게임 개발사는 SDK에 추가된 새 메서드 두 가지를 통해 다양한 옵션을 활용하여 게임상에서 광고를 노출할 수 있습니다.

```objective-c
- (BOOL)setZone:(NSString *)zoneId {
- (BOOL)setZone:(NSString *)zoneId withRewardItem:(NSString *)rewardItemKey {
```
`zoneId`는 Ad-placement를 정의할 때 [Unity Ads 관리 패널][2]에서 정의한 것입니다.
`rewardItemKey`는 보상 아이템을 정의할 때 [Unity Ads 관리 패널][2]에서 정의한 것입니다.

메서드에 관한 참조는 [Unity Ads iOS SDK 참조](./iOS-SDK-Reference)에 있습니다.

#### 통합 테스트하기
통합을 테스트하려면 테스트 모드에서 Unity Ads를 실행하면 됩니다. 이것은 `startWithGameId`를 호출하기 전에 UnityAds 클래스의 setTestMode:(BOOL)testModeEnabled 메서드를 호출하여 처리할 수 있습니다. 예:
```objective-c
[[UnityAds sharedInstance] setTestMode:YES]
[[UnityAds sharedInstance] startWithGameId:"YOUR_GAME_ID_HERE" andWithViewController:myViewController];
```
### Applifier 관리 패널에서 Unity Ads 설정하기
iOS 게임에서 Unity Ads를 설정하려면 https://my.applifier.com/ 에서 [Unity Ads 관리 패널][2]에 로그인하십시오.

#### 게임 추가
먼저, [Unity Ads 관리 패널][2]에서 게임을 등록해야 합니다. 게임을 등록하려면 해당 응용 프로그램의 iTunes application ID가 필요합니다. 게임의 iTunes URL에 있는 여러 코드 중에서 찾을 수 있습니다. 예를 들어, 귀사 게임의 iTunes URL이 다음과 같다면

> #### https://itunes.apple.com/us/app/fatcat-rush/id457251993?mt=8

iTunes application ID는 다음과 같습니다.
> #### https://itunes.apple.com/us/app/fatcat-rush/id457251993?mt=8 -> 457251993

게임을 등록하려면 [Unity Ads 관리 패널][2] 왼쪽, Publisher(판매자) 섹션 아래에 있는 `Games`(게임) 메뉴 항목을 클릭하십시오.

`Games` 메뉴에서 `Add new application`(새 응용 프로그램 추가) 단추를 클릭하여 새 응용 프로그램을 추가할 수 있습니다.

추가 완료한 게임은 `'All Games - Overview'`(모든 게임 - 개요) 목록에 나타납니다. 스크롤을 내려 게임을 찾은 다음 해당 게임의 Edit(편집) 단추를 클릭하십시오. 이렇게 하면 해당 게임의 통합 상세 사항 페이지가 열립니다. 여기서 `startWithGameId`를 호출할 때 사용해야 하는 Unity Ads gameId를 찾을 수 있습니다.

이 페이지의 하단에서 보상 아이템에 대한 통합 설정을 찾을 수 있으며, 반드시 기재해야 합니다. 설정 항목은 다음과 같습니다.

- Item name－이 아이템의 표시 이름으로 사용자가 보게 됩니다.
- Item key－이 특정 아이템을 확인하기 위한 키며, 코드에서만 사용되고 어디에서도 볼 수 없습니다.
- Item picture－보상 아이템의 그림입니다(62X62 픽셀 이미지).

이러한 상세 사항을 기재한 다음 `Save`(저장)를 클릭하여 설정을 저장하십시오.

[1]: https://github.com/Applifier/unity-ads-sdk
[2]: https://my.applifier.com/
