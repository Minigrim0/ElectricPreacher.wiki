# The Screen class
### what a mess

This class is there to handle every screen related thing, such as the creation of the window, the calculation of fps, the loading/stretching of images, the time advance,...

## Screen methods

### Basic
* [`Screen()`](about:blank)
* [`Screen(const Screen& screen)`](about:blank)
* [`~Screen()`](about:blank)
* [`Screen& operator=(const Screen& screen)`](about:blank)

### Getters
* [`int get_height() const`](about:blank)
* [`int get_width() const`](about:blank)
* [`std::string get_caption() const`](about:blank)
* [`SDL_Window* get_window() const`](about:blank)
* [`SDL_Color get_background_color() const`](about:blank)
* [`TTF_Font* get_font() const`](about:blank)
* [`bool is_running() const`](about:blank)
* [`bool get_key(SDL_Keycode code) const`](about:blank)
* [`SDL_Rect get_mouse_pos() const`](about:blank)
* [`SDL_Renderer* get_renderer() const`](about:blank)

### Setters
* [`int set_height(int)`](about:blank)
* [`int set_width(int)`](about:blank)
* [`void set_background_color(SDL_Color)`](about:blank)
* [`void set_background_color(Uint8, Uint8, Uint8)`](about:blank)
* [`void set_font(std::string)`](about:blank)
* [`void set_caption(std::string)`](about:blank)
* [`void toggle_fps_show()`](about:blank)

### Others
* [`int init()`](about:blank)
* [`int build_window()`](about:blank)
* [`SDL_Surface* load_image(std::string)`](about:blank)
* [`SDL_Texture* load_texture(std::string)`](about:blank)
* [`SDL_Texture* convert_surface_to_texure(SDL_Surface*)`](about:blank)
* [`SDL_Surface* render_text_blend(std::string)`](about:blank)
* [`SDL_Surface* render_text_blend(std::string, SDL_Color)`](about:blank)
* [`SDL_Surface* render_text_solid(std::string)`](about:blank)
* [`SDL_Surface* render_text_solid(std::string, TTF_Font* font)`](about:blank)
* [`SDL_Surface* render_text_solid(std::string, TTF_Font* font, SDL_Color color)`](about:blank)
* [`int blit(SDL_Texture*, const SDL_Rect*, int, int)`](about:blank)
* [`int blit(SDL_Texture*, const SDL_Rect*, int, int, int)`](about:blank)
* [`int blit(SDL_Texture*, const SDL_Rect*, int, int, int, int)`](about:blank)
* [`int blit(SDL_Texture*, const SDL_Rect*, SDL_Rect)`](about:blank)
* [`void handle_events(SDL_Event*)`](about:blank)
* [`void update_screen()`](about:blank)
* [`void compute_fps()`](about:blank)