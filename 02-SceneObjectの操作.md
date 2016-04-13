SceneObjectの位置・拡大率・回転はそれぞれ`position`,`scale`,`rotation`メソッドで変更することができます。

```java
SceneObject obj;
obj.position(new Vector3f(0, 2, -6));
obj.scale(new Vector3f(0.5f, 0.75f, 1));
obj.rotation(new Quaternionf().rotate((float) Math.PI,0,0)); // X軸を中心に180度(PIラジアン)回転
```

また、現在の値は引数のないバージョンの各メソッドで取得できます。

```java
SceneObject obj;
Vector3f pos = obj.position();
Vector3f scale = obj.scale();
Quaternionf rotation = obj.rotation();
```

## アニメーション

`SceneObject.animate`メソッドを使うと簡単にオブジェクトのアニメーションが実装できます。`moveTo`,`scaleTo`,`rotateTo`の各メソッドでアニメーションした後の値を指定して、最後に`start`を呼び出すことでアニメーションが行われます。現在の値からの相対値で指定するための`moveBy`,`scaleBy`,`rotateBy`メソッドもあります。

`duration`を使ってアニメーション時間を指定できます。また、`interpolator`を使って時間経過によって値がどのように変化するかを指定できます。

```java
MeganekkoApp app;
SceneObject obj;

// (0, 5, -5)の位置に移動する
obj.animate()
    .moveTo(new Vector3f(0, 5, -5))
    .start(app);

// 1秒(1000ms)で(2,1,1)の拡大率にする
obj.animate()
    .scaleTo(new Vector3f(2, 1, 1))
    .duration(1000)
    .start(app);

// (現在の姿勢から)X軸を中心に180度(PIラジアン)回転する
obj.animate()
    .rotateBy((float)Math.PI, 0, 0)
    .interpolator(new BounceInterpolator())
    .start(app);
```

複数のアニメーションを一度に実行したり、順番に実行することもできます。複数のアニメーションを指定した場合、デフォルトでは同時に実行されます。

```java
obj.animate()
    .moveTo(new Vector3f(0, 5, -5))
    .scaleTo(new Vector3f(1, 0.5f, 1))
    .start(app);
```

順番に実行する場合は`sequential(true)`を呼び出します。

```java
obj.animate()
    .sequential(true)
    .moveTo(new Vector3f(0, 5, -5))
    .scaleTo(new Vector3f(1, 0.5f, 1))
    .start(app);
```

アニメーション終了後に処理を実行したい場合は`onEnd`にコールバックの`Runnable`インスタンスを指定します。

```java
obj.animate()
    .moveBy(new Vector3f(0, 5, -5))
    .scaleBy(new Vector3f(1, 0.5f, 1))
    .onEnd(new Runnable() {
        public void run() {
            obj.animate()
                .moveTo(new Vector3f(0, 0, -5))
                .scaleTo(new Vector3f(1, 1, 1))
                .start(app);
        }
    })
    .start(app);
```

ラムダ式で書くともう少しシンプルになります。(要[Retrolambda](https://github.com/orfjackal/retrolambda))

```java
obj.animate()
    .moveBy(new Vector3f(0, 5, -5))
    .scaleBy(new Vector3f(1, 0.5f, 1))
    .onEnd(() -> {
        obj.animate()
            .moveTo(new Vector3f(0, 0, -5))
            .scaleTo(new Vector3f(1, 1, 1))
            .start(app);
    })
    .start(app);
```
