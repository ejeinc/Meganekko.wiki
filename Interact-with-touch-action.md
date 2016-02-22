```java
public class MyApp extends MeganekkoApp {

    private static final String TAG = "MyApp";

    public MyApp(Meganekko meganekko) {
        super(meganekko);
        setSceneFromXML(R.xml.scene);
    }

    @Override
    public void update() {
        Frame frame = getFrame();

        if (JoyButton.contains(frame.getButtonPressed(), JoyButton.BUTTON_TOUCH_SINGLE)) {
            Log.d(TAG, "Single tap!");
        } else if (JoyButton.contains(frame.getButtonPressed(), JoyButton.BUTTON_TOUCH_DOUBLE)) {
            Log.d(TAG, "Double tap!");
        } else if (JoyButton.contains(frame.getButtonPressed(), JoyButton.BUTTON_TOUCH_LONGPRESS)) {
            Log.d(TAG, "Long press!");
        } else if (JoyButton.contains(frame.getButtonPressed(), JoyButton.BUTTON_SWIPE_BACK)) {
            Log.d(TAG, "Swipe back!");
        } else if (JoyButton.contains(frame.getButtonPressed(), JoyButton.BUTTON_SWIPE_FORWARD)) {
            Log.d(TAG, "Swipe forward!");
        } else if (JoyButton.contains(frame.getButtonPressed(), JoyButton.BUTTON_SWIPE_DOWN)) {
            Log.d(TAG, "Swipe down!");
        } else if (JoyButton.contains(frame.getButtonPressed(), JoyButton.BUTTON_SWIPE_UP)) {
            Log.d(TAG, "Swipe up!");
        }

        super.update();
    }
}
```