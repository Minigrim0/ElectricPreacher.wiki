# The Chunk class
Handles a 'chunk' of the map, defined by a global variable as a square of CHUNK_SIZE by CHUNK_SIZE
## Chunk Methods

### Constructors
* [`Chunk()`](about:blank)
* [`Chunk(Chunk&)`](about:blank)
* [`~Chunk()`](about:blank)

### Overrides
* [`Chunk& operator=(const Chunk&)`](about:blank)

### Getters
* [`SDL_Rect get_position() const`](about:blank)
* [`ImageSet* get_image_set() const`](about:blank)

### Setters
* [`void set_position(int, int)`](about:blank)
* [`void set_position(SDL_Rect)`](about:blank)
* [`void set_image_set(ImageSet*)`](about:blank)

### Others
