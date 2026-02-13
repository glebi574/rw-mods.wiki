[Steam workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3552276389)  
gsl - dependency with features other mods can use. Beyond that it also makes some changes on its own, which include:
* Improved exceptions
* Optimizations of MonoMod methods
* Changelogs available in game  

Remix menu also allows to:
* Log hooks, references and sprites
* Disable `EpicOnlineServices`
* Wrap hooks to prevent init failures (and verify native detours)
* Prevent game updates from disabling mods (requires some setup from user)  

Additionally, `customLogs/gslLog.txt` is produced, which contains mod list(with information about source and plugins and assemblies it defines), messages from gsl and errors with timestamp and source(if applicable).  

This page describes how to use some general features as well as more complex one. Most of other simpler code is only described via xml documentation (and most edge cases - in comments in original code).
## General features
### Changelogs
For changelog of your mod to be available in the game, add `changelog.txt` in the directory of your mod. It'd be inserted as a plain text.
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/d7240323-67ef-4bf5-a32d-984df9ae214d" />