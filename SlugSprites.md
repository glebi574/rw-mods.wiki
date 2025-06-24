# SlugSprites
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
    "tailLength": 6,
    "tailWideness": 2,
    "tailRoundness": 1,
    "body": [
      {
        "order": 0,
        "sprite": "CustomBody"
      }
    ]
  }
}
```
In it:
* `CustomScugName` - name of your custom slugcat(same as `SlugcatStats.Name`), basically the one, you define in SlugBase, as id.
* `atlases` - name of folder inside `slugsprites`, containing atlases for your slugcat.
* `body` - feature you want to modify.