In computer graphics several coordinate systems are used, called spaces. Here the conventions Wurfel Engine uses are presented in sorted order.

# Model Space
Not really used in Wurfel Engine

# Game Space
Internal game coordinates with independent X, Y and Z. Coordinate system origin at game world origin.

y axis faces down

The classes [Point](https://github.com/BSVogler/WurfelEngineSDK/blob/master/core/src/main/java/com/bombinggames/wurfelengine/core/map/Point.java) and [Coordinate](https://github.com/BSVogler/WurfelEngineSDK/blob/master/core/src/main/java/com/bombinggames/wurfelengine/core/map/Coordinate.java) work in this space.

# View Space
Isometric projection of the camera is applied: Y and Z are projected on a shared axis Y and Y is shortened by factor of 0.5. Coordinate system origin at game world origin. Usually in game engines the view space lays in the origin of the camera. In WE this happens in projection space.

y axis faces up

# Projection Space
When camera is applied. Zoom/scaling gets applied. Coordinate origin is at camera center.

y axis faces up

# Screen Space
The stuff on the screen. Coordinate origin bottom left of window.

y axis faces up