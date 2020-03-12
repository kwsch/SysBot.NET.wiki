**Read the [Troubleshooting](https://github.com/kwsch/SysBot.NET/wiki/Troubleshooting) section if you are having trouble running the program!**

Q - _Do I need custom firmware to run this?_

A - Yes.

Q - _Do I need a hackable Nintendo Switch to run this?_

A - Yes.

Q - _How do I know if my Nintendo Switch is hackable?_

A - Try installing custom firmware -- follow an updated text guide from a trusted source (don't ask us for a link -- you can be resourceful!). If custom firmware can be installed, then you're good to go!

Q - _How do I install this?_

A - Download the latest commit (follow the green checkmark on a commit to download the published artifact), then extract and run the executable. Currently, only 64bit platforms are supported.

***

## Communication Issues

Q - _The bot doesn't seem to be sending any inputs to the game?_

A - You have the the bot set to idle or have wireless controllers connected, only physically connected controllers/joy-cons are allowed to be connected. Wireless Controllers/functionality cannot be used! Try docking your joycons and restarting the console if issues persist.

Q - _Atmosphere has crashed?_

A - If you run into issues while running SysBot the best practice would be to run minimal sys-modules.

Q - _My log seems to occasionally have random characters in it or gibberish?_

A - You likely have cheats enabled, Disable them as they will cause issues. This may require you to restart the game if you don't have cheats enabled. Known cheats are Atmosphere, EdiZon, Tesla, Checkpoint.

Q - _How do I disable cheats?_

A - To disable Atmosphere cheats temporarily for a specific title, hold L whilst launching.

Q - _I'm getting bad eggs / values in my game. What is going wrong?_

A - Double check your WiFi settings, and ensure your console is close to your router. Try `ping {ipaddress}` in command prompt to ensure that the ping is low, and that your bot is not dropping packets.

Q - _The bot is sending the wrong inputs/trade code to the game?_

A - Ensure text speed is on fast, and your ping PC<->Console is low.

## General Usage

Q - _I cannot seem to get SysBot to work?_

A - Recommendations would be to backup then wipe your SD Card then reinstall the essentials needed to run SysBot.NET

Q - _Why is SysBot not trading?_

A - You may not be in the right box, you must be in Box 1! Pokémon are injected into Box 1 Slot 1 and the Pokémon is overwritten! Make sure are in Box 1 of your PC or you will be unable to conduct any trades.

Q - *I'm still having trouble getting the bot to run correctly.*

A - **Turn off your console and revert to stock Atmosphere and only install sys-botbase. Dock your joycons, turn off wireless controllers, and ensure your PC is on the same local network as your console, without any VPN/DNS service running. Then, turn on your console and run the bot.**