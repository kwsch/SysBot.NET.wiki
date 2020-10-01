## Information ##
This is a basic guide for common issues that users have with PKHeX-Plugins and SysBot.NET.

## Common Issues for both PKHeX-Plugins and SysBot.NET ##
**I do not have CFW.**  
You are out of luck unless you are able to hack your Switch and install CFW. The rest of this guide will not be helpful to you until you solve this problem.

**I do not have Pokémon Sword/Shield, or I do not have the game open.**  
Please ensure that you have the game and opened it.

**I am not on the latest commit.**  
Many issues people have are already fixed on more recent builds. The most recent release is not the same as the most recent commit! You can build these yourself, or download them from the support server:
- **Development build of PKHeX-Plugins is not recommended unless you are testing something and willing to accept errors. Revert and use stable if you have problems.** For PKHeX-Plugins, download the latest PKHeX-Plugins from #builds in the server. You will also need the [latest development build of PKHeX](https://projectpokemon.org/home/files/file/2445-pkhex-development-build/).
- For SysBot.NET, download the [latest build from Project Pokémon](https://projectpokemon.org/home/files/file/4207-sysbotnet-automatic-build/).
There are often new commits to PKHeX Core and PKHeX-Plugins between updates to SysBot.NET. Refer to the Settings page for [how to update your DLLs](https://github.com/kwsch/SysBot.NET/wiki/Settings-and-Updates) to load up those updates. Do not mix old DLLs with new SysBot.NET; they will override any updates built into the bot.

**I am having an error like "Field not found: 'PKHeX.Core.Legal.CanEatMaxSoup'" or "Method not found: 'Void PKHeX.Core.PKM.set_HT_Memory(Int32)'" every time I try to import a set or trade.**  
Read the issue above. You are not on the latest updates, or you have mismatched the program dlls.
- For PKHeX + PKHeX-Plugins, you must match stable release of PKHeX with stable release of PKHeX-Plugins, or use newest commit of both. **Stable builds are recommended.**
- For SysBot.NET, you must delete or update old PKHeX.Core.dll and old PKHeX.Core.AutoMod.dll when you update SysBot.exe. SysBot.exe already contains these DLLs, and if you keep old DLLs in the same directory, they will override and it is the same as not updating them at all.

**I am unable to trade or generate a Pokémon that is newly released.**  
Ensure that you are on the latest commit of SysBot.NET. If it is an event Pokémon, wait until a Wonder Card is released on [Project Pokemon](https://projectpokemon.org/home/files/category/2-event-gallery/) and put it in your MGDB folder under ``Operation > Legality``. If the latest commit of SysBot.NET does not work, you can [update your PKHeX Core and Auto Legality Mod to UNSTABLE builds](https://github.com/kwsch/SysBot.NET/wiki/Settings-and-Updates#updating-auto-legality-mod-and-pkhex-core), but do not do this unless you understand what you are doing.

**I am using sys-botbase version 1.4 or 1.5.**  
Revert to [sys-botbase version 1.3](https://github.com/olliz0r/sys-botbase/releases/tag/v1.3). Version 1.4 is known to cause many issues, such as bad eggs, box 11, failure to start trades, multiple Y-Comm opens, etc. Version 1.5 has also been reported to cause problems with bad eggs and box shifting.

**I am seeing red boxes when I connect to LiveHex or garbage trainer data when I connect to SysBot.NET.**  
Your RAM is displaced. Ensure that you have disabled all Atmosphere cheats (holding L while booting up the game works temporarily) and you have not opened any apps such as CaptureSight. Reboot your Switch and try again.

**I am unable to connect (no trainer data on SysBot.NET, error in LiveHeX).  
I instantly get a crash every time I try to connect or start a bot.  
I get an error about ``SysBot.Base.SwitchConnectionAsync.Read(Byte[] buffer)``.**  
There is a problem with your connection setup, or your connection has ended and crashed the bot. Ensure that:
1. You have properly installed sys-botbase correctly (this includes putting the files in the right place and restarting your Switch).
2. Your IP is correct (check Homebrew Menu and press Y).
3. Your port is 6000 (DO NOT CHANGE THIS).
4. Your PC is on the same network as your Switch.
5. You are either online in-game or running ldn_mitm.
6. Your Switch is close enough to your router to reduce Wi-Fi errors.


**I am scared of getting banned if I go online.**  
We have not heard of anyone being banned for using either of these tools. However, use these tools at your own risk, and remember to not pirate, install NSPs, etc while online.
- LiveHex can work in LAN mode. To enter LAN mode, go to Options in game and use ``L + R + Left Stick (Press)``.
- SysBot.NET's offline bots will work in LAN mode. Obviously you need to go online if you want to use any of the trade bots.

## Common Issues for PKHeX-Plugins ##
**PKHeX doesn't open after installing the plugins.**  
Make sure that you have unblocked both dlls. Go back to #plugins-guide if you do not know how to do this.

**"Legalize Active Pokémon" is not working.**  
The plugin uses basic information that is available in a Showdown set. Here is an example:
```
Charizard-Gmax  
Ability: Blaze  
Level: 50  
EVs: 1 HP  
IVs: 0 Atk  
- Flamethrower
```  
If you are editing the active Pokémon, ensure that this information is legal and the plugin will fill in the rest once you attempt to "Legalize Active Pokémon". Alternatively, copy the Showdown set and import with CTRL+I. You can go to [Pokémon Showdown](play.pokemonshowdown.com/) and build a Pokémon in Anything Goes, verify that it is legal, and export a Showdown set to import.

## Common Issues for SysBot.NET ##
**I have changed (some setting) but it is not working.**  
Close the bot and restart it.

**I see trainer data when I connect, but the bot is not moving at all.**  
Dock your joycons and disconnect any extra controllers. Check the Controller menu from Home screen and ensure that you see a [Pro Controller at the bottom](https://cdn.discordapp.com/attachments/681314564230610985/687475601510236178/unknown.png). If you see something like "No other controllers are connected," re-install sys-botbase and restart your Switch.

**The bot does not finish entering the Link Code, enters all 1's in the Link Code, or the Link Code doesn't match.**  
You have a bad connection or you did not read the warning in the logs saying to set text speed to FAST.

**I see trainer data when I connect, and the bot starts, but it doesn't make it into PIN entry or trade.**  
Ensure that you have a strong connection and your text speed is set to fast.

**I am getting error messages on Discord such as "The server responded with error 403: Forbidden".**  
Your bot doesn't have permission to manage messages. The bot is attempting to clear trade requests and failing. You need to either set its permissions or re-invite your bot with permission to manage messages. Review the [Discord Integration](https://github.com/kwsch/SysBot.NET/wiki/Discord-Integration) page.

**I want to set my custom OT/TID/SID for the Pokémon created by the bot?**  
This should be in config. Alternatively, you can create a directory with pkm files from trainers in the games you want to use and link that in the hub.

**RaidBot keeps crashing whenever it opens the raid.**  
This is often a symptom of sideloading files via layeredfs. Read the [Raid page](https://github.com/kwsch/SysBot.NET/wiki/Raid) carefully.

**The bot gets stuck on the overworld with "Unexpected behavior, recover position".**
Try changing your ScreenDetection to the other mode. Original mode works fine for many people but can cause errors later down the line.

**How do I get my TID16/SID16?**  
Open the pk8 file in PKHeX and hover over its Pokémon's TID. Both of these should be 5 digit numbers.

**I put files in my Distribution directory but the bot can't find them.**  
Check that 1) the files are legal, 2) they can be Surprise Traded if you're trying to Surprise Trade, 3) you are putting the files in a location where the bot has access (NOT OneDrive).

**Seed checking only returns an error about z3.**  
Review the guide and ensure that you have installed z3 properly. Make sure you have the correct version and you have unblocked the dlls. You may need to check that you have the most recent [Visual C++ Redistributable](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads) installed. In rare cases, you may need to take ownership of the dlls on a Windows PC (Google how to do this).

**I am getting the error "Echo: Exception: TwitchLib.Client.Exceptions.BadStateException: Must be connected to at least one channel." on Twitch.**  
Your bot was slow to connect to Twitch when it tried to send an Echo. This can happen on spotty internet. This should be fine as long as your bot connects eventually and responds.

**I am using a hotspot/hotel Wi-Fi/Windows 7 and the bot quits working midway through a routine.**  
Use a reliable connection. Windows 7 is known to have issues.

## I have read all of this, but nothing is working. ##  
Read the [PKHex-Plugins Wiki](https://github.com/architdate/PKHeX-Plugins/wiki) or the [SysBot.NET Wiki](https://github.com/kwsch/SysBot.NET/wiki). Make sure you have rebooted your Switch. If these still don't resolve your issue, come to the ALM Discord linked on the repository.
- Ask any PKHeX-Plugins questions in #plugins-help.
- Ask any SysBot.NET questions in #sysbot-help.