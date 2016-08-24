```java
import android.util.Log;

import com.eje_c.meganekko.Meganekko;
import com.eje_c.meganekko.MeganekkoApp;
import com.twobigears.TBAudioEngine.TBAudioAsset;
import com.twobigears.TBAudioEngine.TBAudioEngine;
import com.twobigears.TBAudioEngine.TBQuat;
import com.twobigears.TBAudioEngine.TBSpatDecoder;

import org.joml.Quaternionf;

public class App extends MeganekkoApp {
    private TBSpatDecoder decoder;

    protected App(Meganekko meganekko) {
        super(meganekko);
        setSceneFromXML(R.xml.scene);

        // Specify sample rate, buffer size and activity context
        TBAudioEngine.init(44100, 240, getContext());
        // Start audio processing in the engine
        TBAudioEngine.start();

        // Create a new instance of TBSpatDecoder
        decoder = new TBSpatDecoder();

        // Load the asset (from the app's asset folder) and set it to be streamed
        decoder.loadAsset("MyAudio.tbe", TBAudioAsset.AssetLoadType.STREAMING, TBAudioAsset.AssetLocation.APP_BUNDLE);

        // Or load with absolute path. The code below loads the asset from the external storage
        // String path = new File(Environment.getExternalStorageDirectory(), "/AudioAssets/MyAudio.tbe").getAbsolutePath();
        // decoder.loadAsset(path, TBAudioAsset.AssetLoadType.STREAMING, TBAudioAsset.AssetLocation.ABSOLUTE_PATH);

        // This would ideally be called when the video needs to be
        // played back
        decoder.play();
    }

    @Override
    public void update() {

        // Update the listener orientation
        Quaternionf q = getScene().getViewOrientation().invert();
        TBAudioEngine.setListenerOrientation(new TBQuat(q.x, q.y, q.z, q.w));

        super.update();
    }

    @Override
    public void shutdown() {

        // Destroy all components first and TBEngine LAST
        decoder.destroy();
        decoder = null;
        TBAudioEngine.destroy();

        super.shutdown();
    }
}
```

## Required files

* Put `TBAudioEngine.jar` into `app/libs`
* Put `libTBAudioEngine.so` into `app/src/main/jniLibs/armeabi-v7a`