# Usage
The game class is the main working function of the program. This is what runs everything.


### Constructor
**Summary**
Creates an instance of the game class with the provided game options.

**Implementation**
```csharp
Game(GameOptions options)
```

**Vars**
* [options](https://github.com/NocturnalWisp/Tynted-Engine/wiki/GameOptions-Struct) - a struct representation of the options that control the setup and inner workings of the game.


### Run
**Summary**  
Begins initializing and running the main game loop.

**Implementation**
```csharp
Run()
```


### Quit
**Summary**  
Closes the game and stops running the main game loop.

**Implementation**
```csharp
Quit()
```


### Initialize (overridable)
**Summary**
This is called when initializing the game.

**Implementation**
```csharp
override Initialize()
```


### Update (overridable)
**Summary**
This is called each loop the game updates.

**Implementation**
```csharp
override Update(GameTime gameTime)
```

**Vars**
* [gameTime](https://github.com/NocturnalWisp/Tynted-Engine/wiki/GameTime-Struct) - The time represented struct.


### Draw (overridable)
**Summary**
This is called each time the game begins drawing.

**Implementation**
```csharp
override Draw(RenderWindow renderWindow)
```

**Vars**
* renderWindow - The SFML associated window to run draw calls upon.