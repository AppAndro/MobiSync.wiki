This section describes advanced usage and personal customization options and is not mandatory for the integration. ##Hiding the Banner In order to hide an already displayed banner, find the banner's view and use the ``hideBanner()`` method.   
**For example:**    
`Banner banner = (com.startapp.android.publish.ads.banner.Banner) findViewById(R.id.MobiSyncBanner); `
`banner.hideBanner();` 
  
Where `R.id.MobiSyncBanner` is the banner's id from the layout XML file.  
  
In order to show the banner again, simply use the showBanner() method.   

Adding a banner programmatically You can add a banner programmatically, instead of using the layout XML.  
  
For example, this is a basic example of adding a center-aligned banner to the bottom of the layout:     
`// Get the Main relative layout of the entire activity`
`RelativeLayout mainLayout = (RelativeLayout)findViewById(R.id.mainLayout);   `
`// Define StartApp Banner`
`Banner startAppBanner = new Banner(context);`
`RelativeLayout.LayoutParams bannerParameters =`
			`new RelativeLayout.LayoutParams(`
						`RelativeLayout.LayoutParams.WRAP_CONTENT,`
						`RelativeLayout.LayoutParams.WRAP_CONTENT);`
`bannerParameters.addRule(RelativeLayout.CENTER_HORIZONTAL);`
`bannerParameters.addRule(RelativeLayout.ALIGN_PARENT_BOTTOM);    `
`// Add to main Layout`
`mainLayout.addView(MobiSyncBanner, bannerParameters);` 

Adding Banner Callbacks If you implemented the banner via the Activity Layout XML, obtain the banner's view (using ``findViewById()``, for example) and pass an implementation of a ``BannerListener`` to its ``setBannerListener()`` method. The ``BannerListener`` must implement the following methods:    
`@Override`
`public void onReceiveAd(View banner) {`
`}`
`@Override`
`public void onFailedToReceiveAd(View banner) {`
`}`
`@Override`
`public void onClick(View banner) {`
`}`      
If you implemented the banner programmatically, simply pass an implementation of a BannerListener to the banner's constructor:     
`Banner startAppBanner = new Banner(context, new BannerListener() {`
	`@Override`
	`public void onReceiveAd(View banner) {`
	`}`
	`@Override`
	`public void onFailedToReceiveAd(View banner) {`
	`}`
	`@Override`
	`public void onClick(View banner) {`
	`}`
`});`

> IMPORTANT: Do not call loadAd() from within onFailedToReceiveAd(). The SDK will automatically try to reload an ad upon a failure.   
Interstitial Ads Implement interstitial ads with objects for gaining more control over your ads, like using callbacks or using multiple ads with different properties.  

To initialize an interstitial ad object, create a member variable in your activity as follows:

`private MobiSyncAd startAppAd = new MobiSyncAd(this);`  

Showing Exit Ads To show an ad upon exiting your application when pressing the 'Back' button, override the `onBackPressed()` method and add the method `MobiSyncAd.onBackPressed()` BEFORE the method `super.onBackPressed()`:   
You can now use this object to perform the following operations:

`@Override`
`public void onBackPressed() {`
    `startAppAd.onBackPressed();`
    `super.onBackPressed();`
`}`   

Showing Interstitials Call showAd() in the appropriate place(s) in the activity where you would like to show the Ad:  
mobiSyncAd.showAd(); // show the ad   

The following is an example of showing an Interstitial Ad between Activities:    
`public void btnOpenActivity (View view){`
    `Intent nextActivity = new Intent(this, NextActivity.class);`
    `startActivity(nextActivity);`
    `startAppAd.showAd();`
`}`      

Selecting Interstitial Ad Type We highly recommend using our Automatic mode, which automatically selects the best Interstitial Ad to display, meaning the type of Ads that will generate the most revenue for you. To add an automatic Interstitial Ad, please refer to [Interstitial Ads](Android-InApp-Documentation#interstitial). If you do not wish to use the automatic mode, ``startAppAd.loadAd()`` can be directed to load specific Ads to be shown later using the AdMode parameter. The options for the AdMode parameter are:    
