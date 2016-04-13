`Scene`を継承した独自クラスを作成し、`<scene class="クラス名">`のように記述することで該当クラスをインスタンス化して利用することができます。

```java
public class MyScene extends Scene {
}
```

```xml
<scene class="com.yourcompany.MyScene">
    <object
        id="@+id/myObject"
        layout="@layout/hello_world"
        width="1.0"
        height="1.0"
        z="-5.0" />
</scene>
```

同じように`SceneObject`を継承した独自クラスを作成し、`<object class="クラス名">`のように記述することで該当クラスをインスタンス化して利用することができます。

```java
public class MyObject extends SceneObject {
}
```

```xml
<scene>
    <object
        class="com.yourcompany.MyObject"
        id="@+id/myObject"
        layout="@layout/hello_world"
        width="1.0"
        height="1.0"
        z="-5.0" />
</scene>
```

独自クラスを作成することの利点は、内部で様々な動作が発生する複雑なシーンやシーンオブジェクトをカプセル化できることです。特に複数のシーンで構成されるアプリケーションを作成する場合は、Sceneを継承した独自クラスを利用することをおすすめします。