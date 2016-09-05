# Property

## Description

Property is the class which directly defines an Entity and indirectly determines how it behaves. A Property can be anything from size and image, to velocity and another Entity. 

Properties are defined and held by pointer handles in the SystemManager. This is so, because multiple properties work on multiple objects. Their pointer reference is held in an Entity too. 

## Variables

### Private

`std::string id` - The property id.

`std::string typeId` - The projected type id.

`vector<int> dataInt` - Holds integers.

`vector<double> dataDouble` - Holds doubles.

`vector<float> dataFloat` - Holds floats.

`vector<char> dataChar` - Holds characters.

`vector<bool> dataBool` - Holds bools.

`vector<string> dataString` - Holds strings.

`vector<sf::Image *> dataImage` - Holds Image pointers.

`vector<sf::Texture *> dataTexture` - Holds Texture pointers.

`vector<sf::Sprite *> dataSprite` - Holds Sprite pointers.

`vector<sf::CircleShape *> dataCircleShape` - Holds Circle Shape pointers.

`vector<sf::ConvexShape *> dataConvexShape` - Holds Convex Shape pointers.

`vector<sf::RectangleShape *> dataRectangleShape` - Holds Rectangle pointers.

`vector<sf::Text *> dataText` - Holds Text pointers.

`vector<Entity *> dataEntity` - Holds Entity pointers.

`vector<sf::Sound *> dataSound` - Holds Sound pointers.

`vector<sf::SoundBuffer *> dataSound` - Holds Sound Buffer pointers.

`vector<sf::Color *> dataColor` - Holds Color pointers.

`vector<sf::Vertex *> dataLine` - Holds vertex pointers.

## Member Functions

### Public

`Property()` - Constructor for Property.

`Property(std::string)` - Constructor for Property. Sets the typeId.

`~Property()` - Destructor for Property.

`string getId()` - Returns the id.

`void setId(std::string)` - Sets the id.

`vector<int> getDataInt()` - Returns the int vector.

`vector<double> getDataDouble()` - Returns the double vector.

`vector<float> getDataFloat()` - Returns the float vector.

`vector<char> getDataChar()` - Returns the character vector.

`vector<bool> getDataBool()` - Returns the bool vector.

`vector<string> getDataString()` - Returns the string vector.

`vector<sf::Image *> getDataImage()` - Returns the Image vector.

`vector<sf::Texture *> getDataTexture()` - Returns the Texture vector.

`vector<sf::Sprite *> getDataSprite()` - Returns the Sprite vector.

`vector<sf::CircleShape *> getDataCircleShape()` - Returns the Circle Shape vector.

`vector<sf::ConvexShape *> getDataConvexShape()` - Returns the Convex Shape vector.

`vector<sf::RectangleShape *> getDataRectangleShape()` - Returns the Rectangle Shape vector.

`vector<sf::Text *> getDataText()` - Returns the Text vector.

`vector<Entity *> getDataEntity()` - Returns the Entity vector.

`vector<sf::Sound *> getDataSound()` - Returns the Sound vector.

`vector<sf::SoundBuffer *> getDataSoundBuffer()` - Returns the Sound Buffer vector.

`vector<sf::Color *> getDataColor()` - Returns the Color vector.

`vector<sf::Vertex *> getDataLine()` - Returns the Vertex vector.

`void deleteData()` - Deletes all of the data in the data vector.

`void deleteDataPosition(int)` - Deletes the data at a specific position on the data vector.

`void deleteDataPosition(string)` - Deletes the data at a specific id on the data vector. Only works for Entities.

`void addData(T*)` - Adds data in the form of a pointer. Implementation is in separate typed functions.

`void deleteData(T*)` - Deletes data that has the specific data value. Implementation is in separate typed functions.

`void changeData(T*, int)` - Changes data that is in a specific data position. Implementation is in separate typed 
functions.