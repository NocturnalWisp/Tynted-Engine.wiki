# Getting Started
You may think that components should go before systems, but not so much. Despite Systems using components, components are just data. You don't need them until you need new raw variables to "attribute" to an entity. Creating a component shell is just about as easy as creating a game or system. For the sake of this example we will be creating a "Health Component." So here we go.

## Creating the Component class
Starting of yet again with a simple shell is probably the best way of doing this.
```csharp
public class Health : IComponent
{
    public bool Enabled { get; set; }

    public IComponent Clone { get; }
}
```