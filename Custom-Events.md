### **To use a custom event:**

To use a custom event, it's very easy, you would listen to it the same way you would listen to a regular spigot event. This means you must implement the Listener class. And add an @EventHandler tag before the event. Here is an example:

```
public class PlayerDamageByEntityListener implements Listener {
  @EventHandler
  public void blockBreak(PlayerDamageByEntityEvent event) {
    //Execute the required code here
  }  
}
```

### **The Available Events:**

This event checks if a player has taken damage by an Entity:

`PlayerDamageByEntityEvent` - Contains the value of Tools (tool-Type), the Entity that dealt the damage, and the Player in question

This event checks if the player damaged an Entity:

`PlayerDamageEntityEvent` - Contains the value of Tools (tool-Type), the Entity that dealt the damage, and the Player in question

This event checks if a player catches a Fish:

`PlayerFishingEvent` - Contains the value of Tools (tool-Type), the Material that was fished (e.g COD, TROPICAL_FISH), and the Player in question

This event is triggered when a player hoes a Block:

`PlayerHoeBlockEvent` - Contains the value of Tools (tool-Type), the Material that was hoed (e.g DIRT, COARSE_DIRT), and the Player in question

This event is triggered when points are added to a player:

`PointsAddedEvent` - Contains the UUID of the player and the amount of points added

This event is triggered when points are removed from a player:

`PointsRemovedEvent` - Contains the UUID of the player and the amount of points added