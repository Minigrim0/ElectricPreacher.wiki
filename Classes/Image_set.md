# The Image_set class
     Image managing trough SDL_rects. Each objets represents a 'big'
    set of images, divideable into smaller bits
## Image_set Methods

### Constructors
* [`ImageSet()`](about:blank)
* [`ImageSet(const ImageSet&)`](about:blank)
* [`ImageSet(SDL_Texture*)`](about:blank)
* [`~ImageSet()`](about:blank)

### Override
* [`ImageSet& operator=(const ImageSet&)`](about:blank)

### Getters
* [`SDL_Texture* get_texture() const`](about:blank)
* [`const SDL_Rect* get_sub(int, int) const`](about:blank)
* [`int get_width() const`](about:blank)
* [`int get_height() const`](about:blank)

### Setters

### Others
* [`int set_array()`](about:blank)
* [`SDL_Texture* m_tex`](about:blank)
* [`int m_width, m_height`](about:blank)
