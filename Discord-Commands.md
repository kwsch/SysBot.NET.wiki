### Discord Commands:

The following commands are used by the bot if discord integration is enabled. The commands below assume that you have not changed the default prefix from `$`:

### Help Module:
- `$help`: Lists all available bot commands.
- `$help <commandname>`: Lists help for a specific command and lists the arguments/parameters required to use that command

### Hub Module:
- `$status`: Lists the status of the Hub. This includes the current bot state, the number of bots in the hub, the number of Pokemon active in the distribution pool as well as the next person in both the Trade and the Dudu queue.

### Info Module:
- `$info`: Lists out the bot information including the owner, uptime, runtime and the versions of `PKHeX.Core` and `Auto Legality Mod` used in the bot. 
   * This information is very helpful to debug any issues with the bot, however, compiled single-file releases result in jibberish dates for any dependency checking for file timestamp. 
   * Info also states other metadata information such as number of Guilds the bot is a part of, as well as the number of channels and active users who are in the server.

### Legality Check Module:
- `$lc`: Checks the legality of the attached pk8 file.
- `$lcv`: Does the same thing as `$lc` but also gives a verbose report about the legality.

### Legalizer Module:
- `$legalize`: Tries to legalize the attached pkm file using Auto Legality Mod
- `$convert`: Generates a legal pkm file using a showdown set. This also requires an argument for generation in which the Pokemon is supposed to be generated. (Powered by Auto Legality Mod)

### Log Module:
- `$logHere`: This is a bot-admin only command which adds logging to the channel this command was used in. This prints all the logs to that channel in real-time.
- `$logInfo`: Shows the logging settings for the bot
- `$logClear`: Clears all logging settings

### Ping Module:
- `$ping`: Makes the bot respond with Pong! indicating that its running

### Pool Module:
- `$poolReload`: This is a bot-admin only command to reload the bot pool from the settings folder.
- `$poolCount`: Displays the count of Pokémon files in the random pool.

### Trade Module:
- `$tradestatus`: Prints the status of the user in the trade queue (Position and requested PKM)
- `$tradelist`: A bot-admin only command to check the current trade queue users
- `$tradeclear`: Clears the user from the trade queues. Will not remove a user if they are being processed.
- `$tradeclearall`: A bot-admin restricted command to remove everyone from the trade queue
- `$tradetoggle`: A bot-admin restricted command to toggle the users ability to join a trade queue
- `$trade`: Makes the bot trade you the provided PKM/ShowdownSet by adding it to the queue.
- `$seedcheck`: Adds user to the dudubot queue so they can check their raid seed.

Note: As SysBot.Pokemon grows and evolves, the above list may be out of date or incomplete. It is recommended to use the `$help` command to see the currently available commands, or to just view the source code to see what is available.