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

`vector<Image *> dataImage` - Holds Image pointers.

`vector<Texture *> dataTexture` - Holds Texture pointers.

`vector<Sprite *> dataSprite` - Holds Sprite pointers.

`vector<CircleShape *> dataCircleShape` - Holds Circle Shape pointers.

`vector<ConvexShape *> dataConvexShape` - Holds Convex Shape pointers.

`vector<RectangleShape *> dataRectangleShape` - Holds Rectangle pointers.

`vector<Text *> dataText` - Holds Text pointers.

`vector<Entity *> dataEntity` - Holds Entity pointers.

`vector<Sound *> dataSound` - Holds Sound pointers.

## Member Functions

### Public

`Property()` - Constructor for Property.

`Property(std::string)` - Constructor for Property. Sets the typeId.

`~Property()` - Destructor for Property.

`string getId()` - Returns the id.

`void setId(std::string)` - Sets the id.

`vector<int> getDataInt()` - Holds integers.

`vector<double> getDataDouble()` - Holds doubles.

`vector<float> getDataFloat()` - Holds floats.

`vector<char> getDataChar()` - Holds characters.

`vector<bool> getDataBool()` - Holds bools.

`vector<string> getDataString()` - Holds strings.

`vector<Image *> getDataImage()` - Holds Image pointers.

`vector<Texture *> getDataTexture()` - Holds Texture pointers.

`vector<Sprite *> getDataSprite()` - Holds Sprite pointers.

`vector<CircleShape *> getDataCircleShape()` - Holds Circle Shape pointers.

`vector<ConvexShape *> getDataConvexShape()` - Holds Convex Shape pointers.

`vector<RectangleShape *> getDataRectangleShape()` - Holds Rectangle pointers.

`vector<Text *> getDataText()` - Holds Text pointers.

`vector<Entity *> getDataEntity()` - Holds Entity pointers.

`vector<Sound *> getDataSound()` - Holds Sound pointers.

`void deleteData()` - Deletes all of the data in the data vector.

`void deleteDataPosition(int)` - Deletes the data at a specific position on the data vector.

`void addData(T*)` - Adds data in the form of a pointer. Implementation is in separate typed functions.

`void deleteData(T*)` - Deletes data that has the specific data value. Implementation is in separate typed functions.

`void changeData(T*, int)` - Changes data that is in a specific data position. Implementation is in separate typed 
functions.