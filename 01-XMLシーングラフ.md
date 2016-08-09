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
        texture="@layout/hello_world"
        width="1.0"
        height="1.0"
        z="-5.0" />
</scene>
```

drawableリソースを描画することもできます。

```xml
<scene>
    <object
        id="@+id/myObject"
        texture="@drawable/ic_launcher"
        width="0.5"
        height="0.5"
        y="1.0"
        z="-5.0" />
</scene>
```

drawableやlayoutを描画する際、`width`,`height`を省略すると描画サイズから必要な`width`,`height`を逆算して自動的に設定します。

```xml
<scene>
    <object
        texture="@drawable/ic_launcher"
        y="1.0"
        z="-5.0" />

    <object
        texture="@layout/hello_world"
        x="2.0"
        y="-1.5"
        z="-4.0" />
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
            texture="@drawable/ic_launcher"
            width="1.0"
            height="1.0"
            x="-3.0" />

        <object
            id="@+id/upperObject"
            texture="@drawable/ic_launcher"
            width="1.0"
            height="1.0"
            y="3.0" />
    </view>
</scene>
```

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

シーンとシーンオブジェクトについての詳細は[こちら](https://github.com/ejeinc/Meganekko/wiki/%E3%82%B7%E3%83%BC%E3%83%B3%E3%81%A8%E3%82%B7%E3%83%BC%E3%83%B3%E3%82%AA%E3%83%96%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88)