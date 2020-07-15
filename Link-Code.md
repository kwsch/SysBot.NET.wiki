### Link Code Bot
- The bot will trade from your first box & first slot. Be sure that is the box that opens when you view your box data.
- New Pokémon will be injected to this slot, so be sure you aren't storing anything here you don't mind losing.

### Operation through Discord/Twitch/YouTube
- If the `DistributeWhileIdle` field is set to `False` (only checked when pressing Start) then no Pokemon from the distribution folder will be given out at the specified link codes. At this point the only way to trigger a trade through the bot would be through Discord/Twitch/YouTube integration.
- To trade, use the `trade` command with your bot prefix along with either an attached pk8 file or a showdown set (set is generated using [Auto Legality Mod](https://github.com/architdate/PKHeX-Plugins)). The bot will add you to the queue and give you a randomized code to trade to.
- Start searching at that code and once a trainer is found, the bot will trade the requested Pokemon to the trainer.