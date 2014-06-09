Unity Adsは、ユーザーに他ゲームの予告編映像を表示できるマネタイゼーションツールです。ユーザーは視聴する度に通貨を稼ぐことができ、バーチャルアイテムで報酬を得ます。ユーザーをUnity Adsでマネタイズするには、製品をゲームに組み込む必要があります。本ドキュメントではその手順をご紹介します。

Unity Adsの組み込み作業には以下の工程が含まれます：
- Android向けゲームにUnity Adsを組み込む
- [Applifier管理パネル][1]にUnity Adsを設定する

### Android向けゲームにUnity Adsを組み込む
> 
>注意：まだお済みでない場合は、[こちら][2]をクリックしてUnity Ads Android SDKをダウンロードします。
> 

Android向けゲームにUnity Adsを組み込む手順は、とても簡単で難解なインテグレーションを必要としません。アプリにUnity Adsを使用する方法の概要は下記の通りです：

- `unity-ads-android.jar`をプロジェクトに追加
- `AndroidManifest.xml`を編集
- 取得したゲームIDでSDKを初期化
- ユーザーが利用可能なキャンペーンがあるか確認
- Unity Adsをユーザーに表示
- ユーザーがオファーに反応すると、Unity Adsはユーザーに映像を表示します
- ユーザーが映像を視聴し終わったら、報酬としてアイテムを付与

実際のコードレベルでのインテグレーションに関しては下部に説明がございます。製品の組み込みに問題がございましたら、support@applifier.zendesk.com にメールを送信しサポートチケットをご利用下さい。

#### Unity Ads SDKをプロジェクトに追加する
プロジェクトにSDKを追加するためには、Eclipseのプロジェクトを右クリックし、`Project Properties`を選択して下さい。project propertiesのダイアログが開きますので、左側の`Java Build Path`を選択します。

Java Build Path では、Librariesタブを選択し`Add External JAR`をクリックします。SDKのディストリビューションディレクトリ`android/sources/jar/`内で、`unity-ads-android.jar`を確認。`Click OK`で設定を閉じます。

#### AndroidManifest.xmlファイルを編集する
Unity Adsを正しく利用するために、お済みでない場合は`AndroidManifest.xml`ファイルに下記の必要なパーミッションを追加する必要があります：
```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>
<uses-permission android:name="android.permission.INTERNET" />
```
ぱーｍパーミッションを追加後、マニフェスト定義に必要なアクティビティ情報を追加して下さい：
```xml
<activity
   android:name="com.unity3d.ads.android.view.UnityAdsFullscreenActivity"
   android:configChanges="keyboardHidden|orientation|screenLayout|screenSize|smallestScreenSize"
   android:theme="@android:style/Theme.NoTitleBar.Fullscreen"
   android:hardwareAccelerated="true"
/>
```
オプションは`targetSdkVersion`により異なり、上記は目にするする可能性のある全てのオプションを記したものです。

> 注意：アクティビティパラメータの`hardwareAccelerated`プロパティに関するエラーが発生している場合、`targetSdk`を`level 11`に定義して下さい。Android SDKの最小要件に影響はございません。`targetSdk version`を変更できない場合は、hardwareAcceleratedのプロパティを削除することが可能ですがUnity AdsのUXに悪影響を及ぼします。

#### ProGuard互換性
ProGuardがSDKを破壊する方法でクラス名を難読化させるとの報告がございます。その発生を防ぐためには、`proguard.cfg`コンフィグファイルに下記を追加して下さい：
```java
-keep public class com.unity3d.ads.android.webapp.UnityAdsWebBridge
-keepclassmembers class com.unity3d.ads.android.webapp.UnityAdsWebBridge {
    public boolean handleWebEvent (java.lang.String, java.lang.String);
}
```
#### CodebaseにUnity Adsを組み込む

##### UnityAdsを初期化する
Unity Adsの機能性は`UnityAds class`から提供されます。`UnityAds-class`は初期化する際に次の値を渡す必要があります：親Activity（通常は現在のクラス）、ゲームID、そして`UnityAdsListener`。Unity Adsのインスタンスを作成する前に、デバッグとテストモードを必ずオンにして下さい。製品化する前に無効化するようご注意下さい。
```java
UnityAds.setDebugMode(true);
UnityAds.setTestMode(true);
UnityAds unityAds = new UnityAds((Activity)this, "11001", (UnityAdsListener)this);
```
Unity Adsが初期化されると、クラスがSingletonパターンを実行し、`UnityAds.instance`プロパティを通してクラスのインスタンスにアクセスが可能となります。

##### アクティビティのライフサイクルに組み込む
アクティビティのライフサイクルにおける変更は、最新のアクティビティを追跡するためにUnity Ads SDKに通知される必要があります。これは`onResume method`内の`changeActivity(Activity) method`を呼び出すことで簡単に実現できます。

例：
```java
@Override
public void onResume() {
  super.onResume();
  UnityAds.instance.changeActivity(this);
}
```
ほとんどのケースにおいてこれは有効ですが、ゲームでのUnity Adsの起動が散発的である場合は、Activityの`onCreate() method`内にある`changeActivity(this)`を呼び出すことをお勧めします。

#### UnityAdsListenerのインターフェース
Unity Ads SDKは`UnityAdsListener interface`を通して重要なイベントを対象ゲームに通知します。こちらは初期化に際し`UnityAds`に渡す必要がございます。`setListener(UnityAdsListener) method`で別のリスナーを設定することも可能です。最も重要なインターフェースのメソッドは、広告が現在のユーザーに利用可能であるかゲームに通知する`onFetchCompleted`と`onFetchFailed`です。

