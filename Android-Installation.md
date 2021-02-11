1. Before following these steps, ensure you have already completed the instructions found [here](https://github.com/TimmyRB/flutter_snapkit/wiki/Installation-Overview)

2. Edit the `build.gradle` in `android` by adding the snap-kit repository to this block:

```groovy
allprojects {
    repositories {
        google()
        jcenter()
        maven {
            url "https://storage.googleapis.com/snap-kit-build/maven"
        }
    }
}
```

3. Edit the `build.gradle` in `android/app` by adding this to the *dependencies* block

    * You don't need to add the kits you aren't planning on using but always have `com.snapchat.kit.sdk:core` & `com.snapchat.kit.sdk:login`

```groovy
dependencies {
    ...
    implementation([
        'com.snapchat.kit.sdk:creative:1.6.7',
        'com.snapchat.kit.sdk:login:1.6.7',
        'com.snapchat.kit.sdk:bitmoji:1.6.7',
        'com.snapchat.kit.sdk:core:1.6.7'
    ])
}
```

4. Edit your `AndroidManifest.xml` inside `android/src/main`

    * Inside your application tag, add these fields (make sure to set your own `ClientID` & `RedirectURL`):

```xml
<manifest ... >
    <application ... >
        ...

        <meta-data
            android:name="com.snapchat.kit.sdk.clientId"
            android:value="YOUR_CLIENT_ID" />

        <meta-data
            android:name="com.snapchat.kit.sdk.redirectUrl"
            android:value="yourapp://snapchat/oauth2" />

        <meta-data
            android:name="com.snapchat.kit.sdk.scopes"
            android:resource="@array/snap_connect_scopes" />

        <activity
            android:name="com.snapchat.kit.sdk.SnapKitActivity"
            android:launchMode="singleTask">

            <intent-filter>
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />

                <!-- Change this to match your redirect URL -->
                <data
                    android:scheme="yourapp"
                    android:host="snapchat"
                    android:path="/oauth2" />
            </intent-filter>
        </activity>

        <!-- Add this if you want to use the Creative Kit -->
        <provider
            android:name="androidx.core.content.FileProvider"
            android:authorities="${applicationId}.fileprovider"
            android:exported="false"
            android:grantUriPermissions="true">
            <meta-data
                android:name="android.support.FILE_PROVIDER_PATHS"
                android:resource="@xml/file_paths" />
        </provider>

        ...
    </application>

    <!-- For apps targeting Android 11 (API 30) or Higher, add this -->
    <queries>
        <package android:name="com.snapchat.android" />
    </queries>

</manifest>
```

5. Now, create a new file called `file_paths.xml` inside `android/app/src/main/res/xml` with these contents:

```xml
<?xml version="1.0" encoding="utf-8"?>
<paths>
    <root-path name="root" path="." />
</paths>
```

6. Finally, create a new file called `arrays.xml` inside `android/app/src/main/res/values` with the contents:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string-array name="snap_connect_scopes">
        <item>https://auth.snapchat.com/oauth2/api/user.bitmoji.avatar</item>
        <item>https://auth.snapchat.com/oauth2/api/user.display_name</item>
        <item>https://auth.snapchat.com/oauth2/api/user.external_id</item>
    </string-array>
</resources>
```