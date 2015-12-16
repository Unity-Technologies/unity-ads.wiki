/*
Title: Getting Started with Unity Ads
Sort: 1
*/

## Thanks for downloading **Unity Ads!** ##

**Unity Ads** is an incredible mobile game ad network that allows you to easily monetize your existing user base.

Getting started is very simple. Don’t forget to review our [Best Practices Guide](http://unityads.unity3d.com/help/Documentation%20for%20Publishers/Design-Best-Practices) to find the best integration method for your game.

#### Manual For Unity 5.2 and later versions:
Read [Unity Manual for Unity Ads](http://docs.unity3d.com/Manual/UnityAdsHowTo.html) to start using Unity Ads in the simplest way!

#### For Unity 5.1 and earlier:

1. [Download the package](https://www.assetstore.unity3d.com/en/#!/content/21027) from the Unity Asset Store and import into [Unity](www.unity3d.com)
2. Go to http://unityads.unity3d.com and Sign Up for an account
3. Add your game to your profile and get your Game ID
4. Add this line in top of your script:
    ```using UnityEngine.Advertisements;```
4. Use this command when starting up your game:
    ```Advertisement.Initialize ("<YOUR GAME ID HERE>");```
5. And use this code to actually show the ad:
    ``` if(Advertisement.isReady()){ Advertisement.Show();
}```
6. For more information read the [Asset store integration guide](http://unityads.unity3d.com/help/Documentation%20for%20Publishers/Integration-Guide-for-Unity-Asset-Store)

#### For iOS or Android (native):

1. [Download our SDK](http://unityads.unity3d.com/help/Documentation%20for%20Publishers/Downloads)
2. Go to http://unityads.unity3d.com and Sign Up for an account
3. Add your game to your profile and get your Game ID
4. Integrate the SDK into your game.
  * [Integration guide for iOS](http://unityads.unity3d.com/help/Documentation%20for%20Publishers/Integration-Guide-for-iOS)
  * [Integration guide for Android](http://unityads.unity3d.com/help/Documentation%20for%20Publishers/Integration-Guide-for-Android)


That’s it!

Still have questions? Don't hesitate to contact us at unityads-support@unity3d.com
