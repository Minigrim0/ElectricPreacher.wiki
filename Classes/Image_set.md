# The Image_set class
Image managing trough SDL_rects. Each objets represents a 'big'
set of images, divideable into smaller bits
## Image_set Methods

### Constructors
* [`ImageSet()`](https://github.com/fgrimau/fuzzy-waddle/wiki/ImageSet::ImageSet\(\);)
* [`ImageSet(const ImageSet&)`](https://github.com/fgrimau/fuzzy-waddle/wiki/ImageSet::ImageSet\(const%20ImageSet&\);)
* [`ImageSet(SDL_Texture*)`](https://github.com/fgrimau/fuzzy-waddle/wiki/ImageSet::ImageSet\(SDL_Texture*\);)
* [`~ImageSet()`](https://github.com/fgrimau/fuzzy-waddle/wiki/ImageSet::~ImageSet\(\);)

### Override
* [`ImageSet& operator=(const ImageSet&)`](https://github.com/fgrimau/fuzzy-waddle/wiki/ImageSet::ImageSet&%20operator=\(const%20ImageSet&\);)

### Getters
* [`SDL_Texture* get_texture() const`](https://github.com/fgrimau/fuzzy-waddle/wiki/ImageSet::get_texture\(\)%20const;)
* [`const SDL_Rect* get_sub(int, int) const`](https://github.com/fgrimau/fuzzy-waddle/wiki/ImageSet::SDL_Rect*%20get_sub\(int,%20int\)%20const;)
* [`int get_width() const`](https://github.com/fgrimau/fuzzy-waddle/wiki/ImageSet::get_width\(\)%20const;)
* [`int get_height() const`](https://github.com/fgrimau/fuzzy-waddle/wiki/ImageSet::get_height\(\)%20const;)

### Setters

### Others
* [`int set_array()`](https://github.com/fgrimau/fuzzy-waddle/wiki/ImageSet::set_array\(\);)
