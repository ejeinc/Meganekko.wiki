XMLシーングラフの中で`<object texture="@layout/my_view">`のように`texture`に`@layout/xxx`を指定することで、通常のAndroidアプリのようにres/layout内にあるレイアウトXMLを使って画面をレンダリングすることができます。

```xml
<scene>
    // (0, 0, -5)の位置にlayout/activity_mainの内容を描画する
    <object
        texture="@layout/activity_main"
        position="0.0 0.0 -5.0" />
</scene>
```

Viewの内容をプログラムから操作する場合はちょっと手間がかかります。

1. SceneObjectを取得する
2. SceneObjectからViewを取得する
3. Viewの内容を変更する
4. (必要に応じて)Viewのサイズを再計算する

現状まだAPIがわかりやすくなっていないので、今後わかりやすいAPIでViewを操作できるようにする予定です。

### SceneObjectを取得する

これは`Scene.findObjectById`で簡単に行なえます。

```java
SceneObject obj = getScene().findObjectById(R.id.my_object);
```

### SceneObjectからViewを取得する

以下のコードでViewを取得できます。今後もっとわかりやすいAPIを用意する予定です。

```java
SceneObject obj;
Texture.ViewRenderer textureRenderer = (Texture.ViewRenderer) object.material().texture().getRenderer());
View view = textureRenderer.getView();
```

### Viewの内容を変更する
### (必要に応じて)Viewのサイズを再計算する
