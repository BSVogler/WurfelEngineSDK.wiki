## Warning
Making games is hard. A game engine makes development a lot easier. You don't need to think a lot about the rendering, low-level-architecture, etc. but you still need to be able to program on an advanced level. For this engine you need Java.

If you want to understand the engine the article on the [[architecture]] may be helpful.

If you are using NetBeans IDE you can directly skip to this guides: [[Setup in NetBeans]]

## How to develop a game using Wurfel Engine SDK (v1.8)
It is recommended to use an [IDE](https://en.wikipedia.org/wiki/Integrated_development_environment) like Netbeans or IntelliJ IDEA.

1. Download the Wurfel Engine SDK.
2. Programming the engine needs the engine as library include. Therefore either include the _/core/_ folder as a [Maven](https://maven.apache.org) dependency or if you don't want to work with maven (not recommended) include "WurfelEngine.jar" and the libGDX jars as libraries.
3. Most games show some main menu after launch. We also want to add a simple main menu. Therefore your main class should look like this:

    ```java
    public static void main(String[] args) {
        WorkingDirectory.setApplicationName("NameOfYourGame");
        
        BasicMenuItem[] menuItems = new BasicMenuItem[]{
             new BasicMenuItem(0, "Load Map", Controller.class, GameViewWithCamera.class),
             new BasicMenuItem(1, "Map Editor", Controller.class, EditorView.class),
             new BasicMenuItem(2, "Exit")
         };
        
        WE.setMainMenu(new BasicMainMenu(menuItems));
        WE.launch("NameOfYourGame - Made with Wurfel Engine V" + WE.VERSION, args);  
    }
    ```
    This code is similar to the one used in the class `com.bombinggames.wurfelengine.DesktopLauncher`. You can of course use your own main menu.

    If you don't want a main menu the game screen can be set directly after loading. See the next step for an explanation of the view and controller.
    ```java
    WE.addPostLaunchCommands(() -> {
        WE.initAndStartGame(new CustomLoading(), new GameController(), new GameView());
    });
    ```

4. Programm a custom [[Controller]] (game data and logic) and [[View]] (rendering, interface).

    Your Controller must extend `com.bombinggames.wurfelengine.core.Controller` and your view the `com.bombinggames.wurfelengine.core.GameView`

    Extended explanation of this step: [[How to build a custom game]]

5. Optional: Change the engine configuration by modifying [[Cvars|CVar]]
6. Optional: Make your own [[main menu]] by replacing the BasicMainMenu.

## How to use it on Android (experimental)
[[Running the Wurfel Engine on Android]]