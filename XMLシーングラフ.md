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