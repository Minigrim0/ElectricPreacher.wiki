# The Notification class

###  Constructors
* [`Notification()`](https://github.com/fgrimau/ElectricPreacher/wiki/Notification::Notification\(\))
* [`~Notification()`](https://github.com/fgrimau/ElectricPreacher/wiki/Notification::~Notification\(\))

###  Operator
* [`Notification& operator=(const Notification&)`](https://github.com/fgrimau/ElectricPreacher/wiki/Notification::Notification&-operator=\(const-Notification&\))

###  Setters
* [`void set_position(int, int)`](https://github.com/fgrimau/ElectricPreacher/wiki/Notification::set_position\(int,-int\))
* [`void set_icon(SDL_Texture*)`](https://github.com/fgrimau/ElectricPreacher/wiki/Notification::set_icon\(SDL_Texture*\))
* [`void set_width(int)`](https://github.com/fgrimau/ElectricPreacher/wiki/Notification::set_width\(int\))

###  Getters
* [`int get_height() const`](https://github.com/fgrimau/ElectricPreacher/wiki/Notification::get_height\(\)-const)
* [`bool is_alive() const`](https://github.com/fgrimau/ElectricPreacher/wiki/Notification::is_alive\(\)-const)

###  Others
* [`int draw(Screen*) override`](https://github.com/fgrimau/ElectricPreacher/wiki/Notification::draw\(Screen*\)-override)
* [`int update(SDL_Event*, Screen*) override`](https://github.com/fgrimau/ElectricPreacher/wiki/Notification::update\(SDL_Event*,-Screen*\)-override)
* [`void init(Screen*, TTF_Font*)`](https://github.com/fgrimau/ElectricPreacher/wiki/Notification::init\(Screen*,-TTF_Font*\))
