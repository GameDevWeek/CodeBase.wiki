NetCode is a huge topic, and much more than I can cover here right now.
* If you have not worked with Network Code before, this is probably not for you.
* This will give you an overview of the code used in the CodeBase.

# Before you write any code
Never let anyone outside of the NetCode Team work on NetCode. Keep things separate. Let them use [[Events]] and listen for them.

# Examples
First of all, take a look at the [NetCode Examples](https://github.com/GameDevWeek/CodeBase/tree/master/gdw-examples/src/main/java/de/hochschuletrier/gdw/examples/netcode)

# Short description
The most important parts:
* **Datagram**: This is a packet send over the network, containing everything needed to execute code on the other side.
* **DatagramFactory**: Used to identify Datagrams and recreate them automatically.
* **NetServerSimple**: Wraps code together to easily create a server
  * **NetServerSimple.Listener**: Callback interface
* **NetClientSimple**: Wraps code together to easily create a client
  * **NetClientSimple.Listener**: Callback interface
* **Reliable vs Unreliable**:
  * **TCP** is used to send reliable packets, which arrive in order.
  * **UDP** is used for unreliable packets, which may arrive out of order or not at all.

Everything else is not required. You can dig into the netcode to understand it if needed.

# Detailed description
## Datagram
One class per network packet.
Take a look at this [example](https://github.com/GameDevWeek/CodeBase/blob/master/gdw-examples/src/main/java/de/hochschuletrier/gdw/examples/netcode/game/datagrams/PlayerDatagram.java).

The public static create() method is just a helper and is optional. Create these as needed.

Create private (or protected) attributes which contain your RAW data without any references to running code. I.e. do not store Entities directly, instead store their id.
Create getters for them (avoid setters!).

Then there are overridable methods:
* **getMessageType**(): Return NORMAL if you need to write data, and NONE if you just want a Datagram as sort of event without data
* **writeToMessage**(): Called before sending the Datagram to the receiver.
* **readFromMessage**(): Called after receiving a Datagram from the sender, but before it is handled by your listeners (see further below).
* **reset**(): Called when the Datagram gets recycled. Set all attributes back to their default values.

A real-world example: [link](https://github.com/GameDevWeek/GDW-2015-SS-B/blob/master/gdx-minigames/src/main/java/de/hochschuletrier/gdw/ss15/datagrams/AnimationStateChangeDatagram.java)

## DatagramFactory
This is probably the easiest class of all. Just copy the [example](https://github.com/GameDevWeek/CodeBase/blob/master/gdw-examples/src/main/java/de/hochschuletrier/gdw/examples/netcode/game/datagrams/DatagramFactory.java) and supply all Datagram classes to the `NetDatagramPool` constructor.

It will be used to create and recycle datagrams and you only need one class in your game.

## NetServerSimple
Todo...

### NetServerSimple.Listener
Todo...

## NetClientSimple
Todo...

### NetClientSimple.Listener
Todo...

## Reliable vs Unreliable
Todo...


