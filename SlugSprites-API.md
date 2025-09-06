API of SlugSprites(at least part of it, that I wasn't too lazy to document). Most features you should use are already described in xml documentation though.
## Using API
Even if config isn't enough, most things can already be implemented via existing features, such as [animations](https://github.com/glebi574/rw-mods/wiki/SlugSprites-Animation-API) and [meshes](https://github.com/glebi574/rw-mods/wiki/SlugSprites-Meshes). I'd recommend using them, as they're already sprite specific(which simplifies processing) and generalized, allowing them to be used by anyone for any sprite.  

But in case you need to use API, add your method, to event you need in `OnEnable` or other initiating method:
```c#
slugsprites.Plugin.OnInitCachedSpriteNames += Plugin_OnInitCachedSpriteNames;
```
where `Plugin_OnInitCachedSpriteNames` is(method can be automatically generated in vs by pressing TAB after `+=`):
```c#
public void Plugin_OnInitCachedSpriteNames(PlayerGraphics self, SlugcatSprites sprites)
{
  // To only update your slugcat, which you'd want in most cases
  if (sprites?.owner != yourCustomScugStatsName)
    return;
  // Your code ...
}
```
## Events
Use these, when working with your custom sprites - they return `SlugcatSprites` instance for slugcat, that is being drawn. They are called after SlugSprites' own hooks to these methods.
* `Plugin.OnInitCachedSpriteNames` - caches animated sprite names for base sprites(some sprites are set manually by the game, and SlugSprites pretty much relies on original sprite names, so modifying that cache or changing base sprites manually[unless done properly] will break stuff).
  * You can use it to cache your own sprite names, if you're animating something manually.
* `Plugin.OnInitiateSprites` - initiates sprites, tail, if custom one is used and other required custom data.
  * You can use it to initiate something(called every time player is created or enters new room).
* `Plugin.OnDrawSprites` - draws sprites and updates their animation.
  * You can use it to update sprites each tick(including dynamic color change).
* `Plugin.OnAddToContainer` - manages layering.
  * You can use it to change layering(`order` feature pretty much does everything you need though).
* `Plugin.OnApplyPalette` - colors sprites.
  * You can use it to apply room palette and change colors once(it's also called in specific cases, such as hypothermia).
* `AnimationHandler.OnInitiate` - initiates custom `ExtEnum` types for animations.
  * You can use it to initiates custom `ExtEnum` types for your custom animation types.
## Common features
Some fields and methods you'll most likely use. Most fields you should use are already described in xml documentation.  

**`int`** `SlugcatSprites.firstSpriteIndex` - index of first additional sprite in `sLeaser.sprites`.  

**`int`** `SlugSpriteData.realIndex` - index of managed sprite in `sLeaser.sprites`.  

**`int`** `SlugSpriteData.groupIndex` - index of base sprite in `sLeaser.sprites`. It's set to `10` for sprites of `other` group, but they don't have actual base sprite.  

**`SlugSpriteData`** `List<SlugSpriteData>.GetSprite(string)` - returns sprite with given base name from list.  

**`SlugSpriteData`** `List<SlugSpriteData>.GetSpriteFull(string)` - returns sprite with given base or default name from list.  

**`SlugcatStats.Name`** `SlugcatSprites.owner` - name of slugcat, to which these sprites belong.  

**`SlugSpriteData`** `SlugcatSprites.Base*` - according base sprite. Will be `null` if no replacement for base sprite was defined.  

**`List<SlugSpriteData>`** `SlugcatSprites.Custom*` - according list with additional sprites. Will be `null` if no additional sprites were defined.  

`_sprite` - class with useful constants for base sprites. Don't use `other` group sprite indexes it has if you don't know what you're doing.
