Unity Ads는 다른 게임의 예고편 영상을 제공하여 사용자가 시청할 때마다 수익을 올리고 시청한 사용자에게 가상 아이템으로 보상해주는 수익 창출 도구입니다. Unity Ads를 통해 귀사 게임의 사용자를 수익화하려면 게임 내부에 제품을 통합해야 합니다. 이 문서에는 해당 작업 과정이 소개되어 있습니다.

Unity Ads 통합은 다음의 두 과정으로 구성됩니다.
- Unity Ads를 Android 게임에 통합하기
- [Applifier 관리 패널][1]에서 Unity Ads 설정하기

### Unity Ads를 Android Game에 통합하기
> 
> 참고: 아직 Unity Ads Android SDK가 없다면 [여기][2]를 클릭하여 다운로드하십시오.
> 

Android 게임에 Unity Ads를 통합하는 과정은 매우 간단하며 무거운 통합 작업을 요구하지 않습니다. 귀사의 응용 프로그램에서 Unity Ads를 사용하는 과정은 아래에 간단한 절차로 기술되어 있습니다.

- `unity-ads-android.jar`를 프로젝트에 추가
- `AndroidManifest.xml` 편집
- SDK를 game ID로 초기화
- 사용자에게 제공 가능한 캠페인 존재 여부 확인
- 사용자에게 Unity Ads 출력
- 사용자가 제안과 상호작용하면 Unity Ads에서 비디오 재생
- 사용자가 비디오 시청을 마칠 때까지 대기한 다음, 보상으로 아이템 지급

실제 코드 수준의 통합 작업은 아래 섹션에 기술되어 있습니다. 제품 통합 중에 문제가 발생했을 때는 티켓을 기재하여 support@applifier.zendesk.com으로 보내 주십시오.

#### Unity Ads SDK를 프로젝트에 추가
프로젝트에 SDK를 추가하려면 Eclipse에서 해당 프로젝트를 마우스 오른쪽 단추로 클릭한 다음 'Properties'(속성)를 선택합니다. 이렇게 하면 프로젝트 속성 대화 상자가 출력됩니다. 대화 상자 왼쪽에서 'Java Build Path'(Java 빌드 경로)를 선택할 수 있습니다.

Java Build Path 섹션에서 Libraries(라이브러리) 탭을 선택한 다음 `Add External JARs…`(외부 JAR 파일 추가…)를 클릭합니다. SDK 배포 디렉터리 `android/sources/jar/`에서 `unity-ads-android.jar`를 찾습니다. `OK`(확인)를 클릭하여 설정을 닫습니다.

#### AndroidManifest.xml 파일 편집
Unity Ads를 올바르게 사용하려면 `AndroidManifest.xml` 파일에 다음 권한을 추가해야 합니다(아직 포함되지 않았을 경우).
```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>
<uses-permission android:name="android.permission.INTERNET" />
```
권한을 추가한 다음에는 매니페스트에 필수 액티비티 정보를 추가해야 합니다.
```xml
<activity
   android:name="com.unity3d.ads.android.view.UnityAdsFullscreenActivity"
   android:configChanges="keyboardHidden|orientation|screenLayout|screenSize|smallestScreenSize"
   android:theme="@android:style/Theme.NoTitleBar.Fullscreen"
   android:hardwareAccelerated="true"
/>
```
상기 옵션은 `targetSdkVersion`에 따른 것이며, 실제 작업 중에 사용하게 될 수도 있는 옵션일 뿐입니다.

> 참고: 액티비티 매개 변수의 `hardwareAccelerated` 속성과 관련하여 오류가 발생할 때는 `targetSdk`를 `level 11`로 정의해야 합니다. 이 작업은 Android SDK의 최소 요건에 영향을 미치지 않습니다. `targetSdk version`을 변경할 수 없다면 hardwareAccelerated 속성을 제거해도 되지만, 이렇게 하면 Unity Ads의 UX에 나쁜 영향을 줍니다.

#### ProGuard 호환성
ProGuard가 클래스 이름을 난독 처리하여 SDK를 파손시킨다는 일부 보고가 있었습니다. 이 문제를 예방하려면 `proguard.cfg` 설정 파일에 다음 행을 추가해야 합니다.
```java
-keep public class com.unity3d.ads.android.webapp.UnityAdsWebBridge
-keepclassmembers class com.unity3d.ads.android.webapp.UnityAdsWebBridge {
    public boolean handleWebEvent (java.lang.String, java.lang.String);
}
```
#### 코드베이스에 Unity Ads 통합

