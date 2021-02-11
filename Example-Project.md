1. Download the repository from the `master` branch as a ZIP, extract the example folder and place it where ever you like.
1. Follow the first 3 steps [here](https://github.com/TimmyRB/flutter_snapkit/wiki/Installation-Overview) then return back to this page
1. In the project's `pubsec.yaml` make sure to delete the following
```yaml
snapkit:
    # When depending on this package from a real application you should use:
    #   flutter_snapkit: ^x.y.z
    # See https://dart.dev/tools/pub/dependencies#version-constraints
    # The example app is bundled with the plugin so we use a path dependency on
    # the parent directory to use the current plugin's version.
    path: ../
```
4. Then run `flutter pub get` from a terminal in your project's directory
5. Open your `AndroidManifest.xml` inside `android/src/main` and change the following fields
```xml
<application ... >
    ...

    <!-- Make sure to change this to your own ClientID -->
    <meta-data
        android:name="com.snapchat.kit.sdk.clientId"
        android:value="YOUR_CLIENT_ID" />

    <!-- Make sure to change this to your own RedirectURL -->
    <meta-data
        android:name="com.snapchat.kit.sdk.redirectUrl"
        android:value="yourapp://snapchat/oauth2" />

    <activity ... >
        <intent-filter>
            ...
            <!-- Change this to match your redirect URL -->
            <data
                android:scheme="yourapp"
                android:host="snapchat"
                android:path="/oauth2" />
        </intent-filter>
    </activity>

    ...
</application>
```
6. Start developing your application!