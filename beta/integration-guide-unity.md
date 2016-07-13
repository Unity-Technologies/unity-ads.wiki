/*  
Title: Integration Guide for Unity  
Sort: 2  
*/

> If you are upgrading an existing integration, please see the [Upgrade Guide for Unity](upgrade-guide-unity) instead.
>
> **Please note:** the Unity Ads 2.0 SDK plugin for Unity supports Unity 5.3.0 and later. If you are using an earlier version of Unity, you will either need to upgrade to a compatible version of Unity to use the Unity Ads 2.0 SDK plugin, or continue using the [legacy plugin][2].

Follow the steps outlined below to integrate Unity Ads 2.0 SDK BETA plugin in your Unity project.

**Step 1:** Download and import the [Unity Ads 2.0 SDK plugin][4].

**Step 2:** Add a script to initialize Unity Ads when your game loads.

1. Open the scene that loads first in your game.
1. Create a new GameObject in the scene.
1. Add the following script to the new GameObject.
1. Replace the example game IDs with your own.

```csharp  
using UnityEngine;
using UnityEngine.Advertisements;

public class UnityAdsInitializer : MonoBehaviour
{
	[SerializeField]
	private string
		androidGameId = "18658",
		iosGameId = "18660";

	[SerializeField]
	private bool testMode;

	void Start ()
	{
		string gameId = null;

		#if UNITY_ANDROID
		gameId = androidGameId;
		#elif UNITY_IOS
		gameId = iosGameId;
		#endif

		if (Advertisement.isSupported && !Advertisement.isInitialized) {
			Advertisement.Initialize(gameId, testMode);
		}
	}
}
```

**Step 3:** Use a Unity UI button to show an ad when clicked.

1. Select **GameObject > UI > Button** from the Unity menu.
1. Add the following script to the UI button.
1. Set the placement ID to the placement you want to show.

```csharp
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.Advertisements;

public class UnityAdsButton : MonoBehaviour
{
	[SerializeField]
	private string placementId = null;

	private Button _button;

	void Start ()
	{
		_button = GetComponent<Button>();

		if (_button)
		{
			_button.interactable = false;
			_button.onClick.AddListener(ShowAd);
		}
	}

	void Update ()
	{
		if (_button == null) return;

		_button.interactable = (
			Advertisement.isInitialized &&
			Advertisement.IsReady(placementId)
		);
	}

	public void ShowAd ()
	{
		Advertisement.Show(placementId);
	}
}
```

**Step 4:** Build and run your project.

[2]:https://www.assetstore.unity3d.com/en/#!/content/21027
[3]:https://www.assetstore.unity3d.com/en/#!/content/35439
[4]:https://cdn.unityads.unity3d.com/unitypackage/2.0.0-beta5/UnityAds.unitypackage
