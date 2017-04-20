Events are pushed to the event bus whenever something occurs in the game. They contain information about the event, as well as `cancelled` and `timestamp` fields.  

## Listening to events
First, you need to create a class that implements `EventListener`:  
```java
package foo.bar;

import me.benjozork.onyx.event.EventListener;

public class MyEventListener implements EventListener {

}
```

Then, add methods that simply take the desired event as a parameter. They will be called anytime the event takes place.  
The methods can have any name. WARNING: Do not put multiple parameters in the method, or the method won't register correctly.
```java
...

public void myEventMethod(EntityDeathEvent e) {
    // Do stuff here
}

...
```

You then need to subscribe your listener to the event bus in the init code:  
```java
EventManager.subscribe(new MyEventListener());
```

## Pushing events
Pushing events is simple.  
```java
EntityDeathEvent myEvent = new EntityDeathEvent();
myEvent.entity = /* any entity */;
myEvent.cause = DeathCause.KILLED;
EventManager.pushEvent(myEvent);
```

## Custom events
Creating custom events is also extremely simple.
```java
package foo.bar;

import me.benjozork.onyx.event.Event;

public class MyEvent extends Event {
    // Custom fields
}   
```