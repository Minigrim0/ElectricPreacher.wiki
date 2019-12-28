# The Screen class
Handle all the screen/window related things, such as creating it,
naming it, loading images, rendering text, setting fullscreen, ...
## Screen Methods

### Constructors
* [`Screen()`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::Screen\(\);)
* [`Screen(const Screen&)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::Screen\(const%20Screen&\);)
* [`~Screen()`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::~Screen\(\);)

### Override
* [`Screen& operator=(const Screen&)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::Screen&%20operator=\(const%20Screen&\);)

### Getters
* [`int get_height() const`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::get_height\(\)%20const;)
* [`int get_width() const`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::get_width\(\)%20const;)
* [`SDL_Window* get_window() const`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::get_window\(\)%20const;)
* [`SDL_Color get_background_color() const`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::get_background_color\(\)%20const;)
* [`TTF_Font* get_font() const`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::get_font\(\)%20const;)
* [`bool is_running() const`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::is_running\(\)%20const;)
* [`bool get_key(SDL_Keycode)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::get_key\(SDL_Keycode\);)
* [`SDL_Rect get_mouse_pos() const`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::get_mouse_pos\(\)%20const;)
* [`SDL_Renderer* get_renderer() const`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::get_renderer\(\)%20const;)

### Setters
* [`int set_height(int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::set_height\(int\);)
* [`int set_width(int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::set_width\(int\);)
* [`void set_background_color(SDL_Color)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::set_background_color\(SDL_Color\);)
* [`void set_background_color(Uint8, Uint8, Uint8)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::set_background_color\(Uint8,%20Uint8,%20Uint8\);)
* [`void toggle_fps_show()`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::toggle_fps_show\(\);)

### Others
* [`int init()`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::init\(\);)
* [`int build_window()`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::build_window\(\);)
* [`SDL_Texture* convert_surface_to_texure(SDL_Surface*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::convert_surface_to_texure\(SDL_Surface*\);)
* [`int blit(SDL_Texture*, const SDL_Rect*, int, int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::blit\(SDL_Texture*,%20const%20SDL_Rect*,%20int,%20int\);)
* [`int blit(SDL_Texture*, const SDL_Rect*, int, int, int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::blit\(SDL_Texture*,%20const%20SDL_Rect*,%20int,%20int,%20int\);)
* [`int blit(SDL_Texture*, const SDL_Rect*, int, int, int, int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::blit\(SDL_Texture*,%20const%20SDL_Rect*,%20int,%20int,%20int,%20int\);)
* [`int blit(SDL_Texture*, const SDL_Rect*, SDL_Rect)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::blit\(SDL_Texture*,%20const%20SDL_Rect*,%20SDL_Rect\);)
* [`void handle_events(SDL_Event*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::handle_events\(SDL_Event*\);)
* [`void update_screen()`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::update_screen\(\);)
* [`void compute_fps()`](https://github.com/fgrimau/fuzzy-waddle/wiki/Screen::compute_fps\(\);)
