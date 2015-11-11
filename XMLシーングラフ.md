Meganekkoでは、VRシーンをXMLで記述します。XMLはルート要素として`<scene>`を持ちます。

```xml
<scene>

</scene>
```

この中に、描画したいオブジェクトごとに`<object>`要素を作ります。以下はDrawableを前方`5.0`の距離に、横 x 縦が 1.0 x 1.0 の大きさで描画する記述です。

```xml
<scene>
  <object
    position="0.0 0.0 -5.0"
    drawable="@mipmap/ic_launcher"
    width="1.0"
    height="1.0" />
</scene>
```

オブジェクトは入れ子（ネスト）にすることができます。その場合、子要素のオブジェクトは親要素のオブジェクトの座標変換を引き継ぎます。

```xml
<scene>
    <!-- Objects can be nested -->
    <object
        name="parent"
        drawable="@mipmap/ic_launcher"
        height="1.0"
        position="0.0 0.0 -5.0"
        width="1.0">

        <object
            name="child1"
            drawable="@mipmap/ic_launcher"
            height="1.0"
            position="1.0 0.0 0.0"
            width="1.0" />

        <object
            name="child2"
            drawable="@mipmap/ic_launcher"
            height="1.0"
            position="-1.0 0.0 0.0"
            width="1.0" />
    </object>
</scene>
```

## プリミティブオブジェクト

* `<cube>` : 1辺の長さが`1.0`の立方体
* `<sphere>` : 半径が`1.0`の球
* `<cone>` : 円錐
* `<cylinder>` : 円柱

## その他のオブジェクト

* `<video>` : `VideoSceneObject`を作成します。プログラム側で`setMediaPlayer`を呼ぶ必要があります。
* `<canvas>` : `CanvasSceneObject`を作成します。`canvasSize="512 512"`のようにしてキャンバスの解像度を指定します。
* `<view>` : `ViewSceneObject`を作成します。`layout="@layout/my_view"`のようにしてViewを指定します。

## 独自クラスの使用

**1.0.4以上**

`Scene`を継承した独自クラスを利用する場合、`<scene class="クラス名">`のようにするか、`<com.my.class_name>`のように要素名をクラス名にすることで、`Scene`を継承したクラスをルートとして利用することができます。ただし、`XmlSceneParser.parse`の引数に`Scene`のインスタンスを渡した場合はこの処理は行われず、渡した`Scene`にシーングラフが構築されます。

また、シーングラフ内で`SceneObject`を継承した独自クラスを利用する場合も同様に`<object class="クラス名">`のようにするか、`<com.my.class_name>`のように要素名をクラス名にすることで利用できます。