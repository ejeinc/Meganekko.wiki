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

## イベントハンドリング

タッチパッドのタップ・ダブルタップに応じた処理を行うには、`onTouchSingle`,`onTouchDouble`メソッドをオーバーライドします。

```java
public void onTouchSingle() {
  // Do something on single tap
}

public void onTouchDouble() {
  // Do something on double tap
}
```

スワイプジェスチャーに応じた処理を行うには`onSwipeUp`,`onSwipeDown`,`onSwipeForward`,`onSwipeBack`をオーバーライドします。

```java
public void onSwipeUp() {
  // Do something with swipe up gesture
}

public void onSwipeDown() {
  // Do something with swipe down gesture
}

public void onSwipeForward() {
  // Do something with swipe forward gesture
}

public void onSwipeBack() {
  // Do something with swipe back gesture
}
```

戻るボタン等のキーイベントを処理するには、`onKeyShortPress`,`onKeyDoubleTap`,`onKeyLongPress`,`onKeyDown`,`onKeyUp`,`onKeyMax`のメソッドをオーバーライドします。これらのメソッドはbooleanを返却し、**trueを返した場合はデフォルトの挙動をキャンセル**します。

```java
public boolean onKeyShortPress(int keyCode, int repeatCount) {
  // Do something with key event
}

public boolean onKeyDoubleTap(int keyCode, int repeatCount) {
  // Do something with key event
}

public boolean onKeyLongPress(int keyCode, int repeatCount) {
  // Do something with key event
}

public boolean onKeyDown(int keyCode, int repeatCount) {
  // Do something with key event
}

public boolean onKeyUp(int keyCode, int repeatCount) {
  // Do something with key event
}

public boolean onKeyMax(int keyCode, int repeatCount) {
  // Do something with key event
}
```

## フレームごとに処理をする

1秒間にほぼ60回フレームが更新されるタイミングで何かの処理を行いたい場合は、`onFrame`メソッドにコールバックインターフェースを渡すことで通知を受け取ることができるようになります。

```java
onFrame(new FrameListener() {
  @Override
  public void onEvent(VrFrame vrFrame) {
    // Do something on frame update
  }
});
```

## Minimum Vsync

`setMinimumVsync`を使うことでAsynchronous TimeWarpを使用してCPU・GPU負荷を抑え低FPSにしつつヘッドトラッキングの追従性を確保することができます。`setMinimumVsync(2)`とすることでアプリケーション自体のレンダリングFPSは30になります。`setMinimumVsync(4)`とするとFPSは15になります。FPSが落ちても間のフレームはAsynchronous TimeWarpにより自動で補完されるため、あまり動きのないシーンであればほとんど違和感なく描画されます。