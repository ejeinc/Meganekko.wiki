MeganekkoによるVRアプリ開発では`MeganekkoActivity`を継承したActivityを一つ作成し、その中で場面に応じた`Scene`を切り替える方法でアプリケーションを構築します。次のコードは簡単なシーンをJavaコードで記述する例です。

```java
public class MainActivity extends MeganekkoActivity {
  @Override
  protected void oneTimeInit(VrContext context) {
    Scene scene = new Scene(context);
    SceneObject object = new SceneObject(context, 1.0f, 1.0f,
        context.loadTexture(new AndroidResource(context, R.drawable.ic_launcher)));
    object.getTransform().setPosition(0.0f, 0.0f, -3.0f);
    scene.addChildObject(object);
    setScene(scene);
  }
}
```

同様のシーンはXMLを使って記述することもできます。res/xml/scene.xmlというファイルを作成し、その中に以下のように記述します。

```xml
<scene>
  <object width="1.0" height="1.0" drawable="@drawable/ic_launcher" position="0.0 0.0 -3.0"/>
</scene>
```

そしてActivityのコードは以下のようになります。

```java
public class MainActivity extends MeganekkoActivity {
  @Override
  protected void oneTimeInit(VrContext context) {
    parseAndSetScene(R.xml.scene);
  }
}
```

XMLで記述したシーンの中のオブジェクトをプログラムから操作したい場合は、`findObjectByName`を使います。まずXML側で`name`属性を記述しておき、シーンを読み込んだ後に探します。

```xml
<scene>
  <object name="myObj" width="1.0" height="1.0" drawable="@drawable/ic_launcher" position="0.0 0.0 -3.0"/>
</scene>
```

```java
public class MainActivity extends MeganekkoActivity {
  @Override
  protected void oneTimeInit(VrContext context) {
    parseAndSetScene(R.xml.scene);
    SceneObject myObj = findObjectByName("myObj");
    // Do something with myObj
  }
}
```