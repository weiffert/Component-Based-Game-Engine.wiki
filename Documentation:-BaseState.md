escription:
BaseState manages the states of the game. Game calls BaseState for specific functions such as update and render. These functions are virtual in the BaseState so that the specific state is called. BaseState has derived classes of StateWelcome, StateLoading, StateMenu, StatePaused, StateLevel, and StateEnd. BaseState has pure virtual functions of update(), render(), getNumber(), and getId(). These functions' implementation change for every specific state. 
BaseState is used in Game. A BaseState pointer in Game is set to the current game state. This way, the current function implemenation is used. It holds entities, images, and sounds for the current state, and it gets the handle pointers from the SystemsManager and AssetManager. 

Variable: Protected:
vector<Entity *> material                           Holds the entities for the current state.
string id                                           Holds the id for the string.
int number                                          Holds the number id for the string.
SystemManager *systemManager                        Points to the SystemManager for taking and storing data.
AssetManager *assetManager                          Points to the AssetManager for taking and data.

Public Member Functions:
BaseState(SystemManager *, AssetManager *)          Constructor
~BaseState()                                        Destructor
virtual int update(double, sf::RenderWindow) = 0    Pure virtual function.
void render(double, sf::RenderWindow)               Render function.
const int getNumber()                               Returns the id number.
const string getId()                                Returns the id.
void setId(string)                                  Sets the id.
void setNumber(int)                                 Sets the number.
void setMaterial(vector<Entity *>)                  Sets the materials in a state.

Protected Member Functions:
void changeState(BaseState *);                      Changes the state.
void changeState(BaseState *, std::string);         Changes the state.
void changeState(BaseState *, int);                 Changes the state.