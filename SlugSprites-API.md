API of SlugSprites(at least part of it, that I wasn't too lazy to document).
## Events
You can use these to simplify hooks to related methods. They will be called after SlugSprites' own hooks to these methods. Otherwise only difference is that `DrawSprites` and `InitiateSprites` hooks are inside IL hook to properly implement required features.
* `OnInitCachedSpriteNames`
* `OnInitiateSprites`
* `OnDrawSprites`
* `OnAddToContainer`
* `OnApplyPalette`