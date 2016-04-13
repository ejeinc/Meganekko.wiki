MediaPlayerをTextureにセットすることでSceneObjectの表面に動画を表示することができます。

```java
MediaPlayer mp;
SceneObject obj;
obj.material().texture().set(mp);
```

## 例

シーン(res/xml/scene.xml)を以下のように作成します。

```xml
<scene>
    <object
        id="@+id/player"
        width="3.2"
        height="1.8"
        z="-5.0" />
</scene>
```

SceneObjectにMediaPlayerを設定するコードです。

```java
public class App extends MeganekkoApp {
    private MediaPlayer mediaPlayer;

    public App(Meganekko meganekko) {
        super(meganekko);
        mediaPlayer = MediaPlayer.create(getContext(), Uri.fromFile(getVideoFile()));
        setSceneFromXML(R.xml.scene);

        SceneObject player = getScene().findObjectById(R.id.player);
        player.material().texture().set(mediaPlayer);

        mediaPlayer.start();
    }
}
```