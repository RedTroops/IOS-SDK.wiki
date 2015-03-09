<p align="center">
<img src="http://redtroops.com/images/logo_large.png" alt="RedTroops" width="150px">
</p>


#RedTroops SDK 2.0 for IOS
##Unity Documentation
Requirements: **IOS 6.0 +**

###Getting Started

RedTroops SDK 2.0 currently features:

**Push Notifications.**

**Send user spent time.**

**3 types of (HTML5/Image) ads.**


---------------
#####Before adding any of the following to your code, make sure to change the target file extension from (.cpp) to (.mm). 
---------------
**Setting Up RedTroops SDK 2.0 In Your Project**

Follow the steps below to get your RedTroops SDK 2.0 running:


1) Download the SDK from RedTroops' website. (The SDK must be added to the exported xCode project, NOT the unity project).

But before exporting the unity project you must add this code:

```unity
 using UnityEngine;
using System.Collections;

public class RedTroopsSDK : MonoBehaviour {
    
    [System.Runtime.InteropServices.DllImport("__Internal")]
    extern static public void GetUnityInterstitial();
    [System.Runtime.InteropServices.DllImport("__Internal")]
    extern static public void GetUnityBanner();

    void GetInterstitial()
    {
        Debug.Log ("Requested Interstitial");
        GetUnityInterstitial();
    }

    void GetBanner()
    {
        Debug.Log ("Requested Banner");
        GetUnityBanner();
    }
}
```

Add RedTroopsSDK C# script as a new component to the Game Object which will trigger the ads showing (e.g. GameController).

> Note: If your scripts are in C#, do not forget to add `using System;` to import `Exception`.

To show an interstitial ad:-
JS:

```java
     #if UNITY_IPHONE
     if (Application.platform == RuntimePlatform.IPhonePlayer) {
        try{
            this.GetComponent("RedTroopsSDK").GetComponent("RedTroopsSDK").SendMessage("GetInterstitial");
        } catch (err){
            Debug.Log("SDK does not exist");
        }
     }
    #endif
```
C#:
```csharp
     #if UNITY_IPHONE
     if (Application.platform == RuntimePlatform.IPhonePlayer) {
        try{
		this.GetComponent ("RedTroopsSDK").GetComponent ("RedTroopsSDK").SendMessage ("GetInterstitial”);
	} catch (Exception err){
        	Debug.Log("SDK does not exist");
        }
	}
    #endif
```

To show a banner ad:
JS:
```java
     #if UNITY_IPHONE
     if (Application.platform == RuntimePlatform.IPhonePlayer) {
        try{
            this.GetComponent("RedTroopsSDK").GetComponent("RedTroopsSDK").SendMessage(“GetBanner");
        } catch (err){
            Debug.Log("SDK does not exist");
        }
     }
    #endif
```
C#:
```csharp
     #if UNITY_IPHONE
     if (Application.platform == RuntimePlatform.IPhonePlayer) {
        try{
		this.GetComponent ("RedTroopsSDK").GetComponent ("RedTroopsSDK").SendMessage ("GetBanner”);
	} catch (Exception err){
        	Debug.Log("SDK does not exist");
        }
	}
    #endif
```


2) Drag & Drop downloaded files (RedTroops.a + include) to your xCode project.

3) Add following frameworks:

<ul>
<li>SystemConfiguration.framework</li>
<li>QuartzCore.framework</li>
<li>CoreGraphics.framework</li>
<li>Security.framework</li>
<li>MobileCoreServices.framework</li>
<li>CoreTelephony.framework</li>
</ul>


###Initial Setup

1) In your app delegate (AppDelegate.m), import RTSessionManager

```objective-c
    #import "RTSessionManager.h"
```


2) In your app delegate (AppDelegate.m), find the method

```objective-c
   - (BOOL)application:(UIApplication*)application didFinishLaunchingWithOptions:
(NSDictionary*)launchOptions
```

and add the following line of code
```objective-c
    [[RTSessionManager defaultManager]startSessionWithAPIKey:@"Your API KEY"];
```
* Your API Key: You can find it in RedTroops administration panel.
  http://developer.dev.redtroops.com/app/index

