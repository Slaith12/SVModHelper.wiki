# Development Questions

### When I change something with one of the cards/artifacts/etc, it doesn't seem to work properly. What's going on?
If you save the game in the middle of an encounter, then change some of the functionality of some content in your mod, the changes usually won't be applied until you exit out of the encounter and enter a new one. This is because internally, the game creates a copy of all your cards/artifacts/etc when you enter an encounter, which all contain a copy of the functionality associated with it, so modifying the original item doesn't affect those copies.

If you want to easily back out of an encounter without finishing it or restarting the run, you can go to your save folder, delete `encountermodels.txt`, then go to `rundata.txt` and set `CurrentScene` to 9 (which is the encounter select scene).

### How can I figure out what tasks/conditions are available for me to use?
MelonLoader automatically exposes all classes in the game’s code when you install it. You can use a C# debugger like [dnSpy](https://github.com/dnSpyEx/dnSpy) to view the game’s assembly and see what classes are available. You can find the assembly in `[GameFolder]/MelonLoader/Il2CppAssemblies/Il2CppScriptAssembly.dll`. All task classes will end with “Task”, and all condition classes will end with “Condition”. Note that MelonLoader’s assemblies will only contain class/method headers, and will not contain any useful method bodies.

### I’m getting a `NullReferenceException` from StarVaders functions/constructors, and I’m not sure why.
If the function has any `Nullable<>` parameters, those will need to be initialized with some value in order to work correctly (MelonLoader throws an error if you pass `null` to those parameters, and `Nullable<>` parameters in the game’s code use `null` as the default). If you want to use the game’s default value for these parameters, you can just pass in `new()` to those parameters. This is essentially the same as passing in null, but it doesn’t cause MelonLoader to throw an error.

### How can I modify an existing card?
The mod helper has a set of ContentModification classes that can be used to modify existing content. You can use them by overriding `LateRegisterMod()` in your core SVMod class, and using the `RegisterContentMod()` method. You can see some examples of this in the [Demo Mod](https://github.com/Slaith12/SVModHelper/blob/main/DemoMod/Core.cs).

### How do I find what the player targeted in a Selection?
Use `new TargetValue()` to get the selected object. Most of the time, the selected object will be of type `Coord` (if it’s a tile on the board; entity selections also use this) or `CardID` (if it’s a card in hand). You can get a direction selection (like with Bash) by using `DirectionSelectionCondition`, and you can get an extra selection (like with Jab) by using `ExtraSelectionCondition`.

If you’re using multiple sequential selections (like with Airlift), you can get a specific selection by passing a parameter to `new TargetValue()`. The default value is 0, which targets the most recent selection; a value of 1 would target the selection before that, and so on. For example, with Airlift, `TargetValue(1)` would return the position of the selected entity, and `TargetValue(0)` would return the selected destination.

### How do I get an entity to channel Doom?
Channelling doom is treated as a delayed attack, similar to Shooter or Rocketeer’s ability. To get an entity to channel doom, use `AddEntityDelayedAttackTask` with `AbductionDelayedAttack`.
