# The Text_input class
Handle a complete text input, drawing, handling events (such as copy/paste), and text keeping
## Text_input Methods
* [`TextInput()`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::TextInput\(\);)
* [`TextInput(const TextInput&)`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::TextInput\(const%20TextInput&\);)
* [`~TextInput()`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::~TextInput\(\);)
* [`TextInput& operator=(const TextInput&)`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::TextInput&%20operator=\(const%20TextInput&\);)

###  Getters
* [`bool collide(SDL_Event*) const`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::collide\(SDL_Event*\)%20const;)
* [`bool collide(int, int) const`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::collide\(int,%20int\)%20const;)

###  Setters
* [`void set_text_size(int, int)`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::set_text_size\(int,%20int\);)

###  Others
* [`int draw(Screen*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::draw\(Screen*\);)
* [`int update(SDL_Event*, Screen*, TTF_Font*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::update\(SDL_Event*,%20Screen*,%20TTF_Font*\);)
* [`void update_image(Screen*, TTF_Font*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/TextInput::update_image\(Screen*,%20TTF_Font*\);)
