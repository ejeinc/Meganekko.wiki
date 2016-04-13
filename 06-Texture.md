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