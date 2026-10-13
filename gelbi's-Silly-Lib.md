[Steam workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3552276389)  
gsl - dependency with features other mods can use. Beyond that it also makes some changes on its own, which include:
* Optimizations of MonoMod methods
* Improved exceptions
* Logging of local state of stack trace when freezes occur
* Changelogs available in game
* Notifications in the main menu  

Remix menu also allows to:
* Log hooks, references, dependency targets, modify and world defs and sprites
* Search for unresolved member references and rooms with broken geo
* Generate diff files for 1.9 Rain World versions
* Check mods' hooks' base methods for changes throughout versions
* Disable `EpicOnlineServices`
* Wrap hooks to prevent init failures (and verify native detours)
* Wrap plugin init methods to trace otherwise untraceable issues
* Use alternate main menu
* Prevent game updates from disabling mods (requires some setup from user)  

Additionally, `customLogs/gslLog.txt` is produced, which contains mod list(with information about source and plugins and assemblies it defines), messages from gsl and errors with timestamp and source(if applicable).  

Main code features:
* Conditions, hooks and other versioning features based on changes in methods between updates
* Dynamic assembly patches
* Fast JSON parsing and serialization
* Custom save file management
* Structures that simplify access to specific mod data
* Unified conversion to string of MonoMod and Reflection members

Other minor fixes:
* Adds `Location` to some manually loaded assemblies.
* Prevents BepInEx Harmony patch from attempting to load same patched assembly twice.

This page describes how to use some general features as well as more complex ones. Most of other simpler code is only described via xml documentation (and most edge cases - in comments in original code).

***

