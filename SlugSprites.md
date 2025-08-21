<img width="247" height="139" alt="thumbnail" src="https://github.com/user-attachments/assets/a4975f84-ef89-43c8-bf55-f97652fafccf" />

[Steam workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3507791307)

SlugSprites supports plenty of features to customize appearance of your custom scug. Some of its features are modular, meaning someone else can define or code new features using existing API, which you'd be able to use without any code by simply adding dependency.  

Usage of SlugBase is suggested at least for its custom color selectors. If you're not using SlugBase, custom colors should still be applied properly, but you'd have to add custom color selectors yourself. SlugSprites doesn't require SlugBase to work and you can test you configurations even on the base game scugs.  

## Important
* Use sprite names that are not generic - if someone else named their sprite the same, Rain World would only be able to load first occurrence of sprite with that name.
* You can troubleshoot your sprites via `LogOutput.log` - most issues and their possible fixes, are logged there.
* You can configure hot loading in mod's remix menu to not restart the game every time you change something. It'd allow you to dynamically change any sprites, atlases and configs, managed by SlugSprites.

## Table of Contents
* [Getting started](#getting-started)
  * [Sprites](#sprites)
  * [Meshes](#meshes)
  * [Animations](#animations)
* [Feature summary](#feature-summary)
* [Converting sprites & compatibility](#converting-sprites--compatibility)
* [Wiki links](#links)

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
      "other",
    ],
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
* `partOrders` - order in which body parts will be drawn.
* `body`(and other groups) - feature you want to modify. You don't have to list all these features yourself. You only need ones you'll actually use and have sprites for.
* `order` - order in which sprites in group are layered. `0` to replace original sprite.
* `sprite` - base name of your sprite(without suffix). For example, default name for face is `CustomFaceA0`, but you specify `CustomFace`.
* `colorIndex` - index of custom color to be used to color additional(`order` isn't `0`) sprites. For example, `0` is body color, `1` is eye color and next indexes are colors, you've specified in slugbase configuration for slugcat.

See [SlugSprites Features](https://github.com/glebi574/rw-mods/wiki/SlugSprites-features) to learn about all the features.

### Meshes
![slugsprites-preview1](https://github.com/user-attachments/assets/6dab5fb6-e73e-4ce3-b99f-16b1235911c9)

Meshes are defined features, that can de assigned to any non-base sprite. Sprites with assigned mesh would gain unique behavior, defined by that mesh. Meshes require code to add and are less customizable via config than animations, but are easier to code and more flexible. By default all custom tails have assigned default tail mesh.  

See [SlugSprites Meshes](https://github.com/glebi574/rw-mods/wiki/SlugSprites-Meshes) to learn how to add them.

To assign mesh to your sprite, simply add following property with the name of the mesh you want to assign:
```json
"mesh": "tailDefault"
```

### Animations
![slugsprites-preview2](https://github.com/user-attachments/assets/60ba8816-d393-4918-9b79-b096d387e6fa)

Animations are typed features, that can be added to any sprite via config to apply specific behavior to that sprite. Animations themselves also don't require any code.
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
      ["HSV1", 0, 1, 1],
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
      ["HSV1", 0, 1, 1],
      ["HSV1", 0, 0.5, 2],
    ]
  }
}
```
In it:
* `CustomAnimationName` and `CustomAnimation2` - names of your animations. You will use them to apply to your sprites.
* `type` - type of your animation. It determines behavior and some parameters, you can customize. Other mods can add their own animation types.  

Other parameters are specific to animation and tweak different parameters.  
See [SlugSprites Animations](https://github.com/glebi574/rw-mods/wiki/SlugSprites-Animations) to learn about all features animations have.  

To apply your animation, add following property to the sprite:
```json
"animations": ["CustomAnimationName"]
```

## Feature summary
<table>
  <tr><th align="center">Comparer</th><th align="center">Sprites</th><th align="center">Meshes</th><th align="center">Animations</th><th align="center">Animation types</th></tr>
  <tr><td align="center">Definition</td><td align="center">-</td><td align="center">Require code.<br>Customizable</td><td align="center">No code.<br>Customizable<br>(features are defined by type)</td><td align="center">Require code.<br>Not customizable</td></tr>
  <tr><td align="center">Usage</td><td align="center">Very customizable</td><td align="center">Assigned.<br>Uses sprite properties</td><td align="center">Only assigned</td><td align="center">Only assigned</td></tr>
  <tr><td align="center">Features</td><td align="center">Customizable color.<br>Any matrix transformations</td><td align="center">Any dynamic sprite change<br>defined by mesh.<br>Any matrix transformations</td><td align="center">Any dynamic sprite change<br>defined by animation.</td><td align="center">Determines behavior and<br>features of animation</td></tr>
  <tr><td align="center">Reusability</td><td align="center">Config specific</td><td align="center">Reusable</td><td align="center">Reusable</td><td align="center">Reusable</td></tr>
  <tr><td align="center">Code complexity</td><td align="center">-</td><td align="center">Simple</td><td align="center">-</td><td align="center">A bit less simple</td></tr>
</table>

## Converting sprites & compatibility
If your sprites have multiple colors and you want all colors to be properly customizable, you should:  
1. Divide your sprite images into multiple, only containing 1 color(with shades of that color, if you have them) you want to customize(can be easily done with tool, like paint.net's magic wand).
2. Convert your sprite images to white shade, so color can be customized. I've made a tool for that specifically: [convert-to-white-shade](https://github.com/glebi574/convert-to-white-shade).
3. Duplicate your atlases, according to sprite images you've created and change sprite(not image) names in them to be unique, while keeping suffixes in the end, if original ones had them(like `A`, `0`, `B0`, `Dead`, `Stunned`). If you're using working DMS skin, all atlases should already be correct.  

If your sprites don't have any additional colors and you want all colors to be properly customizable, you only need to white shade them, if they aren't white shaded yet(see paragraph `2` above).  

DMS skins will work with SlugSprites. You only need to add config and, if you want, do any of the above.  

<a id="links"></a>
## Wiki links
* [SlugSprites Features](https://github.com/glebi574/rw-mods/wiki/SlugSprites-Features) - list of all available features, you can use, when defining sprites.
* [SlugSprites Animations](https://github.com/glebi574/rw-mods/wiki/SlugSprites-Animations) - list of all features, available in animations.
* [SlugSprites Meshes](https://github.com/glebi574/rw-mods/wiki/SlugSprites-Meshes) - tutorial on how to define new mesh types.
* [SlugSprites API](https://github.com/glebi574/rw-mods/wiki/SlugSprites-API) - general information about API.
* [SlugSprites Animation API](https://github.com/glebi574/rw-mods/wiki/SlugSprites-Animation-API) - tutorial on how to define new animation types.
* [SlugSprites Examples](https://github.com/glebi574/rw-mods/wiki/SlugSprites-Examples) - example SlugSprites configurations.

![slugsprites-preview3](https://github.com/user-attachments/assets/6c23dfe5-8fce-4fa3-b923-e29274ba0c30)