3)  In your app delegate (AppDelegate.m), find the method

```objective-c
   - (void)applicationWillEnterForeground:(UIApplication*)application
```
and add the following line of code
```objective-c
     [[RTSessionManager defaultManager]startSessionWithAPIKey:@"Your API KEY"];
```

4) In your app delegate (AppDelegate.m), find the method

```objective-c
    - (void)applicationWillTerminate:(UIApplication *)application
```

and add the following line of code
```objective-c
    [[RTSessionManager defaultManager] endTheSession];
 ```
 
 5)   In your app delegate (AppDelegate.m), find the method
```objective-c
(void)applicationDidEnterBackground:(UIApplication *)application 
```
and add the following line of code

```objective-c
 [[RTSessionManager defaultManager] endTheSession];
```


---------------
Now to call a 




---------------


####RedTroops offer 3 types of ads:

#####1. Banner  (  Top Screen Banner   - Bottom Screen Banner)

#####2. Interstitial

#####3. Native (  1:1  - 6:1  - 1:6 )







######Before adding a banner or interstitial:
In AppController.mm , add these 2 properties

```objective-c
float heightOfScreen;
float widthOfScreen;
```

add the following method (this method will give the current screen width and height using any iOS)
```objective-c
void getScreenSize ()
{
    
    NSString *osVersion = [[UIDevice currentDevice] systemVersion];
    float osVERSION = [osVersion floatValue];
    
    CGRect screenRect = [[UIScreen mainScreen] bounds];
    CGFloat screenWidth = screenRect.size.width;
    CGFloat screenHeight = screenRect.size.height;
    
    if (osVERSION >= 8)
    {
        heightOfScreen = screenHeight;
        widthOfScreen = screenWidth;
        
    }
    
    else
    {
        UIInterfaceOrientation statusBarOrientation =[UIApplication sharedApplication].statusBarOrientation;
        if (statusBarOrientation==4||statusBarOrientation==3)
        {
            heightOfScreen = screenWidth;
            widthOfScreen = screenHeight;
        }
        else if (statusBarOrientation==1||statusBarOrientation==2)
        {
            heightOfScreen = screenHeight;
            widthOfScreen = screenWidth;
        }
    }
    
}
```

###1. Banner 


#####A. Top Screen Banner

1) Import the following file to AppController.mm

```objective-c
#import “RTAdView.h"
```

In AppController.mm , add this property

```objective-c
RTAdView *topBanner;
```

2) Add the following line to AppController.mm

```objective-c
    getScreenSize();

    float widthOfAd;
    if ( UI_USER_INTERFACE_IDIOM() == UIUserInterfaceIdiomPad )
    {widthOfAd = widthOfScreen*0.5;}
    else
    {widthOfAd = 320;}
    NSLog(@"%f",widthOfScreen);
    NSLog(@"%f",heightOfScreen);
    float heightOfAd = widthOfAd*(75.0/320);
    float xOfAd = (widthOfScreen-widthOfAd)/2;
    float yOfAd = heightOfScreen-heightOfAd;
     
    topBanner = [[RTAdView alloc] initWithSize:RTAdBannerTop];
    topBanner.frame = CGRectMake(xOfAd,0,widthOfAd, heightOfAd);
    [[[[[UIApplication sharedApplication] keyWindow] subviews] objectAtIndex:0] addSubview: topBanner];
    [[[[[UIApplication sharedApplication] keyWindow] subviews] objectAtIndex:0] bringSubviewToFront: topBanner];
    [topBanner prepareAd];
    [topBanner loadRequest:[RTAdRequest request]];
```

#####B. Bottom Screen Banner

1) Import the following file to your view controller

```objective-c
 #import "RTAdView.h"
``` 
 
In AppController.mm , add this property

```objective-c
RTAdView *bottomBanner;
```

2) Add the following line to your view controller

