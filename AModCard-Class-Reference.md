To make a custom card, you'll need to create a new class that inherits from AModCard (it is recommended to make this new class public, though it is not required).

The AModCard class contains all of the data used to make a new card, as well as some helper functions to make certain aspects of card creation easier. In order to define data for a modded card, you'll need to override various properties or functions of the class.

This page lists all of the properties and functions you can overwrite in the AModCard class. It does not contain any full examples for how to make a card. If you want a structured guide on how to make cards, check the [[Beginner's Guide|Your First Card (Beginner Guide)]] (which covers the [Rapid Fire!](https://github.com/Slaith12/SVModHelper/blob/main/DemoMod/RapidFire.cs) card from the demo mod) or the [[Intermediate Guide|]] (which **has not yet been written**, but will cover the Follow Through card from the demo mod). The beginner's guide is targeted towards people who don't have much experience with C#, and it explains how to use C# and Visual Studio at the same time as showing how to make a card. Meanwhile, the intermediate guide assumes you're already familiar with C# and your IDE, and it focuses more on how to make a card and what tools you can use while making it.

# Required Properties

You'll be required to overwrite the following properties when making a card.

* `DisplayName` and `Description`: The in-game name and description that displays for the card. These use unity’s rich text system, allowing for different effects and images to be added to the text.
  * NOTE: Localization is currently not supported for modded content. All text will be the same for all languages.

> ![Example DisplayName and Description](https://github.com/user-attachments/assets/c363e43d-01c7-49dd-bfc8-1efba98e34f2)
>
> Example `DisplayName` + `Description`. Notice the rich text tags used in the description.

* `Class`: The mech class that the card belongs to.
  * This property uses an enum value of type `ClassName`. The possible values are `Neutral`, `Gunner`, `Melee` (Stinger), `Mystic` (Keeper), and `UniquePack` (see the Custom Packs guide for more information on packs).
* `Rarity` (self-explanatory).
  * The standard rarities for cards are `Rarity.Common`, `Rarity.Rare`, and `Rarity.Legendary`. These rarities will allow the card to be obtained normally through rewards and other effects that create random cards.
  * You can also use `Rarity.Starter`, `Rarity.Created`, or `Rarity.Junk` to indicate that a card shouldn’t be obtainable from a random reward, but can be obtained either as part of a pilot’s starter deck or as an effect from another card/artifact (these 3 rarities are functionally the same, though they do affect the sorting order in the compendium).
    * NOTE: Giving a card the Junk *rarity* does not make it considered to be a Junk card. It must have the Junk *trait* to be considered a Junk card by other cards/artifacts.
  * Any other rarity will be invalid and cause the card to not appear in the compendium
    * If this is intended, it’s recommended to use `Rarity.TempRemoved`.
* `Traits`: A list of traits that the card has (i.e. Attack/Tactic/Move/Junk).
  * This uses the HashSet type, which is a collection type. Due to the way MelonLoader handles Il2Cpp types, any collection type used in-game must use a variant from the `Il2CppSystem.Collections.Generic` namespace (as mentioned in the [[Setting up a Project]] guide). For any content properties, the recommended way to create this type of collection is by creating a standard C# collection, then using the `.ToILCPP()` helper function to convert it to its Il2Cpp version.

> ![Example trait set](https://github.com/user-attachments/assets/224ae842-10ac-4b5f-9f28-794e5dbdecf6)
>
> Example trait set. This uses the [C# Collection Initializer](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/object-and-collection-initializers#collection-initializers) to simplify the code. Keep in mind that in this screenshot, `Il2CppCollections` is an alias for `Il2CppSystem.Collections.Generic` as described in the Quality of Life section of the [[Setting up a Project]] guide.

# Recommended Properties

You'll not be required to overwrite these properties, however it is highly recommended you overwrite most if not all of them, as they provide important data and functionality for the card.

* `ClassBaseCost`: The cost of the card. Defaults to 0.
* `[Allowed/Blocked]Component[Traits/Names]`: A set of lists that determine what components are allowed to be added to the card. All lists are empty by default.
  * The `ComponentTrait` sets determine what components are allowed to be added based on the traits they have, while the `ComponentName` sets pick out specific components to include/exclude.
  * Priority: `BlockedComponentNames` > `AllowedComponentNames` > `BlockedComponentTraits` > `AllowedComponentTraits`
  * Any components not included in any of the sets are automatically blocked.
* `Get[Pre/Post]SelectionTaskList()` and `GetSelections()`: The actions that happen when the card is played.
  * Any tasks in the `PreSelectionTaskList` are previewed as soon as the card is hovered over, while any tasks in the `PostSelectionTaskList` are only previewed when hovering the final selection.
  * The `PreSelectionTaskList` is executed before the `PostSelectionTaskList`, but **BOTH** task lists are only executed after ALL selections have been made.
  * Do NOT use the `PurgeCardTask` in the task lists to self-purge a card. Instead, use the `IsPurged` property so that the card has the correct visuals, and so that the purge only happens after any repeats.
  * See the “Tasks” and “STGs” sections of the “Task Engine Basics” guide for more details. [not yet available]

# Optional Properties

These properties provide extra data or functionality to the card that can be useful. Not every card will use these properties, but is still good to be aware of them in case your card should use them. These are listed roughly in order of importance.

* `HiddenTraits`: Any traits that a card has that are NOT displayed on the standard trait row.
  * These are traits that other cards/artifacts may search for that are based on the card’s effects or description.
  * Example 1: Any card that may push or pull as part of their effect would have the `CardTrait.Push` or `CardTrait.Pull` hidden traits, respectively
  * Example 2: Any card that contains “Fire!” in its name would have the `CardTrait.Fire` hidden trait
  * Example 3: Any flow card would have the `CardTrait.Flow` hidden trait
    * Note: The flow trait does not automatically grant the flow effect to cards. Instead, that must be added in the `GetTriggerEffects()` function.
* `PilotUnique`: The pilot that the card belongs to, if any. Defaults to None.
  * If the `PilotUnique` and `Class` properties conflict, the card will be unobtainable. However, it will still appear in the compendium under the selected pilot.
* `GetTriggerEffects()`: Any effects that might occur outside of when this card is played.
  * These can be triggered as long as the card is anywhere in play, even if it’s in the draw pile or on the grid as a pickup.
    * If you want them to trigger only when the card is in your hand or only in your discard or somewhere else, you can add `CardInPileCondition` or `CardInHandButNotBeingPlayedCondition` to the trigger effect conditions.
  * Many common trigger effects are available from the `TriggerEffectHelper` class.
  * See the “Trigger Effects” section of the “Task Engine Basics” guide for more details. [not yet available]
* `GetOnCreateTaskList()`: The effects that occur when the card is created during an encounter.
  * This includes when the card is transferred from the campaign deck to the encounter deck at the beginning of the encounter.
  * See the “Tasks” section of the “Task Engine Basics” guide for more details. [not yet available]
* `GetSelectionTaskGroups()`: The actions that happen when the card is played.
  * This is a combined version of the `GetPreSelectionTaskList()`, `GetPostSelectionTaskList()`, and `GetSelections()` functions.
    * If this function is overwritten, the functions above will be unused.
  * Overwriting this allows you to have multiple sets of selections with different actions occurring between each set of selections.
  * Each individual STG follows the same rules as the functions above.
  * See the “STGs” section of the “Task Engine Basics” guide for more details. [not yet available]
* `PlayCondition`: The condition that must be satisfied for the card to be playable.
  * If overwritten, make sure to include the original default condition as part of the new condition.
  * See the “Conditions” section of the “Task Engine Basics” guide for more details. [not yet available]
* `RepeatAmount`: The base number of repeats the card has.
* `IsPurged`: If true, the card purges itself after being played.
* `IsFree`: If true, the card is free by default.
  * Typically, `PlayCardModifiers` are used to make cards free conditionally. There are no vanilla cards that have this property set to true.
    * See the “PlayCardModifiers” section of the “Task Engine Basics” guide for more details. [not yet available]
* `Destination`: The pile the card goes to after being played. Defaults to the discard pile.
  * If the card drops itself as a pickup as part of being played, override this to `Pile.Pickup`. You’ll also need to add a task that drops the card as a pickup to the STGs (either `ThrowExistingPickupTask` or `AddPickupFromCardTask`, depending on if it’s being thrown or just dropped)
* `ContextPreviewType`: The type of preview shown when the card is highlighted in the shop/reward screens. Defaults to None.
  * Example 1: The “Detonator” card uses the `BombCards` preview type.
  * Example 2: The “Chaos Drive” artifact uses the `NonUpgraded` preview type.
* `MoreInfoWords`: Any definition panels that show up in the more info screen of the card.
* `MoreInfo[Cards/Items/Enemies]`: Any cards/items/enemies that are displayed in the more info screen of the card.
* `IsToken`: Indicates whether the card is a token that is only created by other effects.
  * Any card with `IsToken` set to true will not appear in any card rewards or be selected by any effect that creates a random card.
    * This is done by making `IsShowable` default to false. It is not recommended to overwrite `IsShowable` if overriding `IsToken`.
* `IsShowable`: Determines whether the card can be created by any effect that creates a random card. Default is based on card rarity and `IsToken` toggle.
  * Setting this to false will allow a common/rare/legendary card to not appear from random card effects or from card rewards.
    * This is done for Kaia’s Caltrop and treasure cards.
  * Setting this to true will not allow non-common/rare/legendary cards to appear in card rewards, though it will allow them to appear in some effects that create random cards of any rarity.
    * As of v1.1.0, this would only affect the following vanilla cards: Lucky Shot, Recycle, and Theorycraft.
    * It will also affect any other effect that uses `ContentGetter.GetUnlockedCards()` or `ContentGetter.GetRandomUnlockedCards()` as part of its task.
* `CardViewData`: The sprite shown when the card is displayed. Defaults to using an image named `[name of card class].png`, if it exists.
  * If using Visual Studio, in order for an image to be included in the mod project, you must mark the file as an "Embedded Resource" in its properties.<br>
![Example showing image as an Embedded Resource](https://github.com/user-attachments/assets/ab622854-4400-4279-b19d-fa750f01fad9)
  * If you want to have a different file shown, it’s recommended to use the `GetStandardCardViewData()` helper function.
  * See the “Adding Custom Images” guide for more details. [not yet available]
* `IsPowerCellOnly`: If true, the card can only use energy from the battery for its cost.
  * Has no effect on non-Stinger mechs.
* `RequiresPlayerEntity`: If true, the card can only be played when the player has an active mech/summon on the field.
  * Has no effect on non-Keeper mechs.
    * Even if the Gunner or Stinger mech is somehow removed from the field, this property will still be ignored when playing as either of those mechs (there will likely also be a task engine crash as a task tries to use a non-existent mech).
* `HasSpecialCardModel`/`HasSpecialCardViewPrefab`: Unused.
