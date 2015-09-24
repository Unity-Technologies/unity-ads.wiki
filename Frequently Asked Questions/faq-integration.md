/*
Title: Integration FAQ
Sort: 3
*/

# Frequently asked questions about integrating Unity Ads

### Q: Which version of Unity do I need? Does it work on free version also?

A: Unity Ads will work on unity version 4.3 onward. It works on all versions of Unity, including free.


### Q: I am testing Unity Ads and I can't get any ads

A: Especially if you are testing with "live-ads" you might exhaust your ad-plan. All ads that you view will enter a period of cooldown before they are shown again.

This means that if you are testing in a country that has few campaigns targeting your country, it is very easy to exhaust the adplan.

To always get ads, you can do testing with test-mode. This setting is available in your integration code (just make sure to turn that setting off when you release your game)

If you however want to test with live-ads you can send us your devices advertising identifier (iOS IDFA or Android Google Advertising identifier) and we'll mark your device as test-device which will then get an endless supply of ads.

