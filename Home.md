## Welcome to the appium-uiautomator2-server wiki!

Uiautomator v2 fixes most of the problems in v1. The most important difference is decoupling the upgrade process of the framework from the underlying Android OS. getUiAutomation method introduced in API 18 enables combination of uiautomator APIs with traditional instrumentation APIs.

A netty server that runs on the device listening for commands and executes using Google's [UIAutomator V2](https://developer.android.com/reference/android/support/test/uiautomator/package-summary.html) API.

This module is targeted to re implement [appium-android-bootstrap](https://github.com/appium/appium-android-bootstrap)'s bootstrap module using Google's [UIAutomator V2](https://developer.android.com/reference/android/support/test/uiautomator/package-summary.html) API.


**Expected Working Environment:** This module should support for android API Level >= 19, though we have a [issue](https://github.com/appium/appium-uiautomator2-driver/issues/22) to run on API Level 19.

[[/images/uiautomator2_server_flow_diagram.PNG]]

How It works ?

Client passes the desired capabilities to the appium node server to start new session.Based on the automationName in the capabilities, appium redirects to the corresponding driver module.

If the AutomationName is "uiautomator2" then appium redirects to the appium-uiautomator2-driver.

Driver Module : Creates the session , push the uiautomtor2 serve apk to the device using adb and starts the server(Netty) on the device and initiates a session

Server :



Index:

* [Project build structure](https://github.com/sravanmedarapu/appium-uiautomator2-server/wiki/Android-project-build-structure)
* [Current Issues](https://github.com/sravanmedarapu/appium-uiautomator2-server/wiki/Existing-Issues)
* [Publishing and Using npm packages](https://github.com/sravanmedarapu/appium-uiautomator2-server/wiki/Publishing-and-Using-npm-packages)
* [Current Status and Next Steps](https://github.com/sravanmedarapu/appium-uiautomator2-server/wiki/Current-Status-and-Next-Steps)
 
