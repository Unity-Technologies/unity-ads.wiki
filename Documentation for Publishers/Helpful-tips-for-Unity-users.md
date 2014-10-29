As a quick drag-n-drop solution we are providing this [Unity Ads Helper script](https://gist.github.com/wcoastsands/9c1682579412efd49e32). Simply add it to a new game object in your scene, enter the game IDs specific to each platform in the fields provided, and then call UnityAdsHelper.ShowAd() from anywhere in your game code to show an ad. 

We still recommend that you first check that ads are ready and available, so best to place UnityAdsHelper.ShowAd() within a conditional statement that calls UnityAdsHelper.isReady(). If you're referencing this script from a UnityScript, first move the UnityAdsHelper script to the Standard Assets directory.

The following demo scripts are just a few examples of how to integrate Unity Ads into your project. Each demo is fully commented to help get you up to speed quickly:
* [Basic Unity Ads Demo](https://gist.github.com/wcoastsands/3d003528a76f94fa2ede)
* [Robust Unity Ads Demo](https://gist.github.com/wcoastsands/ddca26812e5e31bc81e3)
* [Super Simple Unity Ads Demo](https://gist.github.com/wcoastsands/b2b8b018a0ffe07e3aee)