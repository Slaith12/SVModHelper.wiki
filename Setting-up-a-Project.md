# Prerequisites

> The modding guides on this wiki assume you have a basic understanding of coding in C#. Additionally, many guides will require you have a basic understanding of inheritance and virtual properties/functions, as they are used extensively when adding new content to the game.

Before you set up a project, make sure you've run the game at least once with MelonLoader installed. This is required for MelonLoader to generate the C# assemblies that contain the game classes and functions you'll be using in the mod.

In order to make mods for the game, you'll need an IDE (integrated development environment) capable of using C#. This guide will be using [Visual Studio](https://visualstudio.microsoft.com/), though any IDE should work if you're more comfortable with a different tool.

# Creating the Project & Setting up References

First, set up the project as detailed by [MelonLoader’s Quick Start guide](https://melonwiki.xyz/#/modders/quickstart). (This guide will be using the provided project template for convenience, though this will still work if you manually set up the project.) Then, add a project reference to the mod helper assembly by right-clicking on the project in the Solution Explorer, then clicking “Add... -> Project Reference -> Browse”. Navigate to the game folder, and select the `SVModHelper.dll` file you installed in the previous guide. (This allows you to use the mod helper's classes and functions in your mod.)

> ![Add menu](https://github.com/user-attachments/assets/e8706580-056d-465a-b479-4706cde23331)
> 
> How to add a project reference

If you manually set up the project, make sure you also have at least the following assemblies included as references (the files can be found in the MelonLoader folder in your game folder). Note that you may need to include additional assemblies if making a more complex mod.

> These assemblies are already included if you used the MelonLoader template

* `...\MelonLoader\net6\0Harmony.dll`
* `...\MelonLoader\net6\MelonLoader.dll`
* `...\MelonLoader\net6\Il2CppInterop.Common.dll`
* `...\MelonLoader\net6\Il2CppInterop.Runtime.dll`
* `...\MelonLoader\Il2CppAssemblies\Il2Cppmscorlib.dll`
* `...\MelonLoader\Il2CppAssemblies\Il2CppScriptAssembly.dll`
* `...\MelonLoader\Il2CppAssemblies\Il2CppSystem.dll`
* `...\MelonLoader\Il2CppAssemblies\Il2CppSystem.Core.dll`
* `...\MelonLoader\Il2CppAssemblies\UnityEngine.dll`
* `...\MelonLoader\Il2CppAssemblies\UnityEngine.CoreModule.dll`

# Start Developing!

Your project should be ready for development now. Make sure to have the main mod class inherit from `SVMod` (also add `using SVModHelper;` to the top of the file so that it can use the mod helper namespace) so that the mod helper can recognize and automatically register your mod’s content. If you get an error when making your class inherit from `SVMod`, it likely means you either aren't using the namespace or you didn’t properly add the mod helper as a reference.

> ![Class inheriting from SVMod (`internal class Core : SVMod`](https://github.com/user-attachments/assets/df98e100-6dca-4a03-a731-bb984dba00f4)
> 
> Make sure the main class inherits from SVMod, NOT MelonMod.

You can now create your own cards/artifacts/components/etc, and the mod helper will automatically register them and add them to the in-game pool. For more detail on how to create modded content, visit the other pages on this wiki, or ask in the StarVaders discord’s #modding channel if the wiki doesn’t have the answers you need. Some recommended places to start are the “Creating a Card” and “Task Engine Basics” guides to get a basic idea of how the codebase works.

## Some Quality of Life Things

StarVaders makes extensive use of various collection types like List and HashSet for lots of things. Due to the way MelonLoader handles Il2Cpp code, any collection types that are used by StarVaders functions and classes do not use the standard type from the `System.Collections.Generic` namespace. Instead, they use a functionally identical but still separate type from the `Il2CppSystem.Collections.Generic` namespace. If you want to be able to use the standard list/collection types in your code while passing any list information to the StarVaders code, it's recommended to create an alias for `Il2CppSystem.Collections.Generic` so that you don't have to type the full namespace whenever you have to specify the Il2Cpp type. You can do this by placing `using Il2CppCollections = Il2CppSystem.Collections.Generic;` at the top of any file that needs to interact with StarVaders code (you may replace `Il2CppCollections` with any name you want). Any guides you see on this wiki, as well as the source code for the mod helper, will be using this alias to save space, so keep this in mind even if you choose not to use the alias.

# Playing your Mod

Once you’re ready to test/play your mod, simply build your project, then copy the .dll file generated to the game’s mods folder.

If you’re using the Visual Studio template provided by MelonLoader, the .dll file will be automatically copied to the mods folder as soon as you build. Otherwise, you can find the .dll file by right-clicking the project, clicking "Open Folder in File Explorer", and navigating to `\bin\[whatever folder is here]\net6.0\[ProjectName].dll` (replace [ProjectName] with the name of your project). If the build folder has a .exe file, or it the folder does not say net6.0, the project is set up improperly. Check the project’s properties and make sure it is set to output a class library for .NET 6.0 (right-click the project, go to "Properties", then make sure it matches the screenshot below).

> ![Output Type: Class Library. Target Framework: .NET 6.0. Target OS: (None)](https://github.com/user-attachments/assets/425c7f46-859b-49a0-9271-f087890e5977)
> 
> Project Properties