`UnityAds class`のインスタンスを作成する際、自動で非同期的にインベントリをチェックします。これが完了すると、利用可能なキャンペーンがある場合は`onFetchCompleted method`を、可能なインベントリがない場合（または接続が限定されている等の理由でインベントリを取得できなかった場合）は`onFetchFailed`を呼び出します。`onFetchCompleted`の情報取得前にユーザーにオファーの宣伝をしてはいけません。

インターフェースはUnity Adsのオファービューに対するユーザーの反応に関する情報も以下のメソッドで提供します：

- `onShow()` ―Unity Adsのオファービューがユーザーに表示された際に呼び出されます
- `onHide()` ―Unity Adsのオファービューがユーザーにより閉じられた際に呼び出されます
- `onVideoStarted()` ―ユーザーにより映像再生が始まった際に呼び出されます
- `onVideoCompleted(String itemKey)` ―映像再生が完了した際に呼び出されます。このステップでは、ユーザーに報酬を付与するべきであるとの通知も行われます。

##### Unity Adsの表示
（`onFetchCompleted`で）現在のユーザーに向けたインベントリが存在することが確認できたら、Unity Adsをユーザーに表示できます。その最も簡単な方法は、ユーザーへのオファーダイアログを開く`show method`の呼び出しです：
```java
UnityAds.instance.show();
```
しかしながら、リクエストされたプロパティを定義する`Map object`である`show method`を渡すことによって、Unity Adsの表示方法の制御が可能です。以下をご参照下さい：

- `UnityAds.UNITY_ADS_OPTION_NOOFFERSCREEN_KEY` ―これをtrueに設定した場合、ユーザーが報酬アイテムを見て視聴映像を選択するオファー画面は表示されず、利用可能なキャンペーンの最初の映像が自動的に再生されます。デフォルトはfalseに設定されます。
- `UnityAds.UNITY_ADS_OPTION_OPENANIMATED_KEY` ―これをtrueに設定した場合、オファースクリーンはアニメで表示されます。デフォルトはfalseに設定されます。
- `UnityAds.UNITY_ADS_OPTION_VIDEO_USES_DEVICE_ORIENTATION` ―これをtrueに設定した場合、Unity Adsの映像ビューはデバイスの向き（orientation）に従います。
- `UnityAds.UNITY_ADS_OPTION_MUTE_VIDEO_SOUNDS` ―これをtrueに設定した場合、トレーラーは音がミュートされた状態で始まります。
- `UnityAds.UNITY_ADS_OPTION_GAMERSID_KEY` ―このパラメータを通してUnity AdsにオファーまたはユーザーIDを与えられます。

例：
```java
HashMap<String,Object> properties = new HashMap<String,Object>();
properties.put(UnityAds.UNITY_ADS_OPTION_NOOFFERSCREEN_KEY, true);
UnityAds.instance.show(properties);
```
#### ユーザーへの報酬付与
ユーザーが映像の視聴を完了したら、約束した報酬を提供しなければいけません。報酬やアイテムのキーの設定は、https://my.applifier.com/ の Applifier管理パネルで行われます。

映像が終わると`onVideoCompleted(String itemKey) listener method`が呼び出され、報酬アイテムキーがパラメータとして渡されます。

> アイテムキーに関して
> アイテムキーはゲームにおける異なる報酬を区別するために使用する方法です。仮想アイテムの補充はゲームコード内で行われるので、ゲームのアップデートをせずに報酬アイテムを変更する方法が必要です。そのため、 Unity Ads SDKはあなたのコードにパスする[Applifier管理パネル][1]のアイテムキーを構成する許可を与えます。できるだけ多くの報酬アイテムをコードに追加することを推奨します。そうすれば、異なるアイテムキーで報酬アイテムを区別することができます。これにより、コードを変更せずにアイテムを変更することができます。

現在設定されたデフォルトの報酬アイテムは、どのアイテムがユーザーに与えられるべきなのかをチェックするために使うことができる `getCurrentRewardItemKey() method`を通して利用することができます。もし変更したい場合は、デフォルトアイテムの代わりに、Unity Adsが報酬としてユーザーにこのアイテムを表示するためのスクリーンを提供することになる`setRewardItemKey(String) method`を起動することで`show`を呼ぶ前にアイテムを変更することができます。`getDefaultRewardItemKey()`を呼び出すことで、デフォルトアイテムのitem keyを常に読み込むことができます。

#### Ad-placementの使用
> 新しい特徴

この機能により[Applifier管理パネル][2]の異なる広告設定に対し、異なる構成をすることができます。典型的な例では、インセンティブありの広告（ビデオを見れば100コインをゲットできる）となしの広告の両方を表示するゲームがあります。通常、インセンティブありの広告はスキップできでも、なしの広告はできません。

二つの新しい方法は、SDKがゲーム開発者にゲームで表示する広告について様々な異なるオプションを選べるようにするために追加されました。

```java
  public boolean setZone(String zoneId) {
  public boolean setZone(String zoneId, String rewardItemKey) {
```

 `zoneId`は、Ad-placementを定義するときに、[Unity Ads管理パネル][1]で定義されます。
 Ad-placementは、報酬アイテムを定義するときに、[Unity Ads管理パネル][1]で定義されます。

#### 構成サポート
製品の組み込みに問題がございましたら、support@applifier.zendesk.com にメールを送信しサポートチケットをご利用下さい。

### フィードバック

[1]: http://my.applifier.com
[2]: https://github.com/Applifier/unity-ads
