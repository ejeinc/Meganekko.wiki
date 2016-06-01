アプリケーション内で描画するシーンを切り替えることもできます。別のシーンを`setSceneFromXML`で指定すれば良いです。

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
                setScene(prevScene);
                prevScene = null;
                return true; // true を返すことで、デフォルトの動作をキャンセルする
            }
        }
        return super.onKeyShortPress(keyCode, repeatCount);
    }
}
```
