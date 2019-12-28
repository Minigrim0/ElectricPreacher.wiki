# The Chunk class
Handles a 'chunk' of the map, defined by a global variable as a square of CHUNK_SIZE by CHUNK_SIZE
## Chunk Methods

### Constructors
* [`Chunk()`](https://github.com/fgrimau/fuzzy-waddle/wiki/Chunk::Chunk\(\);)
* [`Chunk(Chunk&)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Chunk::Chunk\(Chunk&\);)
* [`~Chunk()`](https://github.com/fgrimau/fuzzy-waddle/wiki/Chunk::~Chunk\(\);)

### Overrides
* [`Chunk& operator=(const Chunk&)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Chunk::Chunk& operator=\(const Chunk&\);)

### Getters
* [`SDL_Rect get_position() const`](https://github.com/fgrimau/fuzzy-waddle/wiki/Chunk::get_position\(\) const;)
* [`ImageSet* get_image_set() const`](https://github.com/fgrimau/fuzzy-waddle/wiki/Chunk::get_image_set\(\) const;)

### Setters
* [`void set_position(int, int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Chunk::set_position\(int, int\);)
* [`void set_position(SDL_Rect)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Chunk::set_position\(SDL_Rect\);)
* [`void set_image_set(ImageSet*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Chunk::set_image_set\(ImageSet*\);)

### Others
