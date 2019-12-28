# The Console class
     Handles a complete console with text input for the user,
    text output from the rest of the game, the drawing of itself and the updating
## Console Methods

###  Constructors
* [`Console()`](about:blank)
* [`Console(TTF_Font*)`](about:blank)
* [`Console(const Console&)`](about:blank)
* [`~Console()`](about:blank)
* [`Console& operator=(const Console&)`](about:blank)

###  Getters

###  Setters
* [`int set_font(TTF_Font*)`](about:blank)

###  Others
* [`int draw(Screen*) override`](about:blank)
* [`int update(SDL_Event*, Screen*) override`](about:blank)
* [`int update_layout(Screen*)`](about:blank)
* [`TextInput* m_input`](about:blank)
* [`Button* m_send_button`](about:blank)
* [`TTF_Font* m_font`](about:blank)
