To send a message as PointsCore you can use the following class:

```
//To send an error message to a console sender
Message.errorMessage(String message, CommandSender sender);
Message.errorMessage(String message, Player player);

//To send a notification:
Message.notifyMessage(String notification, CommandSender player);
Message.notifyMessage(String notification, Player player);

//Debug message
Message.debugMessage(String debugMessage, DebugIntensity intensity);
```

The debug intensity can have 3 different values: 
`INTENSE`, `LIGHT` and `NONE`, each one of them will execute depending on what the player puts in their config as "DebugIntensity"