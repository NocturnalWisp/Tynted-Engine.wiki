# System and Component Utility Functions
These are used for adding or removing systems and components.

### Add System
**Summary**  
Adds a system to be run by the manager.

**Implementation**
```csharp
AddSystem<T>() where T : System
```

**Vars**
* T - System Type

### Remove System
**Summary**  
Removes a system from the manager.

**Implementation**
```csharp
RemoveSystem<T>() where T : System
```

**Vars**
* T - System Type

### Add Component
**Summary**  
Adds a component to be held by the manager.

**Implementation**
```csharp
AddComponent<T>() where T : IComponent
```

**Vars**
* T - IComponent Type

### Remove Component
**Summary**  
Removes a component from the manager.

**Implementation**
```csharp
RemoveComponent<T>() where T : IComponent
```

**Vars**
* T - System Type

# Entity Utility Functions
Used to alter entities and their components.

## 