### Contents
1. [Changelogs](https://github.com/glebi574/rw-mods/wiki/gelbi's-Silly-Lib#changelogs)
2. [Notifications](https://github.com/glebi574/rw-mods/wiki/gelbi's-Silly-Lib#notifications)
3. [gslsetup.txt](https://github.com/glebi574/rw-mods/wiki/gelbi's-Silly-Lib#gslsetuptxt)
4. [Versioning features](https://github.com/glebi574/rw-mods/wiki/gelbi's-Silly-Lib#versioning_features)
5. [AssemblyUtils](https://github.com/glebi574/rw-mods/wiki/gelbi's-Silly-Lib#assemblyutils)
6. [SavedDataManager](https://github.com/glebi574/rw-mods/wiki/gelbi's-Silly-Lib#saveddatamanager)
7. [Structures](https://github.com/glebi574/rw-mods/wiki/gelbi's-Silly-Lib#structures)

***

### Changelogs
For changelog of your mod to be available in the game, add `changelog.txt` in the directory of your mod and it'd be inserted as a plain text. You don't have to make gsl a requirement, but changelog will be available in game only if gsl is enabled.
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/d7240323-67ef-4bf5-a32d-984df9ae214d" />

***

### Notifications
Notifications are interactive messages, shown in the main menu, which can be created via `notifications.json` or via code. Notifications are preserved and shown to user until they interact with either of notification's buttons. Temporary notifications can be created via code, which are not preserved after game is closed. Additionally, delegates can be provided in code, which will be invoked when user interact with respective button.  
To send notifications via `notifications.json`, create that file in your mod's directory. It should contain list with objects, each of which has `title` and `message` fields, for example:  
```json
[
  {
    "title": "notification1",
    "message": "message"
  },
  {
    "title": "notification2",
    "message": "message"
  }
]
```
Each title should be unique within your other notifications, as it's used to determine what notifications user saw or interacted with. You can use `"autosplit": true` to automatically split message into lines, otherwise you'd have to specify new line characters manually (each line should be ~68 characters long). There are 2 notification types besides default one, defined by fields notification has.  
If `chance` is defined with `float` value in range (0; 1), each time on startup, notification may be sent with that chance (it will be preserved after being sent).  
If `updateTarget` is defined with `string` value, notification will only be sent when current `modinfo.json` version of your mod is same as that version, while previous recorded version isn't.  
To reset notifications while testing, go to `..\AppData\LocalLow\Videocult\Rain World\gsl-managed\gelbi\sent-notifications.json` and remove data, that matches notifications you sent.  
To send notifications via code, use `Notification.AddNotification` and `Notification.AddTemporaryNotification`. Preserved notifications created this way will be assigned their delegates on method invokation.  
<img width="570" height="352" alt="image" src="https://github.com/user-attachments/assets/af2481f5-0668-4c27-9855-72aaa9e25bcd" />

***

### gslsetup.txt
You can create `gslsetup.txt` in Rain World's directory, which allows to invoke tools when predetermined method is invoked or with other custom conditions. It expects following syntax:
* If line is empty or starts with `//`, it's a comment and is not parsed
* If line is just `ret`, following lines are not processed
* Any other line must start with valid target, followed with `:`, after which tool names are listed separated by `|`. Spacing surrounding separators doesn't matter, tool names are case-insensitive.  

Following example will cause `ScanForBrokenMergedmodsRooms` and `ScanForUnresolvedReferences` to be invoked after `RainWorld.OnModsInit` is invoked:
```
OnModsInit : sbmmr | sur
```
Built-in targets include:
* `Futile` (invoked after `Futile..ctor`, right after `gslsetup.txt` was read)
* `PreModsInit`
* `OnModsInit`
* `PostModsInit`
* `RefreshModsLists`
* `RainWorldGame..ctor`  

Built-in tools include:
* `lar`, `logreferences` - logs all assemblies each loaded assembly references
* `lh`, `loghooks` - logs all hooks
* `ldt`, `logdependencytargets` - logs what mods depend on each enabled mod
* `sur`, `scanunresolvedreferences` - searches assemblies for unresolved member references
* `las`, `logsprites` - logs all cached sprites
* `lmd`, `logmodifydefs` - logs all `\world\modify\` files and their sources
* `lwd`, `logworlddefs` - logs all `\world\` files and their sources
* `sbmr`, `scanmodrooms` - searches mods (except base game ones) for rooms with broken geo
* `sbmmr`, `scanmergedmodsrooms` - searches `mergedmods` for rooms with broken geo
* `profiler.r`, `profiler.reset` - resets profiler data. Requires `Profiler`  

You can add your own targets and tools via code. See `GSLTools` xml documentation.

***

### Versioning features
gsl introduces multiple features, which allow to track method changes on updates, make hooks rely on base methods staying same, etc. These features are accessible via either remix menu or code.  
* `AssemblyMap.Diff` allows to create `diff` file with all changes to methods, limited by defined parameters.
* `AssemblyMap.CompareMethod` allows to know state of the definition in comparison of 1 version to another(but generally you wouldn't need to use it directly).
* `FindChangesForHooks` allows to log base methods of hooks that has changed on updates.  

`VersionSpecific` class implements methods, that simplify version specific hooks, which allow to log warning or prevent hook from being instantiated if base method has changed due to update. To use this feature invoke `VersionSpecific.Update` with required rules and use either of the following:
* `VersionSpecific.new*` - contains most definitions, so generally it should be enough.
* `VersionSpecific.New` - should work for any hook, but requires expression that instantiates hook.
* If neither of previous options work for you, you can use `VersionSpecific.CompareMethod` directly and decide whether to apply hook based on its result.

***

### AssemblyUtils
gsl implements `AssemblyUtils`, main purpose of which is to allow preloader patches to patch dynamically loaded assemblies simultaneously.
* `AddUniversalAssemblyPatch` allows to define patch, that will be applied to all loaded assemblies.
* `AddPatchForAssembly` allows to define patch that will be applied to assembly with specified name.

***

### SavedDataManager
gsl implements `SavedDataManager`, which generalizes saving and loading data at any stage. This class can be used directly, but to simplify management, abstract classes `BaseSavedDataHandler` and `BaseOIBinder` were created. Following is an example usage:  
* Create class that inherits `BaseSavedDataHandler`:
```c#
public class ExampleHandler : BaseSavedDataHandler
{
  public ExampleHandler(string filename) : base(filename) { }

  public ExampleHandler(string[] nestedFolders, string filename) : base(nestedFolders, filename) { }

  public override void BaseLoad()
  {
    // additional logic - for example, parsing variables
  }
}
```
When instantiated, data would be read from assigned save file, written to `data` field and your `BaseLoad` method will be invoked. If you don't need custom logic and will work with data directly, you can rely on `SimpleSavedDataHandler` instead.
* Instantiate your handler or `SimpleSavedDataHandler` and store it:
```c#
exampleHandler = new(["author"], "examplemod");
```
At this point you can access data via `data` field, update it via `Read()`(generally you don't need to do that after instantiation) and save data via `Write()`. To simplifying parsing you can use methods implemented by `Converter.Extensions`.
* Previous steps are enough to manage general data at any point. `BaseOIBinder` allows to bind your saved data handler to option interface in order to automate saving and loading data. To achieve that create class that inherits `BaseOIBinder`, where first generic argument has type of your saved data manager and second generic argument - type of your option interface:
```c#
public class ExampleOIBinder : BaseOIBinder<ExampleHandler, PluginInterface>(manager, oi)
{
  public override void RemixLoad(Dictionary<string, object> data)
  {
    BaseLoad(data);
    // update values in option interface from `data`
  }

  public override void RemixSave()
  {
    // assign values in `data` from option interface
    Write();
  }
}
```
`RemixLoad` provides data loaded from assigned file after remix loads mod's remix settings. It's required that `BaseLoad` is invoked - it assign latest data to respective field and invokes `BaseLoad` implemented in `ExampleHandler`. After that you can update values in option interface with values from `data` or variables you've parsed in your `BaseLoad`.
`RemixSave` is invoked after remix saves settings of your mod. In it you can retrieve values from option interface after user interacted with it and save them to `data`. It's required that `Write` is called after that, as otherwise data won't be saved and values in option interface will be overridden next time it's loaded.  
* Now you only need to instantiate your option interface binder and it would automatically synchronize data saved in assigned file and values stored in option interface:
```c#
pluginInterface = new();
MachineConnector.SetRegisteredOI(Plugin.PLUGIN_GUID, pluginInterface);
new ExampleOIBinder(exampleHandler, pluginInterface);
```
Examples:  
[GSLSettings](https://github.com/glebi574/rw-mods/blob/2201d88b3e3d96534fa328f2d7ff523ebd6e8fe8/gelbi-silly-lib/preloader%5Bseparate%5D/settings.cs#L27) - [GSLOIBinder](https://github.com/glebi574/rw-mods/blob/2201d88b3e3d96534fa328f2d7ff523ebd6e8fe8/gelbi-silly-lib/main.cs#L140)  
[RemixSettings](https://github.com/glebi574/rw-mods/blob/2201d88b3e3d96534fa328f2d7ff523ebd6e8fe8/loading-screen/main.cs#L86) - [OIBinder](https://github.com/glebi574/rw-mods/blob/2201d88b3e3d96534fa328f2d7ff523ebd6e8fe8/loading-screen/main.cs#L431)

***

### Structures
gsl retrieves data you may find useful.
* `RuntimeDetourManager` contains pretty much any information about instantiated hooks.
* `PluginUtils` contains information about plugin assemblies and plugins they define.
* `ModUtils` contains all loaded mods (in a form of 2 dictionaries, which makes search more efficient).  

`PluginUtils` and `ModUtils` together allow to link any mod/plugin/assembly to each other.