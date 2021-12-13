First, you will need to add the [PlayerBorderAPI.jar](https://github.com/ZandyDEV/PlayerBorderAPI/releases/tag/Stable) into your project Libraries:
![](https://imgur.com/i6bvJTb.png)
![](https://imgur.com/6AoI3Jm.png)
![](https://imgur.com/SC4ZFNF.png)
![](https://imgur.com/po5NCtQ.png)
![](https://imgur.com/QGpvMAv.png)

Second, you will have to remove all borders when the plugin is disabling:
``` java
    @Override
    public void onDisable() {
        PlayerBorderAPI.getInstance().removeBorders();
    }
```

Now you've added and hooked your library into your plugin!
Creating a border:
  - [Permanently]()
  - [Temporary]()