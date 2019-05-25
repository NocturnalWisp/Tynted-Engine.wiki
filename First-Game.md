# Getting Started
So, hopefully you have a good grasp upon the way the Game and Scenes work. As a first project, we will be building upon it over time. Only start on this after you have completed the [setup](https://github.com/NocturnalWisp/Tynted-Engine/wiki/Setting-Up) tutorial.

## Creating the Game Class
This is fairly easy. Just start off by creating a new class that inherits from game.
```csharp
include Tynted;

public class YourGameName : Game
{
    public YourGameName(GameOptions options) : base(options) { }

}
```

## Overridables
Now you can override the three main functions.
```csharp
include Tynted;
include Tynted.SFML.Graphics;

public class YourGameName : Game
{
    public YourGameName(GameOptions options) : base(options) { }

    public override void Initialize()
    {
        
    }

    public override void Update(GameTime gameTime)
    {
        
    }

    public override void Draw(RenderWindow renderWindow)
    {
        
    }
}
```