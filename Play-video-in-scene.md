## res/xml/scene.xml

```xml
<scene>
    <object
        id="@+id/player"
        width="3.2"
        height="1.8"
        z="-5.0" />
</scene>
```

## App (MeganekkoApp)

```java

public class App extends MeganekkoApp {
    private MediaPlayer mediaPlayer;

    public App(Meganekko meganekko) {
        super(meganekko);
        mediaPlayer = MediaPlayer.create(getContext(), Uri.fromFile(getVideoFile()));
        setSceneFromXML(R.xml.scene);

        SceneObject player = getScene().findObjectById(R.id.player);
        player.getRenderData().getMaterial().getTexture().set(mediaPlayer);

        mediaPlayer.start();
    }

    @Override
    public void shutdown() {
        super.shutdown();
        mediaPlayer.release();
    }
}
```