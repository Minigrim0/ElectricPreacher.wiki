# The Chunk class
_no description.._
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
* [`ImageSet* m_image_set`](about:blank)
* [`SDL_Rect* m_position`](about:blank)
* [`GroundElement*  m_layer1[CHUNK_SIZE][CHUNK_SIZE]`](about:blank)
* [`WallElement*    m_layer2[CHUNK_SIZE][CHUNK_SIZE]`](about:blank)
* [`SceneryElement* m_layer3[CHUNK_SIZE][CHUNK_SIZE]`](about:blank)
