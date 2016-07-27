Events, also known as Signals in other libraries, are a way of communicating things between systems without these systems having to know about each other. It's basically a listener pattern.

This is a basic template:
```java
package de.hochschuletrier.gdw.ws1516.events;

import com.badlogic.gdx.utils.SnapshotArray;

public class TestEvent { //TODO: change class name (Naming convention: <Name>Event)

    public static interface Listener {

        //TODO: change method name: (Naming convention: on<ClassName>
        void onTestEvent(String message); //TODO: change parameters as needed
    }

    private static final SnapshotArray<Listener> listeners = new SnapshotArray<Listener>();

    public static void emit(String message) { //TODO:  change parameters
        Object[] items = listeners.begin();
        for (int i = 0, n = listeners.size; i < n; i++) {
            ((Listener) items[i]).onTestEvent(message); //TODO: change method name and parameters
        }
        listeners.end();
    }

    public static void register(Listener listener) {
        listeners.add(listener);
    }

    public static void unregister(Listener listener) {
        listeners.removeValue(listener, true);
    }

    public static void unregisterAll() {
        listeners.clear();
    }

}
```

Create one of these classes per event. 
The parts that you need to change are marked with comments. the rest stays as it is.
After creating such a class, you can emit an event like this:
```java
TestEvent.emit("message");
```
And of course, you can add and remove listeners using ```TestEvent.register/unregister```