* When client(test script) request to create new AndroidDriver instance with `automationName` as `UIAutomator2`, 2 Server modules apks will be installed in the corresponding Device/Emulator from [`appium-uiautomator2-driver](https://github.com/appium/appium-uiautomator2-driver/blob/master/lib/uiautomator2.js#L25). 
    1.  appium-uiautomator2-server-vx.x.x.APK responsible for executing handlers.
    2.  appium-uiautomator2-server-debug-androidTest.apk contain a single [test](https://github.com/appium/appium-uiautomator2-server/blob/master/app/src/androidTestServer/java/io/appium/uiautomator2/server/test/AppiumUiAutomator2Server.java#L26) to start the server and listen.

![server module flow](https://drive.google.com/file/d/0B2f3Ro5mDlvTV2hXSHdsVjI2bVU/view?usp=sharing)

* [`AppiumServlet`](https://github.com/appium/appium-uiautomator2-server/blob/master/app/src/main/java/io/appium/uiautomator2/server/AppiumServlet.java) is responsible for handling and responding to requests by redirecting request to corresponding handler.
* [Handlers](https://github.com/appium/appium-uiautomator2-server/tree/master/app/src/main/java/io/appium/uiautomator2/handler) will request UIAutomator v2 to perform corresponding action and status of handler will be captured in [`AppiumResponse`](https://github.com/appium/appium-uiautomator2-server/blob/master/app/src/main/java/io/appium/uiautomator2/http/AppiumResponse.java).
* Captured AppiumResponse will be returned to returned to appium.

