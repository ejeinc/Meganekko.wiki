## Package name

Package name is changed from 3.x. New package name is `org.meganekkovr`. All classes should be imported from it (or its sub packages).

## XML

* Replace `<globe>` to `<entity geometry="primitive: globe">`
* Replace `<object texture="@layout/xxx">` to `<view src="@layout/xxx">`
* Replace `<object texture="@drawable/xxx">` to `<img src="@layout/xxx">`
* Replace `x`,`y`,`z` attributes to `position="x y z"`
* Replace `<object>` to `<entity>`

Example:

```xml
<scene>
    <globe id="@+id/player"/>

    <object id="@+id/waiting">

        <object
            id="@+id/text"
            texture="@layout/waiting"
            z="-5"/>

        <globe
            opacity="0.7"
            texture="@drawable/background"/>
    </object>
</scene>
```

To:

```xml
<scene>
    <entity
        geometry="primitive: globe"
        id="@+id/player"/>

    <entity id="@+id/waiting">

        <view
            id="@+id/text"
            position="0 0 -5"
            src="@layout/waiting"/>

        <entity
            geometry="primitive: globe;"
            opacity="0.7"
            surface="renderer: @drawable/background"/>
    </entity>
</scene>
```

## AndroidManifest.xml

* Add `<application theme="@android:style/Theme.Black.NoTitleBar.Fullscreen">` if not specified.
* Add `<meta-data android:name="com.samsung.android.vr.application.mode" android:value="vr_only"/>` if omitted.
* Replace `<meta-data android:name="com.eje_c.meganekko.App">` to `<meta-data android:name="org.meganekkovr.App">`.
