This article is an abridgement of [my bachelor thesis (German)](http://benediktsvogler.com/downloads/Effizientes%20Rendering%20einer%20isometrischen%20Blockwelt.pdf). Sorting the sprites is non-trivial task with 3 dimensions.
I recommend topological sort or dual depth peeling depending on the hardware or your game.
CPU and gnu based algorithms can be combined but this is not recommended as this used more resources without an improvement of the image.


## CPU based
The cpu based algorithms use the [painter's algorithm](https://en.wikipedia.org/wiki/Painter%27s_algorithm).
Set the used algorithm with [[cvar]] _depthsorter_ `<int>`.

0. no sort
1. Topological Sort
2. Sort by Depth value

## GPU based
Set with [[cvar]] _depthbuffer_ `<int>`.

0. no depth buffer
1. Depth Buffer
2. Depth Peeling (currently only two layers work)

The result of the depth peeling can be improved by uploading a depth map to the GPU. This extension is not yet implemented in the engine. For speed improvement the content of the spritebatch is used twice. If the sprite batch is flushed during the frame only the last part will be rendered. Deactive this speed improvement or use another algorithm.