
SymbioteIosUtils is a library that offers a subset of functionalities for both [SymbIoTeSecurity4iOS](https://github.com/symbiote-h2020/SymbIoTeSecurity4iOS) library and [SSP-iOS](https://github.com/symbiote-h2020/SSP-iOS) App. Utilities is SymbioteIosUtils library are meant avoid redundancy and to unify code calls in SymbIoTeSecurity4iOS and SSP-iOS.  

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
This is a set of classes that parse JSONs from SymbIoTe API to swift classes.
All of models classes has a constructor `public convenience init(j: JSON)` to simplify creation of objects from API data.


###  NotificationCenter+names
Both SymbIoTeSecurity4iOS and SSP-iOS App use NotificationCenter extension to communicate http operation finished status. By using `NotificationInfo` class the developer makes sure that all notification within swift symbiote projects have the same format


