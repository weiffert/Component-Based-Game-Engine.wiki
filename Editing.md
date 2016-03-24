# Editing

## Creating your own game
1. Download source files.
2. Understand how the system works.
3. Create necessary `.txt`, `.cpp`, and other necessary linked files.
4. Edit source code for compatability.
5. Compile
6. Execute

This is very simple in theory, but in practice, you must understand how the engine works. 

## Basic rules:
This, being an open-source project, is fine to edit, and is designed to be. This game engine has multiple places to edit how it runs, most of those being in .txt files or `StateLoading`. There are multiple steps and rules to editing and adding code to the engine:
1. Each system in the game engine must have an initialization file. This can be a `.txt`.
2. Every system in the game engine must have a unique id. C++ is case sensitive, so that helps with creating these.
3. The `.txt` file must follow proper formatting.
4. This initialization file name, _with .file-type_ must be in `file.txt`. 
5. Functionality must be in the code.
Those are the basics. 

Edit properties: Create a new .txt with "property" (Without quotations) in the filename or open an existing one. Please be descriptive NO SPACES IN THE FILE NAME. Follow the format of:

id ; 

type ; 

value value ;

There should only be one line of values. If there is one, do "value ;" There should ALWAYS be a default value! If there are two or more, do "value value value ;" Have a space between values. Type should be the name of the data type EXACTLY! C++ is case-sensitive. ALWAYS check the source code that the data type is currently used in the if/else statements in StateLoading and StatePause. Also, check if data type switching is available for the data type. If the data is not a standard data type or string, give ids for values.

Edit entities: Create a new .txt with "entity" (Without quotations) in the filename or open an existing one. Please be descriptive NO SPACES IN THE FILE NAME. Follow the format of:

id ; 

propertyId ; 

propertyId value value ;

Entites can have multiple properties. Using just the propertyId links the entity to the property with the default values. If other values are included, the entity takes in a copy of the same property and changes the values accordingly.

Edit controllers: Two options: Edit an existing one or create a new controller. 1. open the .cpp and .h file for the controller or edit the .txt file for the id and required properties. Edit accordingly. 2. Just define a new .cpp and .h, write the constructor, destructor, and control function, and then link it to the proper game files. Then, create a new .txt file with "controller" in the name and no spaces. Follow the format of:

id ; 

propertyId ; 

propertyId ;

PropertyId defines the properties that are required. Then, you can use the new controller.

Edit states: States only have an id and an identification number. The only way to edit what is in a state is to change entity properties with the id of "state", for this is what defines what is in a state. Follow the format of:

id ; 

number ;

This creates a new state. The number should be related to its position in game flow. For instance, level one goes before level two, but the main menu goes before all of that. There should only be one loading state! This will make duplicates of all of the entities, properties, controllers, and states everytime a new state is used! This tumbles the program into an INFINITE LOOP!!! Don't do it.