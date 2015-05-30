An entity is an object which is not bound to the grid.

Entities must derive from _AbstractEntity_.

They can be spawned to the map with the method `spawn(Point point)`

### Example
```java
Enemy enemy = (Enemy) new Enemy(). spawn( new Coordinate( Controller.getMap(), 5,5,5).getPoint() );
```

## Reserved entities (v1.2)
Entities with an id <10 are reserved by the engine.

Here is a list of the entities currently used by the engine.

0. invisible stuff
1. not in use
2. not in use
3. not in use
4. not in use
5. not in use
6. not in use
7. not in use
8. not in use
9. not in use
10. not in use

## Registering entities
You can register entities in order to spawn them in the editor.
`AbstractEntity.registerEntity(String name, Class<? extends AbstractEntity> entityClass)`;