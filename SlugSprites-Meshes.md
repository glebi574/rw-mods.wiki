This page explains how to define your own mesh type and lists features mesh configs have.  

## Definition
1. Create `meshes` folder in `slugsprites` folder.
<img width="83" height="37" alt="image" src="https://github.com/user-attachments/assets/c416e114-529e-429e-aab9-76319a588ceb" />  

2. In that folder create `.json` file with configuration.
<img width="162" height="36" alt="image" src="https://github.com/user-attachments/assets/d181ff49-364e-4308-b205-24dfd5e98b6c" />  

3. Add your mesh configuration in it. Default tail mesh will be used as an example.
```json
"tailDefault": {
    "mapUV": true,
    "triangles": [
      [0, 1, 2],
      [1, 2, 3],
      [4, 5, 6],
      [5, 6, 7],
      [8, 9, 10],
      [9, 10, 11],
      [12, 13, 14],
      [2, 3, 4],
      [3, 4, 5],
      [6, 7, 8],
      [7, 8, 9],
      [10, 11, 12],
      [11, 12, 13]
    ]
  }
```
In it:
* `tailDefault` - name of the mesh type.
* `triangles` - triangles(index sets), used to define mesh.
* `mapUV` - one of the features. If `true`, uv map of the mesh will be created.  

All available features are listed below.  

4. Define method handler with `CustomMesh.UpdateHandler` signature, that will update your mesh. This method will be called on each `DrawSprites` call.
```c#
public static void MyMeshHandler(PlayerGraphics self, RoomCamera.SpriteLeaser sLeaser, RoomCamera rCam, float timeStacker, Vector2 camPos, SlugcatSprites sprites, SlugSpriteData updatedSprite)
{
  Vector2[] verticies = (sLeaser.sprites[_sprite.itail] as TriangleMesh).vertices;
  TriangleMesh tail = sLeaser.sprites[updatedSprite.realIndex] as TriangleMesh;
  for (int i = 0; i < verticies.Length; ++i)
    tail.MoveVertice(i, verticies[i]);
}
```
This method is used by SlugSprites for `tailDefault`. It copies base tail's mesh vertex positions.  

5. Define method, assigning your handler to field with your mesh type name in `MeshHandler.meshHandlers` and subscribe it to `MeshHandler.OnInitialize`.
```c#
public static void Initialize()
{
  MeshHandler.meshHandlers["myMesh"] = Plugin.MyMeshHandler;
}
public void RainWorld_OnModsInit(On.RainWorld.orig_OnModsInit orig, RainWorld self)
{
  orig(self);
  
  MeshHandler.OnInitialize += Initialize;
}
```
6. If everything was done properly, your mesh will be loaded successfully. Most possible issues are logged in `LogOutput.log`. If you get the issue, mentioning mesh lacking handler, make sure you're subscribing your method to event before SlugSprites calls its `PostModsInit` initializer.

## Mesh features
Features you can use in any mesh.
* `triangles`(required) - array with triangles(index sets), used to define mesh. Each triangle mush have 3 indexes.
* `mapUV` - if `true`, uv map of the mesh will be created. By default `false`.
* `compatibleAsOther` - if `false`, mesh can't be assigned to sprites of `other` group. Useful if your mesh depends on base sprite. By default `true`.
* `rotateOrigin` - if `true`, origin vector will be rotated by current rotation of body sprite. By default `false`.
* `firstVertexAsOrigin` - if `true`, base origin position would be first vertex of the mesh. By default `false`.
* `fv2AsOrigin` - if `true`, base origin position would be average of first 2 vertexes. By default `false`.
* `originX` - x origin offset in pixels. By default `0`.
* `originY` - y origin offset in pixels. By default `0`.  

Origin vector is used to define proper origin of your mesh for rotation, as its base origin by default is position of base body sprite. Other origin modes may also help you achieve proper rotation.