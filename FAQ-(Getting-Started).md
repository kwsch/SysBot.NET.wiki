**Read the [Troubleshooting](https://github.com/kwsch/SysBot.NET/wiki/Troubleshooting) section if you are having trouble running the program!**

Q - _Do I need custom firmware to run this?_    
A - Yes.

Q - _Do I need a hackable Nintendo Switch to run this?_    
A - Yes.

Q - _How do I know if my Nintendo Switch is hackable?_    
A - Try installing custom firmware -- follow an updated text guide from a trusted source (don't ask us for a link -- you can be resourceful!). If custom firmware can be installed, then you're good to go!

Q - _How do I install this?_    
A - Download the latest commit (follow the green checkmark on a commit to download the published artifact), then extract and run the executable. Currently, only 64bit platforms are supported.

![](https://cdn.discordapp.com/attachments/677045461709881344/684127997451698333/sysbotnet.gif)

***

## General Usage
For best use of SysBot.NET, we recommend a clean installation of Atmosphere on your SD card with as few extras as needed.
* Dock your joycons and disable all wireless controllers.
* Ensure that your PC is on the same local network as your console without any VPN/DNS service running.
* You will need [sys-botbase version 1.3](https://github.com/olliz0r/sys-botbase/releases) for the bot to connect to your Switch.
* Disable any cheats (e.g. via EdiZon or Checkpoint) that can shift your RAM. CaptureSight and Tesla are also known to cause issues.
* Installing ldn_mitm allows the bot to interact with your Switch even when you are not online. One bonus is that if your trade bot is disconnected or you get softbanned, it can reconnect to Y-Comm. This is required for Raid Bot if you want it to close and restart your game between raids.