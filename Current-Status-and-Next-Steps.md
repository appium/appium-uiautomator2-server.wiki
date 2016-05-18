**Current Status on Handlers:**

Following are the work in-progress and yet to implement handlers in V2 with respect bootstrap implemented handlers.

*  MultiPointerGesture 
*  Pinch 
*  TouchUp
*  TouchDown 
*  TouchEvent 
*  TouchMove 

**Next Steps UiAutomator2 Driver module:**

Need to implement the functionality for 
* end points which need be refactored before hitting the V2 handlers(ex: [/wd/hub/session/:sessionId/element/:elementId/element](https://github.com/appium/node-mobile-json-wire-protocol/blob/ac180cb2d2f87342282f2a7268c5d5143e23440a/lib/routes.js#L120))
* NO_PROXY list to avoid proxying the request.

