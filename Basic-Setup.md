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