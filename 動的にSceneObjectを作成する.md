XMLでシーンを構築するのに比べると、動的にSceneObjectを作成するのはいくらか面倒です。今後もっとわかりやすいAPIを作成する予定です。

以下はViewを使ってSceneObjectを作成して現在のシーンに追加するサンプルです。

```java
View view = createView(); // なんらかの方法でViewを作成

Material material = new Material();
material.texture().set(view);

Mesh mesh = Mesh.createQuad(0.006f * view.getMeasuredWidth(), 0.006f * view.getMeasuredHeight());

SceneObject sceneObject = new SceneObject();
sceneObject.material(material);
sceneObject.mesh(mesh);

// (0, 0, 0)の位置に表示されても見えないので適当に奥の位置に設定する
sceneObject.position(new Vector3f(0, 1, -5));

getScene().addChildObject(sceneObject);
```
