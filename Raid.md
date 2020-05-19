# Raid Bot
This bot hosts raids and restarts the game once the raid is starting. Currently does not support adding/deleting friends due to need for more research.

## Configuration
* The recommended method to maintain bot connection to the Switch through restart is with ldn-mitm sysmodule.
* Using hacked ROMs or extra settings (such as sideloading content via layeredfs) to create illegal raids will likely cause errors.
* MinTimeToWait: Set a minimum time to wait (0-180 seconds) before attempting to start a raid. If the lobby fills up before this time is reached, the bot will try to start regardless.
* ExtraTimeEndRaid: Add extra time in milliseconds to wait before hitting HOME and closing the game. You may need to add extra time if your bot is not properly restarting the game or your users are getting disconnected from the raid.
* MinRaidCode / MaxRaidCode: The bot will pick a Link Code between these two numbers. Set them to the same number to use a fixed code or `-1` to use no Link Code.

## Positioning
* Your raid should already be active. Face the nest so that you are able to interact with it.
* Since your player will be leaving the raid and acting as an AI, we recommend setting your first party Pokémon as one that will be helpful even without your input.