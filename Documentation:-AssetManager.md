# AssetManager

## Description:

Holds pointers to images and sounds in vectors.

Passes these reference handles to entities, game states, and properties. 

## Variables

### Private

`vector<sf::Image> image` - Holds images in a vector for each state in another vector.

`vector<sf::Texture> texture` - Holds the textures from the image.

`vector<sf::Sound *> sound` - Holds sounds in a vector for each state in another vector.

`vector<sf::SoundBuffer *> soundBuffer` - Holds sound buffers in a vector for each state in another vector.

`vector<sf::Font *> font - Holds the fonts for printing in a vector.

`vector<string> imageNames` - Holds the image ids.

`vector<string> soundNames` - Holds the sound ids.

`vector<string> textureNames` - Holds the texture ids.

`vector<string> soundBufferNames` - Holds the sound buffer ids.

`vector<string> fontNames` - Holds the font ids.

## Member Functions

### Public

`AssetManager()` - Constructor. 

`~AssetManager()` - Destructor. Deletes the images and sounds.

`sf::Image* getImage(int)` - Returns an image for a property. Takes the vector location.

`sf::Image* getImage(string)` - Returns an image for a property. Takes the name.

`sf::Sound* getSound(int)` - Returns a sound for a property. Takes the vector location.

`sf::Sound* getSound(string)` - Returns a sound for a property. Takes the name.

`sf::Texture* getTexture(int)` - Returns a texture for a property. Takes the vector location.

`sf::Texture* getTexture(string)` - Returns a texture for a property. Takes the name.

`void add(sf::Image*)` - Adds an image to the vector.

`void add(sf::Sound*)` - Adds a sound to the vector.

`void add(sf::Texture*)` - Adds a texture to the vector.

`void add(sf::SoundBuffer*)` - Adds a sound buffer to a vector.

`void add(sf::Font*)` - Adds a font to a vector.

`void addImageString(string)` - Adds an image id to the vector.

`void addSoundString(string)` - Adds a sound id to the vector.

`void addTextureString(string)` - Adds a texture id to the vector.

`void addBuffer(string)` - Adds a sound buffer id to the vector.

`void addFontString(string)` - Adds a font id to the vector.

`void clearSounds()` - Clears the sound buffer.