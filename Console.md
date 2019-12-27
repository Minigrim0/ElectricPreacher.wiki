# The console class

It's main purpose is to propose to user a tool to communicate with the game. It can be used to interact with the game itself (NPCs, ...) or to interact with the environment (debugging, cheats, ...).

## Console Methods
### Basic
* [`Console()`](about:blank)
* [`Console(TTF_Font*)`](about:blank)
* [`Console(const Console&)`](about:blank)
* [`~Console()`](about:blank)
* [`Console& operator=(const Console&)`](about:blank)

### Getters
* [`...`](about:blank)

### Setters
* [`int set_font(TTF_Font*)`](about:blank)
* [`int set_font(std::string, int)`]( about:blank)

### Others
* [`int draw(Screen*) override`](about:blank)
* [`int update(SDL_Event*, Screen*) override`](about:blank)
* [`int update_layout(Screen*)`](about:blank)