# Getting Started
Alright, so having created the game in the first scene, systems happen to be relatively quick and similar to implement. The idea of systems is to control an aspect of the game, whether that be to render some sprites, or to apply physics to physics bodies. Either way, systems are fairly important to the **logic** of your game.

## Setting Up a System
First you need to create your own custom class inheriting from [System](https://github.com/NocturnalWisp/Tynted-Engine/wiki/System-Class). This shell will be where you place all of your logic. I am going to create a "moving object" system which will move objects 😛 
```csharp
public class MovingObjectSystem : System
{
	
}
```

## Overrides
Now we can implement the overrides. (Same as the game class with two extra.)
```csharp
public class MovingObjectSystem : System
    public override void Initialize()
    {
	
    }

    public override void Update(GameTime gameTime)
    {
        
    }

    public override void Draw(RenderWindow renderWindow)
    {
        
    }
```