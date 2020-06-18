# The Screen class
Handle all the screen/window related things, such as creating it,
naming it, loading images, rendering text, setting fullscreen, ...
## Screen Methods

### Constructors
* [`Screen()`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::Screen\(\))
* [`~Screen()`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::~Screen\(\))

### Override
* [`Screen& operator=(const Screen&)`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::Screen&-operator=\(const-Screen&\))

### Getters
* [`int get_width() const`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::get_width\(\)-const)
* [`int get_height() const`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::get_height\(\)-const)
* [`int get_time_elapsed() const`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::get_time_elapsed\(\)-const)
* [`bool is_running() const`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::is_running\(\)-const)
* [`bool get_key(SDL_Keycode)`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::get_key\(SDL_Keycode\))
* [`TTF_Font* get_font() const`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::get_font\(\)-const)
* [`SDL_Rect get_mouse_pos() const`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::get_mouse_pos\(\)-const)
* [`SDL_Window* get_window() const`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::get_window\(\)-const)
* [`SDL_Renderer* get_renderer() const`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::get_renderer\(\)-const)
* [`SDL_Color get_background_color() const`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::get_background_color\(\)-const)

### Setters
* [`void set_width(int)`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::set_width\(int\))
* [`void set_height(int)`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::set_height\(int\))
* [`void set_background_color(SDL_Color)`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::set_background_color\(SDL_Color\))
* [`void set_background_color(Uint8, Uint8, Uint8)`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::set_background_color\(Uint8,-Uint8,-Uint8\))
* [`void toggle_fps_show()`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::toggle_fps_show\(\))

### Others
* [`int init()`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::init\(\))
* [`int build_window()`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::build_window\(\))
* [`SDL_Texture* convert_surface_to_texure(SDL_Surface*)`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::convert_surface_to_texure\(SDL_Surface*\))
* [`int blit(SDL_Texture*, const SDL_Rect*, int, int)`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::blit\(SDL_Texture*,-const-SDL_Rect*,-int,-int\))
* [`int blit(SDL_Texture*, const SDL_Rect*, int, int, int)`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::blit\(SDL_Texture*,-const-SDL_Rect*,-int,-int,-int\))
* [`int blit(SDL_Texture*, const SDL_Rect*, int, int, int, int)`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::blit\(SDL_Texture*,-const-SDL_Rect*,-int,-int,-int,-int\))
* [`int blit(SDL_Texture*, const SDL_Rect*, SDL_Rect)`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::blit\(SDL_Texture*,-const-SDL_Rect*,-SDL_Rect\))
* [`void handle_events(SDL_Event*)`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::handle_events\(SDL_Event*\))
* [`void update_screen()`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::update_screen\(\))
* [`void compute_fps()`](https://github.com/fgrimau/ElectricPreacher/wiki/Screen::compute_fps\(\))
