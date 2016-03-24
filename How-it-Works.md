# How it Works
As said on the home page:
>This game engine is designed off of the idea that any object, called an entity, in a game is a collection of defining properties. These properties can be anything, but they must define the characteristics of an object. An entity's properties are linked to it. Multiple entities can be linked to the same property, which allows multiple changes at once. Therefore, an entity is dependent on the properties. Furthermore, an object behaves in certain manners. These are called controllers. They control how an object moves because of the properties it has. These are the crucial ideas of the engine.

>The entities, properties, and controllers are stored in the `SystemManager`. All data is held by pointers, so anything can be changed anywhere. Furthermore, there are game states which hold entity pointers from the `SystemManager`; these are the necessary entities for the game. Entities can be a part of multiple states.

A firm grasp on this central idea is crucial. Without, this game engine will be useless. The system set up allows for the transferring and editing of data ultimately. There are no temporary changes. Any edit to a property or entity will be permanent. Therefore, all systems in the game-anything held in the `SystemManager`-are initialized before the game will run. 

## Systems
### Entities

Entities are rather simple. They are a class for holding properties and an id for identifying what entity it is. It is just a container. With making properties with the type entity, refer to <https://github.com/weiffert/Component-Based-Game-Engine/wiki/Editing>.

### Properties

Properties are the defining characteristics of an entity. One of the cool features about them is that they can be applied to multiple entities. This allows the user to change one value and affect all of the entities with that value. Properties can be anything. Here is the list of currently supported properties: int, double, bool, char, float, string, Entity, Sprite, Texture, Sound, Image, CircleShape, ConvexShape, and RectangleShape. These can be customized to include any data type. See the this link: <https://github.com/weiffert/Component-Based-Game-Engine/wiki/Editing> for that, but it is good practice to only support the ones needed.

Furthermore, properties can be cloned between entities. There can be multiple properties with the same name on different entities. Refer to <https://github.com/weiffert/Component-Based-Game-Engine/wiki/Editing> for how to do that. That is why searching for a property through the desired entity is necessary, otherwise the program could end up with an entirely different property than the one wanted.

### Controllers

Controllers are the way the game actually plays. The class `Game` has a run-time loop which should not be edited. The states is where game specific event handling and processing occurs. More importantly, specific functionality is called from separate controllers' control function.

These are classes which have a control function; that is all they do. They make up how the actual game plays. They are not event handling, for that happens in the states. But, when they are called they do the task required; this job may be collision checking, game ai, animations, and any other function that would control an entity's behavior. They are the organs of the game. Not the heart but necessary.

### States

States are relatively simple. They contain the necessary entities, and have differing update loops between the purposes of each state. These inherit from `BaseState`, which is where state switching occurs. The states are stored in the `SystemManager` and the states are switched from the state vector in the `SystemManager`. This allows for seamless changing between states for they are already initialized and they return to where the user left off unless the entities in the state were used in another state. There is only one active state and this is defined in `Game`. It determines what update function to use chooses the entities to be displayed. There are currently five states: `StateLoading`, `StateMenu`, `StateStatic`, `StateLevel`, and `StateReInit`.

`StateLoading` is always the first state to be created. This state makes everything necessary for running the game, including other states. It is never called again.

`StateMenu` is a menu. 

`StateStatic` shows static screens meaning that user input is not being polled.

`StateLevel` is the actual game.

`StateReInit` is a state that reinitializes entities and properties to their original loaded values. It is a reset state.

There can be more than one of each state. This is not recommended for `StateLoading` and `StateReInit`, but necessary for `StateStatic`, `StateMenu`, and `StateLevel`. It is encouraged, but if possible, initialize as few states as possible.

## Data Manipulations

### Receiving

To determine what entities to use, controllers have to be able to get to the properties. This is where the beauty of the component based game engine design comes into play. Any data can be accessed with the game's `SystemManager` pointer. This class is a singleton. The same one is passed dynamically between all of the states. Therefore, every state has access to all of the data created when the `.txt` files where read. The best way to show how to get the data is shown in the following image.

![Sequence Diagram](http://weiffert.com/Component-Based-Game-Engine/images/sequence-diagram.jpg)

One important note is that the function arguments are not given.

This process or portions of this process allow controllers and states to interact with entities. This diagram should help increase your understanding on how this engine works.

### Editing Data

Since all heavy data is passed by reference--meaning that basic data types remain statically held, not dynamic, and data like sprites, textures, etc are dynamically held--any change is made in the whole chain. The pointer to the data may be different, but the data is the same. The changes are continuous across the whole engine. As a good rule, when doing manipulations, try to keep the number of data hoops that are jumped through to get to the data at a minimum. Once the data is gotten, store it temporarily, and push it back. This will significantly help with runtime.

### Returning Data

You do not have to, and should not push back any new properties, entities, states, or controllers onto the `SystemManager`. Any data changed using pointers will be saved automatically in the `SystemManager`. This makes sending back data to the `SystemManager` unnecessary. It only has to be pushed onto the current property's data vector to be saved. An important note: the data vectors are not passed by reference. Make sure that the data is pushed onto the vector through the property. 

Do `property->changeData(<value>, location)` not `property->getData().at(location) == <value>` The latter will not save your changes. This is because the `property->getData()` returns a `vector<datatype>`, it does not return a pointer. Therefore, when the function ends, the data change will be terminated. The former goes into `vector<datatype>` in the specific property and changes it there. That is why it is saved.

### Deleting Data

When the player ultimately finishes the game by losing or winning, there are two choices: play again or quit. If quit is chosen, all of the dynamic data has to be released. This is done through destructors in the managers. `SystemManager` deletes all of the entities, properties, controllers, and states. `AssetManager` deletes all of the images, textures, sounds, and others. This prevents memory leaks whether the player uses the quit button or a hard reset. When the destructor is called, the data is erased permanently until the next game initialization.

## File Reading

File reading allows the game engine to read in any game data through a `.txt` file. When in the proper format, it will be read in by `StateLoading` creating an entity, property, controller, or state. All `.txt` files' file names are to be included in the file `file.txt` for finding the references in the project folder. The data is read in, in the proper format, and then the next state of the game will ensue. Another specialized `.txt` file is `game.txt`. It sets the SFML window parameters and the name of the window.

## Storage

Systems are stored dynamically in the `SystemManager`. Game assets like images, sounds, and textures are held dynamically  in the `AssetManager`. The game now has all of the components necessary to run the game.