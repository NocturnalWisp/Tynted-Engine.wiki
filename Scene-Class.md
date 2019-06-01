# Usage
Managing creation of a single scene.


# Scene Handling
Handling various aspects of the scene.

### Scene Name (Property)
**Summary**
The name of the scene.

**Type**
* string


### Paused
**Summary**
If the scene is paused.

**Type**
* bool


### Constructor
**Summary**
Creates a new scene either empty, or by file.

**Implementation**
```csharp
Scene(string scene, bool isPath, Dictionary<string, object> variables)
```

**Vars**
* scene - Either the new scene name, or the path to a scene "json" file.
* isPath - Determines if the scene variable is a path or just a name.
* variables - A dictionary of variables used by a scene file. Of no use for an empty scene.


# Entity Handling
Handling the entities a scene may have.

### Entity Count (Property)
**Summary**
The number of entities in the scene.

**Type**
* int


### Entities (Property)
**Summary**
Returns a list of all the entities in the scene.

**Type**
* List<Entity>