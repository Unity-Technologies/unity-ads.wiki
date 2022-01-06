/*  
Title: API deprecation guidelines
Sort: 100  
*/

**Important**: These guidelines are effective beginning with the release of Unity Ads SDK 4.0.0.

You are encouraged to use the best API set that meets your needs at the time of development. However, Unity encourages all developers to update to the latest SDK version as frequently as possible.

In order to ensure that Unity Ads delivers an optimized and consistent development experience, it must continue to evolve and extend the SDK and its API classes. As we adapt to platform and market changes, API classes become obsolete and need to be replaced by more effective versions.

In the event that Unity Ads intends to remove an API class, or alter it in a manner that breaks the previously supported functionality, Unity will endeavor to:

* Label the API as [deprecated](#deprecation), note the deprecation in the release notes, and (if applicable) update documentation and samples to provide a preferred alternative in the next [major or minor release](#semantic-versioning);
* Remove the deprecated API in a future major release; and
* Use reasonable efforts to provide no less than three (3) months’ notice of the removal of a deprecated API via a Deprecation Notice (see [Notifications](#notifications)).

## Exceptions
Exceptions to the aforementioned deprecation guidelines are cases where: 

* Unity Ads must remove an API as a result of a change in applicable law or its rights under contract;
* Continuing to provide the functionality could create a security, compliance, data privacy or other regulatory risk, or otherwise expose Unity and/or its third party partners and clients to any risk of liability or harm (as determined by Unity in it sole discretion); or 
* Continuing to provide the functionality could create a substantial economic or technical burden to Unity or to its third party partners and clients (including by overburdening, or threatening the integrity, performance or availability of, any underlying Unity services), as determined by Unity in its sole discretion. 

## Notifications
If an API becomes obsolete, Unity Ads will use reasonable efforts to provide a Deprecation Notice  via one or more of the following:

* Developer communication(s) to the [Monetization dashboard](https://dashboard.unity3d.com/monetization). The post will contain the Deprecation Notice, the alternative API (if available), and the target SDK version for removal;
* Official technical documentation updates containing the alternative API (if available); or 
* Updates to the SDK changelog in a section that contains links to more detailed information about which classes are being deprecated, applicable replacement classes, and the projected end of life date. 

## What to expect
Wherever possible, API classes and their supported functionality are maintained in a manner that is compatible with earlier versions. If it is necessary to change something in a way that is not backwards compatible, Unity Ads will create a new resource, media type, or version, and the old resource or media type will be maintained in accordance with the API deprecation policy.

Unity Ads will provide the following information for all announced deprecations:

<table>
  <tr>
   <td><strong>API to be removed</strong>
   </td>
   <td><strong>Deprecated in version</strong>
   </td>
   <td><strong>Removed in version</strong>
   </td>
   <td><strong>Depreciation reason</strong>
   </td>
  </tr>
  <tr>
   <td><code>oldExampleAPI</code>
   </td>
   <td>3.7.4
   </td>
   <td>Future major release
   </td>
   <td>Replace with <code>newExampleAPI</code>
   </td>
  </tr>
</table>

## Changes to these guidelines
These guidelines are subject to change without notice, and Unity reserves the right to modify its API deprecation process in its sole discretion and at any time.

## Definitions and concepts
#### Deprecation
Deprecated API classes may still be used but are no longer supported moving forward and will be removed in a future release.

#### Deprecation Notice
Provides advanced notification that an API class will be replaced in an upcoming SDK release. This is a good time for developers to upgrade their code.

#### Semantic Versioning
The Unity Ads SDK follows [semantic versioning standards](https://semver.org/). API classes will only be removed in major version releases.

#### API backwards compatibility
Unity tries to provide backward compatibility of all public APIs documented in the API reference. Developers must use the supported APIs listed in the API reference to ensure compatibility.

## Deprecated API classes
### Unity (C#)
The following API classes are deprecated or obsolete for the Unity SDK:

<table>
    <tr>
        <td><b>API to be removed</b>
        </td>
        <td><b>Deprecated in version</b>
        </td>
        <td><b>What to use instead</b>
        </td>
        <td><b>Removed in version</b>
        </td>
        <td><b>Depreciation reason</b>
        </td>
    </tr>
    <tr>
        <td><code>IsReady()</code>
        </td>
        <td>NA</td>
        <td>Use the updated <code>Load</code> method signature to access load callbacks.</td>
        <td>4.0.0</td>
        <td>No longer required with <code>Load</code> and <code>Show</code> functionality.</td>
    </tr>
    <tr>
        <td><code>IsReady(string placementId)</code>
        </td>
        <td>NA</td>
        <td>Use the updated <code>Load</code> method signature to access load callbacks.</td>
        <td>4.0.0</td>
        <td>No longer required with <code>Load</code> and <code>Show</code> functionality.</td>
    </tr>
    <tr>
        <td><code>AddListener(IUnityAdsListener listener)</code>
        </td>
        <td>NA</td>
        <td>Use the <code>Initialize</code>, <code>Load</code>, and <code>Show</code> methods' listeners.</td>
        <td>4.0.0</td>
        <td>Improved callbacks for <code>Load</code> and <code>Show</code> APIs.</td>
    </tr>
    <tr>
        <td><code>RemoveListener(IUnityAdsListener listener)</code>
        </td>
        <td>NA</td>
        <td>Use the <code>Initialize</code>, <code>Load</code>, and <code>Show</code> methods' listeners.</td>
        <td>4.0.0</td>
        <td>Improved callbacks for <code>Load</code> and <code>Show</code> APIs.</td>
    </tr>
    <tr>
        <td><code>GetPlacementState()</code>
        </td>
        <td>NA</td>
        <td>No direct replacement.</td>
        <td>4.0.0
        </td>
        <td>Improved callbacks for <code>Load</code> and <code>Show</code> APIs.</td>
    </tr>
    <tr>
        <td><code>GetPlacementState(string placementId)</code>
        </td>
        <td>NA
        </td>
        <td>No direct replacement.</td>
        <td>4.0.0
        </td>
        <td>No longer required with <code>Load</code> and <code>Show</code> functionality.
        </td>
    </tr>
    <tr>
        <td><code>IUnityAdsListener</code>
        </td>
        <td>NA
        </td>
        <td>Use the <code>IUnityAdsInitializationListener</code>, <code>IUnityAdsLoadListener</code>, and <code>IUnityAdsShowListener</code> interfaces.</td>
        <td>4.0.0
        </td>
        <td>Improved callbacks for <code>Load</code> and <code>Show</code> APIs.</td>
    </tr>
    <tr>
        <td><code>Show()</code>
        </td>
        <td>NA
        </td>
        <td>Use the <code>Show(string placementId)</code> method signature to specify an Ad Unity ID.
        </td>
        <td>4.0.0
        </td>
        <td>Updated <code>Load</code> and <code>Show</code> functionality.
        </td>
    </tr>
    <tr>
        <td><code>ShowOptions.resultCallback</code>
        </td>
        <td>3.1.0
        </td>
        <td>Use the <code>IUnityAdsShowListener</code> interface callbacks.
        </td>
        <td>4.0.0
        </td>
        <td>Updated <code>Load</code> and <code>Show</code> functionality.
        </td>
    </tr>
</table>

### Android (Java)
The following API classes are deprecated or obsolete for the Android SDK:

<table>
    <tr>
        <td><b>API to be removed</b>
        </td>
        <td><b>Deprecated in version</b>
        </td>
        <td><b>What to use instead</b>
        </td>
        <td><b>Removed in version</b>
        </td>
        <td><b>Depreciation reason</b>
        </td>
    </tr>
    <tr>
        <td><code>initialize(final Activity activity, final String gameId, final IUnityAdsListener listener)</code>
        </td>
        <td>3.4.0
        </td>
        <td>Use the consolidated <code>initialize</code> method signature.</td>
        <td>4.0.0
        </td>
        <td>Replaced by consolidated <code>initialize</code> API.
        </td>
    </tr>
    <tr>
        <td><code>initialize(final Activity activity, final String gameId)</code>
        </td>
        <td>3.4.0
        </td>
        <td>Use the consolidated <code>initialize</code> method signature.</td>
        <td>4.0.0
        </td>
        <td>Replaced by consolidated <code>initialize</code> API.
        </td>
    </tr>
    <tr>
        <td><code>initialize(final Activity activity, final String gameId, final IUnityAdsInitializationListener initializationListener)</code>
        </td>
        <td>3.4.0
        </td>
        <td>Use the consolidated <code>initialize</code> method signature.</td>
        <td>4.0.0
        </td>
        <td>Replaced by consolidated <code>initialize</code> API.
        </td>
    </tr>
    <tr>
        <td><code>initialize(final Activity activity, final String gameId, final IUnityAdsListener listener, final boolean testMode)</code>
        </td>
        <td>3.4.0
        </td>
        <td>Use the consolidated <code>initialize</code> method signature.</td>
        <td>4.0.0
        </td>
        <td>Replaced by consolidated <code>initialize</code> API.
        </td>
    </tr>
    <tr>
        <td><code>initialize(final Activity activity, final String gameId, final boolean testMode)</code>
        </td>
        <td>3.4.0
        </td>
        <td>Use the consolidated <code>initialize</code> method signature.</td>
        <td>4.0.0
        </td>
        <td>Replaced by consolidated <code>initialize</code> API.
        </td>
    </tr>
    <tr>
        <td><code>initialize(final Activity activity, final String gameId, final boolean testMode, final IUnityAdsInitializationListener initializationListener)</code>
        </td>
        <td>3.4.0
        </td>
        <td>Use the consolidated <code>initialize</code> method signature.</td>
        <td>4.0.0
        </td>
        <td>Replaced by consolidated <code>initialize</code> API.
        </td>
    </tr>
    <tr>
        <td><code>initialize(final Activity activity, final String gameId, final IUnityAdsListener listener, final boolean testMode, final boolean enablePerPlacementLoad)</code>
        </td>
        <td>3.4.0
        </td>
        <td>Use the consolidated <code>initialize</code> method signature.</td>
        <td>4.0.0
        </td>
        <td>Replaced by consolidated <code>initialize</code> API.</td>
    </tr>
    <tr>
        <td><code>initialize(final Activity activity, final String gameId, final boolean testMode, final boolean enablePerPlacementLoad)</code>
        </td>
        <td>3.4.0
        </td>
        <td>Use the consolidated <code>initialize</code> method signature.</td>
        <td>4.0.0
        </td>
        <td>Replaced by consolidated <code>initialize</code> API.
        </td>
    </tr>
    <tr>
        <td><code>initialize(final Activity activity, final String gameId, final boolean testMode, final boolean enablePerPlacementLoad, final IUnityAdsInitializationListener initializationListener)</code>
        </td>
        <td>3.4.0
        </td>
        <td>Use the consolidated <code>initialize</code> method signature.</td>
        <td>4.0.0
        </td>
        <td>Replaced by consolidated <code>initialize</code> API.
        </td>
    </tr>
    <tr>
        <td><code>initialize(final Context context, final String gameId, final boolean testMode, final boolean enablePerPlacementLoad)</code>
        </td>
        <td>NA
        </td>
        <td>Use the consolidated <code>initialize</code> method signature.</td>
        <td>4.0.0
        </td>
        <td>Replaced by consolidated <code>initialize</code> API.
        </td>
    </tr>
    <tr>
        <td><code>initialize(final Context context, final String gameId, final boolean testMode, final boolean enablePerPlacementLoad, final IUnityAdsInitializationListener initializationListener)</code>
        </td>
        <td>NA
        </td>
        <td>Use the consolidated <code>initialize</code> method signature.</td>
        <td>4.0.0
        </td>
        <td>Replaced by consolidated <code>initialize</code> API.
        </td>
    </tr>
    <tr>
        <td><code>setListener(IUnityAdsListener listener)</code>
        </td>
        <td>3.4.0
        </td>
        <td>Use the <code>initialize</code>, <code>load</code>, and <code>show</code> methods' listeners.</td>
        <td>4.0.0
        </td>
        <td>Improved callbacks for <code>Show</code> and <code>Load</code> APIs.
        </td>
    </tr>
    <tr>
        <td><code>getListener()</code>
        </td>
        <td>3.4.0
        </td>
        <td>Use the <code>initialize</code>, <code>load</code>, and <code>show</code> methods' listeners.				</td>
        <td>4.0.0
        </td>
        <td>Improved callbacks for <code>Show</code> and <code>Load</code> APIs.
        </td>
    </tr>
    <tr>
        <td><code>addListener(IUnityAdsListener listener)</code>
        </td>
        <td>NA
        </td>
        <td>Use the <code>initialize</code>, <code>load</code>, and <code>show</code> methods' listeners.</td>
        <td>4.0.0
        </td>
        <td>Improved callbacks for <code>Show</code> and <code>Load</code> APIs.
        </td>
    </tr>
    <tr>
        <td><code>removeListener(IUnityAdsListener listener)</code>
        </td>
        <td>NA
        </td>
        <td>Use the <code>initialize</code>, <code>load</code>, and <code>show</code> methods' listeners.</td>
        <td>4.0.0
        </td>
        <td>Improved callbacks for <code>Show</code> and <code>Load</code> APIs.
        </td>
    </tr>
    <tr>
        <td><code>isReady()</code>
        </td>
        <td>3.7.1
        </td>
        <td>Use the updated <code>load</code> method signature to access load callbacks.</td>
        <td>4.0.0
        </td>
        <td>Introduced a <code>Load</code> API with callbacks.
        </td>
    </tr>
    <tr>
        <td><code>isReady(String placementId)</code>
        </td>
        <td>3.7.1
        </td>
        <td>Use the updated <code>load</code> method signature to access load callbacks.</td>
        <td>4.0.0
        </td>
        <td>Introduced a <code>Load</code> API with callbacks.
        </td>
    </tr>
    <tr>
        <td><code>getPlacementState()</code>
        </td>
        <td>NA
        </td>
        <td>No direct replacement.</td>
        <td>4.0.0
        </td>
        <td>No longer required with <code>Load</code> and <code>Show</code> functionality.
        </td>
    </tr>
    <tr>
        <td><code>show(final Activity activity)</code>
        </td>
        <td>3.7.0
        </td>
        <td>Use the updated <code>show</code> method signature to access show callbacks.
        </td>
        <td>4.0.0
        </td>
        <td>Introduced a <code>Show</code> API with callbacks.
        </td>
    </tr>
    <tr>
        <td><code>IUnityAdsListener</code>
        </td>
        <td>NA
        </td>
        <td>Use the <code>IUnityAdsInitializationListener</code>, <code>IUnityAdsLoadListener</code>, <code>IUnityAdsShowListener</code>
interfaces.</td>
        <td>4.0.0
        </td>
        <td>Improved callbacks for <code>Show</code> and <code>Load</code> APIs.</td>
    </tr>
    <tr>
        <td><code>IUnityAdsExtendedListener</code>
        </td>
        <td>NA
        </td>
        <td>Use the <code>IUnityAdsShowListener</code> interface.</td>
        <td>4.0.0
        </td>
        <td>Improved callbacks for <code>Show</code> and <code>Load</code> APIs.	
        </td>
    </tr>
    <tr>
        <td><code>com.unity3d.services.monetization</code>
        </td>
        <td>NA
        </td>
        <td>Use the <code>UnityAds.java</code> API.</td>
        <td>4.0.0
        </td>
        <td>Legacy <code>Monetization</code> API not supported.
        </td>
    </tr>
    <tr>
        <td><code>com.unity3d.services.purchasing</code>
        </td>
        <td>NA
        </td>
        <td>No direct replacement.</td>
        <td>4.0.0
        </td>
        <td>Legacy <code>Monetization</code> API not supported.
        </td>
    </tr>
</table>

### iOS (Objective-C)
The following API classes are deprecated or obsolete for the iOS SDK:

<table>
    <tr>
        <td><b>API to be removed</b>
        </td>
        <td><b>Deprecated in version</b>
        </td>
        <td><b>What to use instead</b>
        </td>
        <td><b>Removed in version</b>
        </td>
        <td><b>Depreciation reason</b>
        </td>
    </tr>
    <tr>
        <td><code>UnityAdsDelegate</code>
        </td>
        <td>NA
        </td>
        <td>Use the <code>UnityAdsInitializationDelegate</code>, <code>UnityAdsLoadDelegate</code>, and <code>UnityAdsShowDelegate</code> interfaces.
        </td>
        <td>4.0.0
        </td>
        <td>Replaced by consolidated <code>Initialize</code> API.
        </td>
    </tr>
    <tr>
        <td><code>UnityAdsDelegateUtil</code></td>
        <td>NA
        </td>
        <td>Use the <code>UnityAdsInitializationDelegate</code>, <code>UnityAdsLoadDelegate</code>, and <code>UnityAdsShowDelegate</code> interfaces.
        </td>
        <td>4.0.0
        </td>
        <td>Replaced by consolidated <code>Initialize</code> API.</td>
    </tr>
    <tr>
        <td><code>UADSInAppPurchaseMetaData</code>
        </td>
        <td>NA
        </td>
        <td>No direct replacement; however you can use the generic <code>MetaData</code> class.
        </td>
        <td>4.0.0
        </td>
        <td>Replaced by consolidated <code>Initialize</code> API.</td>
    </tr>
    <tr>
        <td><code>UnityAdsExtendedDelegate</code>
        </td>
        <td>NA
        </td>
        <td>Use the <code>UnityAdsInitializationDelegate</code>, <code>UnityAdsLoadDelegate</code>, and <code>UnityAdsShowDelegate</code> interfaces.
        </td>
        <td>4.0.0
        </td>
        <td>Replaced by consolidated <code>Initialize</code> API.</td>
    </tr>
    <tr>
        <td>
            <p><code>initialize: (NSString &ast;)gameId<br />	delegate: (nullable id&lt;UnityAdsDelegate&gt;)</code>
            </p>
        </td>
        <td>3.4.0
        </td>
        <td>
            <p>Use the consolidated <code>Initialize</code> method signature.</p>
        </td>
        <td>4.0.0
        </td>
        <td>Replaced by consolidated <code>Initialize</code> API.
        </td>
    </tr>
    <tr>
        <td><code>initialize: (NSString &ast;)gameId<br />	delegate: (nullable id&lt;UnityAdsDelegate&gt;)delegate<br />	testMode: (BOOL)testMode</code>
        </td>
        <td>3.4.0
        </td>
        <td>
            <p>Use the consolidated <code>Initialize</code> method signature.</p>
        </td>
        <td>4.0.0
        </td>
        <td>Replaced by consolidated Initialize API.
        </td>
    </tr>
    <tr>
        <td><code>initialize: (NSString &ast;)gameId<br />	delegate: (nullable id&lt;UnityAdsDelegate&gt;)delegate<br />	testMode: (BOOL)testMode<br />	enablePerPlacementLoad: (BOOL)enablePerPlacementLoad</code>
        </td>
        <td>3.4.0
        </td>
        <td>
            <p>Use the consolidated <code>Initialize</code> method signature.</p>
        </td>
        <td>4.0.0
        </td>
        <td>Replaced by consolidated Initialize API.
        </td>
    </tr>
    <tr>
        <td><code>initialize: (NSString &ast;)gameId<br />	testMode: (BOOL)testMode<br />	enablePerPlacementLoad: (BOOL)enablePerPlacementLoad</code>
        </td>
        <td>3.4.0
        </td>
        <td>
            <p>Use the consolidated <code>Initialize</code> method signature.</p>
        </td>
        <td>4.0.0
        </td>
        <td>Replaced by consolidated <code>initialize</code> API.
        </td>
    </tr>
    <tr>
        <td><code>initialize: (NSString &ast;)gameId<br />	testMode: (BOOL)testMode<br />	enablePerPlacementLoad: (BOOL)enablePerPlacementLoad<br />	initializationDelegate: (nullable id&lt;UnityAdsInitializationDelegate&gt;)initializationDelegate;</code>
        </td>
        <td>3.4.0
        </td>
        <td>
            <p>Use the consolidated <code>Initialize</code> method signature.</p>
        </td>
        <td>4.0.0
        </td>
        <td>Replaced by consolidated <code>initialize</code> API.
        </td>
    </tr>
    <tr>
        <td><code>show: (UIViewController &ast;)viewController</code>
        </td>
        <td>3.7.0
        </td>
        <td>
            <p>Use the updated <code>show</code> method signature.</p>
        </td>
        <td>4.0.0
        </td>
        <td>Introduced a <code>show</code> API with callbacks.
        </td>
    </tr>
    <tr>
<<<<<<< HEAD
        <td><code>show: (UIViewController &ast;)viewController<br />	placementId: (NSString &ast;)placementId</code>
=======
        <td><code>show: (UIViewController \*)viewController<br />  placementId: (NSString \*)placementId</code>
>>>>>>> 7de6e9a57ea35748a692aba55aede2e7f7f81fa9
        </td>
        <td>3.7.0
        </td>
        <td>
            <p>Use the updated <code>show</code> method signature.</p>
        </td>
        <td>4.0.0
        </td>
        <td>Introduced a <code>show</code> API with callbacks.
        </td>
    </tr>
    <tr>
        <td><code>show: (UIViewController &ast;)viewController<br />	placementId: (NSString &ast;)placementId<br />	options: (UADSShowOptions &ast;)options</code>
        </td>
        <td>3.7.0
        </td>
        <td>
            <p>Use the updated <code>show</code> method signature.</p>
        </td>
        <td>4.0.0
        </td>
        <td>Introduced a <code>Show</code> API with callbacks.
        </td>
    </tr>
    <tr>
        <td><code>getDelegate</code>
        </td>
        <td>3.4.0
        </td>
        <td>Use the <code>initialize</code>, <code>load</code>, and <code>show</code> methods' delegate interfaces.
        </td>
        <td>4.0.0
        </td>
        <td>No longer required with <code>Load</code> and <code>Show</code> functionality.
        </td>
    </tr>
    <tr>
        <td><code>setDelegate: (id&lt;UnityAdsDelegate&gt;)delegate</code>
        </td>
        <td>3.4.0
        </td>
        <td>Use the <code>initialize</code>, <code>load</code>, and <code>show</code> methods' delegate interfaces.</td>
        <td>4.0.0
        </td>
        <td>No longer required with <code>Load</code> and <code>Show</code> functionality.</td>
    </tr>
    <tr>
        <td><code>addDelegate: (__nullable id&lt;UnityAdsDelegate&gt;)delegate</code>
        </td>
        <td>3.7.0
        </td>
        <td>Use the <code>initialize</code>, <code>load</code>, and <code>show</code> methods' delegate interfaces.</td>
        <td>4.0.0
        </td>
        <td>No longer required with <code>Load</code> and <code>Show</code> functionality.</td>
    </tr>
    <tr>
        <td><code>removeDelegate: (id&lt;UnityAdsDelegate&gt;)delegate;</code>
        </td>
        <td>NA
        </td>
        <td>Use the <code>initialize</code>, <code>load</code>, and <code>show</code> methods' delegate interfaces.
        </td>
        <td>4.0.0
        </td>
        <td>No longer required with Load and Show functionality.
        </td>
    </tr>
    <tr>
        <td><code>isReady</code>
        </td>
        <td>3.7.1
        </td>
        <td>
            <p>Use the updated <code>load</code> method signature.</p>
        </td>
        <td>4.0.0
        </td>
        <td>Introduced a <code>load</code> API with callbacks.
        </td>
    </tr>
    <tr>
        <td><code>isReady: (NSString &ast;)placementId</code>
        </td>
        <td>3.7.1
        </td>
        <td>
            <p>Use the updated <code>load</code> method signature.</p>
        </td>
        <td>4.0.0
        </td>
        <td>Introduced a <code>load</code> API with callbacks.</td>
    </tr>
    <tr>
        <td><code>getPlacementState</code>
        </td>
        <td>NA
        </td>
        <td>No direct replacement.
        </td>
        <td>4.0.0
        </td>
        <td>No longer required with <code>Load</code> and <code>Show</code> functionality.
        </td>
    </tr>
    <tr>
        <td><code>getPlacementState: (NSString &ast;)placementId</code>
        </td>
        <td>NA</td>
        <td>No direct replacement.</td>
        <td>4.0.0</td>
        <td>No longer required with <code>Load</code> and <code>Show</code> functionality.</td>
    </tr>
    <tr>
        <td>All of the <code>monetization</code> classes</td>
        <td>3.4.0</td>
        <td>Use the <code>UnityAdvertisement.h</code> class.</td>
        <td>4.0.0</td>
        <td>Legacy <code>Monetization</code> API not supported.</td>
    </tr>
    <tr>
        <td>All of the <code>purchasing</code> classes</td>
        <td>3.4.0</td>
        <td>No direct replacement.</td>
        <td>4.0.0</td>
        <td>Legacy <code>Monetization</code> API not supported.</td>
    </tr>
</table>