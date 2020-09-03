### **Basic Setup:**

To setup PointsCore you need to do the following:
  * Check if PointsCore is enabled on the server
  * Create an instance of Points Core
  * Use that instance
```
PointsCore pointsCore;
//To check if points core is enabled you must include the following statement in your onEnable
public void onEnable() {
  if(Bukkit.getPluginManager().getPlugin("PointsCore") != null) {
    pointsCore = (PointsCore) UpgradeableTools.plugin.getServer().getPluginManager().getPlugin("PointsCore");
  }
}
```

Then before you use pointsCore, you must make sure it's not equal to null.

Adding points to a player with points core:
```
  public boolean addPointsToAPlayer(Material material, Player player, double amount) {
    Tools tool = new VersionUtil().getToolType(material);
    return pointsCore.playerPoints.addPointsToToolType(tool, player, amount);
  }
```
And removing them:
```
  public boolean removePointsFromAPlayer(Material material, Player player, double amount) {
    Tools tool = new VersionUtil().getToolType(material);
    return pointsCore.playerPoints.removePointsToToolType(tool, player, amount);
  }
```

### **Alternate Way to add points:**
Adding points to a certain points class:
```
  public void getSpecificPoints() {

    //To remove any point just replace "armorPoints" with the type of point you want

    pointsCore.playerPoints.armorPoints.removePointsFromPlayer(Player player, Double points);

    //To remove any point just replace "armorPoints" with the type of point you want
    //You can also use the same methods by using a UUID converted to string

    pointsCore.playerPoints.armorPoints.removePointsFromPlayer(Player player, Double points);
  }
```

**Types of Points:**
`armorPoints`,
`axePoints`,
`fishingPoints`,
`hoePoints`,
`meleeWeaponPoints`,
`pickaxePoints`,
`rangedWeaponPoints`,
`shovelPoints`.

### **Adding a Point Multiplier:**

All you have to do is add a player to the multiplier map, to do so you may need 2 pieces of data,
either a Date and a double (for the end-time and the amount to multiply by), or a string representation
of the date such as "7d2h3m5s" and a double.

The hashmap can be accessed through the playerPoints instance as well:
```
//The following line will give the player a 2.0 multiplier for 7 days 2 hours, 3 minutes and 5 seconds
playerPoints.multiplierMap.putIfAbsent(player.getUniqueId(), new CooldownUtil("7d2h3m5s", 2.0));'``

That should be it!