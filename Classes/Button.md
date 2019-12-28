# The Button class
     Defines a button and its methods (with animations, ...)
## Button Methods

### Constructors
* [`Button()`](about:blank)
* [`Button(const Button&)`](about:blank)
* [`~Button()`](about:blank)

### Operators
* [`Button& operator=(const Button&)`](about:blank)

### Getters
* [`SDL_Rect get_rect() const`](about:blank)
* [`SDL_Color get_background_color() const`](about:blank)
* [`SDL_Color get_foreground_color() const`](about:blank)
* [`SDL_Color get_contour_color() const`](about:blank)
* [`SDL_Rect get_text_position(SDL_Surface*) const`](about:blank)

### Setters
* [`void set_rect(SDL_Rect)`](about:blank)
* [`void set_rect(int, int, int, int)`](about:blank)
* [`void set_position(SDL_Rect)`](about:blank)
* [`void set_position(int, int)`](about:blank)
* [`void set_text_pos(int, int)`](about:blank)
* [`void set_text_color(int, int, int)`](about:blank)
* [`void set_background_color(int, int, int)`](about:blank)
* [`void set_contour_color(int, int, int)`](about:blank)
* [`void set_size(SDL_Rect)`](about:blank)
* [`void set_size(int, int)`](about:blank)

### Others
* [`int update_layout(Screen*, TTF_Font*)`](about:blank)
* [`int draw_contour(SDL_Surface*, SDL_Color)`](about:blank)
* [`int draw(Screen*)`](about:blank)
* [`void update(Screen*)`](about:blank)
* [`bool collide(SDL_Rect) const`](about:blank)
* [`SDL_Rect* m_rect`](about:blank)
* [`SDL_Rect* m_absolute_text_position`](about:blank)
* [`int m_text_position`](about:blank)
* [`bool m_hover`](about:blank)
* [`SDL_Color m_background_color`](about:blank)
* [`SDL_Color m_foreground_color`](about:blank)
* [`SDL_Color m_contour_color`](about:blank)
* [`SDL_Texture* m_image`](about:blank)
* [`bool m_pos_as_text`](about:blank)
* [`TTF_Font* m_font`](about:blank)
