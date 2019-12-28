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

###  Setters
* [`void set_position(int, int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::set_position\(int,-int\))
* [`void set_text_size(int, int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::set_text_size\(int,-int\))

###  Others
* [`int draw(Screen*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::draw\(Screen*\))
* [`int update(SDL_Event*, Screen*, TTF_Font*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::update\(SDL_Event*,-Screen*,-TTF_Font*\))
* [`void update_image(Screen*, TTF_Font*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::update_image\(Screen*,-TTF_Font*\))
