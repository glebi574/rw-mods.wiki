This page describes a process of defining new animation types/subtypes.
## Animations
To create new animation type you have to create class, inheriting `Animation` class, implement its features and some other methods, telling SlugSprites that your animation type exists and how to use it. Subtypes are similar to animation types and created as a means to allow customizing existing animation types even further.
1. Create class, inheriting `Animation` and define following methods. They're required for animation to be defined and function properly.
```c#
public class AnimationWawa : Animation
{
  public AnimationWawa () { }

  public AnimationWawa (Dictionary<string, object> animation)
    : base(animation)
  {

  }

  public override Animation Clone()
  {
    AnimationWawa newAnimation = new();
    CopyBase(newAnimation);

    return newAnimation;
  }

  public override void Initialize(PlayerGraphics self, RoomCamera.SpriteLeaser sLeaser, SlugcatSprites sprites, SlugSpriteData spriteData)
  {

  }

  public override void Update(PlayerGraphics self, RoomCamera.SpriteLeaser sLeaser, RoomCamera rCam, float timeStacker, Vector2 camPos, SlugcatSprites sprites, SlugSpriteData spriteData)
  {

  }
}
```
In this example:
* `AnimationWawa(Dictionary<string, object> animation)` - constructor, that will be called each time your animation type is used in a config. Use it to read custom properties if you have any(see how `Animation` itself does it - GSL has some useful utilities for that) and initialize some values if you need to do so.
* `Animation Clone()` - clone method, that will be called each time animation is assigned to sprite to create new animation with unique set of properties. Remember to copy custom properties you define using this method.
* `Initialize(...)` - method, called on sprite initiation. Use it to modify assigned sprite or to define properties, that require information only available on sprite initiation.
* `Update(...)` - method, called, when sprite is being drawn. Use it to apply your animation.  

2. Define `AnimationType` `ExtEnum` with name of your animation type - it will be used to recognize whenever anyone wants to use animation of that type. You can do that at any point before SlugSprites initialization(before its `PostModsInit` call).
```c#
new AnimationType("Wawa", true);
```

3. Define method, that stores constructor with `AnimationHandler.AnimationNewD`(one was defined earlier in the example) signature of your animation type and subscribe it to `AnimationHandler.OnInitialize`. Name of the key, your constructor is stored at should be same as name of the `ExtEnum` you've defined earlier. It is required, so handler knows how to initialize animations with your animation type.
```c#
public static void Initialize()
{
  AnimationHandler.animationCtors["Wawa"] = animation => new AnimationWawa(animation);
}
public void RainWorld_OnModsInit(On.RainWorld.orig_OnModsInit orig, RainWorld self)
{
  orig(self);
  
  AnimationHandler.OnInitialize += Initialize;
}
```

If everything was done correctly you should be able to successfully use your animation type in animations. Check `LogOutput.log` if anything doesn't work - most issues and their possible solutions, related to animation type definition are logged there.  

Process of defining new subtype is pretty much similar - some methods you have to define would be different, as well as subtype `ExtEnum` you define, but most otherwise process is pretty much same as one, described above. Base classes also have xml documentation for ease of use, so use [AnimationHandler.cs](https://github.com/glebi574/rw-mods/blob/main/slugsprites/AnimationHandler.cs) as a reference.