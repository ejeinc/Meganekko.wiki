## What is Meganekko?

Meganekko is an open-source Gear VR application framework for creating virtual reality (VR) experiences with standard Android development skills. Example:

```xml
<scene>
    <view src="@layout/view" position="0 0 -10"/>
</scene>
```

and

```xml
<?xml version="1.0" encoding="utf-8"?>
<TextView xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello World!!"/>
```

## How to use

Add dependency to build.gradle.

```groovy
dependencies {
    compile 'org.meganekkovr:meganekko:3.0.+'
}
```

Add some attributes to AndroidManifest.xml

```xml
<application
    android:icon="@mipmap/ic_launcher"
    android:label="@string/app_name"
    android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen">

    <!-- You have to declare this meta data to notify to system to launch Gear VR screen -->
    <meta-data
        android:name="com.samsung.android.vr.application.mode"
        android:value="vr_only" />

    <!-- Declare your App class extends MeganekkoApp -->
    <meta-data
        android:name="org.meganekkovr.App"
        android:value="com.your.company.App"/>

    <!-- Preferred configuration -->
    <activity
        android:name="org.meganekkovr.GearVRActivity"
        android:configChanges="orientation|screenSize|keyboard|keyboardHidden"
        android:excludeFromRecents="true"
        android:launchMode="singleTask"
        android:screenOrientation="landscape">

        <!-- This intent filter should be removed when submit to Oculus Store -->
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>
</application>
```

## Other resources

These documents in Oculus official website are useful in using Meganekko.

* [Oculus Signature File (osig) and Application Signing](https://developer3.oculus.com/documentation/mobilesdk/latest/concepts/mobile-submission-sig-file/)
* [Developer Mode: Running Apps Outside of the Gear VR Headset](https://developer3.oculus.com/documentation/mobilesdk/latest/concepts/mobile-troublesh-device-run-app-outside/)
* [Android Manifest Settings](https://developer3.oculus.com/documentation/mobilesdk/latest/concepts/mobile-native-manifest/)
* [Mobile VR Media Overview](https://developer3.oculus.com/documentation/mobilesdk/latest/concepts/mobile-media-overview/)
* [Mobile Best Practices](https://developer3.oculus.com/documentation/mobilesdk/latest/concepts/book-mobile-best-practices/)
* [Testing and Troubleshooting](https://developer3.oculus.com/documentation/mobilesdk/latest/concepts/book-testing/)