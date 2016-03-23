# Welcome to the Component-Based-Game-Engine wiki!

Hopefully, this will answer all of your questions on how to use, edit, and understand this game engine!
-The authors

## The Idea
This game engine is designed off of the idea that any object, called an entity, in a game is a collection of defining properties. These properties can be anything, but they must define the characteristics of an object. An entity's properties are linked to it. Multiple entities can be linked to the same property, which allows multiple changes at once. Therefore, an entity is dependent on the properties. Furthermore, an object behaves in certain manners. These are called controllers. They control how an object moves because of the properties it has. These are the crucial ideas of the engine.

### Additional Information on what is included
The entities, properties, and controllers are stored in the `SystemManager`. All data is held by pointers, so anything can be changed anywhere. Furthermore, there are game states which hold entity pointers from the `SystemManager`; these are the necessary entities for the game. Entities can be a part of multiple states.