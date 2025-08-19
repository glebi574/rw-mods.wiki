SlugSprites supports plenty of features to customize appearance of your custom scug. Usage of SlugBase is suggested at least for its custom feature color selectors. If you're not using SlugBase, custom colors should still be applied properly, but you'd have to add custom feature color selectors yourself.  

If your sprites have multiple colors and you want all colors to be properly customizable, you should:  
1. Divide your sprite images into multiple, only containing 1 color(with shades of that color, if you have them) you want to customize(can be easily done with paint.net's magic wand tool).
2. Convert your sprite images to white shade, so color can be customized. I've made a tool for that specifically: [convert-to-white-shade](https://github.com/glebi574/convert-to-white-shade).
3. Duplicate your atlases, according to sprite images you've created and change sprite(not image) names in them to be unique, while keeping suffixes in the end, if original ones had them(like `A`, `0`, `B0`, `Dead`, `Stunned`).  

If your sprites don't have any additional colors and you want all colors to be properly customizable, you only need to white shade them, if they aren't white shaded yet(see paragraph `2` above).  

DMS skins will work with SlugSprites. You only need to add config and, if you want, do any of the above.

## Important
* Use sprite names that are not generic - if someone else named their sprite the same, Rain World would only be able to load first occurrence of sprite with that name.
* You can troubleshoot your sprites via `LogOutput.log` - most issues and their possible fixes, are logged there.
* You can configure hot loading in mod's remix menu to not restart the game every time you change something.

## Getting started
### Sprites
1. Create folder `slugsprites` in your mod folder.  
![image](https://github.com/user-attachments/assets/49fdec0f-008b-485e-8bc7-f2e4adbf319f)  
2. In that folder create `.json` file with configuration and put your folder with atlases there. File names don't matter.  
![image](https://github.com/user-attachments/assets/2ad188ab-223b-421a-b88d-8cc9a470f22e)  
3. Use the following configuration as an example:
```json
{
  "CustomScugName": {
    "atlases": "your_scug",
    "body": [
      {
        "order": 0,
        "sprite": "CustomBody"
      },
      {
        "order": 1,
        "sprite": "CustomBody2",
        "colorIndex": 2
      }
    ],
    "hips": [
      {
        "order": 0,
        "sprite": "CustomHips"
      }
    ],
    "tail": [
      {
        "order": 0,
        "sprite": "CustomTailTexture"
      },
      {
        "order": 1,
        "sprite": "CustomTailTexture2",
        "colorIndex": 2
      }
    ],
    "head": [
      {
        "order": 0,
        "sprite": "CustomHead"
      }
    ],
    "legs": [
      {
        "order": 0,
        "sprite": "CustomLegs"
      }
    ],
    "arm": [
      {
        "order": 0,
        "sprite": "CustomPlayerArm"
      }
    ],
    "terrainHand": [
      {
        "order": 0,
        "sprite": "CustomOnTopOfTerrainHand"
      }
    ],
    "face": [
      {
        "order": 0,
        "sprite": "CustomFace"
      }
    ],
    "pixel": [
      {
        "order": 0,
        "sprite": "Custompixel"
      }
    ]
  }
}
```
In it:
* `CustomScugName` - name of your custom slugcat(same as `SlugcatStats.Name`), basically the one, you define in SlugBase, as id.
* `atlases` - name of folder inside `slugsprites`, containing atlases for your slugcat.
* `body`(and other groups) - feature you want to modify. You don't have to list all these features yourself. You only need ones you'll actually use and have sprites for.
* `order` - order in which sprites in group are layered. `0` to replace original sprite.
* `sprite` - base name of your sprite(without suffix). For example, default name for face is `CustomFaceA0`, but you specify `CustomFace`.
* `colorIndex` - index of custom color to be used to color additional(`order` isn't `0`) sprites. For example, `0` is body color, `1` is eye color and next indexes are colors, you've specified in slugbase configuration for slugcat.

See [SlugSprites Features](https://github.com/glebi574/rw-mods/wiki/SlugSprites-features) to learn about all the features.

### Meshes
TBD
```json
"mesh": "tailDefault"
```

### Animations
1. Create folder `animations` in `slugsprites` folder.  
![image](https://github.com/user-attachments/assets/bd997bcb-d034-43ea-9ea3-602a3de0dc28)
2. In that folder create `.json` file, which will store your animations.  
![image](https://github.com/user-attachments/assets/7d631f8c-8759-414c-a21a-0fb35009c88b)
3. Use the following configuration as an example
```json
{
  "CustomAnimationName": {
    "type": "Color",
    "subtype": "RandomPulse",
    "delay": 7,
    "delayMultiplier": 1.2,
    "chanceRange": 280,
    "colorModifiers": [
      ["HSV1", 0, 0.5, 2.2],
      ["HSV1", 0, 3, 0.7],
      ["HSV1", 0, 0.8, 1.6],
      ["HSV1", 0, 4, 0.7]
    ]
  },
  "CustomAnimation2": {
    "type": "Color",
    "subtype": "Wave",
    "transitionSpeed": 0.01,
    "randomOffset": true,
    "colorModifiers": [
      ["HSV1", 0, 0.5, 2],
    ]
  }
}
```
In it:
* `CustomAnimationName` and `CustomAnimation2` - names of your animations. You will use them to apply to your sprites.
* `type` - type of your animation. It determines behaviour and some parameters, you can customize. Other mods can add their own animation types.  

Other parameters are specific to animation and tweak different parameters.  
See [SlugSprites Animations](https://github.com/glebi574/rw-mods/wiki/SlugSprites-Animations) to learn about all features animations have.  

To apply your animation, add this to each sprite, you want to be animated with it:
```json
"animations": ["CustomAnimationName"]
```