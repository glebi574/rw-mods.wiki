# Optimize
Someone said that guide for optimizing would be helpful, so there you go. Some of these are only applicable in context of Mono runtime, .NET Framework 4.8 and Rain World, and may not behave same way in different context. I could've omitted some things that I consider obvious which may still be important.

May be obvious, but attempting to optimize everything isn't always beneficial considering time is limited (unless that's style in which you write code), so generally you would only attempt to optimize methods, overhead of which actually matters.

Ranging from least complex to most complex in terms of implementation I'd generalize optimizations as follows:
* Reallocations - simple changes to assignments, locals and field access, which improve efficiency slightly, but usually significant only in tight loops
* General microoptimizations - other low-level optimizations, specific to the way compiler functions. Can require lots of testing and specific knowledge, but allows for significant efficiency gains in some cases
* Multithreading - rewriting parts of the method, that processes lots of data can be beneficial, but can also introduce overhead in new ways, which can make multithreading not worth it. Can also complicate development of that method or abstractions containing data it processes
* Inlining - manually integrating method, which can be significant due to reduction in allocations and method calls. Can be rather complex depending on inlined method and how it's invoked in original method. Can also be bad code due to manual copying of the method's code
* Structural changes - other changes to structure, that can simplify branching or introduce changes that make algorithm slightly faster on average without changes in its logic. Depend on specific method and can require lots of testing
* Algorithm changes - changes in algorithm, that method implements, requiring full knowledge of the algorithm. Efficiency gains are unpredictable. Usually only applicable to math and data processing

You can also think of these as questions you ask when trying to optimize something:
* Is it faster to retrieve the value again or to store it?
* How does compiler interpret this?
* Is there too much data being processed at once?
* How much of underlying method actually needs to be executed?
* What's the most optimal execution flow?
* Can equal model be designed, that's executed faster?

## General optimizations
Mainly, changes in style and tools you use.

* Avoid LINQ - any LINQ structure can be implemented via loops. Using LINQ makes related code at least 10% slower
* Avoid `[.. array1, array2]` concatenation - while `[.. array]` itself would just invoke `.ToArray` or similar, using it to concatenate collections will generate complex loops manually inserting elements one by one, which is especially slow for big collections. Using `Buffer.` for same purpose or similar is much faster
* Avoid recursion - any recursion can be replaced with loop, which is faster most of the time

## Reallocations
Main goal is to apply microoptimizations in order to reduce amount of reallocations and use more efficient instructions when applicable.

Locals are faster to access than fields, but creating and assigning locals isn't free either; methods with no locals should be fastest. Generally, if some field is accessed 4 or more times, it's more efficient to define local and assign value of the field to it and use this local instead.  
Even more reasons to apply this optimization if it's same property or value returned by method you repeatedly access. Similar logic applies to indexing.
```c#
foreach (Creature crit in rooms)
  crit.FirstChunk().pos += creatures[0].FirstChunk().vel;
// becomes
Vector2 vel = creatures[0].FirstChunk().vel;
foreach (Creature crit in rooms)
  crit.FirstChunk().pos += vel;
```

