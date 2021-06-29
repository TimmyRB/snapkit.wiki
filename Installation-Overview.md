1. First, add `snapkit` as a [dependency in your pubspec.yaml file](https://flutter.io/platform-plugins/).

```yaml
dependencies:
  snapkit: ^1.0.0
  ...
```

2. Then, register an app on the [SnapKit portal](https://kit.snapchat.com/portal), and get your client ID.
3. Also, create a redirect url that looks something like `yourapp://snapchat/oauth2`.

![SnapKit Redirect URL Instructions](https://i.imgur.com/8eLtrDH.png)

* Follow these instructions to get SnapKit working with Flutter on iOS & Android:
    * [Android Installation](https://github.com/TimmyRB/flutter_snapkit/wiki/Android-Installation)
    * [iOS Installation](https://github.com/TimmyRB/flutter_snapkit/wiki/iOS-Installation)

* Or start your new project using the included example project by following these simple steps:
    * [using the Example Project](https://github.com/TimmyRB/flutter_snapkit/wiki/Example-Project)