If you want to use custom [[blocks|Block]] you need to override the class _[CustomBlocks](http://bsvogler.github.io/WurfelEngineSDK/com/bombinggames/wurfelengine/core/map/BlockConfig.html)_ and set it [to the maps](http://bsvogler.github.io/WurfelEngineSDK/com/bombinggames/wurfelengine/core/map/Map.html#setBlockConfig-com.bombinggames.wurfelengine.core.map.CustomBlocks-).

```java
CustomBlocks customBlocks = new YourCustomBlocks();
Map.setBlockConfig(customBlocks);
```

Wurfel Engine expects that every block type has a unique id or a different value.


## Outdated Example
```java
@Override
public Block produce(int id, int value, Coordinate coords) {
	Block block;
	switch (id){
		case 70:
			block = Block.createBasicInstance(id); 
			block.setTransparent(true);
			block.setNoSides();
		break;
		case 72:
			block = new AnimatedBlock(id, new int[]{1000,1000},true, true);//animation lighting
			block.setObstacle(true);
		break;
		default:
			Gdx.app.error("CustomBlockFactory", "Block "+id+"not defined.");
			block = Block.createBasicInstance(id);;
		}
		return block;
	}	
}
```

To use this class and register it as your block factory class set it 
```java
public class CustomConfiguration extends Configuration {
	private CustomBlockFactory factory = new CustomBlockFactory();

	@Override
	public BlockFactory getBlockFactoy() {
		return factory;
	}
}
```

Then you can use non-default blocks [[as usual |Block]] via 
```java
Block.getInstance(id)
```