This guide will be going over how to make a basic modded card. It's recommended that you know the basics of programming and C#, but this guide is designed so that you can still follow along relatively easily even if you don't have much experience. We'll be going over how to make the "Rapid Fire!" card from the demo mod, which has the following effect:

`   Fire a Bullet upwards.    `

`   This card has +5 Repeat.  `

This guide will assume you’re using Visual Studio (not Visual Studio Code) with the project template shown in the [[Setting up a Project]] guide. If you’re using a different IDE, the UI may be different, but most of the steps should remain the same. If you want to see the full code for this card, you can find it in the `DemoMod` folder on the main repository [here](https://github.com/Slaith12/SVModHelper/blob/main/DemoMod/RapidFire.cs).

# Creating a New Card Class

To make a new card, you’ll first need to create a new class. The class will essentially serve as the blueprint that the mod helper uses to build your card in-game. To make a new class, right-click the project in the Solution Explorer, then navigate to “Add -> New Item...”. (If you don’t see the Solution Explorer, you can open it by going to the “View” menu at the top and clicking “Solution Explorer”.) Click on it, then create a new class named “RapidFire.cs”.

> <img alt="Finding the Add menu in Visual Studio" src="https://github.com/user-attachments/assets/1a9ba573-652c-4df8-85a9-f7766bb7e1bd" />

You should see a new file showing your new class, as well as some `using` statements at the top. These `using` statements automatically include namespaces for us to use, which gives us access to helpful functions and classes within this file. In addition to the default namespaces provided, we’ll also want to add `using` statements for `SVModHelper`, `SVModHelper.ModContent`, and `Il2CppStarvaders`. It’s also recommended to add an alias for `Il2CppSystem.Collections.Generic`, as mentioned in the [[Setting up a Project]] guide.

> <details>
> <summary>If you're getting errors at this point...</summary>
>
> If the project isn’t set up properly, you may be getting errors on some of these `using` statements. Below are some problems you may run into:
>
> - “I’m getting an error on `using Il2CppStarVaders;`<br>
> This means your project isn’t linked to the `Il2CppScriptAssembly.dll` file, which includes all the game code. First, make sure that file actually exists by opening your file explorer and going to `[game directory]/MelonLoader/`, and check if there’s a folder called `Il2CppAssemblies`. If there isn't, run the game at least once, waiting for the Pengonauts logo to appear on screen. This should generate the assemblies folder and all the needed files. Then, restart Visual Studio. If the folder exists and you’re still having errors, follow the instructions in the [[Setting up a Project]] guide to link the assemblies to the project.
>
> - “I’m getting an error on `using SVModHelper;`<br>
> This means your project isn’t linked to the `SVModHelper.dll` file. Make sure you have it in your mods folder, then follow the instructions in the [[Setting up a Project]] guide to link it to the project.
</details>

On top of adding the namespaces, we also want to have the class inherit from `AModCard`, so that it can be used by the mod helper to create a new card. We do this by adding `: AModCard` on the class definition line.

<details>
<summary>How the code should look after adding `using` statements and inheritance</summary>

```csharp
using System;
using System.Collections.Generic;
using SVModHelper;
using SVModHelper.ModContent;
using Il2CppStarVaders;
using Il2CppCollections = Il2CppSystem.Collections.Generic;

namespace DemoMod
{
	public class RapidFire : AModCard
	{
	}
}
```
</details>

You may notice the program is showing an error after adding `AModCard`. This is because when making a card class, you'll be required to define certain properties for it, as shown when hovering over the error.

> <img alt="Hovering over error" src="https://github.com/user-attachments/assets/a40a7542-87bc-44a2-af84-13a11d01fde4" />
>
> Compiler error showing required properties.

You can automatically add these required properties by using Quick Actions (clicking the light bulb) and selecting “Implement abstract class”.

<details>
<summary>Auto-generated properties after using quick actions</summary>

```csharp
public class RapidFire : AModCard
{
	public override string DisplayName => throw new NotImplementedException();
	public override string Description => throw new NotImplementedException();
	public override Il2CppCollections.HashSet<CardTrait> Traits => throw new NotImplementedException();
	public override ClassName Class => throw new NotImplementedException();
	public override Rarity Rarity => throw new NotImplementedException();
}
```

</details>

C# automatically provides a default implementation for these properties. However, that default will just throw a runtime error if we leave it like that. So, we need to set all these properties ourselves to appropriate values.

# Setting Required Properties

`DisplayName` and `Description` are the text fields shown to the player when the card is displayed. This is where we’d enter the card’s name and what the card does. You can see below how you’d enter this card’s data.

```csharp
public override string DisplayName => "Rapid Fire!";

public override string Description => "Fire a <nobr><sprite=\"TextIcons\" name=\"Bullet\"> <b><color=#FFBF00>Bullet</color></b></nobr> upwards.\n" +
                                     "This card has +5 <b><color=#FFBF00>Repeat</color></b>.";
```

> <details>
> <summary>What's going on in the description there?</summary>
>
> The weird extra symbols you see in the description are tags for unity’s rich text system. They’re what allow the cards to have highlighted keywords and images in their text. The system works similar to HTML, with the tags you see here being the ones most often used in-game.
>
> - \<b>: Bolds the text. Used for all keywords.
> - \<color>: Changes the text’s color. Most keywords use this. You need to indicate the color to use, with the default yellow color being #FFBF00.
> - \<sprite>: Adds an image in the middle of the text. All vanilla sprites use <sprite=\”TextIcons\” name = \”...\”>, with the name being the standard keyword used for the icon (i.e. Flow, Bomb, Shield)
> - \<nobr>: Makes it so that all text within the tag will be on the same line if possible. This is used for icon+keyword pairs so that they stay together.
> - \\" and \\n: These are escape sequences, representing double-quotes and a new line, respectively. These are used since you can't normally put quotation marks or new lines within strings (quotes would simply end the string normally, while new lines would be interpreted as regular spaces), so you must use special symbols to be able to include those in a string.
>   - Escape sequences are not a part of unity's rich text system, but is instead a standard feature for C# strings. You may learn more about them from [Microsoft's C# documentation](https://learn.microsoft.com/en-us/cpp/c-language/escape-sequences?view=msvc-170).
</details>

`Traits`, `Class`, and `Rarity` are all basic properties that are required to be defined for every card. `Traits` determines the basic categories listed for the card (i.e. Attack/Move/Tactic/Junk), `Class` determines what mech class gets access to the card, and `Rarity` determines the rarity. `Class` and `Rarity` both use enum values (standard numbers with labels to denote what the number means), while `Traits` uses a collection (specifically a `HashSet`) to allow multiple values to be defined for it. Below shows appropriate values for the card, as well the recommended way to write them.

```csharp
public override Il2CppCollections.HashSet<CardTrait> Traits => new HashSet<CardTrait>() { CardTrait.Attack }.ToILCPP();

public override ClassName Class => ClassName.Gunner;

public override Rarity Rarity => Rarity.Legendary;
```
> Notice that while the Traits property uses the Il2Cpp HashSet type, we use the standard C# HashSet type, then use the .ToILCPP() helper function provided by the mod helper to convert it into the Il2Cpp type. If you see an error here, it’s likely because you have both `using System.Collections.Generic;` and `using Il2CppSystem.Collections.Generic;` in this file, which causes a name conflict with `HashSet`, as the compiler can’t determine which namespace to use for it.

This is the minimum that’s needed to make a new card that shows up in-game. If you build the program (press CTRL+B, or use the Build menu at the top) and run the mod, you’ll be able to see the new card in the compendium, and, with enough searching, even find it in-game in the encounter rewards.

> <img alt="In-game screenshot of the card" src="https://github.com/user-attachments/assets/633ac1a6-561a-43df-9e5a-898047fea0b1" />

**NOTE**: As of now, using the “Skip Pilots and Unlocks” button in the settings does NOT cause modded cards/artifacts to show as discovered in the compendium. You’ll need to either find the card in-game or edit your save in order to be able to look at the card properly.

# Setting Data & Functionality Properties

Of course, at this point, the card is still missing a lot of stuff. The properties that are explicitly required are not enough to have a full functioning card. We still have the following problems:

- The card costs 0 (this probably wouldn’t be balanced at 0 cost).
- It is not considered a Fire! card by other effects like Fire Everything or Lock n' Load, even though it has "Fire!" in the name.
- It can’t receive any components (where’s the fun in a high-repeat card if you can’t give it extra effects?)
- Most importantly of all, it doesn’t actually do anything! It doesn’t fire a bullet upwards, and it does not have +5 repeat (the card says it should do these things!)

These are all things we need to define within our card class. The card class has many properties beyond the ones already covered that allow us to change the card’s data, give it certain tags for other cards to detect, and add functionality. You can see a list of properties available to change by typing `override` on a new line, and the IDE’s Intellisense will automatically display all of the properties of the card you can modify. (If you want to learn more about how this works, you can read how [polymorphism](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism) works in C#, as that’s the main concept being used for the card/artifact/etc classes).

> <img alt="Intellisense display for AModCard inherited properties" src="https://github.com/user-attachments/assets/8b2cfec8-5d81-4198-ade7-c3b6220b1db5" />
>
> List of properties we can override from AModCard. We only need a few of these for this card!

Let’s start with the cost, as that’s the easiest thing to adjust. Select `ClassBaseCost` in the list, and press enter to have it autocomplete the line (you can also start by typing out the property, and Intellisense will automatically try to find the closest matching results to what you’re typing). Then, simply replace the default value with a reasonable cost for the card (I’ll be setting it to 3). We can also follow a similar process for the repeats: just find the property, add it to the class, and replace the value with what we want it to be.

Next, let’s make the card actually do something when played. For this, we’re going to have to give it a task list that’s executed when the card is played.

All cards, artifacts, and other effects use the task engine when doing anything that affects the board state during an encounter. When we want to do something in an encounter, we pass in tasks to the task engine for it to execute, which also allows other effects to possibly modify and/or respond to the tasks that are executed. We have 4 functions we can override to determine the tasks executed when our card is played: `GetPreSelectionTaskList`, `GetPostSelectionTaskList`, `GetSelections`, and `GetTaskSelectionGroups`. For this card, we only need `GetPreSelectionTaskList`.

> If you want to know the differences between the functions listed above and when each one would be used, check the [[AModCard Class Reference]]. The first 3 functions can be found under "Recommended Properties", while `GetTaskSelectionGroups` is under "Optional Properties".

Let’s start by adding the function to the class, and creating a new task list (using the Il2Cpp list type). We'll be returning this list at the end of the function.

<details>
<summary>Basic skeleton for the task list function</summary>

```csharp
public override Il2CppCollections.List<ATask> GetPreSelectionTaskList(OnCreateIDValue cardID)
{
	Il2CppCollections.List<ATask> taskList = new(); //Create task list

	//add task(s) here

	return taskList;
}
```
</details>

Since the repeats are handled by a separate property, all we need to include in the list is the task to fire a bullet, aptly named `FireBulletTask`. All tasks are classes, so we need to call the constructor to create a new instance. We'll then immediately add this new instance to the list.

<details>
<summary>Task list function with `FireBulletTask` added</summary>

```csharp
public override Il2CppCollections.List<ATask> GetPreSelectionTaskList(OnCreateIDValue cardID)
{
	Il2CppCollections.List<ATask> taskList = new(); //Create task list

	taskList.Add(new FireBulletTask()); //add task(s) here

	return taskList;
}
```
</details>

When you type out `FireBulletTask` and add the parentheses, you’ll see a list of parameters you can pass into the class constructor (if it disappeared, you can get it again by typing and deleting a comma inside the parentheses). These let us modify the task if we want to do something different from its default behavior, like fire in a different direction, have a different strike effect, or something else.

> <img alt="Parameter list for FireBulletTask" src="https://github.com/user-attachments/assets/a21acf00-2225-41a1-8338-2ed9a8c1dd76" />
> 
> All parameters available for `FireBulletTask`. This task is quite customizable! Most tasks have fewer parameters than this.

By default, it’s behavior is identical to how the normal "Fire!" card works (firing a bullet upwards, which strikes the first entity it collides with). This is exactly what we want here, so we can leave it in its default state.

However, due to a quirk with the Il2Cpp conversion process, we still need to pass a value to the `animationSourceCoord` parameter. This is because it uses the `Nullable` type, which, as the name suggests, is a type that you’re supposed to be able to set to null. As such, it’s used in many places of the game’s code for parameters that have a default value. However, if you pass null into any of these `Nullable` parameters (or, more accurately, let the parameter default to null), the program will throw an error at runtime. In this case, we need to pass a value in for that parameter.

We still want it to use the default value, so we can just pass in `new()` (this is a shorthand for the class’s constructor, which we can use to save on typing in this case). This will effectively give the same result as `null`, but it won't throw an error.

<details>
<summary>Complete task list function</summary>

```csharp
public override Il2CppCollections.List<ATask> GetPreSelectionTaskList(OnCreateIDValue cardID)
{
	Il2CppCollections.List<ATask> taskList = new();

	taskList.Add(new FireBulletTask(animationSourceCoord: new())); //add task(s) here

	return taskList;
}
```
</details>

With that done, we now have a functional card that fires a bullet when played, and has +5 repeats. You can try testing it out in-game to make sure it works. However, we still have some other things to take care of before the card is fully finished.

First off is its interaction with cards like Fire Everything and Lock n’ Load. These cards are supposed to interact with cards with “Fire!” in their name, and our card would be one of them. However, in order for these cards to detect this, we need to add a trait to the card that marks it as a “Fire!” card. We do this with the `HiddenTraits` property, which contains all the traits of the card that are not shown on the trait display for the card.

There are also some smaller things to handle, like adding info boxes for **Bullet** and **Repeat** on the more info screen. We should also the fact that this card can only be used if a mech is on the field. (This is relevant if we want any Keepers to get access to this card, notably Garu. It’s also just good practice to mark this for any appropriate cards.) With all the properties we’ve added so far, our class should look something like this right now.

<details>
<summary>The full class so far</summary>

```csharp
public class RapidFire : AModCard
{
	//Required properties
	public override string DisplayName => "Rapid Fire!";

	public override string Description => "Fire a <nobr><sprite=\"TextIcons\" name=\"Bullet\"> <b><color=#FFBF00>Bullet</color></b></nobr> upwards.\n" +
	                                    "This card has +5 <b><color=#FFBF00>Repeat</color></b>.";

	public override Il2CppCollections.HashSet<CardTrait> Traits => new HashSet<CardTrait>() { CardTrait.Attack }.ToILCPP();

	public override ClassName Class => ClassName.Gunner;

	public override Rarity Rarity => Rarity.Legendary;

	//Other properties (still important!)
	public override Il2CppCollections.HashSet<CardTrait> HiddenTraits => new HashSet<CardTrait>() { CardTrait.Fire }.ToILCPP();
	public override Il2CppCollections.HashSet<MoreInfoWordName> MoreInfoWords => new HashSet<MoreInfoWordName>() { MoreInfoWordName.Bullet, MoreInfoWordName.Repeat }.ToILCPP();
	public override int ClassBaseCost => 3;
	public override bool RequiresPlayerEntity => true;

	//Main functionality properties
	public override int RepeatAmount => 5;

	public override Il2CppCollections.List<ATask> GetPreSelectionTaskList(OnCreateIDValue cardID)
	{
		Il2CppCollections.List<ATask> taskList = new();

		taskList.Add(new FireBulletTask(animationSourceCoord: new()));

		return taskList;
	}
}
```
</details>

# Component Properties

The last thing we have to handle are the components. Components are handled by using traits to determine what's allowed on the card and what's not. All components are given a set of traits based on what types of cards they should be applicable to or excluded from. Cards are then able to whitelist certain component traits, such that any components with those traits can be applied to the card. They’re also able to blacklist certain traits, as well as allow or block specific components so that they bypass the trait checking.

> See the component guide for more information on how component traits work. [not yet available]

For this card, the following properties are recommended:

```csharp
//Component properties
//There are a lot of components that can work with this card, though there are some we still want to restrict.
public override Il2CppCollections.HashSet<ComponentTrait> AllowedComponentTraits => new HashSet<ComponentTrait>()
{
	ComponentTrait.Basic,
	ComponentTrait.Bullet,
	ComponentTrait.SelectionLess,
	ComponentTrait.Attack
}.ToILCPP();

public override Il2CppCollections.HashSet<ComponentTrait> BlockedComponentTraits => new HashSet<ComponentTrait>()
{
	ComponentTrait.Repeated
}.ToILCPP();

public override Il2CppCollections.HashSet<ComponentName> BlockedComponentNames => new HashSet<ComponentName>()
{
	ComponentName.Fiery
}.ToILCPP();
```

Here, the `AllowedComponentTraits` property will allow any components from the following pools to be applied to the card:
- `Basic` components are components that can generally be applied to any card and don’t require any special conditions from the card.
  - Examples: Tactical, Echo, Chilled
- `Bullet` components assume that the card fires a bullet, and they modify the bullet fired.
  - Examples: Piercing, Breezy
- `SelectionLess` components assume the card doesn’t have any selections, and typically add their own selections.
  - Example: Swift (currently the only component with this trait)
- `Attack` components assume the card is an attack that’s able to destroy entities, and adds an effect based on that.
  - Example: Chain (currently the only component with this trait)

For `BlockedComponentTraits`, the only component type we don’t want is components that add repeats, since the card is already a high-repeat card, so repeat components would be significantly less effective (this blocks components like Echo, Risky, and Boosted).

On top of that, we also want to disallow the “Fire!” component (called `Fiery` internally), since this is already a Fire! card. We can also consider disallowing the “Tactical” component for balance reasons, as the high repeat count on the card may lead to excessive card draw with this component. On the other hand, it can be fun allowing people to get absurd card draw with this 3-cost card. For this guide, we’ll be allowing the Tactical component.

We can re-build the mod and check our changes. If you look in-game and click the “View Possible Components” button on the card’s more info screen, you should see all the following components available for the card:

> <img alt="All possible components for the card" src="https://github.com/user-attachments/assets/5810d2e5-1b58-4142-bcc7-b58c2082780f" />

# Adding a Card Sprite

Finally, let’s get some proper card art rather than using the game’s default placeholder. We can import any image into the game to use as the sprite for any content. For this card, let’s use [this image from the demo mod repository](https://github.com/Slaith12/SVModHelper/blob/main/DemoMod/RapidFire.png) (made by photoshopping the Quick Fire card art).

Copy the image into your project folder and make sure that it has the same name as the class. By default, any modded content will search for a .png with the same name, and if it finds one, it'll use it as its sprite. We also need to make sure the image is included within the build so that the code can find it later. To do this, we go to the file’s properties and set its “Build Action” to “Embedded Resource”.

> <img alt="File properties window in Visual Studio" src="https://github.com/user-attachments/assets/2119a896-8248-47f6-82b4-71301b438246" />
> 
> If you want to learn more about how this works or want more control over how the content finds the image, check the "Adding Custom Images" guide for more information. [not yet available]

Now, if we re-build the mod and open the game, our card should have the new card art!

> <img alt="In-game screenshot of the card, now with card art" src="https://github.com/user-attachments/assets/f575380b-f78d-463e-8720-ce389cf98460" />

And with that, we’ve made a fully complete card for our mod! A lot of the principles that went into making this card can be used for many other types of content you may want to add.

If you want to learn how to make a card that makes use of selections (allowing cards to get additional player input when being played) and trigger effects (allowing cards to do something outside of when they’re played), see the next card guide that covers the Follow Through card. [not yet available]

Alternatively, if you want to review all the properties you can modify for cards and what they may be used for, you can check the [[AModCard Class Reference]].
