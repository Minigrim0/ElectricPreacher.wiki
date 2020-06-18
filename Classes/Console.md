# The Console class
Handles a complete console with text input for the user,
text output from the rest of the game, the drawing of itself and the updating
## Console Methods

###  Constructors
* [`Console()`](https://github.com/fgrimau/ElectricPreacher/wiki/Console::Console\(\))
* [`Console(int, int)`](https://github.com/fgrimau/ElectricPreacher/wiki/Console::Console\(int,-int\))
* [`Console(int, int, int)`](https://github.com/fgrimau/ElectricPreacher/wiki/Console::Console\(int,-int,-int\))
* [`Console(int, int, int, int)`](https://github.com/fgrimau/ElectricPreacher/wiki/Console::Console\(int,-int,-int,-int\))
* [`Console(TTF_Font*)`](https://github.com/fgrimau/ElectricPreacher/wiki/Console::Console\(TTF_Font*\))
* [`~Console()`](https://github.com/fgrimau/ElectricPreacher/wiki/Console::~Console\(\))
* [`Console& operator=(const Console&)`](https://github.com/fgrimau/ElectricPreacher/wiki/Console::Console&-operator=\(const-Console&\))

###  Getters

###  Setters
* [`void set_position(int, int)`](https://github.com/fgrimau/ElectricPreacher/wiki/Console::set_position\(int,-int\))
* [`void set_size(int, int)`](https://github.com/fgrimau/ElectricPreacher/wiki/Console::set_size\(int,-int\))
* [`int set_font(TTF_Font*)`](https://github.com/fgrimau/ElectricPreacher/wiki/Console::set_font\(TTF_Font*\))

###  Others
* [`void init(Screen*)`](https://github.com/fgrimau/ElectricPreacher/wiki/Console::init\(Screen*\))
* [`int draw(Screen*) override`](https://github.com/fgrimau/ElectricPreacher/wiki/Console::draw\(Screen*\)-override)
* [`int update(SDL_Event*, Screen*) override`](https://github.com/fgrimau/ElectricPreacher/wiki/Console::update\(SDL_Event*,-Screen*\)-override)
* [`int update_layout(Screen*)`](https://github.com/fgrimau/ElectricPreacher/wiki/Console::update_layout\(Screen*\))
* [`void init_send_button()`](https://github.com/fgrimau/ElectricPreacher/wiki/Console::init_send_button\(\))
* [`void create_entry(Screen*)`](https://github.com/fgrimau/ElectricPreacher/wiki/Console::create_entry\(Screen*\))
