# Usage
Both the Game and Scene classes are utilized to organize the game into its various components. The game differs in that it controls the whole game, each scene control "mini" games.

# [Game](https://github.com/NocturnalWisp/Tynted-Engine/wiki/Game-Class)
The game class has 4 main functions that you will utilize. 

### Run
The run function is used only once in a program. Often placed in the Program.cs file, this function initializes each of the games initial functions, and starts the main loop that will run until the game is closed. The main feature of the game is the RenderWindow from the SFML library. All draw functions, and various other things are built off of the SFML window.

### Initialize
The initialize function enables you to run setup for your game. If you need to reset the game, often just calling the initialize should be enough. This is where you create each of the scene, entities, systems, and components.

This function also initializes the input and various other ECSManager functions that require it.

### Update
This overridable function is processed each time the loop is iterated over. It happens before the draw, and loops until the game stops. The update function also updates all of the scenes that have been created. It accepts one perimeter being of type [GameTime](https://github.com/NocturnalWisp/Tynted-Engine/wiki/Util-Functions). Game time will help you track the time between frames (elapsedTime.) It will also help with the total game time since starting (totalTime.) 

Utilize it when you need to run certain functions ever frame, but it honestly doesn't need to be used with the ECS pattern utilizing [systems](https://github.com/NocturnalWisp/Tynted-Engine/wiki/System-Class).

### Draw
The draw function, like the update function, is often unimportant unless for quick testing purposes. It takes in one perimeter, the RenderWindow. This allows for drawing directly to the window. It handles drawing scenes and other various drawing methods across the engine.

## Suggestions
You should only be utilizing the game class to initialize all the various scenes, entities, systems, and components. Any of the other functions should be used across those various groupings.

I highly recommend running the game this way, as it is this quickest and easiest to setup:
```csharp
using (YourGameClass game = new YourGameClass(GameOptions.Default))
{
    game.Run();
}
```