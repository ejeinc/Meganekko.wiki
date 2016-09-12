```xml
<scene>

    <entity geometry="primitive: globe"
            surface="renderer: @drawable/background"/>

    <entity geometry="primitive: plane; width: 1.6; height: 0.9;"
            surface="renderer: @layout/my_view"
            position="0 0 -5"/>

    <entity geometry="primitive: plane; width: 1; height: 1;"
            surface="renderer: com.my.company.CustomRenderer"
            position="5 1 1"
            scale="1.5 1.25 1"
            rotation="0 -45 0"/>

    <entity position="-5 2 -5">
        <view src="@layout/my_view"/>
        <view src="@layout/my_view" position="0 -1 0"/>
    </entity>

    <camera>
        <img src="@drawable/cursor"/>
    </camera>
</scene>
```

## Entity & Component

## &lt;scene&gt;

## &lt;entity&gt;

## &lt;camera&gt;

Creates `Entity` which has `CameraComponent`. This element's children are shown on fixed position because `CameraComponent` rotates Entity to match to head tracking.

## &lt;img&gt;

Creates `Entity` which renders image on plane geometry.

## &lt;view&gt;

Creates `Entity` which renders `View` on plane geometry.