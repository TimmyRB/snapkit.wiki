Before following these steps, ensure you have already completed the instructions found [here](https://github.com/TimmyRB/flutter_snapkit/wiki/Installation-Overview)

## Info.plist

Add the following fields in your application’s `Info.plist` file, the best way to edit your `Info.plist` is to 
```
open Xcode -> Open Existing -> yourapp/ios/Runner.xcworkspace -> Runner -> Runner -> Right click Info.plist -> Open as -> Source Code
```
You must have run your project at least once for it to generate a `Runner.xcworkspace` file

#### `SCSDKClientId (string)`
This is your application’s client ID, used for OAuth. Copy it from the developer portal, under App Info > OAuth2 Client ID.
```xml
<key>SCSDKClientId</key>
<string>YOUR_CLIENTID_HERE</string>
```

#### `SCSDKRedirectUrl (string)`
This URL will handle and complete login requests. Use any naming convention that works for you, with the URL syntax `foo://bar`. If you need ideas, you could try `myapp://snap-kit/oauth2`.
```xml
<key>SCSDKRedirectUrl</key>
<string>myapp://snap-kit/oauth2</string>
```

#### `SCSDKScopes (string-array)` 
Your application will request scopes of access from the user. For help defining scopes, see the [Understanding Scopes section](https://kit.snapchat.com/docs/login-kit-ios#understanding-scopes).
```xml
<key>SCSDKScopes</key>
<array>
	<string>https://auth.snapchat.com/oauth2/api/user.bitmoji.avatar</string>
	<string>https://auth.snapchat.com/oauth2/api/user.display_name</string>
	<string>https://auth.snapchat.com/oauth2/api/user.external_id</string>
</array>
```
These are the default scopes for getting a user's Id, DisplayName & Bitmoji

#### `LSApplicationQueriesSchemes (string-array)`
 This must contain `snapchat`, `bitmoji-sdk`, and `itms-apps`.
```xml
<key>LSApplicationQueriesSchemes</key>
<array>
	<string>snapchat</string>
	<string>bitmoji-sdk</string>
	<string>itms-apps</string>
</array>
```

#### `CFBundleURLSchemes (string-array)`
This should contain your redirect URL’s scheme. If your redirect URL is `myapp://snap-kit/oauth2`, this field would be `myapp`.
```xml
<key>CFBundleURLSchemes</key>
<array>
	<string>myapp</string>
</array>
```

## AppDelegate.swift

Make sure your `AppDelegate.swift`, found in `Runner -> Runner -> AppDelegate.swift`, matches the following below

```swift
import UIKit
import Flutter

import SCSDKLoginKit

@UIApplicationMain
@objc class AppDelegate: FlutterAppDelegate {
    override func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
    ) -> Bool {
        GeneratedPluginRegistrant.register(with: self)
        return super.application(application, didFinishLaunchingWithOptions: launchOptions)
    }
    
    override func application(
        _ app: UIApplication,
        open url: URL,
        options: [UIApplication.OpenURLOptionsKey : Any] = [:]) -> Bool {
        return SCSDKLoginClient.application(app, open: url, options: options)
    }
}
```

[Sourced from Snapchat](https://kit.snapchat.com/docs/login-kit-ios)