# StateReInit

## Description

StateReInit is has a specific update(), render(), id and number. The rest is inherited from BaseState. StateReInit controls the entities used in updating and rendering for the specific state of the application.

StateReInit is called from Game using a BaseState pointer. The specific update and render is used because BaseState has these functions as pure virtuals.

## Variables

### Inherited

`vector<Entity *> material` - Holds the entities for the current state.

`string id` - Holds the id for the state.

`int number` - Holds the number for the state.

### Private

`vector<string> filenames` - Holds filenames.

`vector<string> substrings` - Holds sorting substrings.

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

### Public

`StateReInit(SystemManager *, AssetManager *)` - Constructor

`~StateReInit()` - Destructor

### Private

`string fileDeterminer()` - Determines the correct file to parse for data.

`void substringSorter()` - Sorts the substrings into order.