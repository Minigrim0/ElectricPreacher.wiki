# The Map_manager class
     Contains the prototypes for the MapManager class
## Map_manager Methods
     Manages a "chunk" of the total map, which size is defined by CHUNK_SIZE
    A chunk is composed of three layers of "items/images", the ground, the scenery, and the "objects"
## Map_manager Methods

### Constructors
* [`MapManager()`](about:blank)
* [`MapManager(const MapManager&)`](about:blank)
* [`MapManager(int, int)`](about:blank)
* [`MapManager(SDL_Rect)`](about:blank)
* [`~MapManager()`](about:blank)

### Override
* [`MapManager& operator=(const MapManager&)`](about:blank)

### Getters
* [`SDL_Rect* get_position() const`](about:blank)

### Setters
* [`void set_position(SDL_Rect)`](about:blank)
* [`void set_position(int, int)`](about:blank)

### Others
* [`SDL_Rect* m_position`](about:blank)
* [`Chunk* m_chunk`](about:blank)
