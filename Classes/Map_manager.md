# The Map_manager class
Contains the prototypes for the MapManager class
## Map_manager Methods
Manages a "chunk" of the total map, which size is defined by CHUNK_SIZE
A chunk is composed of three layers of "items/images", the ground, the scenery, and the "objects"
## Map_manager Methods

### Constructors
* [`MapManager()`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapManager::MapManager\(\);)
* [`MapManager(const MapManager&)`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapManager::MapManager\(const%20MapManager&\);)
* [`MapManager(int, int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapManager::MapManager\(int,%20int\);)
* [`MapManager(SDL_Rect)`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapManager::MapManager\(SDL_Rect\);)
* [`~MapManager()`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapManager::~MapManager\(\);)

### Override
* [`MapManager& operator=(const MapManager&)`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapManager::MapManager&%20operator=\(const%20MapManager&\);)

### Getters
* [`SDL_Rect* get_position() const`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapManager::get_position\(\)%20const;)

### Setters
* [`void set_position(SDL_Rect)`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapManager::set_position\(SDL_Rect\);)
* [`void set_position(int, int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapManager::set_position\(int,%20int\);)

### Others
