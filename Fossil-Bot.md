**This bot functions in Sword/Shield only.**

## Configuration  
This is under the FossilSWSH section of the Hub. 
* **Species**: The fossil species that you want the bot to revive. It's best to only have the pieces for the one you want to reduce button clicks.
* **InjectWhenEmpty**: Tells the bot to reset to your inventory to the state it was in when the bot was first started. This results in the bot always having access to fossils whenever it runs low. If this option is disabled, the bot will stop running once all fossil pieces are exhausted.
* **ContinueAfterMatch**: Settings to tell the program what to do when a match is found.  
    * `StopExit`: Stop upon finding a match.
    * `PauseWaitAcknowledge`: Wait for the user to respond on Discord. Typing `$toss` will skip the match and continue searching.
    * `Continue`: Continue searching even if a match is found.
* Set up your [Stop Conditions](https://github.com/kwsch/SysBot.NET/wiki/Stop-Conditions) to tell the bot what kind of Pokémon to target.
* If added to Discord, the bot can be configured to send matches to echo channels.  See [Discord Integration](https://github.com/kwsch/SysBot.NET/wiki/Discord-Integration) for how to set this up.

## In Game Setup
1. The bot will receive fossils in the first slot of your first box. **HAVE A FULL PARTY.** If this slot is occupied, the bot will dump the Pokémon in the "save" folder.
1. "Send Pokemon to Box" setting should be enabled.
1. Setting nicknames for Pokemon should be disabled.
1. Text speed should be set to "Fast."
1. Your character should be able to talk to the fossil reviver (example shown below).

![Cara Liss](https://i.imgur.com/O4DUtJc.png)