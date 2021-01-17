## Information ##
This is a basic guide for common issues that users have with SysBot.NET.

## Common Issues for SysBot.NET ##
**I do not have CFW.**  
You are out of luck unless you are able to hack your Switch and install CFW. The rest of this guide will not be helpful to you until you solve this problem.

**I do not have Pokémon Sword/Shield, or I do not have the game open.**  
Please ensure that you have the game and opened it. In particular, the bot will not detect trainer data properly if you start it before the game has loaded.

**I am not on the latest commit.**  
Many issues people have are already fixed on more recent builds. The most recent release is not the same as the most recent commit! You can build these yourself, or download the [latest build from Project Pokémon](https://projectpokemon.org/home/files/file/4207-sysbotnet-automatic-build/).

**Nothing happens when I try to open SysBot.exe.**  
This is usually a problem with mismatched DLLs or a bad config.json. Remove your extra `PKHeX.Core.dll` and `PKHeX.Core.Automod.dll` files; you should only be using these if you are willing to risk problems with development builds. You may have to delete config.json and redo your settings if your problem is not with DLLs.

**I am having an error about "Field not found" or "Method not found" every time I try to trade.**  
Ensure that you have the latest commit. Remove any ``PKHeX.Core.dll`` or ``PKHeX.Core.AutoMod.dll`` files in the SysBot.exe directory; these should only be added if you want to risk unstable development builds. SysBot.exe already contains stable versions of these DLLs.

**I am unable to trade or generate a Pokémon that is newly released.**  
**I do not know how to make new event Pokémon legal in SysBot.**  
- Ensure that you are on the latest commit of SysBot.NET.
- For new event Pokémon, follow the instructions for setting up ``MGDBPath`` on [Legality Settings](https://github.com/kwsch/SysBot.NET/wiki/Legality#other-settings).
- If the latest commit of SysBot.NET does not work, you can [update your PKHeX Core and Auto Legality Mod to UNSTABLE builds](https://github.com/kwsch/SysBot.NET/wiki/Updating-PKHeX-Core-and-ALM), but do not do this unless you understand what you are doing.

**I am using sys-botbase version 1.3, 1.4, or 1.5, and I am having connection errors or bad eggs.**  
The currently recommended version of sys-botbase is [version 1.6](https://github.com/olliz0r/sys-botbase/releases/tag/v1.6). Previous versions contain a bug that is known to cause many issues, such as bad eggs, shifting to box 11, failure to start trades, multiple Y-Comm opens, etc. Remember to restart your Switch after installing a sysmodule. If you still have problems with Wi-Fi connection dropping, consider switching to [USB-Botbase](https://github.com/kwsch/SysBot.NET/wiki/Configuring-a-new-USB-Connection).

**I am seeing empty or garbage trainer data when I connect to SysBot.NET.**  
When you first connect, the bot should display your trainer name and 6-digit trainer ID. If you do not see this, this means your RAM is displaced. This is usually because of Edizon's cheat engine (even if no cheats are loaded), Tesla, Capturesight, or layeredFS / game mods. You can temporarily disable all Atmosphère cheats by holding L while booting up the game. Once you have made those changes, reboot your Switch and try again. If you still cannot fix the problem after removing the known offenders, you may need to delete everything except the Nintendo folder and reinstall CFW.

**I instantly get a crash every time I try to connect or start a bot.  
I get an error about ``SysBot.Base.SwitchConnectionAsync.Read(Byte[] buffer)``.**  
Open Command Prompt and try to ``ping`` your IP. If this fails, you have a problem with your connection setup. These errors can happen if your connection has ended and crashed the bot. Ensure that:
1. You have properly installed sys-botbase correctly (this includes putting the files in the right place and restarting your Switch).
2. Your IP is correct (check Homebrew Menu and press Y).
3. Your port is 6000 (DO NOT CHANGE THIS).
4. Your PC is on the same network as your Switch.
5. You are either online in-game or running ldn_mitm.
6. Your Switch is close enough to your router to reduce Wi-Fi errors.  

If you still have problems with Wi-Fi connection dropping, consider switching to [USB-Botbase](https://github.com/kwsch/SysBot.NET/wiki/Configuring-a-new-USB-Connection).

**I am scared of getting banned if I go online.**  
We have not heard of anyone being banned for using SysBot.NET. However, use these tools at your own risk, and do not pirate, install NSPs, etc while online. SysBot.NET's offline bots will work in LAN mode. Obviously you need to go online if you want to use any of the trade bots online.

**I have changed (some setting) but it is not immediately working.**  
Close the program and restart it.

**I see trainer data when I connect and the bot produces messages, but the game is not moving at all.**  
Dock your joycons and disconnect any extra controllers. It is also acceptable to [disconnect all controllers entirely](https://www.nintendo.co.uk/Support/Nintendo-Switch/How-to-Delete-Pairing-from-a-Nintendo-Switch-Console-1471336.html) from the system menu. Check the Controller menu from Home screen and ensure that you see a [Pro Controller at the bottom](https://cdn.discordapp.com/attachments/681314564230610985/687475601510236178/unknown.png) when the bot is activated. If you see "No other controllers are connected" after starting the bot, re-install sys-botbase or USB-Botbase and restart your Switch.

**The bot does not finish entering the Link Code, enters all 1's in the Link Code, or the Link Code doesn't match.**  
You have a bad connection or you did not read the warning in the logs saying to set text speed to FAST. If your Wi-Fi network is unable to handle fast keypresses, increase the timing under ``Operation > Timings > KeypressTime``.

**I see trainer data when I connect, and the bot starts, but it doesn't make it into PIN entry or trade.**  
Ensure that you have a strong connection and your text speed is set to fast.

**I am getting error messages on Discord such as "The server responded with error 403: Forbidden".**  
Your bot doesn't have permission to manage messages. The bot is attempting to clear trade requests and failing. You need to either set its permissions or re-invite your bot with permission to manage messages. Review the [Discord Integration](https://github.com/kwsch/SysBot.NET/wiki/Discord-Integration) page.

**I want to set my custom OT/TID/SID for the Pokémon created by the bot.**  
This should be in config. Alternatively, you can create a directory with pkm files from trainers in the games you want to use and link that in the hub. See the [Link Trade](https://github.com/kwsch/SysBot.NET/wiki/Link-Trade#auto-legality-mod-alm) bot page and [Legality Settings](https://github.com/kwsch/SysBot.NET/wiki/Legality#custom-trainer-data) pages for more information on ALM configuration.

**RaidBot keeps crashing whenever it opens the raid.**  
This is often a symptom of sideloading files via layeredfs. Read the [Raid Bot page](https://github.com/kwsch/SysBot.NET/wiki/Raid-Bot) carefully.

**The bot gets stuck on the overworld with "Unexpected behavior, recover position".**  
Try changing your ScreenDetection to the other mode. Original mode works fine for many people but can cause errors later down the line.

**How do I get my TID16/SID16?**  
Open the pk8 file in PKHeX and hover over the Pokémon's TID. Both of these should be 5 digit numbers.

**I put files in my Distribution directory but the bot can't find them or won't trade them.**  
Check that 1) the files are legal, 2) they can be Surprise Traded if you're trying to Surprise Trade, 3) you are putting the files in a location where the bot has access (NOT OneDrive), 4) you do not have ads in the Pokémon's nickname or OT, 5) you have at least two unique trainer names.

**Seed checking only returns an error about z3.**  
Review the guide and ensure that you have installed z3 properly. Make sure you have the correct version and you have unblocked the dlls. You may need to check that you have the most recent [Visual C++ Redistributable](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads) installed. In rare cases, you may need to take ownership of the dlls on a Windows PC (Google how to do this).

**I am getting the error "Echo: Exception: TwitchLib.Client.Exceptions.BadStateException: Must be connected to at least one channel." on Twitch.**  
Your bot was slow to connect to Twitch when it tried to send an Echo. This can happen on spotty internet. This should be fine as long as your bot connects eventually and responds.

**I am using a hotspot/hotel Wi-Fi/Windows 7 and the bot quits working midway through a routine.**  
Use a reliable connection. Use USB-Botbase if you do not have a stable connection with sys-botbase over Wi-Fi. Windows 7 is known to have issues and not supported.

## I have read all of this, but nothing is working. ##  
Read the [SysBot.NET Wiki](https://github.com/kwsch/SysBot.NET/wiki) for the bot you are trying to run. Make sure you have rebooted your Switch. If these still don't resolve your issue, come to the ALM Discord linked on the repository.
- Ask any SysBot.NET questions in #sysbot-pkm-help.