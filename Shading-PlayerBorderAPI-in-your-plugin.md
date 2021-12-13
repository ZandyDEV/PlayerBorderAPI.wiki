First, you will need to add the [PlayerBorderAPI.jar](https://github.com/ZandyDEV/PlayerBorderAPI/releases/tag/Stable) into your project Libraries:

![](https://imgur.com/i6bvJTb.png)
![](https://imgur.com/6AoI3Jm.png)
![](https://imgur.com/SC4ZFNF.png)
![](https://imgur.com/po5NCtQ.png)
![](https://imgur.com/QGpvMAv.png)
![](https://imgur.com/hSFKfPH.png)
![](https://imgur.com/SCVbAlW.png)
![](https://imgur.com/YrKT8nm.png)

Second, you will need to set the java plugin instance:
```java
@Override
public void onEnable() {
    PlayerBorderAPI.getInstance().setJavaPlugin(this);
}
```

Third, you will have to remove all borders when the plugin is disabling:
```java
@Override
public void onDisable() {
    PlayerBorderAPI.getInstance().removeBorders();
}
```

Now you've added and hooked your library into your plugin! Creating a border:
  - [Permanently]()
  - [Temporary]()