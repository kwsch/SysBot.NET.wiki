**Read the [Troubleshooting](https://github.com/kwsch/SysBot.NET/wiki/Troubleshooting) section if you are having trouble running the program!**

Q: _Do I need custom firmware to run this?_    
A: Yes.

Q: _Do I need a hackable Nintendo Switch to run this?_    
A: Yes.

Q: _How do I know if my Nintendo Switch is hackable?_    
A: Try installing custom firmware -- follow an updated text guide from a trusted source (don't ask us for a link -- you can be resourceful!). If custom firmware can be installed, then you're good to go!

Q: _Can I use this on SXOS?_    
A: Some people have figured out how to get it to run sys-modules. We don't provide any technical support for SXOS so you have to figure it out yourself.

Q: _Can I use this on LGPE, SM/USUM, XY/ORAS, etc?_    
A: No, this only works for Pokémon Sword and Pokémon Shield.

Q: _How do I install this?_  
A: Download the latest commit ([link to download page](https://projectpokemon.org/home/files/file/4207-sysbot-automatic-build/)), then extract and run the executable. Currently, only 64-bit platforms are supported.

***

## General Usage
For best use of SysBot.NET, we recommend a clean installation of Atmosphere on your SD card with as few extras as needed.
* Dock your joycons and disable all extra controllers. It is also acceptable to [disconnect all controllers entirely](https://www.nintendo.co.uk/Support/Nintendo-Switch/How-to-Delete-Pairing-from-a-Nintendo-Switch-Console-1471336.html) from the system menu.
* Ensure that your PC is on the same local network as your console without any VPN/DNS service running. Make sure your console and PC have a reliable internet connection as timing is important for these bots.
* Current requirements for Atmosphère, sys-botbase, and ldn_mitm:
    - **sys-botbase** or **USB-Botbase** is required for SysBot.NET to communicate with the Switch.
       - **sys-botbase**: Download ``sys-botbase.zip`` version 1.8 from [Releases](https://github.com/olliz0r/sys-botbase/releases/tag/1.8) and extract the contents to the root of your SD card. This connects on port 6000. Reboot your Switch afterwards.
       - **USB-Botbase**: If you are unable to maintain a stable Wi-Fi connection, consider [USB-Botbase](https://github.com/kwsch/SysBot.NET/wiki/Configuring-a-new-USB-Connection) instead.
    - Latest version of [**Atmosphère**](https://github.com/Atmosphere-NX/Atmosphere/releases) and [**Hekate**](https://github.com/CTCaer/hekate/releases) are recommended. Follow their installation instructions.
    - **ldn_mitm** 1.7.0 [Release](https://github.com/spacemeowx2/ldn_mitm/releases/tag/v1.7.0) allows connecting to Switch without being online. It is necessary for Raid Bot, a helpful feature to counteract softbans and disconnects in tradebots, and optional otherwise. It is unnecessary if you choose to run USB-Botbase. (Currently awaiting official support for Atmosphère 0.19.1)
* Disable any CFW-based RAM read/writing processes and cheats (e.g. via EdiZon or Checkpoint) that can shift your RAM. CaptureSight and Tesla are also known to cause issues.
* Set your text speed to **Fast**. The bot should set your in-game PC to Box 1 if necessary. You should not have any in-game menus open when starting the bot.
* Disable casual controls from the in-game Settings.
* All of your files need to be somewhere accessible to the bot. Do not put your bot files in OneDrive.

## Bot Requirements  
In addition to the hub configuration, you must ensure the game is set up correctly. Ensure the game is in a quiet area. Certain considerations are listed on the associated Bot Wiki page. Ensure that the settings necessary for your bot have been configured properly. Double check your Player Character starting position for the bot you are trying to run.

## GUI Usage
1. Launch the executable (.exe). You will see a program pop up. This example has already had some bots added but not started:  

   ![Main Screen](https://user-images.githubusercontent.com/30205550/104850962-aecf1b00-58b7-11eb-9266-feff3e5ab220.png)

1. Add Pokémon to the Hub's configured folders. The distribution/dump folders will be automatically created. You can always change the settings to different folders from default.
1. Verify the Hub's settings. It is recommended that you change the default trade code settings to something unique! See the individual pages of this wiki for the bot you want to configure.  

   ![Config](https://user-images.githubusercontent.com/30205550/89702816-c4084c80-d90a-11ea-887c-8aa0568ece6a.png)

1. Add the IP/Port of the console for each bot. The port should always be **6000** for sys-botbase and varies for USB-botbase.
1. Click **Start** when ready. You should see trainer data appear and the lamp should turn green.

   ![Running](https://user-images.githubusercontent.com/30205550/104851133-b7742100-58b8-11eb-8843-8b8200ad5df8.png)

1. Bots will run until **Stop** is pressed. **Idle** can be used to tell a trade bot to complete the current trade and then do nothing.
1. Close the program. The settings will be saved between sessions.
1. Note: Some settings can be changed during runtime, while others are only used during startup (high initialization cost). 

**Note**: For clean stopping (finish current task) rather than an abrupt stopping, hold control or shift when clicking the Stop button. The bot will finish its current task, and go to the idle state. You can also right click a specific bot and choose "Idle". If you want to restart, do a regular Stop, then Start.

If anything here is not behaving as expected, refer to [Troubleshooting](https://github.com/kwsch/SysBot.NET/wiki/Troubleshooting).