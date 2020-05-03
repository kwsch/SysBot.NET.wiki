# Using Encounter Bot
This guide assumes you have followed the instructions under [Bot Startup Details](https://github.com/kwsch/SysBot.NET/wiki/Bot-Startup-Details).

## Configuration
* Under the Hub tab, set the **EncounteringType** you want to run.
* Set **StopOnSpecies** if you want to select for a shiny Pokémon of a particular species. By default, it is set to "None" and will stop on any shiny Pokémon. This setting does nothing for Zacian, Zamazenta, or Eternatus.
* Set **DesiredNature** if you want to select for a specific nature. By default, it is set to "Random" and will stop on a shiny Pokémon or legendary of any nature.
* The **DesiredIVs** setting allows you to specify IVs you want the bot to search for. The bot matches 0's and 31's, and otherwise considers any values a minimum value. When defining a spread, use "x" for unchecked IVs and "/" as a separator. By default, DesiredIVs is empty and the bot will not check any IVs. This setting is primarily for the Eternatus or LengendaryDogs mode as high IVs are impractical for overworld spawns.
  * Examples: specifying 31/0/25/25/25/25 will select for any Pokémon with 31 HP IV, 0 Att IV, and 25-31 of everything else. Specifying 31/0/x/x/x/x will select for any Pokémon with 31 HP IV, 0 Att IV, and any IV for the rest.
* If you want the bot to capture a 30 second video clip when it find a shiny Pokémon, set CaptureVideoClip under FeatureToggle to "True." This does nothing for the legendary encounters since they are indistinguishable from video.

## In-Game Setup
1. Optimally, your first Pokémon should not be shiny or have any announced abilities. It should also have enough Speed to run away from the opposing Pokémon if this is part of the routine. This makes encounters faster.
1. Position your character depending on the EncounteringType below.

### VerticalLine (Optimized for Glimwood Tangle)
Back yourself up against a wall at the bottom of your screen. Starting in this mode will force your character to walk down until it hits the wall. Ensure that you do not drift left or right during this process.
![Glimwood Tangle](https://i.imgur.com/hl42cDl.png)
![Wild Area](https://i.imgur.com/KUOrZgI.png)

### HorizontalLine
Back yourself up against a wall to the left left of your screen.  Starting in this mode will force your character to walk left until it hits the wall. Ensure that you do not drift up or down during this process. This mode will not work in the Wild Area because of the camera. Instead, rotate the camera so that the wall is behind you and use VerticalLine.
![Route 9](https://i.imgur.com/j26KAAv.png)

### Eternatus
1. Bring only one or two Pokémon.
1. Start the fight against Eternatus, then faint the two Legendary Dogs and then Hop's Pokémon.
1. Do not defeat Eternatus. Instead, allow it to knock out all of your Pokémon, sending you to the Pokémon Center.
1. Travel from the Pokémon Center to the top of the tower again and position your character like in the example below. Be careful to not touch the stairs or the battle will begin.
1. Save your game once you are standing right in front of the stairs.
![Eternatus Fight](https://i.imgur.com/7Rn9wvz.png)

### LegendaryDogs
* Stand right in front of the Legendary Dog where you are able to talk to it.