##### UnityAds 초기화
Unity Ads의 기능은 `UnityAds` 클래스를 통해서 제공됩니다. `UnityAds-class`를 초기화할 때는 부모 액티비티(대체로 현재 클래스), game ID, `UnityAdsListener`를 전달해야 합니다. 참고: Unity Ads의 인스턴스를 생성하기 전에 반드시 디버그 및 테스트 모드가 설정되어 있어야 합니다. 프로덕션으로 이행하기 전에 두 모드를 사용하지 않음으로 설정하십시오.
```java
UnityAds.setDebugMode(true);
UnityAds.setTestMode(true);
UnityAds unityAds = new UnityAds((Activity)this, "11001", (UnityAdsListener)this);
```
해당 클래스는 싱글톤 디자인 패턴을 구현하므로, Unity Ads의 초기화가 완료되면 `UnityAds.instance` 속성을 통해서 클래스 인스턴스에 액세스할 수 있습니다.

##### 액티비티 수명 주기로 통합
Unity Ads SDK는 액티비티 수명 주기 내에 발생하는 변경을 통지받아야 하며, 이렇게 해야 현재 액티비티를 계속 추적할 수 있습니다. 이것은 `onResume 메서드`에서 `changeActivity(Activity)` 메서드를 호출하여 쉽게 처리할 수 있습니다.

예:
```java
@Override
public void onResume() {
  super.onResume();
  UnityAds.instance.changeActivity(this);
}
```
대체로 이 정도로 충분하지만 Unity Ads를 시작할 때 응용 프로그램 내에서 산발적인 동작이 관찰된다면, 액티비티의 `onCreate()` 메서드에서 `changeActivity(this)`도 함께 호출할 것을 권장합니다.

#### UnityAdsListener 인터페이스
Unity Ads SDK는 `UnityAdsListener` 인터페이스를 통해 중요한 이벤트를 게임에 통지하는데, 이 인터페이스는 초기화 시에 반드시 `UnityAds`로 전달해야 합니다. 또, `setListener(UnityAdsListener)` 메서드를 통해 대체 리스너를 설정해도 됩니다. 해당 인터페이스에서 가장 중요한 메서드는 `onFetchCompleted`과 `onFetchFailed`이며, 이들은 게임에 현재 사용자의 광고 시청 가능성을 통지합니다.

`UnityAds` 클래스는 인스턴스화할 때 비동기적 인벤토리 확인을 자동으로 수행하며, 확인을 완료한 다음에는 캠페인이 사용 가능하다면 `onFetchCompleted` 메서드를, 사용 가능한 인벤토리가 없다면(또는 제한된 연결성 등으로 인벤토리를 가져올 수 없다면) `onFetchFailed`를 호출합니다. `onFetchCompleted` 정보를 받기 전에는 사용자에게 어떠한 제안도 홍보해서는 안 됩니다.

이 인터페이스는 다음 메서드를 통해서 Unity Ads 뷰와 상호 작용하는 사용자에 관한 정보도 제공합니다.

- `onShow()`－사용자가 Unity Ads 제안 뷰를 볼 때 호출됨
- `onShow()`－사용자가 Unity Ads 제안 뷰를 닫을 때 호출됨
- `onVideoStarted()`－사용자가 비디오 재생을 시작할 때 호출됨
- `onVideoCompleted(String itemKey)`－비디오 재생이 완료되면 호출됨. 이 단계는 사용자에게 보상이 지급되어야 함도 알려줍니다.

##### Unity Ads 출력
현재 사용자를 위한 인벤토리가 있음이 확인(`onFetchCompleted`을 통해서)되면 사용자에게 Unity Ads를 출력해도 됩니다. 가장 간단한 방법은 사용자에게 제안 대화 상자를 열어주는 `show` 메서드를 호출하는 것입니다.
```java
UnityAds.instance.show();
```
하지만 `show` 메서드에 요청받은 매개 변수를 정의하는 `Map` 객체를 전달하여 Unity Ads가 출력되는 방법을 제어할 수 있습니다. 매개 변수는 다음과 같습니다.

