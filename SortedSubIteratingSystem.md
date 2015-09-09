If you have to iterate over sorted entities in a big system with different subtasks you might want to consider implementing sub systems to divide the work and keep your code readable and maintainable. The [SortedSubIteratingSystem](https://github.com/GameDevWeek/CodeBase/blob/master/gdw-commons-gdx/src/main/java/de/hochschuletrier/gdw/commons/gdx/ashley/SortedSubIteratingSystem.java) will make your life easier by providing the required infrastructure.
# How to use it
Let’s say we want to create a RenderSystem in a 2D sidescroller.

To support multiple layers (background, foreground…) we create a LayerComponent:
```java
public class LayerComponent extends Component implements Pool.Poolable {
    public int layer = 0;

    @Override
    public void reset() {
        layer = 0;
    }
}
```
To render our entities in the correct order we use this component in our [comparator](https://docs.oracle.com/javase/tutorial/collections/interfaces/order.html):
```java
private static final class RenderComparator implements Comparator<Entity> {
    @Override
    public int compare(Entity e1, Entity e2) {
        LayerComponent l1 = ComponentMappers.layer.get(e1);
        LayerComponent l2 = ComponentMappers.layer.get(e2);
             
        return l1.layer - l2.layer;
    }
 }
```
Our RenderSystem has multiple sub systems like TextureRenderer, ParticleRenderer and LightRenderer. All of them extend from an abstract class: The SubSystem:
```java
public static abstract class SubSystem {
    private final Family family;

    public SubSystem(Family family) {
        this.family = family;
    }

    public abstract void processEntity(Entity entity, float deltaTime);
}
```
The [entity family]( https://github.com/libgdx/ashley/wiki/How-to-use-Ashley#entity-families) is used here to determine the sub system which is responsible to process the entity of that family.
So the TextureRender could look like this:
```java
public class TextureRenderer extends SortedSubIteratingSystem.SubSystem {
    public TextureRenderer() {
        super(Family.all(TextureComponent.class).get());
    }

    @Override
    public void processEntity(Entity entity, float deltaTime) {
        render(entity);
    }
}
```
And finally in the RenderSystem we have to add our sub systems (renderer classes) and let them do the magic in the update function:
```java
public class RenderSystem extends SortedSubIteratingSystem {

    private final static RenderComparator renderComparator = new RenderComparator();

    public RenderSystem(int priority) {
        super(Family.all(PositionComponent.class, LayerComponent.class).get(), 
              renderComparator, priority);

        addSubSystem(new TextureRenderer());
        addSubSystem(new ParticleRenderer());
        addSubSystem(new LightRenderer());
    }

    @Override
    public void update (float deltaTime) {
        super.update(deltaTime); // SubSystems will take care of things
    }
}
```

The family of the SortedSubIteratingSystem imposes a restriction on all of its SubSystems to only allow entities of that family. In this case the RenderSystem only accepts entities which have a PositionComponent and a LayerComponent.