Provide `struct` arguments by reference. Any structure argument is instantiated as new object and constructed each time method is invoked. Providing structure via reference is much faster. [Example](https://github.com/glebi574/rw-mods/blob/f10de155bff1e242f2b32f20bbc36f71fd21a91d/faster-world/world.cs#L591)

You can define locals by reference. This can reduce repeated complex structures when you need to change value you're working with. This can also reduce overhead caused by instantiating structures, which could be referenced instead. [Example](https://github.com/glebi574/rw-mods/blob/f10de155bff1e242f2b32f20bbc36f71fd21a91d/faster-world/world.cs#L706)

If method's optimization is important, you could reuse existing locals and arguments instead of creating new ones, while generally aiming to minimize amount of locals and arguments. Overcomplicates code for minor efficiency gains. [Example](https://github.com/glebi574/rw-mods/blob/f10de155bff1e242f2b32f20bbc36f71fd21a91d/faster-world/world.cs#L153)

## Microoptimizations
Main goal is to minimize instructions and use most efficient ones.

You can chain methods of some classes, like `StringBuilder` and `ILCursor`, which return instance. That reduces repeated access to fields or locals. [Example](https://github.com/glebi574/rw-mods/blob/f10de155bff1e242f2b32f20bbc36f71fd21a91d/gelbi-silly-lib/mods.cs#L182)

`?.` and `??` are compiled into complex structures, but alternatives aren't that much faster, while being more complex.

## Multithreading
Main goal is to multithread tasks when applicable or minimize overhead of thread-safe code.  
Any multithreading introduces overhead, so you generally would only apply it to code that takes more than 2ms.

Arrays are most optimal for multithreading, though not always applicable. Concurrent structures have significantly higher overhead compared to other collections, while `lock`s are even less efficient. Use arrays when you can, avoid concurrent structures, but use them over `lock`s.

If data is only accessed at some point in future, only generated once and is slow to generate, you can make it into `Task` and process it in the background, introducing barely any overhead at startup, while reducing time that would've been spent to generate it when required.

You can multithread filesystem requests for minor efficiency gains. [Example](https://github.com/glebi574/rw-mods/blob/f10de155bff1e242f2b32f20bbc36f71fd21a91d/faster-world-extra/assets.cs#L99)

You can use threads to avoid overhead introduced by filesystem or similar. Usually program's execution doesn't depend on data being written to file, so you can make these asynchronous or run in separate thread. [Example](https://github.com/glebi574/rw-mods/blob/f10de155bff1e242f2b32f20bbc36f71fd21a91d/gelbi-silly-lib/preloader%5Bseparate%5D/writer-thread.cs#L29)

`lock`s based on locals are significantly faster compared to field based ones.

## Inlining
Main goal is to reduce allocations caused by function calls and reduce algorithm, considering context in which it's being inlined. Sometimes you don't have to inline manually and specifying aggressive inlining would work fine on its own (that doesn't apply to optimizations you'd manually apply to algorithm of inlined method).

Inlining simple methods with many arguments reduces overhead slightly, but usually not needed, as compiler can do that itself or if you specify aggressive inlining.

Sometimes inlined method's logic can be changed or integrated in a ways, that reduce overall complexity:
* Branches, requiring conditions that would never be achievable in current context can be reduced
* Inlined conditions can be integrated and restructured in order to reduce branching. [Example](https://github.com/glebi574/rw-mods/blob/f10de155bff1e242f2b32f20bbc36f71fd21a91d/faster-world/math.cs#L212)
* Inlined conditions can be reordered in a way, that reduces minimum execution time
* Inlined method often recalculates values, which you've already calculated and could use instead of recalculating

You can inline math performed on `Vector2` and similar, and modify their fields directly, which saves on both structure copying, whenever argument is provided to operator or other function, and reinstantiation when these objects are copied and reassigned. It's often even better to assign values of these structures' fields to locals and work with them, updating fields of the structure afterwards.

## Structural changes
Main goal is to optimize execution flow.

You can use `goto` to leave nested loops instead of relying on outside condition. Preview C# versions also introduce `break goto`s.
```c#
for (int i = 0; i < 2; ++i) {
  bool isDone = false;
  for (int j = 0; j < 2; ++j)
    if (j == -1) {
      isDone = true;
      break;
    }
  if (isDone)
    break;
}
// becomes
for (int i = 0; i < 2; ++i) {
  for (int j = 0; j < 2; ++j)
    if (j == -1)
      goto _finish;
}
_finish:;
```

You can often reorder conditions and checks you perform, that allow to finish execution earlier. That allows to reduce execution of more complex logic. Reordering these checks from fastest to slowest optimizes flow even further.

There are multiple ways to implement branching based on lots of conditions. Method you choose is often insignificant compared to actual code. Generally you'd just use `if else` if there are less than 8 branches. If there are more branches: `switch` for compile-time constants and variations of it for everything else, like `ExtEnum` or delegate dictionaries.

## Alternatives
C# lets you make choices. Sometimes there is no choice, other solutions are just worse.

Strings are immutable, use `StringBuilder` when you need to concatenate many of them or you'd end up with exponential complexity Rain World's saves have.

`[,]` are faster than `[][]`.

In loops, it's faster to use `Directory.EnumerateFiles` instead of `Directory.GetFiles`.

`Regex.Split` can be replaced with `string.Split`, though there isn't that much efficiency gain, as most of the time is spent on string reallocation.

## Specific optimizations

### Reflection
Reflection should be consistent, sometimes it isn't. When retrieving member, it's supposed to get all members of the class and search through them, but that doesn't happen most of the time. Ideally, you'd retrieve member you need directly with specific modifiers it has, but that doesn't guarantee reflection wouldn't decide to spend a few hundred milliseconds retrieving all members (actual time depends on class and wouldn't be that critical for small classes).

When possible, retrieve `MethodInfo` via `((Delegate)YourMethod).Method` instead of using reflection.

When possible, retrieve delegates of `MethodInfo`s you intend to invoke via `.CreateDelegate`, as `MethodInfo.Invoke` is significantly slower.

If you really want, you can emit `ldtoken`s via preloader patches or generate assembly with them to avoid using reflection.

### MonoMod
MonoMod offers multiple hook types, which serve specific needs. You can range them from fastest to slowest by:
* Application time - `NativeDetour` > `Detour` > `Hook` > `ILHook` - native detours mainly just replace function pointer; other detour types need to generate wrapper methods and IL hooks reapply their entire chain each time new IL hook is applied
* Invocation time - `NativeDetour` > `Detour` = `ILHook` > `Hook` - less significant metric, as introduced overhead is usually small. Native detours replace pointer to method completely, making their invocation as fast as original method's; other detour types use wrappers

Most of the time you wouldn't use detours though. They are most efficient if you're implementing optimized rewrites of methods, but you have to ensure compatibility with other mods.

You can emit method calls directly via `.Emit(OpCodes.Call, methodInfo)` instead of using `.EmitDelegate(method)`. Latter should produce same result for static methods, but sometimes it doesn't. Still, it's much simpler to use latter if you need to emit instance method. Also, `.EmitDelegate` doesn't return cursor, so you can't chain emits after it.

## Hidden optimizations
Not optimizations you'd need to implement yourself, but some things compiler will automatically optimize, so you don't have to worry about them.

String concatenation chains are converted to `string.Concat` invocation, so `string1 + string2 + .. + stringN` will be compiled into `string.Concat(string1, string2, .., stringN)`.

## Lies
Sometimes compiler doesn't produce what you expect it to, so you have to manually write more optimal code.

As mentioned earlier, `[.. A, B]` concatenation doesn't use concatenation methods, but fills array via loop instead.

Switch expressions and type based switch statements are often just `if else` wrappers.

## Cursed
Evil code.

You can apply attributes to lambdas.
```c#
Action method = [MethodImpl(MethodImplOptions.AggressiveInlining)] () => { };
```

In some cases you can inline method, that's invoked multiple times as a code that can only be branched to via `goto` with additional variable determining where to branch to after inlined method is executed and theoretically that should be faster than alternatives.
```c#
bool mark = false;
if (condition1)
  goto _f1;
_ret1:
// ...code
mark = true;
if (condition2)
  goto _f1;
_ret2:
// ...code
return;
_f1:
// ...code
if (mark)
  goto _ret2;
else
  goto _ret1;
```