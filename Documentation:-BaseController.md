Description:
BaseController is a parent class for controller classes. It contains an id and functions to get the id. BaseController exists for the sole reason of holding the controllers of an Entity polymorphically.
It is held by reference in vectors in the SystemManager and in the Entity. 

Variables: Private:
string id                                                   The id for the property. 
vector<BaseComponent *> requiredProperty                    The list of required properties for the controller to be applied.

Public Member Functions:
BaseController()                                            The constructor for BaseController.
~BaseController()                                           The destructor for BaseController.
const string getId()                                        Returns the id of BaseController.
void setId(string)                                          Sets the id of the BaseController.
void setRequiredProperties(vector<BaseComponent*>*)         Sets the required properties of the BaseController.