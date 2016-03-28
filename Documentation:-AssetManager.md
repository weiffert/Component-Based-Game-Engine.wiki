Description:
Holds pointers to images and sounds in vectors.
Passes these reference handles to entities, game states, and properties. 

Variables: Private
vector<Image> image                             Holds images in a vector for each state in another vector.
vector<Texture> texture                         Holds the textures from the image.
vector<Sound *> sound                           Holds sounds in a vector for each state in another vector.
vector<string> imageNames			Holds the image ids.
vector<string> soundNames			Holds the sound ids.
vector<string> textureNames			Holds the texture ids.

Public Member Functions
AssetManager()                                  Constructor. 
~AssetManager()                                 Destructor. Deletes the images and sounds.
Image* getImage(int)                            Returns an image for a property. Takes the vector location.
Image* getImage(string)                         Returns an image for a property. Takes the name.
Sound* getSound(int)                            Returns a sound for a property. Takes the vector location.
Sound* getSound(string)                         Returns a sound for a property. Takes the name.
Texture* getTexture(int)                        Returns a texture for a property. Takes the vector location.
Texture* getTexture(string)                     Returns a texture for a property. Takes the name.
void add(sf::Image*)                       	Adds an image to the vector.
void add(sf::Sound*)                       	Adds a sound to the vector.
void add(sf::Texture*)                   	Adds a texture to the vector
void addImageString(string)                     Adds an image id to the vector.
void addSoundString(string)                     Adds a sound id to the vector.
void addTextureString(string)                   Adds a texture id to the vector.