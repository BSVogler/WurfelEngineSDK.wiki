This guides were made using Netbeans 8.

## Game Developers only
**If you just want to make games and don't want to change the Engine for your needs choose this guide.**

1. Create New Project -> Java -> Java Application
2. Choose own name and location
3. In the project overview right click on Libraries.
4. Add WurfelEngine.jar and the libGDX .jar files. They should be:
    * gdx-controllers-desktop-natives.jar
    * gdx-controllers-desktop.jar
    * gdx-controllers.jar
    * gdx-backend-lwjgl-natives.jar
    * gdx-backend-lwjgl.jar
    * gdx-natives.jar
    * gdx.jar

## Game Developers + Engine Developers
**If you want to improve the engine or tailor it for your needs choose this guide.**

The following guide creates two separate projects. One is for the engine and one is for the game.
For bigger projects I recommend using only one project.
### Setup Wurfel Engine
1. Create New Project -> Java -> Java Application
2. Choose own name and location
3. Right click on the new project -> Properties.
4. Remove old source folder.
5. "Add Folder…" then choose `<WE source directory>/src`.
6. In the project overview: Right click on "Libraries" folder and add the libGDX files.
They should be:
    * gdx-controllers-desktop-natives.jar
    * gdx-controllers-desktop.jar
    * gdx-controllers.jar
    * gdx-backend-lwjgl-natives.jar
    * gdx-backend-lwjgl.jar
    * gdx-natives.jar
    * gdx.jar

### Setup your game
1. Create new project.
2. Right click on the Libraries folder -> "Add Project…", add the Wurfel Engine project you just created.
3. Again add the need jar files.