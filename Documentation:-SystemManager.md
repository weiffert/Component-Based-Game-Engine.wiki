# SystemManager

## Description:

SystemManager contains the entities, controllers, and properties of the game. Entities are contained in a vector for each state inside of a vector. Controllers and Properties are held in single vectors. 

SystemManager is used in Game, Entity, StateManager, Property, and controllers. Pointer handles are passed between these classes.

## Variables

### Private

`vector<BaseState *> state` - Vector of pre-initialized game states.

`vector<Entity *> material` - Vector of entities in a vector for the specific state.

`vector<Property *> component` - Vector of components.

## Member Functions

### Public

`SystemManager()` - Constructor.

`~SystemManager()` - Destructor. Deletes the entities, properties, and controllers.

`void add(Entity *)` - Pushes an entity to the proper class.                      

`void add(Property *)` - Pushes back a property.              

`void add(BaseState *)` - Pushes back a state.

`void remove(Entity *)` - Deletes an entity. This is the standard delete function.

`void remove(Property *)` - Deletes a property. This is the standard delete function.

`void remove(BaseState *)` - Deletes a state. This is the standard delete function.

`void deleteMaterial(string)` - Deletes an entity off of the vector. Secondary delete function. Takes the entity id.

`void deleteComponent(string)` - Deletes a property off of the vector. Secondary delete function. Takes the entity id.

`void deleteState(string)` - Deletes a state off of the vector. Secondary delete function. Takes the entity id.

`void deleteState(int)` - Deletes a state off of the vector. Secondary delete function. Takes the entity number.

`vector<*Entity> getMaterial(BaseState *)` - Returns the state vector. Takes the state for the correct state.

`Entity * getMaterial(string)` - Returns an entity. Takes the entity id.

`BaseState * getState(string)` - Returns a state. Takes the state id.

`BaseState * getState(int)` - Returns a state. Takes the state number.