# Installing MelonLoader

In order to use the mod helper, [MelonLoader](https://melonwiki.xyz/#/) must be installed first. It is used as the mod loader that allows the mod helper and any other mods to hook into the game's code. Follow the instructions in the website above to download MelonLoader, and make sure to install the correct version (the mod helper currently uses nightly version 0.7.2 of MelonLoader. If you install a different version, you may run into problems when starting up the game. The game may crash the first few times you open it after installing MelonLoader, but it should fix itself quickly.)

# Installing the Mod Helper

Download the mod helper from the [Releases](https://github.com/Slaith12/SVModHelper/releases) page of this repository. The mod helper, as well as any other mods for the game, should be just a single .dll file. Then, go to the game's files (if you have the game on Steam, the easiest way to do this is by right-clicking it in your games library, then clicking on "Manage -> Browse Local Files"), then placing the .dll file in the "Mods" folder that MelonLoader generated.

If you don't see a "Mods" folder but there is a "MelonLoader" folder, run the game once then try again. If there is no "MelonLoader" folder, make sure you correctly installed MelonLoader in the previous section. If you're still having issues, feel free to ask for help either in the MelonLoader discord (in the #ml-support channel) or in the StarVaders discord (in the #modding channel)

# That's It!

You should be all set up to start playing modded StarVaders. If you want to add any mods, simply place them in the "Mods" folder, and they'll be automatically loaded the next time you play. If you want to remove any mods, simply delete them or move them out of the "Mods" folder (I'd recommend making a separate "Unused Mods" folder outside of the Mods folder for any mods you wish to temporarily disable.)

## Things to Keep in Mind

* When booting up the game with MelonLoader installed, it will first open up a console for MelonLoader before opening the game up. It will also take slightly longer for the game to start once the window opens due to MelonLoader checking for and loading mods. If you click the console during this time, it will pause (and possibly crash) the startup process, so try to avoid doing so until the game has fully loaded (you'll know the game's loaded once the Pengonauts logo shows up and music begins playing).

* The first time you boot up the game after installing MelonLoader or after the game is updated, this startup process will take SIGNIFICANTLY longer to finish than normal as MelonLoader generates the assemblies for mods to use. This will take about a minute or two, and during this the console will still pause if you click on it. If you do this, simply click back onto the main game window to unpause it.

* The mod helper is still in active development. Whenever the mod helper is updated, there's a chance that it will break any existing mods until they are updated for the new version. Any breaking changes will usually be noted on the release's changelog, so keep an eye out for that.