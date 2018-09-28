
SymbioteIosUtils is a library that offers a subset of functionalities for both [SymbIoTeSecurity4iOS](https://github.com/symbiote-h2020/SymbIoTeSecurity4iOS) library and [SSP-iOS](https://github.com/symbiote-h2020/SSP-iOS) App. Utilities in SymbioteIosUtils library are meant avoid redundancy and to unify code calls in SymbIoTeSecurity4iOS and SSP-iOS.  

## Note:
 This library by itself is not sufficient to access SymbIoTe core securely. To make API requests you need to use [SymbIoTeSecurity4iOS](https://github.com/symbiote-h2020/SymbIoTeSecurity4iOS) library.    


# Installation
SymbioteIosUtils is available through CocoaPods. To install it, simply add the following line to Podfile in your workspace:

`pod 'SymbioteIosUtils'`
and run 
`pod install`
command


# Classes overview

## Models
This is a set of classes that parse JSONs from SymbIoTe API to swift classes (e.g. sensors' observations and their values). There are also parent common classes to unify data from core(L1) and SSP(L3/L4) (If for example the JSONs representing SSP smart devices and core smart devices are slightly different). 
All of models classes has a constructor `public convenience init(j: JSON)` to simplify creation of objects from API data.


###  NotificationCenter+names
Both SymbIoTeSecurity4iOS and SSP-iOS App use NotificationCenter extension to communicate http operation finished status. By using `NotificationInfo` class the developer makes sure that all notification within swift symbiote projects have the same format

### Logger
This is a set of simple global functions for logging. Those functions add sufficient prefix in the console and check logging level `logVerbose` < `log` < `logWarn` < `logError`   (the logging level is set in `GlobalSettings`)  

### SecurityConstants
Set of global constants e.g. URLs sufikses, http headers attributes names, used encryption algorithms  