```objective-c
    getScreenSize();

    float widthOfAd;
    if ( UI_USER_INTERFACE_IDIOM() == UIUserInterfaceIdiomPad )
    {widthOfAd = widthOfScreen*0.5;}
    else
    {widthOfAd = 320;}
    NSLog(@"%f",widthOfScreen);
    NSLog(@"%f",heightOfScreen);
    float heightOfAd = widthOfAd*(75.0/320);
    float xOfAd = (widthOfScreen-widthOfAd)/2;
    float yOfAd = heightOfScreen-heightOfAd;

    bottomBanner = [[RTAdView alloc] initWithSize:RTAdBannerBottom];
    bottomBanner.frame = CGRectMake(xOfAd,yOfAd, widthOfAd, heightOfAd);
    [[[[[UIApplication sharedApplication] keyWindow] subviews] objectAtIndex:0] addSubview: bottomBanner];
    [[[[[UIApplication sharedApplication] keyWindow] subviews] objectAtIndex:0] bringSubviewToFront: bottomBanner];
    [bottomBanner prepareAd];
    [bottomBanner loadRequest:[RTAdRequest request]];
```


######Important notes:
Note 1: Banner’s size and position are fixed, changing any will result in removing them from the view.

Note 2: Hidding the adView will result in deleting it. Instead use the following method.

```objective-c
 [self.adView removeTheAd];
```

---------------

###2. Interstitial 

1) Import the following file to your view controller
```objective-c
    #import "RTAdView.h"
```

In AppController.mm , add this property

```objective-c
RTAdView *ad;
```

2) Add the following line to your view controller
```objective-c
    getScreenSize();
    ad = [[RTAdView alloc] initWithSize:RTAdPopUp];
    ad.frame = CGRectMake(0,0,widthOfScreen,heightOfScreen);
   [[[[[UIApplication sharedApplication] keyWindow] subviews] objectAtIndex:0] addSubview: ad];
    [[[[[UIApplication sharedApplication] keyWindow] subviews] objectAtIndex:0] bringSubviewToFront: ad];
    [ad prepareAd];
    [ad loadRequest:[RTAdRequest request]];
```

---------------

###2. Native

######Native Ads are offered in three aspect ratios:

######A) 1 : 1  
######B) 6 : 1  
######C) 1 : 6


####A) 1 : 1

1. Import the following file to your view controller

```objective-c
	#import "RTAdView.h"
```	

In AppController.mm , add this property

```objective-c
      RTAdView *native;
```

2. Add the following line to your view controller

```objective-c
    native = [[RTAdView alloc] initWithSize:RTAdNative1to1];
    native.frame = CGRectMake(100,400,300,300);
    [[[UIApplication sharedApplication]keyWindow]addSubview:native];
    [[[UIApplication sharedApplication]keyWindow]bringSubviewToFront:native];
    [native prepareAd];
    [native loadRequest:[RTAdRequest request]];
```

######Second line of code means that the ad will be on position (x=100,y=400) with size (width=300, height=300). 

####B) 6 : 1

1. Import the following file to your view controller

```objective-c
	#import "RTAdView.h"
```			
			
In AppController.mm , add this property

```objective-c
RTAdView *native;
```

2. Add the following line to your view controller

```objective-c
    native = [[RTAdView alloc] initWithSize:RTAdNative6to1];
    native.frame = CGRectMake(100,400,300,50);
    [[[UIApplication sharedApplication]keyWindow]addSubview:native];
    [[[UIApplication sharedApplication]keyWindow]bringSubviewToFront:native];
    [native prepareAd];
    [native loadRequest:[RTAdRequest request]];
```

######Second line of code means that the ad will be on position (x=100,y=400) with size (width=300, height=50).



####C) 1 : 6

1. Import the following file to your view controller

```objective-c
	#import "RTAdView.h"
```	

In AppController.mm , add this property

```objective-c
RTAdView *native;
```

2. Add the following lines to your view controller

