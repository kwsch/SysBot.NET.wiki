# YouTube Integration

**NOTE: YouTube Integration as of this moment only supports distributions and not trades. Please continue to follow this guide only if you are interested in setting up YouTube Integration for distributions. Also YouTube bots get rate-limited extremely fast and so cannot be used for long periods of time. Support for this Integration is experimental**

## Setup
Create a new YouTube Bot Application on Google's Developer Portal. You can create authorization credentials (OAuth 2.0) for your bot by following the guide [here](https://developers.google.com/youtube/registering_an_application). Please create OAuth 2.0 Credentials only. This is necessary for Hub Settings. Note down the `Client ID` and the `Client Secret` that you get after you create an application. 

## Before Starting
Paste your Bot's `Client ID` and `Client Secret` in the Hub Settings for YouTube.

Enter your own `Channel ID` in the Hub Settings. To find the Channel ID for your own channel, follow the instructions listed [here](https://support.google.com/youtube/answer/3250431?hl=en)

When you Start your bots via the GUI, the YouTube bot will be launched. 

**NOTE**: Restarting the program will not retain the users that have joined the queue.

## Settings
### Startup Settings (Mandatory):
- **ClientID**: Client ID from the OAuth 2.0 Application Credentials.
- **ClientSecret**: Client Secret from the OAuth 2.0 Application Credentials.
- **ChannelID**: Your own Channel ID for the bot to send messages to.
- **CommandPrefix**: Prefix for the bot commands. The default is `$`.

### Operation Settings (Optional):
- **MessageStart**: Message that gets sent after the countdown to trade.
- **SudoList**: List of usernames that have admin powers over the bot in the YouTube chat.
- **UserBlacklist**: List of usernames that cannot trade with the bot separated by commas.

## Commands
### Sudo Commands:
Following commands assume the prefix is `$`
- `$pr`: Reloads the distribution pool. To be used by sudo members after changing Pokemon in the distribution folder.
- `$pc`: Returns the number of Pokemon in the distribution pool.


When setting things up (prior to hitting Start for the first time), it is recommended that you close the program afterwards so that your settings are saved -- don't kill the process (if running under a debugger like Visual Studio).