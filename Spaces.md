In computer graphics several coordinate systems are used, called _spaces_. Here the conventions Wurfel Engine uses are presented in sorted order.

# Model Space
Not really used in Wurfel Engine as everything is stored in world/game space.

# Game Space
Or called world space. Internal game coordinates with independent X, Y and Z. Coordinate system origin at game world origin with z at the bottom.

The classes [Point](https://github.com/BSVogler/WurfelEngineSDK/blob/master/core/src/main/java/com/bombinggames/wurfelengine/core/map/Point.java) and [Coordinate](https://github.com/BSVogler/WurfelEngineSDK/blob/master/core/src/main/java/com/bombinggames/wurfelengine/core/map/Coordinate.java) work in this space.

# View Space
Isometric projection of the camera is applied: Gamespace Y and Z are projected on a shared axis Y, and Y is shortened by factor of 0.5. Coordinate system origin at game world origin. Usually in game engines the view space origin is in the origin of the camera. In WE this happens in projection space.

y axis faces up

# Projection Space
Also called clip space.
The view space is transformed to projection space by applying camera specific transformation.
The coordinate origin is moved to the camera center (usually done in view space). The zoom/scaling gets applied here.

y axis faces up

# Screen Space
The stuff on the screen. Coordinate origin bottom left of window.

y axis faces up


For more information on coordinate systems used in computer graphics read [here](https://learnopengl.com/#!Getting-started/Coordinate-Systems).
