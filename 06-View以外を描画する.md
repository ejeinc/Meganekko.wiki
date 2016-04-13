Viewを使用する以外にもSceneObjectを描画する方法があります。`Texture`を使うと様々なソースをシーンに描画することができます。

```java
Texture texture = sceneObject.material().texture();

// Texture from Bitmap
Bitmap bmp = BitmapFactory.decodeFile(filepath);
texture.set(bmp);

// Texture from Drawable
Drawable d = getContext().getDrawable(R.drawable.ic_launcher);
texture.set(d);

// Texture from View
View view = LayoutInflater.from(getContext()).inflate(R.layout.my_layout, null);
texture.set(view);

// Texture from MediaPlayer
MediaPlayer mp = MediaPlayer.create(getContext(), R.raw.video);
texture.set(mp);
```

`Texture.CanvasRenderer`を実装したクラスを作成することで、カスタムViewを作成するような感じで`Canvas`を使った独自の描画処理を実装できます。

メソッド | 説明
--- | ---
getWidth | 設定したいCanvasの幅を返します。
getHeight | 設定したいCanvasの高さを返します。
isDirty | trueを返した場合は描画処理が実行されます。falseを返した場合は描画処理が実行されず、直前に描画した内容が表示され続けます。描画内容が変更されない場合はfalseを返すことで処理時間を節約できます。
render | 引数に渡された`Canvas`に対して描画処理を行います。