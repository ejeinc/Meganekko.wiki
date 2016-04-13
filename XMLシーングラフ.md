Meganekkoでは、VRシーンをXMLで記述します。XMLファイルはリソースとしてres/xml/以下に配置します。

XMLはルート要素として`<scene>`を持ちます。

```xml
<scene>

</scene>
```

この中に、描画したいオブジェクトごとに`<object>`要素を作ります。以下はres/layout/hello_worldのViewを前方`5.0`の距離に、横 x 縦が 1.0 x 1.0 の大きさで描画する記述です。奥方向はZ軸の負の方向なので、`z="-5.0"`と指定します。

```xml
<scene>
    <object
        id="@+id/myObject"
        layout="@layout/hello_world"
        width="1.0"
        height="1.0"
        z="-5.0" />
</scene>
```

オブジェクトは入れ子（ネスト）にすることができます。その場合、子要素のオブジェクトは親要素のオブジェクトの座標変換を引き継ぎます。

```xml
<scene>
    <!-- Objects can be nested -->
    <object
        id="@+id/myObject"
        layout="@layout/hello_world"
        width="1.0"
        height="1.0"
        z="-5.0">

        <object
            id="@+id/leftObject"
            layout="@layout/hello_world"
            width="1.0"
            height="1.0"
            x="-3.0" />

        <object
            id="@+id/upperObject"
            layout="@layout/hello_world"
            width="1.0"
            height="1.0"
            y="3.0" />
    </view>
</scene>
```

## 独自クラスの使用

`Scene`を継承した独自クラスを利用する場合、`<scene class="クラス名">`のようにすることで`Scene`を継承したクラスをルートとして利用することができます。

また、`<object class="クラス名">`のようにすることでシーングラフ内で`SceneObject`を継承した独自クラスを利用することができます。


## シーンの設定

XMLシーンを作成してres/xml/内に配置したら、`MeganekkoApp`を継承したクラスのコンストラクタで`setSceneFromXML`を呼び出すことでシーンが描画されるようになります。

```java
public class MyApp extends MeganekkoApp {
    public MyApp(Meganekko meganekko) {
        super(meganekko);
        setSceneFromXML(R.xml.scene);
    }
}
```

シーン内のオブジェクトをプログラムから操作するには、`Scene.findObjectById`で`SceneObject`を取得します。

```java
public class MyApp extends MeganekkoApp {
    public MyApp(Meganekko meganekko) {
        super(meganekko);
        setSceneFromXML(R.xml.scene);
        SceneObject myObject = getScene().findObjectById(R.id.myObject);
    }
}
```