- `UnityAds.UNITY_ADS_OPTION_NOOFFERSCREEN_KEY`－이것을 true로 설정하면 사용자가 보상 아이템을 확인하고 비디오를 선택하게 해주는 제안 화면이 출력되지 않지만, 사용 가능한 캠페인의 첫 번째 비디오가 자동으로 재생됩니다. 기본 설정은 false입니다.
- `UnityAds.UNITY_ADS_OPTION_OPENANIMATED_KEY`－이것을 true로 설정하면 제안 화면이 애니메이션 처리되어 출력됩니다. 기본 설정은 false입니다.
- `UnityAds.UNITY_ADS_OPTION_VIDEO_USES_DEVICE_ORIENTATION`－이것을 true로 설정하면 Unity Ads 비디오 뷰가 장치의 방향을 따릅니다.
- `UnityAds.UNITY_ADS_OPTION_MUTE_VIDEO_SOUNDS`－이것을 true로 설정하면 무음 상태로 예고편이 시작됩니다.
- `UnityAds.UNITY_ADS_OPTION_GAMERSID_KEY`－이 매개 변수를 통해서 Unity Ads에 제안이나 user ID를 전달할 수 있습니다.

예:
```java
HashMap<String,Object> properties = new HashMap<String,Object>();
properties.put(UnityAds.UNITY_ADS_OPTION_NOOFFERSCREEN_KEY, true);
UnityAds.instance.show(properties);
```
#### 사용자에게 보상
비디오 시청을 완료한 사용자는 약속된 보상을 지급받아야 합니다. 보상 및 아이템 키는 https://my.applifier.com/ 의 Applifier 관리 패널에서 설정합니다.

비디오가 완료되면 `onVideoCompleted(String itemKey)` 리스너 메서드가 호출되고 현재 보상 아이템 키가 매개 변수로 전달됩니다.

> 아이템 키에 대해서:
> 아이템 키는 게임 내의 다양한 보상을 구분하기 위한 것입니다. 게임 코드 내부에서 가상 아이템의 지급을 완료하려면 게임을 업데이트하지 않고 보상 아이템을 변경할 방법이 필요합니다. 따라서 Unity Ads SDK에서는 코드로 전달되는 아이템 키를 [Applifier 관리 패널][1]상에서 설정할 수 있게 해줍니다. 코드에 가능한 한 많은 아이템을 추가하고 여러 아이템 키를 사용하여 각 아이템을 구분하는 것이 좋습니다. 이렇게 하면 코드를 변경하지 않고도 아이템을 변경할 수 있습니다.

현재 설정된 기본 보상 아이템은 `getCurrentRewardItemKey()` 메서드를 통해서 사용할 수 있는데, 이 메서드는 사용자에게 보상해야 할 아이템이 어떤 것인지 확인하는 용도로 사용할 수 있습니다. 원한다면 `show`를 호출하기 전에 `setRewardItemKey(String)` 메서드를 호출하여 아이템을 변경할 수 있습니다. 이렇게 하면 Unity Ads 제안 화면에서 기본 아이템 대신 변경한 아이템을 보상으로 보여줍니다. 항상 `getDefaultRewardItemKey()`를 호출하여 기본 아이템의 아이템 키를 가져올 수 있습니다.

#### Ad-placement 사용
> 새 기능

이 기능은 [Applifier 관리 패널][1]에서 별개의 광고 설정을 다르게 구성할 수 있게 해줍니다. 일반적인 예로는 보상형(예: 비디오를 시청하면 코인 100개 지급)과 비 보상형 광고를 둘 다 보여주는 게임을 들 수 있겠습니다. 일반적으로 보상형 광고는 건너뛸 수 없고 비 보상형 광고는 건너뛸 수 있습니다.

게임 개발사는 SDK에 추가된 새 메서드 두 가지를 통해 다양한 옵션을 활용하여 게임상에서 광고를 노출할 수 있습니다.

```java
  public boolean setZone(String zoneId) {
  public boolean setZone(String zoneId, String rewardItemKey) {
```

`zoneId`는 Ad-placement를 정의할 때 [Unity Ads 관리 패널][1]에서 정의한 것입니다.
`rewardItemKey`는 보상 아이템을 정의할 때 [Unity Ads 관리 패널][1]에서 정의한 것입니다.

#### 통합 관련 지원
제품 통합 중에 문제가 발생했을 때는 티켓을 기재하여 support@applifier.zendesk.com으로 보내 주십시오.

### 의견

[1]: http://my.applifier.com
[2]: https://github.com/Applifier/unity-ads
