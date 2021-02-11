# Attributes

## Initialized
```dart
SnapKitPlugin().initialized;
```
Attribute for whether `init()` has been called or not.

**Type**: bool

## Logged-in User
```dart
SnapKitPlugin().loggedInUser;
```
Gets the logged-in user if exists.

**Type**: [SnapchatUser](https://github.com/TimmyRB/flutter_snapkit/wiki/SnapchatUser)

## Snapchat Installed
```dart
await SnapKitPlugin().snapchatInstalled;
```
Whether or not the device has Snapchat installed.

**Type**: Future\<bool\>

# Methods

## Init
```dart
await SnapKitPlugin().init();
```
Initializes the plugin and retrieves the logged-in user if available. Must be called before using this plugin.

**Parameters**:

**Returns**: Future<dynamic>

## Login
```dart
await SnapKitPlugin().login();
```
Checks if a user is already logged-in then returns the logged-in user or opens the Snapchat OAuth screen if to prompt the user to log in.

**Parameters**:

**Returns**: Future<[SnapchatUser](https://github.com/TimmyRB/flutter_snapkit/wiki/SnapchatUser)>

## Logout
```dart
await SnapKitPlugin().logout();
```
Logs out the user and clears their token.

**Parameters**:

**Returns**: Future<dynamic>

## Send
```dart
await SnapKitPlugin().send();
```
Opens the Snapchat send screen

**Parameters**:
* `mediaType` : [SnapMediaType](https://github.com/TimmyRB/flutter_snapkit/wiki/SnapMediaType)
* `path` : String
* `sticker` : [SnapchatSticker](https://github.com/TimmyRB/flutter_snapkit/wiki/SnapchatSticker)
* `caption` : String
* `attachment` : String

**Returns**: Future<dynamic>