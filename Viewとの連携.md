XMLシーングラフの中で`<view>`要素を使うことで、res/layout内にあるレイアウトXMLを使って画面をレンダリングすることができます。

```xml
<scene>
    <view
        layout="@layout/activity_main"
        position="0.0 0.0 -5.0" />
</scene>
```

Javaから操作する場合は`ViewSceneObject`を使用します。

```xml
<scene>
    <view
        name="myView"
        layout="@layout/activity_main"
        position="0.0 0.0 -5.0" />
</scene>
```

```java
ViewSceneObject myView = (ViewSceneObject) findObjectByName("myView");
View view = myView.getView();
```

Viewの内容を変更した場合は`updateLayout()`を呼び出してViewのサイズを再計算してください。

```java
ViewSceneObject myView = (ViewSceneObject) findObjectByName("myView");
...
myView.updateLayout();
```