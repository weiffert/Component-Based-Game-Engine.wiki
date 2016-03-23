# How to Use
## Creating your own game
1. Download source files.
2. Understand how the system works.
3. Create necessary `.txt`, `.cpp`, and other necessary linked files.
4. Edit source code for compatability.
5. Compile
6. Execute

This is very simple in theory, but in practice, you must understand how the engine works. 

## How the engine works
As said on the home page:
>This game engine is designed off of the idea that any object, called an entity, in a game is a collection of defining properties. These properties can be anything, but they must define the characteristics of an object. An entity's properties are linked to it. Multiple entities can be linked to the same property, which allows multiple changes at once. Therefore, an entity is dependent on the properties. Furthermore, an object behaves in certain manners. These are called controllers. They control how an object moves because of the properties it has. These are the crucial ideas of the engine.

>The entities, properties, and controllers are stored in the `SystemManager`. All data is held by pointers, so anything can be changed anywhere. Furthermore, there are game states which hold entity pointers from the `SystemManager`; these are the necessary entities for the game. Entities can be a part of multiple states.

A firm grasp on this central idea is crucial. Without, this game engine will be useless. The system set up allows for the transferring and editing of data ultimately. There are no temporary changes. Any edit to a property or entity will be permanent. Therefore, all systems in the game-anything held in the `SystemManager`-are initialized before the game will run. 

### File Reading

In order to do this on a dynamic level, that it would work for all types of games, a `.txt` file format will be read in by `StateLoading`. This is the default, or first, state of the game. All `.txt` files' file names are to be included in the file `file.txt` for finding the references in the project folder. The data is read in, in the proper format, and then the next state of the game will ensue.

### Storage

Thus, now every part of the game has been made. Systems are stored dynamically in the `SystemManager`. Game assets like images, sounds, and textures are held dynamically  in the `AssetManager`. The game now has all of the components necessary to run the game.

### Controllers

The next portion of important game manipulation is runtime. The class `Game` has a run-time loop which should not be edited. The states is where game specific event handling and processing occurs. These state call controllers.

These are classes which have a control function; that is all they do. They make up how the actual game plays. They are not event handling, for that happens in the states. But, when they are called they do the task required; this job may be collision checking, game ai, animations, and any other function that would control an entity's behavior. They are the organs of the game. Not the heart but necessary.

### Deleting Data

When the player ultimately finishes the game by losing or winning, there are two choices: play again or quit. If quit is chosen, all of the dynamic data has to be released. This is done through destructors in the managers. `SystemManager` deletes all of the entities, properties, controllers, and states. `AssetManager` deletes all of the images, textures, sounds, and others. This prevents memory leaks whether the player uses the quit button or a hard reset. When the destructor is called, the data is erased permanently until the next game initialization.