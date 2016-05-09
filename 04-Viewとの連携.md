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

### SceneObjectを取得する

これは`Scene.findObjectById`で簡単に行なえます。

```java
SceneObject obj = getScene().findObjectById(R.id.my_object);
```

### SceneObjectからViewを取得する(2.1.0)

以下のコードでViewを取得できます。

```java
SceneObject obj;
View view = obj.view();
```

### SceneObjectからViewを取得する(2.1.0以前)

以下のコードでViewを取得できます。

```java
SceneObject obj;
Texture.ViewRenderer textureRenderer = (Texture.ViewRenderer) object.material().texture().getRenderer());
View view = textureRenderer.getView();
```

### Viewの内容を変更する

通常のAndroidアプリを作る場合と同じように、`findViewById`でViewを取得して編集します。

```java
TextView textView = (TextView) view.findViewById(R.id.my_text);
textView.setText("Hello World!");
```

注意しなければいけないのはMeganekkoでは**Viewの描画はAndroidのメインスレッドではなくGLスレッドで行われる**という点です。`setText`などViewの描画内容の変更を行う処理はGLスレッドで行う必要があります。GLスレッド以外からViewを更新したい場合は、`runOnGlThread`を使用します。

```java
app.runOnGlThread(new Runnable() {
    public void run() {
        TextView textView = (TextView) view.findViewById(R.id.my_text);
        textView.setText("Hello World!");
    }
});
```

逆に`setPressed`など内部的に`Looper`を使用するAPIはAndroidのメインスレッドで実行する必要があります。

```java
app.runOnUiThread(new Runnable() {
    public void run() {
        view.setPressed(true);
    }
});
```

### (必要に応じて)Viewのサイズを再計算する

例えばTextViewに最初にHelloという文字が設定されていて、後からHello World!という文字に変えたとします。文字数が変わるとViewの描画領域のサイズが変わる場合があります。
Android標準アプリではViewの内容を変更した時にViewのサイズが変わると自動的に描画領域を再計算してくれますが、MeganekkoではViewの描画領域の変更は自動で反映できません。

以下のコードでViewのサイズを再計算できます。

#### 2.1.0以前

```java
view.measure(0, 0);
view.layout(0, 0, view.getMeasuredWidth(), view.getMeasuredHeight());
```

#### 2.1.0

```java
SceneObject obj;
obj.updateViewLayout();
```

大元のViewのサイズが変わると、それに合わせてSceneObjectのMeshのサイズを変えないと歪んだ表示になってしまいます。
2.1.0では`updateViewLayout(true)`とすることで、Meshのサイズも一緒に変更します。
Viewのサイズに合わせたMeshを作成する場合は、以下のようにします。

```java
// 2.1.0以前
// Mesh mesh = Mesh.createQuad(0.006f * view.getMeasuredWidth(), 0.006f * view.getMeasuredHeight());

Mesh mesh = Mesh.from(view); // 2.1.0
```

作成したMeshをSceneObjectに設定します。~~その際、古いMeshのネイティブリソースを開放するために`delete`を呼ぶようにしてください。~~2.1.0ではなくなりました。

```java
// 古いMeshを削除 (2.1.0以前)
// Mesh oldMesh = sceneObject.mesh()
// oldMesh.delete();

// 新しいMeshを設定
Mesh mesh = Mesh.createQuad(0.006f * view.getMeasuredWidth(), 0.006f * view.getMeasuredHeight());
sceneObject.mesh(mesh);
```

以上のことをまとめると、以下のような流れになります。

#### 2.1.0以前

```java
// Viewを取得する
SceneObject obj;
Texture.ViewRenderer textureRenderer = (Texture.ViewRenderer) object.material().texture().getRenderer());
View view = textureRenderer.getView();

// viewを操作する処理を行う
TextView textView = (TextView) view.findViewById(R.id.my_text);
textView.setText("Hello World!");

// Viewのサイズを再計算する
view.measure(0, 0);
view.layout(0, 0, view.getMeasuredWidth(), view.getMeasuredHeight());

// 古いMeshを削除
Mesh oldMesh = sceneObject.mesh()
oldMesh.delete();

// Viewのサイズに合わせたMeshを作成して設定
Mesh mesh = Mesh.createQuad(0.006f * view.getMeasuredWidth(), 0.006f * view.getMeasuredHeight());
sceneObject.mesh(mesh);
```

#### 2.1.0

```java
// Viewを取得する
SceneObject obj;
View view = obj.view();

// viewを操作する処理を行う
TextView textView = (TextView) view.findViewById(R.id.my_text);
textView.setText("Hello World!");

// Viewのサイズを再計算する(Meshも再設定する)
obj.updateViewLayout(true);
```