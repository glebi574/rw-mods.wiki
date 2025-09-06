This is a list of all animation types and their features you can use to define custom animations with configuration.  

## Base
These features are common among all animation types.
* `type` - type of the animation. Mods can add their own animation types.
## Color animations
Animation, specified by `type` having value `Color`.  
* `subtype` - subtype of the color animation.
* `colorModifiers` - list of color modifiers, which set different points of color animation.
```json
"colorModifiers": [
    ["HSV1", 0, 0.5, 2.2],
    ["HSV1", 0, 3, 0.7],
    ["HSV1", 0, 0.8, 1.6],
    ["HSV1", 0, 4, 0.7]
  ]
```
Each color modifier is a list of 4 elements. First element is type of color modifier, next 3 elements are used by color modifier to create new color, based on previous one(base color for the first color modifier is base sprite color). This creates animation, consisting of `N` color points, where `N` is amount of color modifiers.
### Color Modifiers
This is a list of available color modifier types and what they do.
* `HSL1` - modifies color, based on its HSL version.
* `HSLB` - same as `HSL1`, but base color is always base sprite color.
* `HSV1` - modifies color, based on its HSV version.
* `HSVB` - same as `HSV1`, but base color is always base sprite color.
> `[0]` - hue offset. Cycled.  
> `[1]` - saturation multiplier. Capped.  
> `[2]` - value multiplier. Capped.  

Next is the list of subtypes of color animation and their features.
### RandomPulse
Randomly pulses. Each pulse starts the animation and plays it till the last point in animation.
* `delay` - delay in ticks before switching to next animation point. By default `5`.
* `delayMultiplier` - delay multiplier. Delay is effectively multiplied by `delayMultiplier ^ (currentAnimationPoint - 1)`. Allows to tweak speed of animation. Set below `1` to make subsequent delay shorter and above `1` to make subsequent delay longer. By default `1`.
* `chanceBase` - base random chance of triggering pulse. By default `2`.
* `chanceRange` - base random range of each roll. Chance of triggering animation would be `chanceBase / chanceRange`. If `chanceRange` is below `chanceBase`, pulse will be triggered each time animation of previous one ends. By default `100`.
### Wave
Smoothly transitions between animation points.
* `transitionSpeed` - rate at which animation is progressed from `0` to `1`. There are `40` ticks each second, so `transitionSpeed` of 0.025 will switch to next animation point in 1 second. By default `0.01`.
* `transitionOffset` - each animation will start with at this transition level. By default `0`.
* `equalOffset` - if `true`, default transition will increase for each subsequent sprite with that animation by `1 / N`.
* `randomOffset` - if `true`, randomizes starting transition point of each animated sprite. Otherwise all sprites with that animation will transition at the same time. Overrides any other kind of default offset. By default `false`.
## Position animations
Animation, specified by `type` having value `Pos`.  

...  
Not implemented.
## Element animations
Animation, specified by `type` having value `Element`.  

...  
Not implemented.