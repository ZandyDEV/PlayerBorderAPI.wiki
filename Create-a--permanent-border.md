# Create a permanent border for a player

Method:
```java
PlayerBorderAPI.getInstance().setBorder(Player player, BorderColor borderColor, int borderSize, int borderX, int borderZ);
```

Example:
```java
Location location = player.getLocation();
PlayerBorderAPI.getInstance().setBorder(player, BorderColor.RED, 15, location.getBlockX(), location.getBlockY());
```