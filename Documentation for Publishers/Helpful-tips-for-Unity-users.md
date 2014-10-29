As a quick drag-n-drop solution we are providing this [Unity Ads Helper script](https://gist.github.com/wcoastsands/9c1682579412efd49e32). 

Simply add it to a new game object in your scene, enter the game IDs specific to each platform in the fields provided, and then call UnityAdsHelper.ShowAd() from anywhere in your game code to show an ad.

A few of the benefits of using this script is that it manages your game IDs, test mode, and SDK debug output levels for you depending on whether _Build Settings_ in Unity has _Development Build_ enabled. This gives you the flexibility to test without the hassle of having to make changes to your code, or risk submitting a production build with test mode still enabled. Use this script to customize and create new ShowAd and HandleShowResult methods. Then call your ShowAd methods from any script in your project.

If you want to keep usage stats generated while testing separate from production stats, create a secondary game profile for each platform in the [Unity Ads Admin](http://unityads.unity3d.com/admin/), then enter the new game IDs into the Test Game ID fields. Test profiles can also be useful if you have a development server for testing [S2S redeem callbacks](https://github.com/Applifier/unity-ads/wiki/Server-to-server-Redeem-Callbacks).

We still recommend that you first check that ads are ready and available, so best to place UnityAdsHelper.ShowAd() within a conditional statement that calls UnityAdsHelper.isReady(). If you're referencing this script from a UnityScript, first move the UnityAdsHelper script to the Standard Assets directory.

For example:
`using UnityEngine;

public class UnityAdsButton : MonoBehaviour
{
	public string zone = string.Empty;

	void Update ()
	{
		collider.enabled = UnityAdsHelper.isReady(zone);
	}

	void OnMouseUpAsButton ()
	{
		UnityAdsHelper.ShowAd(zone);
	}
}`

The following demo scripts are just a few examples of how to integrate Unity Ads into your project. Each demo is fully commented to help get you up to speed quickly:
* [Basic Unity Ads Demo](https://gist.github.com/wcoastsands/3d003528a76f94fa2ede)
* [Robust Unity Ads Demo](https://gist.github.com/wcoastsands/ddca26812e5e31bc81e3)
* [Super Simple Unity Ads Demo](https://gist.github.com/wcoastsands/b2b8b018a0ffe07e3aee)