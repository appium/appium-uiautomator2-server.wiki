## Welcome to the appium-uiautomator2-server wiki!

* appium-uiautomator2-server module is targeted to re implement [appium-android-bootstrap](https://github.com/appium/appium-android-bootstrap)'s bootstrap module using Google's [UIAutomator V2](https://developer.android.com/reference/android/support/test/uiautomator/package-summary.html) API.

* [appium-android-bootstrap](https://github.com/appium/appium-android-bootstrap/tree/master/bootstrap) built on top of Google's UIAutomator v1 and Google's UIAutomator v1 API is broken and officially depreciated now.

* Google UIAutomator v2 fixes most of the problems in v1. The most important difference is decoupling the upgrade process of the framework from the underlying Android OS.


**Prerequisites:** This module should support from Android 5.0 (API Level 20) and above

**Usage:**
From Appium server it is requested by specifying the desired capability `automationName` as `uiautomator2` when starting a session.

[[/images/uiautomator2_server_flow_diagram.PNG]]

### How It works ?

When client request to create a new AndroidDriver session, client passes desired capabilities to the appium node server. Based on the `automationName` property in the desired  capabilities, appium redirects to the corresponding driver module (by default appium passes to appium-android-driver on the absence of `automationName`)

If the `automationName` is `uiautomator2` then appium redirects to appium-uiautomator2-driver to create the new session.

**UIAutomator2 Driver Module:** Creates the session , installs the appium uiautomtor2 server apks on the device, starts the server(Netty) and initiates a Netty server session. 

**UIAutomator2 Server Module:** Once Netty server session initiated by driver module, server continues to listen on device for requests and responds accordingly until DELETE SESSION gets invoked.



### Behavioral Changes with respect to existing appium android driver(bootstrap):
* As per the new implementation of google's UI Automator v2 whenever there is a change in the current UI view, always recommended to re finding the element(using findElement) instead of referring already created element. 
* Referring to existing element may either throws [StaleObjectException](https://developer.android.com/reference/android/support/test/uiautomator/StaleObjectException.html) or returns irrelevant element.
 
***

Index for other sections:
* [How appium-uiautomator2-server works?](https://github.com/appium/appium-uiautomator2-server/wiki/How-Server-module-works)
* [appium-uiautomtor2-server vs appium-bootstrap-driver](https://github.com/appium/appium-uiautomator2-server/wiki/bootstrap-vs-appium-uiautomator2-server-module)
* [Project build structure](https://github.com/appium/appium-uiautomator2-server/wiki/Android-project-build-structure)
* [Current Issues](https://github.com/appium/appium-uiautomator2-server/wiki/Current-Issues)
* [Publish and Release](https://github.com/appium/appium-uiautomator2-server/wiki/Publish-and-Release)
* [Current Status and Next Steps](https://github.com/appium/appium-uiautomator2-server/wiki/Current-Status-and-Next-Steps)
 
