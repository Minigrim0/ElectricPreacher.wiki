# The Console class
Handles a complete console with text input for the user,
text output from the rest of the game, the drawing of itself and the updating
## Console Methods

###  Constructors
* [`Console()`](https://github.com/fgrimau/fuzzy-waddle/wiki/Console::Console\(\);)
* [`Console(TTF_Font*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Console::Console\(TTF_Font*\);)
* [`Console(const Console&)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Console::Console\(const%20Console&\);)
* [`~Console()`](https://github.com/fgrimau/fuzzy-waddle/wiki/Console::~Console\(\);)
* [`Console& operator=(const Console&)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Console::Console&%20operator=\(const%20Console&\);)

###  Getters

###  Setters
* [`int set_font(TTF_Font*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Console::set_font\(TTF_Font*\);)

###  Others
* [`int draw(Screen*) override`](https://github.com/fgrimau/fuzzy-waddle/wiki/Console::draw\(Screen*\)%20override;)
* [`int update(SDL_Event*, Screen*) override`](https://github.com/fgrimau/fuzzy-waddle/wiki/Console::update\(SDL_Event*,%20Screen*\)%20override;)
* [`int update_layout(Screen*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/Console::update_layout\(Screen*\);)
