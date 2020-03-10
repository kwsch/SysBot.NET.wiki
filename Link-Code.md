### Link Code Bot
- The bot will trade from your first box & first slot. Be sure that is the box that opens when you view your box data.
- New Pokémon will be injected to this slot, so be sure you aren't storing anything here you don't mind losing.

### Operation through Discord/Twitch
- If the `DistributeWhileIdle` field is set to `False` (only checked when pressing Start) then no Pokemon from the distribution folder will be given out at the specified link codes. At this point the only way to trigger a trade through the bot would be through Discord/Twitch integration.
- To trade, use the `trade` command with your bot prefix along with either an attached pk8 file or a showdown set (set is generated using [Auto Legality Mod](https://github.com/architdate/PKHeX-Plugins)). The bot will add you to the queue and give you a randomized code to trade to.
- Start searching at that code and once a trainer is found, the bot will trade the requested Pokemon to the trainer.

### Operation when Idle
- When the bot(s) do not have any priority trades to make, they will be left idle.
- If you wish to keep the bots busy, set the `DistributeWhileIdle` field to be set to `True` before the bots are called to Start.
- This will grab legal pk8 files from the distribution folder and randomly choose a Pokemon to trade from that pool.
- The trade code used will be between the Min and Max range that you have specified in the Hub settings.
- This feature would typically be used for trade bot streams to distribute a specific Pokemon/random Pokemon from a pool to the viewers.
- Continue reading for details on how users can influence your Bot to give them a specific Pokemon rather than random.

### Ledy Functions
In prior generations, trade bots were able to perform automated trades across the GTS.
- Users would upload a Ledyba with a specific nickname. 
- When the bot sees their Ledyba with a specific nickname, it will fulfill the trade with something matching their specific request.

With SysBot, we can perform similar functions to allow your randomly matched trade partners some control in what is traded to them.
- Name your files in the distribution folder with unique names. Make sure they aren't bad words (wordfilter).
- In the SysBot settings, double check the Species the trade partner must offer in to unlock this function (default Wooloo). 
  - To disable this restriction and allow any species (only check nicknames), set the Species to None.
- When doing random distribution, if your matched trade partner shows a Pokemon with a nickname matching one of your magic filenames, the bot will trade that magic Pokemon instead!