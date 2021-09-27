Discord integration requires configuration in the Hub for it to be functional in a server.

## Setup
Create a new Discord Application and Bot for your server on Discord's [Developer Portal](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwiIkvHx1NvpAhUNZc0KHZtrAtkQFjAAegQIBxAC&url=https%3A%2F%2Fdiscord.com%2Fdevelopers&usg=AOvVaw0LumgydjtyvdMHMjRiLkAM).  

To invite the Bot to your server, you must generate an OAuth2 URL with the correct permissions.  Click on the OAuth2 tab in the sidebar, select ``bot`` under "Scopes," and grant your bot permissions.  You will need at minimum:
- Manage Messages (deletes a user's message to hide their trade code, for privacy)
- Send Messages
- Read Message History
- Attach Files (if ``convert`` is used to create a PKM file)
- Embed Links (for the neat embeds such as in ``$stats``)

Under the Bot tab, make your bot private to prevent other people from inviting it to their servers and using your Switch.
- Enable ``Privileged Gateway Intents`` and ``Server Members Intent`` under the same tab.

## Before Starting
Once you have added your Discord bot to your server, paste your Bot Token into the program's Hub config. Do not share the token or other people will be able to access your Discord bot account.

When you Start your bots via the GUI, the Discord bot will be launched. 

Configure the bot's settings on your server. If you only want it in a few specific channels, remove all the permissions on the bot's role itself and add the role to specific channels only. Ensure that you do not have any other roles that are restricting the bot's permissions (including the "everyone" role), and you enter any extra codes needed if you have 2FA enabled.

**NOTE**: Restarting the program will not retain the users that have joined the queue.

## Settings
### Basic Settings 
- **CommandPrefix**: Used before all commands. Default is `$`.
- **ModuleBlacklist**: Add the names of any modules you do not want loaded. Separate multiple module names with commas. A full list is available under ``$help``.
- **BotGameStatus**: Displays the status of the bot as the game it is playing.
- **HelloResponse**: Customized response for ``$hi``.
- **ReturnPKMs**: If enabled, the bot will send users a PK8 in PMs when they interact with the trade bot functions.
- **BotColorStatusTradeOnly**: If enabled, the bot's presence status on Discord will only be based on Trade-type bots.
- **ReplyCannotUseCommandInChannel**: If enabled, the bot will tell users when they cannot use a command. Otherwise, it will ignore them.
- **AsyncCommands**: Toggle to handle commands asynchronously or synchronously. Can be left alone.

### Role and User Settings  
- **RoleCanTrade** / **RoleCanSeedCheck** / **RoleCanClone** / **RoleCanDump** / **RoleRemoteControl**: Roles are defaulted to `DISABLE` which hopefully isn't a name of one of your Discord roles. If users do not have the required role, they will not be able to use the command. Separate multiple roles with commas. Roles are case-sensitive and must be entered exactly. If you want to permit anyone to use a command, set the field as ``@everyone``.
- **RoleSudo**: Gives a role admin powers over the bot and bypasses all command restrictions. Should not be given out lightly as sudo users can cause damage by changing your bot configurations.
- **GlobalSudoList** / **AllowGlobalSudo**: List of user IDs that have admin powers over the bot in all servers, all channels, everywhere. Turn on the second setting to enable this.
- **UserBlacklist**: List of user IDs that cannot trade with the bot separated by commas. To get a user ID, you need to be in Developer Mode on Discord and right click a user's name to "Copy ID". Users can also be added with the ``$blacklist @user`` or ``$blacklistid #`` commands on Discord. They can be removed with the ``$unblacklist`` and ``$unblacklistid``.

### Channel Settings 
- **ChannelWhitelist**: If any channels are added, these will be the only channels that the bot acknowledges commands. Channels can be added with ``$addchannel`` and removed with ``$removechannel``.
- **LoggingChannels**: List of comma-separated channels where the bot posts its logs. If this is set to a public channel, users will be able to see link codes.
- **TradeStartingChannels**: List of comma-separated channels where the bot announces trades by ticket number. Use this if you want to inform users of where they are in the queue so they do not have to constantly spam ``$qs``.
- **EchoChannels**: List of comma-separated channels where the bot announces status changes (e.g. start, stop, idle, queue opening/closing). Also used for certain bots such as RaidBot to announce that a raid is starting.

_**Refer to the specific bot page or ``$help`` commands for more details.**_

When setting things up (prior to hitting Start for the first time), it is recommended that you close the program afterwards so that your settings are saved -- don't kill the process (if running under a debugger like Visual Studio).