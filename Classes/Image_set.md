# The Image_set class
Image managing trough SDL_rects. Each object represents a 'big'
set of images, divideable into smaller bits
## Image_set Methods

### Constructors
* [`ImageSet()`](https://github.com/fgrimau/ElectricPreacher/wiki/ImageSet::ImageSet\(\))
* [`ImageSet(SDL_Texture*)`](https://github.com/fgrimau/ElectricPreacher/wiki/ImageSet::ImageSet\(SDL_Texture*\))
* [`~ImageSet()`](https://github.com/fgrimau/ElectricPreacher/wiki/ImageSet::~ImageSet\(\))

### Override
* [`ImageSet& operator=(const ImageSet&)`](https://github.com/fgrimau/ElectricPreacher/wiki/ImageSet::ImageSet&-operator=\(const-ImageSet&\))

### Getters
* [`SDL_Texture* get_texture() const`](https://github.com/fgrimau/ElectricPreacher/wiki/ImageSet::get_texture\(\)-const)
* [`const SDL_Rect* get_sub(int, int) const`](https://github.com/fgrimau/ElectricPreacher/wiki/ImageSet::SDL_Rect*-get_sub\(int,-int\)-const)
* [`int blit_sub(Screen*, int, int, int, int) const`](https://github.com/fgrimau/ElectricPreacher/wiki/ImageSet::blit_sub\(Screen*,-int,-int,-int,-int\)-const)
* [`int get_width() const`](https://github.com/fgrimau/ElectricPreacher/wiki/ImageSet::get_width\(\)-const)
* [`int get_height() const`](https://github.com/fgrimau/ElectricPreacher/wiki/ImageSet::get_height\(\)-const)

### Setters

### Others
* [`int set_array()`](https://github.com/fgrimau/ElectricPreacher/wiki/ImageSet::set_array\(\))
