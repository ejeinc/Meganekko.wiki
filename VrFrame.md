`FrameListener.onEvent`の引数に渡されるVrFrameオブジェクトからはアニメーション等を実装するのに必要な情報が取得できます。

## 時間取得

VRシーンで「今」のタイミングを取得するには`getPredictedDisplayTimeInSeconds`を使用します。メソッドの名前からもわかるとおり、実際に表示されるであろう時間を予測して取得するので、`System.currentTimeMillis()`等を使うよりも**レンダリング結果的に**より正確な時間となります。

直前フレームからの差分時間を取得するには`getDeltaSeconds`を使用します。

## ボタン状態取得

タッチパッドやジョイパッドの入力は簡易的にはMeganekkoActivityへのコールバックとして受け取れますが、より詳細な処理を実装したい場合に`getButtonState`,`getButtonPressed`,`getButtonReleased`のメソッドを使います。これらのメソッドで取得されるのは各ボタンのON/OFFの状態が各ビットに設定されたint型の整数です。このままでは使いづらいので、`JoyButton.contains`メソッドを使って処理すると良いです。

```java
onEvent(VrFrame vrFrame) {
   if (JoyButton.contains(vrFrame.getButtonState(), JoyButton.BUTTON_TOUCH)) {
     // Do something on user is tou
   }
}
```