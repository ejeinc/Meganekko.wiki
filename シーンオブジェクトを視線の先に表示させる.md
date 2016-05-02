視線カーソルのように視線の先にオブジェクトを表示したい場合は、`Scene.getViewOrientation()`を使ってオブジェクトの位置と回転量を計算します。

```java
SceneObject object;
Vector3f vec = new Vector3f(0, 0, -7); // 適当な奥行き距離
Quaternionf viewOrientation = getScene().getViewOrientation();
viewOrientation.transform(vec);

object.position(vec);
object.rotation(rotation);
```

視線の先に常に追従するような動きをさせたい場合は、`update()`の中で毎フレーム上記処理を行います。

視線のyaw(Y軸を中心とした回転)のみが必要な場合(視線の先は計算するけどYは常に0にしたい場合)

```java
Vector3f vec = new Vector3f(0, 0, -1);
Quaternionf viewOrientation = getScene().getViewOrientation();
viewOrientation.transform(vec);
vec.y = 0;
vec.normalize().mul(7); // 適当な奥行き距離
object.position(vec);

float theta = (float) (Math.atan2(vec.x, vec.z) + Math.PI);
Quaternionf rotation = new Quaternionf().rotationY(theta);
object.rotation(rotation);
```