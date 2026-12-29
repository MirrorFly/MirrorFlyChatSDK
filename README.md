# MirrorFlySDK 1.0.1-beta.1

Binary Swift package of the MirrorFly chat SDK for iOS. No source code is included.

## Requirements

- iOS 15 or later
- Built with Xcode 26.2; use this version of Xcode or later

## Installation

1. In Xcode choose File > Add Package Dependencies.
2. Enter `https://github.com/MirrorFly/MirrorFlyChatSDK` and select the `MirrorFlySDK` product for your app target.
3. `import MirrorFlySDK`

MirrorFlyCallKit 2.0.3-beta.1 is added automatically.

## Note

The package brings its own Realm, RealmSwift, XMPPFramework, KissXML, CocoaAsyncSocket and
CocoaLumberjack. Do not add another copy of any of them to the same app (through Swift Package
Manager or CocoaPods).

Third-party licenses are in the `LICENSE-*` files.
