`SysBot.Pokemon`'s settings are split into multiple classes, arranged by their general function. When you click on a setting's row, the bottom pane will give you a description of what the setting controls.

## General

* Most settings can be changed while the program is running, allowing for small behavior tweaks without stopping the bots. Examples include:
   * Toggling the ability for users to join the queue
   * Changing when the queue automatically closes/opens
   * Folder of where to dump things
* Some settings are only checked when the program first starts, generally for computationally intensive setup. Examples include:
   * Fake trainer data used to generate new `PKM` files from a `ShowdownSet`. For fake TID/SID, we need the 16 bit values rather than the 6digit TID style of current games. Hover over the TID/SID in PKHeX to get the old-style representation (16bit).
   * Role/UserID permissions (to join a queue).

Settings are saved when you hit Start, and are also saved when you close the program. The values are saved in `config.json`. 
* Deleting the config will cause the program to regenerate the default settings the next time it opens.
* In general, config files are compatible for future updates. However, some settings may be forgotten/reset, so if you notice things misbehaving, double check your settings for that feature.

## Legality

Note: For custom trainer data, refer to Auto Legality Mod's PKHeX-Plugins [trainer data section](https://github.com/architdate/PKHeX-Plugins/wiki/Automatic-Legality#trainer-data). 
* It should be noted that you need trainer data for EVERY version ID if you want to ensure that any generated Pokémon has the trainer details you provide.
* The legality search will yield the first valid encounter. If you provided data for Ruby and not for Sapphire, a Sapphire encounter will create default data instead based off of the settings, rather than a provided trainer template.

## Queue Mode

The queue can be automatically closed by the program.
1. Threshold: The queue will close when the amount of users in the queue hits the maximum threshold value. The queue will open once the amount of users in the queue decreases to the minimum threshold value.
1. Interval: The queue will open for a specified amount of time, and will stay closed for another amount of time before re-opening.
1. Manual: Sudo users can manually toggle the queue.

## Flex Trade Settings
You can adjust the weights of the queues to customize how users are prioritized:
1. First come, first serve: 
   * Set the Count weights to zero, set the weight mode to Add, and set the Time weights to the same value.
1. Biggest queue first: Set the Count weights to the same value, and set the time weights to zero.
   * Mix and match the weights as you see fit. Default is 100 for count, and 1 for time.

Note: Users with sudo permission are given highest weight, and will be processed first.