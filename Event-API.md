Events are pushed to the event bus whenever something occurs in the game. They contain information about the event, as well  
as `cancelled` and `timestamp` fields.  

## Listening to events
First, you need to create a class that extends `EventProcessor`:  
```java
package foo.bar;

import me.benjozork.onyx.event.EventProcessor;

public class MyEventListener extends EventProcessor {

}
```

Then, add methods that simply take the desired event as a parameter. You can use multiple parameters in one method as well.  
The methods can have any name.  
```java
...

public void myEventMethod(EntityDeathEvent e) {
    // Do stuff here
}

...
```

We then need to subscribe our listener to the event bus:  
```java
EventHandler.subscribe(new MyEventListener());
```

## Pushing events
Pushing events is simple.  
```java
EntityDeathEvent myEvent = new EntityDeathEvent();
myEvent.entity = /* any entity */;
myEvent.cause = DeathCause.KILLED;
EventHandler.pushEvent(myEvent);
```