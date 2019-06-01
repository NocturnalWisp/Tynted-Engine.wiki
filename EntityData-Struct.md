# Usage
Handles the various aspects of an entity.


### Entity ID (Property)
**Summary**
The ID of the entity.

**Type**
* int


### Tag (Property)
**Summary**
The tag of the entity.

**Type**
* string


### Scene Name (Property)
**Summary**
The name of the scene the entity is in.

**Type**
* string


### Constructor
**Summary**
Creates a new EntityData object.

**Implementation**
```csharp
EntityData(int entityID, string name, string sceneName, string tag)
```

**Vars**
* entityID - The ID of the entity.
* name - The name of the entity.
* sceneName - The name of the scene the entity is in.
* tag - The tag of the entity