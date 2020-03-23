## Discord Integration

Discord integration requires configuration prior to it being launched & functional within your server.

Configure the integration in the `Hub` tab of the GUI program.

### Setup
Create a new Discord app & bot for your server on Discord's site. The OAuth2 permissions required are:
- Delete Messages (will delete a user's message to hide their trade code, for privacy). {aka Manage Channels}
- Send Messages
- Basically everything in the middle column, except TTS and external emojis (unused).

Make your bot Private, to prevent other people from inviting it to other servers.

### Before Starting
Once you have added your Discord bot to your server, paste your Bot token into the program's Hub config.

When you Start your bots via the GUI, the Discord bot will be launched. 

**NOTE:** Restarting the program will not retain the users that have joined the queue.

### Operation
- Configure the command prefix (default `$`) for your bot.
- Specify the name of the Role that users will be assigned to join the trade queue.
- Specify the name of the Role that has admin powers of the bot (bypasses all command restrictions).
- Roles are defaulted to `DISABLED` which hopefully isn't a name of one of your Discord roles. If users do not have the required role, they will not be able to use the command. Separate multiple roles with commas. Roles are case-sensitive and must be entered exactly. **If you want to permit anyone to use it, leave it blank.**
- Turn off `DistributeWhileIdle` if you want to remain idle until someone requests a trade. Otherwise, leave it on and it will distribute a random Pokémon from your distribution folder while nobody is wanting a trade.
- You can whitelist certain user IDs if you want them to have permission to use any command.
- _Refer to the info/help commands for more details._

### Summary
The bot will perform trades as per their corresponding queue. The Seed Check queue is separate from the Trade queue, and bots only process the queue they are assigned to. If the bot is assigned as **Flex**, it will process all queues assigned to their weight.

The bot will private message users while their scheduled trade is being processed by a bot.

When setting things up (prior to hitting Start for the first time), it is recommended to close the program afterwards so that your settings are saved -- don't kill the process (if running under a debugger like Visual Studio).