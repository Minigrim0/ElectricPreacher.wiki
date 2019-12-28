# The Screen class
Handle all the screen/window related things, such as creating it,
naming it, loading images, rendering text, setting fullscreen, ...
## Screen Methods

### Constructors
* [`Screen()`](about:blank)
* [`Screen(const Screen&)`](about:blank)
* [`~Screen()`](about:blank)

### Override
* [`Screen& operator=(const Screen&)`](about:blank)

### Getters
* [`int get_height() const`](about:blank)
* [`int get_width() const`](about:blank)
* [`SDL_Window* get_window() const`](about:blank)
* [`SDL_Color get_background_color() const`](about:blank)
* [`TTF_Font* get_font() const`](about:blank)
* [`bool is_running() const`](about:blank)
* [`bool get_key(SDL_Keycode)`](about:blank)
* [`SDL_Rect get_mouse_pos() const`](about:blank)
* [`SDL_Renderer* get_renderer() const`](about:blank)

### Setters
* [`int set_height(int)`](about:blank)
* [`int set_width(int)`](about:blank)
* [`void set_background_color(SDL_Color)`](about:blank)
* [`void set_background_color(Uint8, Uint8, Uint8)`](about:blank)
* [`void toggle_fps_show()`](about:blank)

### Others
* [`int init()`](about:blank)
* [`int build_window()`](about:blank)
* [`SDL_Texture* convert_surface_to_texure(SDL_Surface*)`](about:blank)
* [`int blit(SDL_Texture*, const SDL_Rect*, int, int)`](about:blank)
* [`int blit(SDL_Texture*, const SDL_Rect*, int, int, int)`](about:blank)
* [`int blit(SDL_Texture*, const SDL_Rect*, int, int, int, int)`](about:blank)
* [`int blit(SDL_Texture*, const SDL_Rect*, SDL_Rect)`](about:blank)
* [`void handle_events(SDL_Event*)`](about:blank)
* [`void update_screen()`](about:blank)
* [`void compute_fps()`](about:blank)