```objective-c
    native = [[RTAdView alloc] initWithSize:RTAdNative1to6];
    native.frame = CGRectMake(100,400,50,300);
    [[[UIApplication sharedApplication]keyWindow]addSubview:native];
    [[[UIApplication sharedApplication]keyWindow]bringSubviewToFront:native];
    [native prepareAd];
    [native loadRequest:[RTAdRequest request]];
```


######Second line of code means that the ad will be on position (x=100,y=400) with size (width=50, height=300).

######Important Notes: 

Note 1.Native ads can be placed anywhere INSIDE the screen. Placing the ad outside the boarder of the screen will result in deleteing the ad. (This also apply after device orientation)

Note 2.Sizes are limited to:

######1:1 —> Minimum 50x50 and Maximum 300x300
######6:1 —> Minimum 300x50 and Maximum 3750x625
######1:6 —> Minimum 50x300 and Maximum 625x3750

Note 3: Hidding the adView will result in deleting it. Instead use the following method

```objective-c
 [self.adView removeTheAd];
```
---------------
Use following method to remove the ad

```objective-c
 [myAd removeTheAd];
```

---------------


###Push Notifications

** You can find the guide for generating certificates and integrating them with RedTroops on this [link](https://github.com/RedTroops/IOS-SDK/wiki/iOS-Push-Notification-Integration)

1) Import the following file to your app delegate AppDelegate.m
```objective-c
    #import “RTNotificationManager.h"
```

2) In your app delegate (AppDelegate.m), find the method
```objective-c
    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
```

and add the following line of code
```objective-c
	application.applicationIconBadgeNumber = 0 ;

    if ([application respondsToSelector:@selector(isRegisteredForRemoteNotifications)])
      {
	//iOS 8
	[application registerUserNotificationSettings:[UIUserNotificationSettings settingsForTypes:
	(UIUserNotificationTypeSound | UIUserNotificationTypeAlert |UIUserNotificationTypeBadge) categories:nil]];
        
        [application registerForRemoteNotifications];
        
      } else {
 
 	//iOS < 8
	[application registerForRemoteNotificationTypes:
	(UIUserNotificationTypeBadge | UIUserNotificationTypeSound |UIUserNotificationTypeAlert)];
      }
    
    
    if ([launchOptions objectForKey:UIApplicationLaunchOptionsRemoteNotificationKey])
     {
        NSDictionary *payload = [launchOptions objectForKey:UIApplicationLaunchOptionsRemoteNotificationKey];
        [[RTNotificationManager defaultManager]startProcessingNotificationPayload:payload];
     }
```
*Note: This code snippet handles notifications for iOS 8 and earlier versions. if you are targeting iOS 8 only, you can add the first part of the first if statement.


3) In your app delegate (AppDelegate.m), find the method
```objective-c
    -(void)application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData*)deviceToken
```
and add the following line of code
```objective-c
    [[RTSessionManager defaultManager] registerDeviceToken:deviceToken];
```

4) In your app delegate (AppDelegate.m), find the method
```objective-c
    -(void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo
```
and add the following line of code
```objective-c
  [UIApplication sharedApplication].applicationIconBadgeNumber = [[[userInfo objectForKey:@"aps"] objectForKey: @"badgecount"] intValue];
  
  [[RTNotificationManager defaultManager]startProcessingNotificationPayload:userInfo];
```

5) In your app delegate (AppDelegate.m), find the method
```objective-c
-(void)application:(UIApplication *)application didFailToRegisterForRemoteNotificationsWithError:(NSError *)error
```
and add the following line of code

```objective-c
    NSLog(@"4:%@", error.localizedDescription);
```

*Remember: After creating you application on redtroop.com there 2 options (Development and Production).

Development is when the app is still underdevelopment and not on the AppStore yet. The certificates on Apple Dev Center are still the development ones.

Production is when the application is in on the AppStore. The certificates on Apple Dev Center must be the production ones.

--------------

Common Log Errors 

Click [here](https://github.com/RedTroops/IOS-SDK/wiki/Common-Log-Errors)

-------------

**If you need any help or for more information, please visit:**  <a href="http://docs.redtroops.com" class="btn">RedTroops Docs</a>