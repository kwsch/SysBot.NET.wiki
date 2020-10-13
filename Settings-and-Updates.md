`SysBot.Pokemon`'s settings are split into multiple classes, arranged by their general function. When you click on a setting's row, the bottom pane will give you a description of what the setting controls.

## General
If you cannot get a setting to "stick", restart the program or remove/readd the bot.
* Most settings can be changed while the program is running, allowing for small behavior tweaks without stopping the bots. Examples include:
   * Toggling the ability for users to join the queue
   * Changing when the queue automatically closes/opens
   * Folder of where to dump things
* Some settings are only checked when the program first starts, generally for computationally intensive setup. Examples include:
   * Fake trainer data used to generate new `PKM` files from a `ShowdownSet`. For fake TID/SID, we need the 16 bit values rather than the 6digit TID style of current games. Hover over the TID/SID in PKHeX to get the old-style representation (16bit).
   * Role/UserID permissions (to join a queue).
   * Stop conditions (for loading in IVs).

Settings are saved when you hit Start, and are also saved when you close the program. The values are saved in `config.json`.
* Deleting the config will cause the program to regenerate the default settings the next time it opens.
* In general, config files are compatible for future updates. However, some settings may be forgotten/reset, so if you notice things misbehaving, double check your settings for that feature.

## Legality

