# The Text_input class
Handle a complete text input, drawing, handling events (such as copy/paste), and text keeping
## Text_input Methods
* [`TextInput()`](https://github.com/fgrimau/ElectricPreacher/wiki/TextInput::TextInput\(\))
* [`~TextInput()`](https://github.com/fgrimau/ElectricPreacher/wiki/TextInput::~TextInput\(\))
* [`TextInput& operator=(const TextInput&)`](https://github.com/fgrimau/ElectricPreacher/wiki/TextInput::TextInput&-operator=\(const-TextInput&\))

###  Getters
* [`bool collide(SDL_Event*) const`](https://github.com/fgrimau/ElectricPreacher/wiki/TextInput::collide\(SDL_Event*\)-const)
* [`bool collide(int, int) const`](https://github.com/fgrimau/ElectricPreacher/wiki/TextInput::collide\(int,-int\)-const)
* [`TTF_Font* get_font() const`](https://github.com/fgrimau/ElectricPreacher/wiki/TextInput::get_font\(\)-const)
* [`bool is_empty() const`](https://github.com/fgrimau/ElectricPreacher/wiki/TextInput::is_empty\(\)-const)

###  Setters
* [`void set_position(int, int)`](https://github.com/fgrimau/ElectricPreacher/wiki/TextInput::set_position\(int,-int\))
* [`void set_text_size(int, int)`](https://github.com/fgrimau/ElectricPreacher/wiki/TextInput::set_text_size\(int,-int\))
* [`void set_font(TTF_Font*)`](https://github.com/fgrimau/ElectricPreacher/wiki/TextInput::set_font\(TTF_Font*\))

###  Others
* [`int draw(Screen*) override`](https://github.com/fgrimau/ElectricPreacher/wiki/TextInput::draw\(Screen*\)-override)
* [`int update(SDL_Event*, Screen*) override`](https://github.com/fgrimau/ElectricPreacher/wiki/TextInput::update\(SDL_Event*,-Screen*\)-override)
* [`void update_image(Screen*)`](https://github.com/fgrimau/ElectricPreacher/wiki/TextInput::update_image\(Screen*\))
* [`void flush(Screen*)`](https://github.com/fgrimau/ElectricPreacher/wiki/TextInput::flush\(Screen*\))
