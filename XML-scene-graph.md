```xml
<scene>

    <entity geometry="primitive: globe"
            surface="renderer: @drawable/background"
            id="background"/>

    <entity geometry="primitive: plane; width: 1.6; height: 0.9;"
            surface="renderer: @layout/my_view"
            position="0 0 -5"/>

    <entity geometry="primitive: plane; width: 1; height: 1;"
            surface="renderer: com.my.company.CustomRenderer"
            position="5 1 1"
            scale="1.5 1.25 1"
            rotation="0 -45 0"/>

    <entity position="-5 2 -5"
            id="container">
        <view src="@layout/my_view"/>
        <view src="@layout/my_view" position="0 -1 0"/>
    </entity>

    <camera>
        <img src="@drawable/cursor"/>
    </camera>
</scene>
```

## Entity & Component

Meganekko (above 3.0.0) is based on an entity-component-system pattern (ECS), a pattern common in game development that emphasizes composability over inheritance:

* An `Entity` is a general-purpose object that inherently does and renders nothing.
* A `Component` is a reusable module that is plugged into entities in order to provide appearance, behavior, and/or functionality. They are plug-and-play for objects.

ECS lets us build complex entities with rich behavior by plugging different reusable components into the sockets on the entity. Contrast this to traditional inheritance where if we want to extend an object, we would have to manually create a new class to do so.

`Component`s are represented as XML attributes such as `geometry`, `surface`.

## &lt;scene&gt;

A scene is represented by the `<scene>` element. The scene is the global root object, and all entities are contained within the scene.

The scene inherits from the `Entity` class so it inherits all of its properties, its methods, the ability to attach components.

## &lt;entity&gt;

Creates empty `Entity`. You can attach component with XML attribute or Java code.

Example:

```java
// Get entity with ID
Entity entity = getScene().findById("myID");

// Attach SurfaceRendererComponent to render something
SurfaceRendererComponent surfaceRenderer = new SurfaceRendererComponent();
surfaceRenderer.setCanvasRenderer(myRenderer);
entity.add(surfaceRenderer);

// Attach GeometryComponent to define geometry
GeometryComponent geometry = new GeometryComponent();
geometry.buildPlane(1.6f, 1.2f);
entity.add(geometry);
```

## &lt;camera&gt;

Creates `Entity` which has `CameraComponent`. This element's children are shown on fixed position because `CameraComponent` rotates Entity to match to head tracking.

## &lt;img&gt;

Creates `Entity` which renders image on plane geometry.

## &lt;view&gt;

Creates `Entity` which renders `View` on plane geometry.