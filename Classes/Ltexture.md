# The Ltexture class
     Temporary class handling texture managing
## Ltexture Methods
* [`LTexture()`](about:blank)
* [`LTexture(const LTexture&)`](about:blank)
* [`~LTexture()`](about:blank)
* [`LTexture& operator=(const LTexture&)`](about:blank)
* [`void free_texture()`](about:blank)
* [`void setColor(Uint8 red, Uint8 green, Uint8 blue)`](about:blank)
* [`void setBlendMode(SDL_BlendMode blending)`](about:blank)
* [`void setAlpha(Uint8 alpha)`](about:blank)
* [`void render(Screen*, int x, int y, SDL_Rect* clip = NULL, double angle = 0.0, SDL_Point* center = NULL, SDL_RendererFlip flip = SDL_FLIP_NONE)`](about:blank)
* [`int getWidth()`](about:blank)
* [`int getHeight()`](about:blank)
* [`SDL_Texture* m_texture`](about:blank)
* [`int m_width`](about:blank)
* [`int m_height`](about:blank)
