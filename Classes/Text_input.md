# The Text_input class
     Handle a complete text input, drawing, handling events (such as copy/paste), and text keeping
## Text_input Methods
* [`TextInput()`](about:blank)
* [`TextInput(const TextInput&)`](about:blank)
* [`~TextInput()`](about:blank)
* [`TextInput& operator=(const TextInput&)`](about:blank)

###  Getters
* [`bool collide(SDL_Event*) const`](about:blank)
* [`bool collide(int, int) const`](about:blank)

###  Setters
* [`void set_text_size(int, int)`](about:blank)

###  Others
* [`int draw(Screen*)`](about:blank)
* [`int update(SDL_Event*, Screen*, TTF_Font*)`](about:blank)
* [`void update_image(Screen*, TTF_Font*)`](about:blank)
* [`SDL_Texture* m_tex`](about:blank)
* [`SDL_Surface* m_background_image`](about:blank)
* [`SDL_Rect* m_init_size`](about:blank)
* [`SDL_Rect* m_screen_pos_size`](about:blank)
* [`Sint32 m_cursor_pos`](about:blank)
* [`Sint32 m_selection_len`](about:blank)
* [`bool m_is_active`](about:blank)
