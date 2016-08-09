Meganekkoアプリケーションでは`MeganekkoActivity`を継承したActivityを作成します。このActivityは`createMeganekkoApp`をオーバーライドしてその中で`MeganekkoApp`を継承したクラスのインスタンスを作成します。Activityが行うことはほとんどこれだけであり、実質的なアプリケーションのメインは`MeganekkoApp`を継承したクラスになります。

```java
public class MainActivity extends MeganekkoActivity {
    @Override
    public MeganekkoApp createMeganekkoApp(Meganekko meganekko) {
        return new App(meganekko);
    }
}
```

```java
public class App extends MeganekkoApp {
    public App(Meganekko meganekko) {
        super(meganekko);
        // シーンの初期化等を行う(何らかのシーンをここで設定しないとエラーで落ちます)
        setSceneFromXML(R.xml.scene);
    }

    public void update() {
        // 1秒間に約60回実行され、オブジェクトを操作したりユーザーの操作に応答したりする処理を書く

        super.update(); // オーバーライドする時は必ず親のメソッドを呼び出すこと
    }
}
```

主な役割分担としては、`MeganekkoActivity`を継承したクラスでは`Service`を起動したり`BroadcastReceiver`を設定したり、Androidのシステムやライフサイクルと関わる処理を書き、`MeganekkoApp`を継承したクラスではVRシーンに関連する処理を中心に書いていくのが良いでしょう。

さらにVRシーンは`Scene`を継承したクラスを作成することで、シーンごとの処理を分割できます。複数シーンを遷移するアプリケーションの場合は`App.update()`よりも`Scene.update()`をオーバーライドして使った方がよいでしょう。