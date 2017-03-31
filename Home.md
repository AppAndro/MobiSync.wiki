# Welcome to MobiSync Integration Guide for Android Apps  

###  The given document describes the procedure for integrating MobiSync ads into your mobile application.After this integration you will be able to get the maximum benefits of MobiSync Publisher platform to maximise your revenue.
***
### Notes
>The code samples in this document can be copy/pasted into your source code  
>Please notice that steps 1-3 are mandatory  
>If you have any questions, contact us via support@mobisync.net  

## Getting Started  
Step 1:- Adding the SDK to Your Project Copy the @mobisync.jar file from the SDK zip to the “libs” directory of your project.  
Step 2:- Update Your AndroidManifest.xml File  
Add the following permissions under the main <manifest> element:  
   ` <uses-permission android:name="android.permission.INTERNET" />`  
   `<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />`  
   `<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />`  
   `<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />`  
   `<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />`  
   `<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />`  
   `<uses-permission android:name="android.permission.BLUETOOTH" />`




