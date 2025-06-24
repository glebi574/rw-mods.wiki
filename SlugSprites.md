SlugSprites supports plenty of features to customize appearance of your custom scug. As of now it depends on SlugBase for custom colors, so only custom slugcats are supported.

## Getting started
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