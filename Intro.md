* Currently Appium's [appium-bootstrap-driver](https://github.com/appium/appium-android-bootstrap/tree/master/bootstrap) built on top of Google's UI Automator v1 to perform actions on Android Native Apps and v1 API is broken and officially depreciated.
* Google's UI Automator v2 fixes most of the problems in UI Automator v1 like decoupling the upgrade process of the framework from the underlying Android OS.
* The [appium-uiautomator2-server](https://github.com/appium/appium-uiautomator2-server) module built on top google's [UI Automator v2](https://developer.android.com/reference/android/support/test/uiautomator/package-summary.html?hl=es) API.
* Supports on Android API above 19

### Usage:
From Appium server it is requested by specifying the desired capability `automationName` as `uiautomator2` when starting a session.


### Behavioral Changes with respect to existing appium driver(bootstrap):
* As per the new implementation of google's UI Automator v2 when ever there is a change in the current UI view, always recommended to re finding the element(using findElement) instead of referring already created element object. 
* Referring to existing element may either throw [StaleObjectException](https://developer.android.com/reference/android/support/test/uiautomator/StaleObjectException.html) or returns irrelevant element.



