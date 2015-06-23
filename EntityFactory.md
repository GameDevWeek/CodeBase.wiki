A big problem with so many different people trying to create game content is separation.
Usually we had a huge MapLoader class where everybody was contributing to. This was a huge bottleneck and caused lots of problems.

The following helper classes where created to solve this in a generic way.

# The concept of this idea
The idea is to have json file that contains all information needed to create entities using a string identifier.
This file will be parsed and when an entity is created, that information will be used to call factories to create the entities and components required.

## The JSON file
The JSON is a simple map from key to object:

    {
        "cookie": {
            "meta": {
                "frequency": 5
            },
            "components": {
                "Position": {},
                "Eatable" : {
                    "energy": 10,
                    "sound": "eatable_generic"
                },
                "RenderTexture": {
                    "image": "eatable_cookie"
                },
                "PhysixBody": { "type": "item", "scale": 18 }
            }
        },
        "muffin": {
    ...
        }
    }

As you can see, each entity definition object has two members:
* meta
    * This is a map from key to (int, float, boolean or string)
    * Use it to store information about the entity that does not belong to any component, like spawn-frequency.
* components
    * This is a map from key to object, where object can contain exactly the same values as meta.
    * Each component to be added can define its construction parameters here.
    * If a component does not need parameters, the object still needs to exist.