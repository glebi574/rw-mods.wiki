API of SlugSprites(at least part of it, that I wasn't too lazy to document).
## Events
Use these, when working with your custom sprites - they return `SlugcatSprites` instance for slugcat, that is being drawn. They are called after SlugSprites' own hooks to these methods.
* `Plugin.OnInitCachedSpriteNames` - caches animated sprite names for base sprites(`FaceStunned` and `FaceDead` can still be set by the game, so, if you're using API, keep that in mind).
* * You can use it to cache your own sprite names, if you're animating something manually.
* `Plugin.OnInitiateSprites` - initiates sprites, tail, if custom one is used and other required custom data.
* * You can use it to initiate something(called every time player is created or enters new room).
* `Plugin.OnDrawSprites` - draws sprites and updates their animation.
* * You can use it to update sprites each tick(including dynamic color change).
* `Plugin.OnAddToContainer` - manages layering.
* * You can use it to change layering(`order` feature pretty much does everything you need though).
* `Plugin.OnApplyPalette` - colors sprites.
* * You can use it to apply room palette and change colors once(it's also called in specific cases, such as hypothermia).
* `AnimationHandler.OnInitiate` - initiates custom `ExtEnum` types for animations.
* * You can use it to initiates custom `ExtEnum` types for your custom animation types.
## Using API
In case you need to use API, add your method, to event you need in `OnEnable` or other initiating method:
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
## Animation API
Following API allows to add custom animation types and subtypes.  

1. Define class, inheriting `Animation` if you want to add new animation type or, similarly, any subtype if you want to add subtype for some animation type.
2. Make constructor, which processes custom fields if you add any customizable settings.
3. Implement required fields of base abstract class.
* If you're adding new animation type, call `CopyBase(newAnimation)` in your `Clone` method, or some properties won't be properly copied.
* `Apply` is called once for color modifiers in `AnimationColor.Initiate`, use it to create color, based on previous one.
* `Initiate` is called once for animations and some subtypes in `InitiateSprites`, use it to initiate custom values, that depend on initiated sprites.
* `Update` is called in `DrawSprites`, use it to process your animation.
4. Define class, inheriting `ExtEnum<YourTypeClass>`, which will store enums with types of your animations.
5. Add you initiation method to `AnimationHandler.OnInitiate` to store your animation types/subtypes, so animation handler can find them.  

See [AnimationHandler.cs](https://github.com/glebi574/rw-mods/blob/main/slugsprites/AnimationHandler.cs) as an example.
## Common features
Some fields and methods you'll most likely use.  

**`int`** `SlugcatSprites.firstSpriteIndex` - index of first additional sprite in `sLeaser.sprites`.  

**`int`** `SlugSpriteData.realIndex` - index of managed sprite in `sLeaser.sprites`.  

**`int`** `SlugSpriteData.groupIndex` - index of base sprite in `sLeaser.sprites`. It's set to `10` for sprites of `other` group, but they don't have actual base sprite.  

**`SlugSpriteData`** `List<SlugSpriteData>.GetSprite(string)` - returns sprite with given base name from list.  

**`SlugSpriteData`** `List<SlugSpriteData>.GetSpriteFull(string)` - returns sprite with given base or default name from list.  

**`SlugcatStats.Name`** `SlugcatSprites.owner` - name of slugcat, to which these sprites belong.  

**`SlugSpriteData`** `SlugcatSprites.Base*` - according base sprite. Will be `null` if no replacement for base sprite was defined.  

**`List<SlugSpriteData>`** `SlugcatSprites.Custom*` - according list with additional sprites. Will be `null` if no additional sprites were defined.  

`_sprite` - class with useful constants for base sprites. Don't use `other` group sprite indexes it has if you don't know what you're doing.
