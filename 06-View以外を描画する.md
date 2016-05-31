`SceneObject.from()`のバリエーションを使う他、`Texture`を使うことでも様々なソースをシーンに描画することができます。

```java
VideoTexture vt = new VideoTexture();
vt.setMediaPlayer(mediaPlayer);
sceneObject.material().setTexture(vr);
```

`CanvasTexture`のサブクラスを作成することで、カスタムViewを作成するような感じで`Canvas`を使った独自の描画処理を実装できます。まず`setWidth()`と`setHeight()`を呼び出してCanvasの大きさを設定します。
無意味に毎フレーム描画を行うとすぐにアプリケーションが重たくなってしまうので、一度描画が行われると、`CanvasTexture.invalidate()`が呼ばれるまで再描画は行わなくなります。
問答無用で毎フレーム描画を行いたい場合は、`update()`をオーバーライドしてその中で`invalidate()`を呼ぶようにします。

メソッド | 説明
--- | ---
render | 引数に渡された`Canvas`に対して描画処理を行います。
invalidate | 再描画を要求します。