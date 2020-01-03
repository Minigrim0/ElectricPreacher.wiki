# The Text_input class
Handle a complete text input, drawing, handling events (such as copy/paste), and text keeping
## Text_input Methods
* [`TextInput()`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::TextInput\(\))
* [`TextInput(const TextInput&)`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::TextInput\(const-TextInput&\))
* [`~TextInput()`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::~TextInput\(\))
* [`TextInput& operator=(const TextInput&)`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::TextInput&-operator=\(const-TextInput&\))

###  Getters
* [`bool collide(SDL_Event*) const`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::collide\(SDL_Event*\)-const)
* [`bool collide(int, int) const`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::collide\(int,-int\)-const)
* [`TTF_Font* get_font() const`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::get_font\(\)-const)

###  Setters
* [`void set_position(int, int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::set_position\(int,-int\))
* [`void set_text_size(int, int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::set_text_size\(int,-int\))
* [`void set_font(TTF_Font*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::set_font\(TTF_Font*\))

###  Others
* [`int draw(Screen*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::draw\(Screen*\))
* [`int update(SDL_Event*, Screen*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::update\(SDL_Event*,-Screen*\))
* [`void update_image(Screen*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::update_image\(Screen*\))
* [`void flush(Screen*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::flush\(Screen*\))
