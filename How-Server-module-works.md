* When client(test script) requests to create a new AndroidDriver instance with `automationName` as `UIAutomator2`, server modules apks will be installed in the corresponding Device/Emulator from [`appium-uiautomator2-driver`](https://github.com/appium/appium-uiautomator2-driver/blob/master/lib/uiautomator2.js#L25). 
    1.  appium-uiautomator2-server-vx.x.x.APK responsible for executing handlers.
    2.  appium-uiautomator2-server-debug-androidTest.apk contains a single [test](https://github.com/appium/appium-uiautomator2-server/blob/master/app/src/androidTestServer/java/io/appium/uiautomator2/server/test/AppiumUiAutomator2Server.java#L26) to start the server and listen.

[[images/appium_ui2_server_flow.png]]

[[images/ui2-server_flow.png]]

* [`AppiumServlet`](https://github.com/appium/appium-uiautomator2-server/blob/master/app/src/main/java/io/appium/uiautomator2/server/AppiumServlet.java) is responsible for handling and responding to requests by redirecting request to corresponding handler.
* [Handlers](https://github.com/appium/appium-uiautomator2-server/tree/master/app/src/main/java/io/appium/uiautomator2/handler) will request UIAutomator v2 to perform corresponding action and status of handler will be captured in [`AppiumResponse`](https://github.com/appium/appium-uiautomator2-server/blob/master/app/src/main/java/io/appium/uiautomator2/http/AppiumResponse.java).
* Captured AppiumResponse will be returned to appium.

