This is a list of all features, you can use to set up sprites and customize looks of your slugcat.
## Slugcat features
* `atlases`(required) - name of folder inside `slugsprites`, containing atlases for your slugcat.
* `tailLength`, `tailWideness`, `tailRoundness` - tail parameters, which function same as DMS ones.
### Supported body parts
* `body` -> `Body`
* `hips` -> `Hips`
* `tail` -> `TailTexture`
* `head` -> `Head`
* `legs` -> `Legs`
* `arm` -> `PlayerArm`
* `terrainHand` -> `OnTopOfTerrainHand`
* `face` -> `Face`
* `pixel` -> `pixel`
* `other` -> `body`*  

All these body parts, except `other`, function and are animated the same way, original sprites do. `other` is attached to body, but only its position is synchronized.
## Sprite features
You can use these features in each sprite you define.
* `sprite`(required) - specifies base name of the sprite, that will be used. That means name of the sprite without suffix, like:
* * `BodyA` -> `Body`
* * `TailTexture` -> `TailTexture`
* * `FaceA0` -> `Face`
* `order`(important) - defines layering and function of that sprite. If not defined, set to `1`. If `0`, replaces original sprite. If bigger than `0`, it will be placed in front of original sprite and other sprites in the same group in order, relative to other sprites' order. Similarly, if lower than `0`, it'll be place behind original sprite in order, relative to other sprites.
* * Defining sprite in group `other` with order `0` won't do anything.
* * Defining multiple sprites in group with order `0` will only save the last one.
* `colorIndex` - used to specify index of custom color, which will be used to color sprite.
* * If order is `0`, it won't do anything.
* `anchorX` - x offset in tiles.
* `anchorY` - y offset in tiles.
* `scaleX` - x scale.
* `scaleY` - y scale.
* `rotation` - rotation.  

Offsets and scales are mostly useful for `other` group, as most of these values for other sprites will be changed by the game. They also don't do anything for tail.