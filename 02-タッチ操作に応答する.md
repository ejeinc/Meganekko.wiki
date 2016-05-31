タッチ操作に応じて何かアクションを起こしたい場合は、`JoyButton`と`Frame`を使用し、以下のようなコードで処理します。

```java
public class App extends MeganekkoApp {

    private static final String TAG = "App";

    public App(Meganekko meganekko) {
        super(meganekko);
        setSceneFromXML(R.xml.scene);
    }

    @Override
    public void update() {
        Frame frame = getFrame();
        int buttonPressed = frame.getButtonPressed();

        if (JoyButton.contains(buttonPressed, JoyButton.BUTTON_TOUCH_SINGLE)) {
            Log.d(TAG, "Single tap!");
        } else if (JoyButton.contains(buttonPressed, JoyButton.BUTTON_TOUCH_DOUBLE)) {
            Log.d(TAG, "Double tap!");
        } else if (JoyButton.contains(buttonPressed, JoyButton.BUTTON_TOUCH_LONGPRESS)) {
            Log.d(TAG, "Long press!");
        } else if (JoyButton.contains(buttonPressed, JoyButton.BUTTON_SWIPE_BACK)) {
            Log.d(TAG, "Swipe back!");
        } else if (JoyButton.contains(buttonPressed, JoyButton.BUTTON_SWIPE_FORWARD)) {
            Log.d(TAG, "Swipe forward!");
        } else if (JoyButton.contains(buttonPressed, JoyButton.BUTTON_SWIPE_DOWN)) {
            Log.d(TAG, "Swipe down!");
        } else if (JoyButton.contains(buttonPressed, JoyButton.BUTTON_SWIPE_UP)) {
            Log.d(TAG, "Swipe up!");
        }

        // 親のupdate()は必ず呼び出すようにしてください。
        super.update();
    }
}
```

`update`はフレーム更新のタイミングで呼ばれます。通常は1秒間に約60回程度呼ばれます。

`Frame`は約1/60秒間のフレームに関する情報を持っています。`frame.getButtonPressed()`を使うと、そのフレームで押されたボタンの情報が取得できます。ボタンの情報は32bit整数で表されており、各bitの1か0かが各ボタンのON/OFFに対応しています。`JoyButton.contains`の呼び出しは`(buttonPressed & JoyButton.BUTTON_TOUCH_SINGLE) > 0`のようなビット演算を行うのと同じ意味になります。