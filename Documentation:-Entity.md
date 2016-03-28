Descripton:
Entity is a class that represents an object. It has properties which explains what it is. Furthermore, there are controllers which define how it behaves. These are dependant on the properties the class has. For example, a gravity controller is placed on an Entity if it has the mass and velocity properties. If it does not have both of those, gravity cannot work on the Entity.
An Entity gets property and controller pointers from the SystemManager. Controllers held by pointer handles in a vector of BaseControllers. Properties are held similarly.
An Entity is used by a pointer reference from the SystemManager. The Entity has an id that allows for identification. Also, entities are referenced by the states they are used in. These references are from the SystemManager too. 

Variables: Protected:
string id                             The id for the entity.
vector<BaseComponent *> component     Holds the properties in a vector using polymorphism.
vector<BaseController *> controller   Holds the controllers in a vector using polymorphism.

Public Member Functions:
Entity()                              The constructor for Entity.
~Entity()                             The destructor for Entity.
const string getId()                  Returns the id for the Entity.
string setId()                        Sets the id for the Entity.
void add(BaseComponent *)             Adds a component to the vector of BaseComponent references.
void add(BaseController *)            Adds a controller to the vector of BaseController references.
void remove(BaseComponent *)          Removes a component from the vector of BaseComponent references.
void remove(BaseController *)         Removes a controller from the vector of BaseController references.
bool hasComponent(string)             Returns a boolean value if Entity has the component.
bool hasController(string)            Returns a boolean value if Entity has the controller.
BaseComponent* getComponent(string)   Returns a component from the vector of BaseComponents
BaseController* getController(string) Returns a property from the vector of components.