**Current Status on Handlers:**

Following are the work in-progress and yet to implement handlers in V2 with respect bootstrap implemented handlers.

* [x] ~~MultiPointerGesture~~
* [x] ~~Pinch~~ 
* [x] ~~TouchUp~~
* [x] ~~TouchDown~~ 
* [x] ~~TouchEvent~~ 
* [x] ~~TouchMove~~
* [ ] Reimplementing xpath by referring [droiddriver](https://github.com/appium/droiddriver/)'s xpath implementation
* [ ] Implement IdleStateHandler for netty server to stop the server up on no request received for a give time.
* [ ] Implement accessibilityId strategy for findElement 

**Next Steps for UiAutomator2 Driver module:**


* [ ] Need to implement the functionality for end points which need be refactored before hitting the V2 handlers(ex: [/wd/hub/session/:sessionId/element/:elementId/element](https://github.com/appium/node-mobile-json-wire-protocol/blob/ac180cb2d2f87342282f2a7268c5d5143e23440a/lib/routes.js#L120)) as we did for [android-driver](https://github.com/appium/appium-base-driver/blob/631c3bef20c25e0011a90bc65d7d601f7ced0061/lib/basedriver/commands/find.js#L22)
* [ ] Need to add specs for handlers functionality

