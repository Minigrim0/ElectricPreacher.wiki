# The Map_element class
A 'Super' class, defining the base for each element of the map (Ground, wall, ...)
## Map_element Methods

### Constructors
* [`MapElement()`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapElement::MapElement\(\);)
* [`MapElement(const MapElement&)`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapElement::MapElement\(const%20MapElement&\);)
* [`~MapElement()`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapElement::~MapElement\(\);)

### Operators
* [`MapElement& operator=(const MapElement&)`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapElement::MapElement&%20operator=\(const%20MapElement&\);)

### Getters
* [`bool get_accessibility(int) const`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapElement::get_accessibility\(int\)%20const;)
* [`SDL_Rect get_rect() const`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapElement::get_rect\(\)%20const;)

### Setters
* [`void set_accessibility(int, bool) const`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapElement::set_accessibility\(int,%20bool\)%20const;)
* [`void set_rect(SDL_Rect)`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapElement::set_rect\(SDL_Rect\);)
* [`void set_rect(int, int, int, int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapElement::set_rect\(int,%20int,%20int,%20int\);)

### Others
* [`int draw(Screen*, int, int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapElement::draw\(Screen*,%20int,%20int\);)
* [`int draw(Screen*, SDL_Rect)`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapElement::draw\(Screen*,%20SDL_Rect\);)
* [`SDL_Rect* m_image_rect`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapElement::m_image_rect;)
* [`bool m_accessibility[4]`](https://github.com/fgrimau/fuzzy-waddle/wiki/MapElement::m_accessibility[4];)
