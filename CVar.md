Cvars are used for configuration of the engine and storing permanent information.

The cvars are separated in three layers:

1. Engine Layer : Dependent on the loaded game
2. Map Layer: Dependent on the loaded map
3. Save Layer: Dependent on the loaded save

Depending of the layer the cvars are saved in the [[working directory]] folder, the map folder or the save folder. The default suffix is _.wecvars_.

To access the cvars from code use
```java
WE.getCVars()
```
[Javadoc](http://bsvogler.github.io/WurfelEngineSDK/com/bombinggames/wurfelengine/WE.html#getCVars--) 

During runtime cvars can be read and set via the [[Console]]. You can use TAB to use the autocompletion feature. It is possible to [register cvars](http://bsvogler.github.io/WurfelEngineSDK/com/bombinggames/wurfelengine/core/cvar/AbstractCVarSystem.html#register-com.bombinggames.wurfelengine.core.cvar.CVar-java.lang.String-) in custom games.

# List of cvars
This is a list of selected cvars. 
For a full list look at the source code of the following files.
* _[com.bombinggames.wurfelengine.core.cvar.CVarSystemRoot](https://github.com/BSVogler/WurfelEngineSDK/blob/master/core/src/main/java/com/bombinggames/wurfelengine/core/cvar/CVarSystemRoot.java)_
* _[com.bombinggames.wurfelengine.core.cvar.CVarSystemMap](https://github.com/BSVogler/WurfelEngineSDK/blob/master/core/src/main/java/com/bombinggames/wurfelengine/core/cvar/CVarSystemMap.java)_
* _[com.bombinggames.wurfelengine.core.cvar.CVarSystemSave](https://github.com/BSVogler/WurfelEngineSDK/blob/master/core/src/main/java/com/bombinggames/wurfelengine/core/cvar/CVarSystemSave.java)_

## development
* **devmode** `<boolean>` activates some debugging tools
* **DevDebugRendering** `<boolean>` draw debug information like chunk outlines
* **showMiniMapChunk** `<boolean>`

## rendering
* **lenormalmaprendering** `<boolean>` set the use of normal maps (le is a reference to the [[light engine]])
* **clearBeforeRendering** `<boolean>` clear the screen before a redraw
* **MaxSprites** `<int>`
* **ambientOcclusion** `<float>` strength of the ambient occlusion. 0 is strong.
* **depthSorter** `<int>` select a [[depth sorting]] algorithm
* **depthbuffer** `<int>` 0 no depth buffer, 1 usual depth buffer, 2 depth peeling with two layers

## Physics
* **friction** `<float>` value is used for physics
* **timespeed** `<float>` can be used to fasten or slow down the physics
* **gravity** `<float>` the acceleration of the ground.

## Engine
* **music** `<float>` loudness between 0 and 1
* **sound** `<float>` loudness between 0 and 1
* **soundDecay** `<float>` how fast is the sound decaying based on distance
* **CameraLeapRadius** `<int>`
* **undohistorySize** `<int>` amount of steps in the undo history
* **MaxDelta** `<float>` maximum delta value. limiting is useful when pausing the game
* **limitfps** `<int>`
* **numFramesAverageDelta** `<int>` the amount of frames which are used to averaging the delta time. No averaging with 1.
* **mapMaxMemoryUseBytes** `<int>` 
* **mapIndexSpaceSize** `<int>` 
* **lastConsoleCommand** `<String>` 
* **loadedMap** `<String>` name

### Map Specific CVars
* **chunkBlocksX** `<int>`
* **chunkBlocksY** `<int>`
* **chunkBlocksZ** `<int>`