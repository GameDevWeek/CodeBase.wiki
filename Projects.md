
# Maven projects in the Master branch:
* GDW-Parent => A Maven projekt for generic settings like LibGDX Version, etc.
* GDW-Commons => Contains helper classes that are not dependent on LibGDX.
* GDW-Commons-GDX => Contains helper classes that build upon LibGDX.
* GDW-Examples => Contains some example codes for the Commons package.
* GDX-Test => A basic example game project.
* GDX-Tools => A project to put the font and particle editor of LibGDX inside a runnable JAR file.

## Commons
This project contains the following helpers:
* A.I. BehaviourTree [ [Examples](https://github.com/GameDevWeek/CodeBase/tree/master/gdw-examples/src/main/java/de/hochschuletrier/gdw/examples/ai/behaviourtree) ]
* JSON Reading/Writing Helper [ [Examples](https://github.com/GameDevWeek/CodeBase/tree/master/gdw-examples/src/main/java/de/hochschuletrier/gdw/examples/jackson) ]
* Developer Console Framework
* NetCode (TCP/UDP) [ [Examples](https://github.com/GameDevWeek/CodeBase/tree/master/gdw-examples/src/main/java/de/hochschuletrier/gdw/examples/netcode), [Real Game Use](https://github.com/GameDevWeek/GDW-2012-SS/tree/master/gdx-sotf/src/main/java/de/hochschuletrier/gdw/ss12) ]
* Tiled Map Loader (TMX) [ [[Examples|Tiled]] ]
* A couple of more small utilities.

## Commons GDX
This project contains the following helpers:

* Helpers to load assets (images, animations, sounds, etc.) [ [[Examples|AssetManagerX]] ]
* Music and sound manager for easy sound positioning, etc. [ [[Examples|Audio]] ]
* Several orthogonal cameras [ [[Examples|Cameras]] ]
* Developer Console Interface for Scene2D [ [[Examples|Developer Console]] ]
* Input helper & Hotkey manager [ [[Examples|Hotkeys]] ]
* Menu manager [ [[Examples|Menu]] ]
* Physics helper (Ashley ECS classes, builders, debug renderer, etc.) [ [[Examples|Physix Helpers]] ]
* Scene Animator [ [[Examples|SceneAnimator]] ]
    * For fancy credits animations and possibly intro / outro sequences
    * Loads simple JSON files.
* Settings helper classes [ [[Examples|Settings]] ]
* State and transition helpers [ [[Examples|States]] ]
* Tiled map renderer [ [[Examples|Tiled]] ]
* Helpers to load entity and component definitions from a JSON file. [ [[Examples|EntityFactory]] ]
    * Creates entities and components using supplied factories
* Several more small utilities and helpers