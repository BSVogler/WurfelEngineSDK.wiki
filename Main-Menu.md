## How to use your own main menu.

The BasicMainMenu is just very basic and looks not good. Sooner or later you should use your own main menu.
Programm your own [[main menu]] (start by extending from [AbstractMainMenu.html](http://wurfelengine.net/javadoc/com/bombinggames/wurfelengine/core/AbstractMainMenu.html)) and pass it to the engine like this:
```java
public static void main(String[] args) {
    WE.setMainMenu(new CustomMainMenuScreen());
    WE.launch("NameOfYourGame - Made with WE V" + WE.VERSION, args);  
}
```

To start the game from your own main menu call [WE.initAndStartGame](http://bsvogler.github.io/WurfelEngineSDK/com/bombinggames/wurfelengine/WE.html#initAndStartGame-com.bombinggames.wurfelengine.core.Controller-com.bombinggames.wurfelengine.core.GameView-com.bombinggames.wurfelengine.core.loading.LoadingScreen-):
```java
WE.initAndStartGame(new CustomLoadingScreen(), new CustomGameController(), new CustomGameView());
```
This will show the loading screen until every resource is loaded and then uses the controller for data management and the view for rendering.

You also should add your custom files to the queue with
```java
WE.getAssetManager().load(String fileName, Class<T> type)
```