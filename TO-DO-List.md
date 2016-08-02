
## appium-uiautomator2-server module

* [x] MultiPointerGesture
* [x] Pinch 
* [x] TouchUp
* [x] TouchDown 
* [x] TouchEvent 
* [x] TouchMove
* [ ] Reimplementing xpath by referring [droiddriver](https://github.com/appium/droiddriver/)'s xpath implementation
* [ ] Implement IdleStateHandler for netty server to stop the server up on no request received for a give time.
* [x] Implement accessibilityId strategy for findElement 

## appium-uiautomator2-driver module:

* [ ] Need to implement the functionality for end points which need be refactored before hitting the V2 handlers(ex: [/wd/hub/session/:sessionId/element/:elementId/element](https://github.com/appium/node-mobile-json-wire-protocol/blob/ac180cb2d2f87342282f2a7268c5d5143e23440a/lib/routes.js#L120)) as we did for [android-driver](https://github.com/appium/appium-base-driver/blob/631c3bef20c25e0011a90bc65d7d601f7ced0061/lib/basedriver/commands/find.js#L22)
    * [ ] Drag as part of `performTouch (/touch/perform )`
    * [ ] tap
    * [ ] click
    * [ ] toggle_location_services

* [ ] Need to add specs for handlers functionality


## E2E Testing
* [ ] **client-driver-server** combination testing with uiautomator2. (MobileCapabilityType.AUTOMATION_NAME, "uiautomator2");


