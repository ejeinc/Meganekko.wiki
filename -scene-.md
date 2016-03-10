## シーン

```xml
<scene>
    <object
        layout="@layout/hello_world"
        z="-5.0" />
</scene>
```

シーンはレンダリングされるVRの3D空間を表します。シーンの中にはシーンオブジェクトが内包されていて、そのうち`Mesh`と`Material`を持つものが実際に描画されます。`<scene>`～`</scene>`で表します。

`Scene`のインスタンスは`MeganekkoApp.getScene()`で取得できます。

## 属性値

| 属性 | 説明 |
| --- | --- |
| class | `setSceneFromXML`でシーンを設定する際にインスタンス化される`Scene`のサブクラス名を指定します。指定しない場合は`com.eje_c.meganekko.Scene`のインスタンスが作成されます。 |