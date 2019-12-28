# The Map_element class
     A 'Super' class, defining the base for each element of the map (Ground, wall, ...)
## Map_element Methods

### Constructors
* [`MapElement()`](about:blank)
* [`MapElement(const MapElement&)`](about:blank)
* [`~MapElement()`](about:blank)

### Operators
* [`MapElement& operator=(const MapElement&)`](about:blank)

### Getters
* [`bool get_accessibility(int) const`](about:blank)
* [`SDL_Rect get_rect() const`](about:blank)

### Setters
* [`void set_accessibility(int, bool) const`](about:blank)
* [`void set_rect(SDL_Rect)`](about:blank)
* [`void set_rect(int, int, int, int)`](about:blank)

### Others
* [`int draw(Screen*, int, int)`](about:blank)
* [`int draw(Screen*, SDL_Rect)`](about:blank)
* [`SDL_Rect* m_image_rect`](about:blank)
* [`bool m_accessibility[4]`](about:blank)
