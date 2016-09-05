# StateLevel

## Description

StateLevel is has a specific update(), render(), id and number. The rest is inherited from BaseState. StateLevel controls the entities used in updating and rendering for the specific state of the application.

StateLevel is called from Game using a BaseState pointer. The specific update and render is used because BaseState has these functions as pure virtuals.

## Variables

### Inherited

`vector<Entity *> material` - Holds the entities for the current state.

`string id` - Holds the id for the state.

`int number` - Holds the number for the state.

`SystemManager *systemManager` - Points to the SystemManager for taking and storing data.

`AssetManager *assetManager`- Points to the AssetManager for taking and storing data.

### Private

sf::Vector2i centerCoordinates - unsure about purpose.

## Member Functions

### Inherited

`int update(double, sf::RenderWindow)` - Updates the screen.

`void render(double, sf::RenderWindow)` - Renders the screen. The double is for time displacement.

`const int getNumber()` - Returns the id number.

`const string getId()` - Returns the id.

`void setId(string)` - Sets the id.

`void setNumber(int)` - Sets the number.

`void setMaterial(vector<Entity *>)` - Sets the materials in a state.

`int conversionInt(string)` - Changes a string to an int.

`float conversionFloat(string)` - Changes a string to a float.

`float conversionDouble(string)` - Changes a string to a double.

### Public

`StateLevel()` - Default Constructor.

`StateLevel(SystemManager *, AssetManager *)` - Constructor that stores the SystemManager and AssetManager.

`~StateLevel()` - Destructor