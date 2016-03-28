Description:
Initializes, runs, and closes the game.
Created in main(). Main then runs run(). Run returns an exitCode.

Variables: Private:
int exitCode															      An exitCode for logging errors and proper runs.
BaseState *state								                Controls the state of the game.
SystemManager *systemManager                    Holds the systemManager for the game.
AssetManager *assetManager                      Holds the assetManager for the game.
string gameName                                 Holds the game name.
sf::vector2i windowResolution                   Stores the resolution of the game window.
string gameName                                 Stores the game windows name.
sf::RenderWindow gameWindow                     Holds the SFML game window.

Member Functions: Public
Game(int, int, string)													Constructor. Initializes the resolution height, resolution width, and window name
~Game()																		      Destructor. Deletes data off of the heap. Logs the exitCode. Closes files.
int run()																	      Runs the program.

Member Functions: Private
int gameLoop()														      Runs the game loop and processes.