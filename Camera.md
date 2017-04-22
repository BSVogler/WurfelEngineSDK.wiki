A camera with an orthographic projection is indefinite far away. To change the "distance" the scaling can be used. If the scaling exceed the borders of the current [[RenderChunks|RenderChunk]] a black border is visible.

The solution is by using more blocks per chunk. 

To change the dimensions of a chunk change the map [[CVars|CVar]]
* chunkBlocksX
* chunkBlocksY
* chunkBlocksZ

To change the dimensions of a block the source file for the class com.bombinggames.wurfelengine.core.map.rendering.RenderCell must be edited.