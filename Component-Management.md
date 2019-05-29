# Getting Started
Components are a big part of the engine, and therefore have multiple use cases and implementations. If you would like to learn how to create a new component, look [here](https://github.com/NocturnalWisp/Tynted-Engine/wiki/Your-First-Component). Throughout this doc I would like to talk about how to add, remove, and utilize components you have created.

### Adding and Removing
Both of these add and remove components that have been registered to the ECSManager. _Note. This does not remove a component from an entity, it removes the component from being used in a system, or being put on any entities._
```csharp
//Adding a component you have created.
ECSManager.AddComponent<ComponentType>();

//Removing a component you have created. Not really ever needed.
ECSManager.RemoveComponent<ComponentType>();
```

### Utilizing
Components are utilized on entities and systems. You can take a look at the API for usage information. [ECSManager](https://github.com/NocturnalWisp/Tynted-Engine/wiki/ECSManager-Reference). [System Attributes](https://github.com/NocturnalWisp/Tynted-Engine/wiki/System-Attributes-Reference).
Also Check out the tutorials for more information on actually applying these principles. [System](https://github.com/NocturnalWisp/Tynted-Engine/wiki/Your-First-System). [Entities and Registering Components](https://github.com/NocturnalWisp/Tynted-Engine/wiki/First-Game).