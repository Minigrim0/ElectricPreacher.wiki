# The Button class
Defines a button and its methods (with animations, ...)
## Button Methods

### Constructors
* [`Button()`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::Button\(\);)
* [`Button(const Button&)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::Button\(const%20Button&\);)
* [`~Button()`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::~Button\(\);)

### Operators
* [`Button& operator=(const Button&)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::Button&%20operator=\(const%20Button&\);)

### Getters
* [`SDL_Rect get_rect() const`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::get_rect\(\)%20const;)
* [`SDL_Color get_background_color() const`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::get_background_color\(\)%20const;)
* [`SDL_Color get_foreground_color() const`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::get_foreground_color\(\)%20const;)
* [`SDL_Color get_contour_color() const`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::get_contour_color\(\)%20const;)
* [`SDL_Rect get_text_position(SDL_Surface*) const`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::get_text_position\(SDL_Surface*\)%20const;)

### Setters
* [`void set_rect(SDL_Rect)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::set_rect\(SDL_Rect\);)
* [`void set_rect(int, int, int, int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::set_rect\(int,%20int,%20int,%20int\);)
* [`void set_position(SDL_Rect)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::set_position\(SDL_Rect\);)
* [`void set_position(int, int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::set_position\(int,%20int\);)
* [`void set_text_pos(int, int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::set_text_pos\(int,%20int\);)
* [`void set_text_color(int, int, int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::set_text_color\(int,%20int,%20int\);)
* [`void set_background_color(int, int, int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::set_background_color\(int,%20int,%20int\);)
* [`void set_contour_color(int, int, int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::set_contour_color\(int,%20int,%20int\);)
* [`void set_size(SDL_Rect)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::set_size\(SDL_Rect\);)
* [`void set_size(int, int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::set_size\(int,%20int\);)

### Others
* [`int update_layout(Screen*, TTF_Font*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::update_layout\(Screen*,%20TTF_Font*\);)
* [`int draw_contour(SDL_Surface*, SDL_Color)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::draw_contour\(SDL_Surface*,%20SDL_Color\);)
* [`int draw(Screen*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::draw\(Screen*\);)
* [`void update(Screen*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::update\(Screen*\);)
* [`bool collide(SDL_Rect) const`](https://github.com/fgrimau/fuzzy-waddle/wiki/Button::collide\(SDL_Rect\)%20const;)
