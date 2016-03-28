Description:
StateReInit is has a specific update(), render(), id and number. The rest is inherited from BaseState. StateReInit controls the entities used in updating and rendering for the specific state of the application.
StateReInit is called from Game using a BaseState pointer. The specific update and render is used because BaseState has these functions as pure virtuals.

Inherited Variables:
vector<Entity *> material                           Holds the entities for the current state.
string id                                	          Holds the id for the state.
int number                                          Holds the number for the state.

Inherited Member Functions:
int update(double, sf::RenderWindow)                Updates the screen.
void render(double, sf::RenderWindow)               Renders the screen. The double is for time displacement.
const int getNumber()                               Returns the id number.
const string getId()                                Returns the id.
void setId(string)                                  Sets the id.
void setNumber(int)                                 Sets the number.
void setMaterial(vector<Entity *>)                  Sets the materials in a state.

Varaibles: Private:
vector<string> filenames                            Holds the filenames.
vector<string> substrings                           Holds the substrings for sorting filenames.

Member Functions: Public:
StateEnd(SystemManager *, AssetManager *)           Constructor
~StateEnd()                                         Destructor

Member Functions: Private:
string fileDeterminer()                             Determines the file to open.
void substringSorter()                              Sorts the substrings.