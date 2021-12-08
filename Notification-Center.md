This is a very useful bit of architecture I got from [The Liquid Fire](http://theliquidfire.com/2015/06/15/better-than-events/).  You can read the whole article there to get a detailed view of its implementation, but I'll just put a few notes here on how to use this in our game.

### What is it
The Notification center is a design pattern that allows us to pass data between objects in our Unity scene without tight coupling.  A Unit can, for example, tell the GridController where it is located on the grid without needing a direct reference to it, using notifications.  Our implementation includes an Extensions class that inherits from the base Unity Object, which means that any C# class we have in our scene is able to act as both a listener and a poster of notifications.  This system is all over the place in this project, and drives data exchange in awarding exp, skirmishes between units, between updating unit locations, basically everything.  Understanding it is really important to know what's going on in the code.  Fortunately its not too complicated.

### Posting and Listening
The notification center makes it possible for every class in our game to post notifications and to add listeners that react to a particular notification.  This allows our low level models and components to talk to each other indirectly, which saves us a lot of headaches when it comes to managing a bunch of direct references.  For a class to post a notification, it's really easy -- all you need to write is one line:
```
this.PostNotification("NotificationName", object)
```  
The `NotificationName` is a string that needs to match up exactly with the thing the intended listener is listening for, so typos there are potentially dangerous (more on that later).  The `object` is what really shows off how powerful this system is -- we can add any object we want as an argument, and it gets sent to the listener.  Effectively, we can pass any bit of data to the listener, with no constraints.  This is incredibly useful, but just be careful!  Type errors can trip you up here, and you need to know exactly what posters are posting and that it matches up with what listeners are expecting to recieve.

Listening is a little more complicated.  Usually, Listeners will be Unity Components and inherit from the Monobehaviour class.  This means we can use the built-in `Start` method to set up our listeners when the scene starts so we avoid situations where notifications are posted before the listener has started listening.  Already this presents a design pitfall -- Don't use notifications when loading data for initialization of any kind.  We can't control when exactly Start methods get called, so posting notifications wont work reliably until all the Listeners are set up.

Adding a listener looks like this:
```
this.AddObserver(OnNotification, "NotificationName")
```
the `NotificationName` is the same string as the one we posted before, so that means that these objects will be talking to each other.  When the notification above gets posted, this component will know.  It then responds by calling the method with the name that gets passed as the first parameter, here it's `OnNotification`. The method can be called anything, but I think our convention should be to have it match the name of the notification, or at least be close to it.  We can implement it as follows:
```
public void OnNotification(object sender, object obj)
{
  Debug.Log($"You posted this: {obj}");
} 
```
When the notification is posted, the listener reacts by calling the function above, which prints the object passed as an argument to the console.  Note the two parameters, both generic object types, in the function signature.  These cannot change, and our AddObserver function will complain if the method passed to it in the first argument doesn't have this identical signature.  

### A note on posting generic objects

By making the parameter for the object we're posting with the notification a generic `object` type, it allows us to post objects of any type, as every object in c# inherits from this base object.  However, it does require then that if we want to use a specific object, we need to explicitly cast it to that type when it gets used.  

As an example, say I post a Tile in a notification.
```
this.PostNotification("TILE_INFO", someTile);
```
In our listener, we want to look at this tiles coordinates, so we try this:
```
this.AddObserver(OnTileInfo, "TILE_INFO");

public void OnTileInfo(object sender, object tile)
{
  Debug.Log(tile.x);
}
```
This won't work!  The line ```Debug.Log(tile.x)``` will complain that the type object doesn't have an accessible field called 'x'.  This has an easy fix though, and its handy, as it basically fixes the issue with type safety caused by allowing any object to be posted as part of a notification.

Instead of the above implementation of OnTileInfo, try:
```
public void OnTileInfo(object sender, object tile)
{
  Tile t = tile as Tile;
  //Or: Tile t = (Tile)tile;
  Debug.Log(t.x);
}
```
Both lines, the commented and uncommented ones, do the same thing: they explicilty cast the generic object to the type we want, a Tile.  Because tile is an object of type Tile, the cast will be successful.  If we cast a Tile to the type Round, for example, C# will complain about no such type cast exists.  Thus, we have makeshift type safety.

### NotificationBook
Earlier we mentioned an issue with Notification names being strings.  As we saw above, posters an listeners need to have the exact same string as a notification name, otherwise they will not be looking/saying the right thing and they wont be able to talk to each other.  A typo in a string won't throw an error of any kind, so this is a dangerous situation, as any bugs arising from this will be very quiet.  

However, we have a solution -- the NotificationBook struct!!

The NotificationBook is a static lookup struct we use to document our Notifications and prevent us from making typos when typing Notification names.  Whenever the need arises for a new notification, it should be put into the notification book as a string property with the same name.  Next to the notification, you should also write in a comment the name of the class that listens for the notification, as well as any classes that post the notification.  It's easy to find these by using vscode's reference lookup, but it saves us a bit of time for the notifications with a lot of posters.

For reference, a new notification should look like this:
```
public static string NOTIFICATION_NAME = "NOTIFICATION_NAME" // listener: NotificationListener, poster: NotificationPosterA, NotificationPosterB
```

Keep the notifications grouped in the relevant region, creating a new one whenever necessary.  Keep the regions alphabetized and the notifications alphabetized within each region.
 