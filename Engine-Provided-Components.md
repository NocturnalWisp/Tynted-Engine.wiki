# Getting Started

At the moment there are 3 engine provided components.
* Transform
* SpriteRenderee
* RigidBody

You can utilize these different components as you like, or you can even remove them if you don't want to use them at all. _Note. You need to remove each of the systems that the engine comes with as well._

Here are the constructors for them:
```csharp
Transform t = new Transform(position, rotation(optional), scale(optional));
SpriteRenderee sr = new SpriteRenderee(texture);
RigidBody rb = new RigidBody(initialVelocity, world, mass(optional), shape(optional));
```

The attributes for each:
* Transform
    * SetParent() - Sets the parent of the transform
    * GetParent() - Returns the parent of the transform
    * CalculateLocalToParentMatrix() - Returns the matrix of the transform based on it's parents position.
    * GetWorldPosition() - Returns the position of the object based around the (0, 0) point.
    * TransformPoint() - Returns the position based around a point.
    * TransformDirection() - Returns the direction based on the point vs the transform.
    * InverseTransformPoint() - Opposite of TransformPoint.
    * InverseTransformDirection() - Opposite of TransformDirection.
    * **LocalPosition** - Returns the local position of the transform.
    * **LocalRotation** - Returns the rotation of the transform.
    * **LocalScale** - Returns the scale of the transform.
* SpriteRenderee
    * Sprite - The resulting sprite the component creates based off of the texture given. (SFML)
* RigidBody (Box2D)
    * velocity - The speed of the rigidbody.
    * mass - The mass of the rigidbody.
    * body - The body of the rigidbody.

# Conclusion
Overall these should be helpful in multiple different circumstances, however; you are welcome to use these components in any way you want, or not at all.