Welcome to the GameDevWeek wiki!

# Used technologies:
* Framework: [LibGDX](https://github.com/libgdx/libgdx/wiki)
* Entity Component System: [Ashley](https://github.com/libgdx/ashley/wiki)
* Logging Framework: [SL4J](http://www.slf4j.org/) with [Logback] (http://logback.qos.ch/)
* XML Parser: [XStream](http://x-stream.github.io/)
* JSON Parser: [Jackson](http://wiki.fasterxml.com/JacksonHome)
* Build System: [Maven](https://maven.apache.org/)

# Maven projects in the Master branch:
* GDW-Parent => A Maven projekt for generic settings like LibGDX Version, etc.
* GDW-Commons => Contains helper classes that are not dependent on LibGDX.
* GDW-Commons-GDX => Contains helper classes that build upon LibGDX.
* GDW-Examples => Contains some example codes for the Commons package.
* GDX-Test => A basic example game project.
* GDX-Tools => A project to put the font and particle editor of LibGDX inside a runnable JAR file.

## Commons
This project contains the following helpers:
* A.I. BehaviourTree [[Examples](https://github.com/Lusito/GameDevWeek/tree/master/gdw-examples/src/main/java/de/hochschuletrier/gdw/examples/ai/behaviourtree)]
* JSON Reading/Writing Helper [[Examples](https://github.com/Lusito/GameDevWeek/tree/master/gdw-examples/src/main/java/de/hochschuletrier/gdw/examples/jackson)]
* Developer Console Framework
* NetCode (TCP/UDP) [[Examples](https://github.com/Lusito/GameDevWeek/tree/master/gdw-examples/src/main/java/de/hochschuletrier/gdw/examples/netcode)], [[Real Game Use](https://github.com/Lusito/GameDevWeek/tree/survival-of-the-fattest/gdx-sotf/src/main/java/de/hochschuletrier/gdw/ss12)]
* Tiled Map Loader (TMX)
* A couple of more small utilities.

## Commons GDX
This project contains the following helpers:

* Helpers to load assets (images, animations, sounds, etc.) [[Examples](https://github.com/Lusito/GameDevWeek/wiki/AssetManagerX)]
* Music and sound manager for easy sound positioning, etc. [[Examples](https://github.com/Lusito/GameDevWeek/wiki/Audio)]
* Several orthogonal cameras
* Developer Console Interface for Scene2D
* Input helper & Hotkey manager
* Menu manager
* Physics helper (Ashley ECS classes, builders, debug renderer, etc.)
* Scene Animator (For fancy credits animations and possibly intro / outro sequences)
    * Loads simple JSON files.
* Settings helper classes [[Examples](https://github.com/Lusito/GameDevWeek/wiki/Settings)]
* State and transition helpers
* Tiled map renderer
* Helpers to load entity and component definitions from a JSON file. 
    * Creates entities and components using supplied factories [[Examples](https://github.com/Lusito/GameDevWeek/wiki/EntityFactory)]
* Several more small utilities and helpers
