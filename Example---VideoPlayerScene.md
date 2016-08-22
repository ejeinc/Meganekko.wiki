## VideoPlayerScene

```java
import android.media.AudioManager;
import android.media.MediaPlayer;

import com.eje_c.meganekko.Material;
import com.eje_c.meganekko.MeganekkoApp;
import com.eje_c.meganekko.Mesh;
import com.eje_c.meganekko.Scene;
import com.eje_c.meganekko.SceneObject;

import java.io.IOException;

public class VideoPlayerScene extends Scene {
    private MediaPlayer mediaPlayer = new MediaPlayer();

    @Override
    protected void initialize(MeganekkoApp app) {
        super.initialize(app);

        mediaPlayer.setAudioStreamType(AudioManager.STREAM_MUSIC);

        Mesh mesh = new Mesh();
        mesh.buildGlobe(1, 1);

        Material material = Material.from(mediaPlayer);

        SceneObject sceneObject = new SceneObject();
        sceneObject.mesh(mesh);
        sceneObject.material(material);

        addChildObject(sceneObject);
    }

    public void load(String path) throws IOException {
        mediaPlayer.setDataSource(path);
        mediaPlayer.prepare();
    }

    public void start() {
        mediaPlayer.start();
    }

    public void pause() {
        mediaPlayer.pause();
    }

    public void stop() {
        mediaPlayer.stop();
    }

    public void release() {
        if (mediaPlayer != null) {
            mediaPlayer.setSurface(null);
            mediaPlayer.release();
            mediaPlayer = null;
        }
    }
}
```

## How to use

```java
import android.os.Environment;

import com.eje_c.meganekko.Meganekko;
import com.eje_c.meganekko.MeganekkoApp;

import java.io.File;
import java.io.IOException;

public class App extends MeganekkoApp {

    protected App(Meganekko meganekko) {
        super(meganekko);
    }

    @Override
    public void init() {
        super.init();

        PlayerScene playerScene = new PlayerScene();
        File file = new File(Environment.getExternalStorageDirectory(), "Oculus/360Videos/video.mp4");
        String path = file.getAbsolutePath();

        try {
            playerScene.load(path);
        } catch (IOException e) {
            throw new RuntimeException(e);
        }

        playerScene.start();
        setScene(playerScene);
    }
}
```