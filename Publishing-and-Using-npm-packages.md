**Publishing:**

Currently we are publishing UIAutomator2 server and driver modules as [uiautomator2-server-test-1](https://www.npmjs.com/package/appium-uiautomator2-server-test-1) and [appium-uiautomator2-driver-test-1](https://www.npmjs.com/package/appium-uiautomator2-driver-test-1).

We can publish the packages with more appropriate names(uiautomator2-server and uiautomator2-driver) once everything looks good to go.

***

**Using:**

* We just need to add appium-uiautomator2-driver-test-1 dependency in appium's [package.json](https://github.com/appium/appium/blob/master/package.json#L37) 

     Ex: **"appium-uiautomator2-driver-test-1": "^X.Y.Z"** where **X.Y.Z** represents version

* uiautomator2-server-test-1 is acting as a dependency for appium-uiautomator2-driver-test-1 module so no need to specify UIAutomator2-server module in appium's depedency.

***
**Post Install Actions (while installing npm modules):**
refer [package.json](https://github.com/appium/appium-uiautomator2-server/blob/master/package.json#L7)
````
"scripts": {
    "postinstall": "gradle clean assembleServerDebug assembleServerDebugAndroidTest && gulp copyServerApks"
  }
````

* Android project will build while installing the npm modules 
* In Windows OS, built apks will be copied from [windowsBuildDir](https://github.com/appium/appium-uiautomator2-server/blob/master/package.json#L6) parameter path to current repo. 

Note: refer [build-directory](https://github.com/sravanmedarapu/appium-uiautomator2-server/wiki/Android-project-build-structure#build-directory) section to know more about why we are performing copyServerApks