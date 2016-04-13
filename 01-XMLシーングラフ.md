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

## 複数のシーンを切り替える

アプリケーション内で描画するシーンを切り替えることもできます。別のシーンを`setSceneFromXML`で指定すれば良いです。
シーンの切り替えによってもう二度と使用されることのない不要なシーンができた場合は、`delete`メソッドを呼び出してネイティブリソースを開放する必要があります。

Activityの遷移とは異なり、`setSceneFromXML`でシーンを設定した後に戻るボタンを押しても前のシーンに戻ることはできません。後から元のシーンに戻ってくる動作をしたい場合は、独自に実装する必要があります。一度`setSceneFromXML`で作成されたシーンを`getScene`で取得してから再設定する際には`setScene`を使います。

```java
public class MyApp extends MeganekkoApp {

    private Scene prevScene;

    public MyApp(Meganekko meganekko) {
        super(meganekko);
        setSceneFromXML(R.xml.scene1);
    }

    public void update() {
        if (JoyButton.contains(getFrame().getButtonPressed(), JoyButton.BUTTON_TOUCH)) {
            if (prevScene == null) {
                prevScene = getScene();
                setSceneFromXML(R.xml.scene2);
            }
        }
        super.update();
    }

    @Override
    public boolean onKeyShortPress(int keyCode, int repeatCount) {
        if (keyCode == KeyCode.OVR_KEY_BACK) {
            if (prevScene != null) {
                getScene().delete();
                setScene(prevScene);
                prevScene = null;
                return true;
            }
        }
        return super.onKeyShortPress(keyCode, repeatCount);
    }
}
```