Note: For custom trainer data, refer to Auto Legality Mod's PKHeX-Plugins [trainer data section](https://github.com/architdate/PKHeX-Plugins/wiki/Automatic-Legality#trainer-data).
* It should be noted that you need trainer data for EVERY version ID if you want to ensure that any generated Pokémon has the trainer details you provide.
* You can specify your own TID/SID in the bot settings, but these should be the 5 digit numbers seen in PKHeX when hovering over the trainer information. These values may be changed by ALM if required for legality, such as for shiny Pokémon. If you do not provide trainer files for other games, ensure that your OT does not contain any characters that are illegal in any game.
* The legality search will yield the first valid encounter. If you provided data for Ruby and not for Sapphire, a Sapphire encounter will create default data instead based off of the settings, rather than a provided trainer template.
* Other settings:
   * **MGDBPath**: directory for any additional Wonder Cards that should be loaded. Most Wonder Cards should be bundled with the PKHeX Core, but this can be used to load in any new Wonder Cards before an official release is published. New Wonder Cards can be obtained from [Project Pokémon](https://projectpokemon.org/home/files/category/2-event-gallery/) and should end in `.wc8`.
   * **SetAllLegalRibbons**: attempts to add all legal ribbons according to PKHeX legality.
   * **SetMatchingBalls**: applies a legal Pokéball that matches the color of the Pokémon.
   * **ForceSpecifiedBall**: allows the user to attempt to specify a legal Pokéball by including it as a line in their set. This should be used as `Ball: Level Ball`.
   * **UseXOROSHIRO**: generates legal nonshiny raid Pokémon based on the game's RNG. Due to the restrictions of Xoroshiro, Pokémon IVs will very likely be imperfect and then Hyper-Trained afterwards.
   * **EnableEasterEggs**: Tells the bot to replace illegal sets with Easter Egg joke Pokémon instead.
   * **VerifyLegality**: uses the PKHeX core to check legality of Pokémon before trading or cloning. This is the best way to avoid generating Pokémon that do not trade.
   * **AllowTrainerDataOverride**: Allows usage of the `OT:`, `TID:`, `SID:`, and `OTGender` fields.
   * **AllowBatchCommands**: Enables use of Batch Editor commands for further customization.
   * **ResetHOMETracker**: zeroes out the HOME tracker for traded and cloned Pokémon.

## Feature Toggle
These are various settings that can be configured.
* **AntiIdle**: The bot will press ``B`` periodically to keep the Switch from going into sleep mode. You can also disable sleep through the Switch settings.
* **ScreenDetection** / **ConsoleLanguage**: Allows switching between Original and ConsoleLanguageSpecific screen detection. ConsoleLanguageSpecific is currently safer for overworld detection. Ensure that you have set your ConsoleLanguage properly.

## Queue Settings  
### Flex Mode  
1. **Weighted** mode allows you to assign customized weight to each type of queue. This allows you to specify how much you want the number of people in the queue and how long those people have waited to matter when the bot decides the next queue to process.
2. **LessCheatyFirst** mode goes in the order SeedCheck, Clone, Dump, and Link Trade. The idea is less-popular and faster modes should be processed first.

### Queue Toggle Mode
The queue can be automatically opened and closed by the program.
1. **Threshold**: The queue will close when the amount of users in the queue hits the maximum threshold value. The queue will open once the amount of users in the queue decreases to the minimum threshold value.
1. **Interval**: The queue will open for a specified amount of time and will stay closed for another amount of time before re-opening.
1. **Manual**: Sudo users can manually toggle the queue open or closed with ``$tt``. The queue will not open or close otherwise.

Note: If the mode is set to Threshold or Interval, the bot will automatically open the queue if conditions are met, even if a sudo user closes it manually.

### Example FlexTrade Settings
You can adjust the weights of the queues to customize how users are prioritized:
1. First come, first served: 
   * Set the Count weights to zero, set the weight mode to Add, and set the Time weights to the same value.
1. Biggest queue first: Set the Count weights to the same value, and set the time weights to zero.
   * Mix and match the weights as you see fit. Default is 100 for count and 1 for time.

Note: Users with sudo permission are given highest weight and will be processed first. Giving out sudo is not recommended except for testing since sudo users have power over your bot.

## Stop Conditions
These settings need be configured for Fossil Bot, Egg Bot, and Encounter Bot to tell the bot when it has found its target. It is your responsibility to ensure that these settings make sense for what you are hunting.
* **StopOnSpecies**: Stop only on Pokémon of a particular species. If set to "None", it will not check species at all.
* **TargetNature**: Stop only on Pokémon with a specific nature. If set to "Random", it will allow any nature.
* **TargetIVs**: Allows you to specify IVs you want the bot to search for. The bot matches 0's and 31's, and otherwise considers any values a minimum value. When defining a spread, use "x" for unchecked IVs and "/" as a separator. By default, TargetIVs is empty and the bot will not check any IVs.
  * Examples: specifying 31/0/25/25/25/25 will select for any Pokémon with 31 HP IV, 0 Att IV, and 25-31 of everything else. Specifying 31/0/22/x/x/x will select for any Pokémon with 31 HP IV, 0 Att IV, at least 22 Def IV, and any IV for the rest.
* **ShinyTarget**: Allows you to specify the type of shiny to stop on. "DisableOption" ignores the shiny status.
* **MarkOnly**: Only stops on Pokémon with a [Mark](https://bulbapedia.bulbagarden.net/wiki/Mark) if set to "true".
* **CaptureVideoClip** / **ExtraTimeWaitCaptureVideo**: If enabled, the bot will hold Capture to record a 30 second video clip when it finds a target. Adjust the time in milliseconds if you want it to wait longer after a match. Beware that many encounters are detected before the Pokémon is visible on screen.
* **MatchShinyAndIV**: If set to "true", the bot will only stop if the encounter matches the TargetIvs and ShinyTarget. Otherwise, it will stop if either of them match. This is useful if you are okay with specific IVs or any shiny with any IVs, but do not necessarily want both on the same Pokémon.

## Extra Time Settings
These should be adjusted if your Switch takes more time than usual to click certain buttons.  Delays required are highly variable due to factors such as where the game is loaded from, the speed of the SD card, any extra apps, and strength of internet or Wi-Fi connection.

### General Extra Time Settings
* **ExtraTimeLoadProfile**: Add extra time in milliseconds to wait if clicking on a game requires more time for the profiles to load.
* **ExtraTimeCheckDLC**: Add extra time in milliseconds if your game requires you to check if DLC is usable before starting.
* **ExtraTimeLoadGame**: Add extra time in milliseconds to wait after starting the game and before pressing A to exit the title screen. Add time if your game gets stuck in the title screen. You can further extend this if you want to increase the interval between raids.
* **ExtraTimeReturnHome**: Add extra time in milliseconds to wait after pressing HOME to minimize the game.
* **ExtraTimeCloseGame**: Add extra time in milliseconds to wait after hitting A to close the game. Add extra time if your Switch takes longer than 5 seconds to close the game.
* **ExtraTimeReconnectYComm**: Add extra time in milliseconds to wait right after clicking ``+`` to reconnect to Y-Comm.

### Raid Bot Extra Time Settings
* **ExtraTimeLoadRaid**: Add extra time in milliseconds to wait right after clicking the den, but before entering Link Code. Add time if your game requires more than 5 seconds to load the raid.
* **ExtraTimeOpenRaid**: Add extra time in milliseconds to wait right after "Invite Others". Add time if your game requires more than 7 seconds before you can lock into a Pokémon.
* **ExtraTimeEndRaid**: Add extra time in milliseconds to wait before hitting HOME and closing the game. You may need to add extra time if your users are getting disconnected from the raid.
* **ExtraTimeAddFriend** / **ExtraTimeDeleteFriend**: Add extra time in milliseconds to confirm adding or deleting a friend if the bot does not manage to add as many friends as you designated.

## Updating Auto Legality Mod and PKHeX Core
SysBot already contains stable releases of Auto Legality Mod and PKHeX Core. However, it does not automatically update legality checking for every new bug fix or new event. **Please note that updating the DLLs will put you on an UNSTABLE BUILD which can break the bot. To revert, delete the DLLs and use the stable versions that are already built into the bot instead.**
1. To update, download or build the most recent commit (developer build) for PKHeX and PKHeX-Plugins.
1. Place `AutoModPlugins.dll` and `PKHeX.Core.dll` in the same folder as `SysBot.exe`.
1. You may need to right click each of the DLL files and unblock them if you downloaded from online.
1. **Do not mix old DLLs with new SysBot.NET; they will override any updates built into the bot.** Either delete old DLLs and use the one bundled into SysBot.exe, or download/build brand new ones to replace the ones you have.