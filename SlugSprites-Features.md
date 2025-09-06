This is a list of all features, you can use to set up sprites and customize looks of your slugcat.
## Slugcat features
* `atlases` - name of folder inside `slugsprites`, containing atlases for your slugcat.
```json
"atlases": "myscug"
```
* `tailLength`, `tailWideness`, `tailRoundness` - tail parameters, which function same as DMS ones.
```json
"tailLength": 6
```
* `colorSets` - array with 4 arrays(for each slugcat) with colors for each feature. Only used in specific cases in multiplayer, when colors can't be customized(jolly AUTO coloring and arena, latter can be done with SlugBase, but will be replaced by this feature).
```json
"colorSets": [
  ["222222", "6a6a6a", "1100a2", "fafafa"],
  ["222222", "6a6a6a", "ffd000", "ffff97"],
  ["222222", "6a6a6a", "ff3c2b", "ff958c"],
  ["222222", "6a6a6a", "00ff50", "96ffb7"]
]
```
* `partOrders` - array with body part names, describing in which order to draw sprites. If not specified, default rain world order is used. If not full(12 elements, as described below), order of unspecified parts may be unpredictable.
```json
"partOrders": [
  "tail",
  "legs",
  "body",
  "hips",
  "arm1",
  "arm2",
  "head",
  "face",
  "terrainHand1",
  "terrainHand2",
  "pixel",
  "other"
],
```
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

*All these body parts, except `other`, function and are animated the same way, original sprites do. `other` is attached to body, but only its position and rotation are synchronized.
## Sprite features
Features, you can use in (almost) any sprite you define.
* `sprite`(required) - specifies base name of the sprite, that will be used. That means name of the sprite without suffix, like:
  * `BodyA` -> `Body`
  * `TailTexture` -> `TailTexture`
  * `FaceA0` -> `Face`
* `order`(important) - defines layering and function of that sprite. If not defined, set to `0`.
  * If `0`, replaces original sprite.
  * If bigger than `0`, it will be placed in front of original sprite and other sprites in the same group in order, relative to other sprites' order. Similarly, if lower than `0`, it'll be place behind original sprite in order, relative to other sprites.
  * You can't define sprites in group `other` with `order` `0`.
  * Defining multiple sprites in group with order `0` will only save the last one.
* `isAsymmetric` - if `true`, `Left*` and `Right*` versions of sprites will be used instead, similarly to how it works in DMS. Can only be applied to `head`, `arm`, `terrainHand` and `face`.
* `mesh` - used to assign mesh to sprite.
  * Can't assign mesh to sprites with order `0`.
  * By default custom tails are assigned `tailDefault` mesh.
```json
"mesh": "tailDefault"
```
* `animations` - used to assign animations to sprite.
  * Assign only 1 animation of each type - all of them are processed, but only last animation of each type matters(it may also lead to unexpected behavior).
```json
"animations": ["YourCustomAnimationName"]
```
* `colorIndex` - used to specify index of custom color, which will be used to color sprite.
* `anchorX` - x offset in tiles.
* `anchorY` - y offset in tiles.
* `scaleX` - x scale.
* `scaleY` - y scale.
* `rotation` - rotation.  

Offsets and scales are applied on top of ones, assigned by the game and are not applied to base sprites. If mesh is assigned to sprite, offsets are in pixels, rather than tiles.