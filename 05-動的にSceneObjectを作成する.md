`new SceneObject()`でシーンオブジェクトを作成して`sceneObject.mesh(mesh)`と`sceneObject.material(material)`で描画情報を設定すれば動的にシーンオブジェクトを追加することができますが、より簡単に行うためのメソッドがあります。

```java
SceneObject viewObject = SceneObject.from(view);
SceneObject bitmapObject = SceneObject.from(bitmap);
SceneObject drawableObject = SceneObject.from(drawable);
```

作成した後は位置を設定して`Scene.addChildObject()`または`SceneObject.addChildObject()`に渡します。
