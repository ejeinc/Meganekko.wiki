## package name

Package name is changed from 3.x. New package name is `org.meganekkovr`. All classes should be imported from it (or its sub packages).

## XML

* Replace `<globe>` to `<entity geometry="primitive: globe">`
* Replace `<object texture="@layout/xxx">` to `<view src="@layout/xxx">`
* Replace `<object texture="@drawable/xxx">` to `<img src="@layout/xxx">`
* Replace `x`,`y`,`z` attributes to `position="x y z"`
* Replace `<object>` to `<entity>`

## AndroidManifest.xml

* Add `<application theme="@android:style/Theme.Black.NoTitleBar.Fullscreen">` if not specified.
* Add `<meta-data android:name="com.samsung.android.vr.application.mode" android:value="vr_only"/>` if omitted.
* Replace `<meta-data android:name="com.eje_c.meganekko.App">` to `<meta-data android:name="org.meganekkovr.App">`.

```xml
<scene class="com.eje_c.videolink4.PlayerScene">

    <object id="@+id/waiting">

        <object
            id="@+id/text"
            texture="@layout/waiting"
            z="-5"/>

        <globe
            opacity="0.7"
            texture="@drawable/background"/>

    </object>

    <globe id="@+id/player"/>

</scene>
```