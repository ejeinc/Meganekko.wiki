`new SceneObject()`でシーンオブジェクトを作成して`sceneObject.mesh(mesh)`と`sceneObject.material(material)`で描画情報を設定すれば動的にシーンオブジェクトを追加することができますが、より簡単に行うためのメソッドがあります。

```java
SceneObject viewObject = SceneObject.from(view);
SceneObject viewObject = SceneObject.fromLayout(context, R.layout.layoutRes);
SceneObject drawableObject = SceneObject.from(drawable);
SceneObject drawableObject = SceneObject.fromDrawable(context, R.drawable.drawableRes);
```

作成した後は`object.position(new Vector3f(x, y, z))`のように位置を設定して`Scene.addChildObject()`または`SceneObject.addChildObject()`に渡します。
