## Link Trade Bot
- The bot will trade from your first box & first slot. Be sure that is the box that opens when you view your box data.
- New Pokémon will be injected to this slot, so be sure you aren't storing anything here you don't mind losing.

## Operation through Discord/Twitch
- If the `DistributeWhileIdle` field is set to `False` (only checked when pressing Start) then no Pokemon from the distribution folder will be given out at the specified link codes. At this point the only way to trigger a trade through the bot would be through Discord/Twitch/YouTube integration.
- To trade, use the `trade` command with your bot prefix along with either an attached Pokémon file (.pk8, .pa8, .pb8, .pk9) or a Showdown set (set is generated using [Auto-Legality Mod](https://github.com/architdate/PKHeX-Plugins)). The bot will add you to the queue and give you a randomized code to trade to.
- Start searching at that code and once a trainer is found, the bot will trade the requested Pokemon to the trainer.

## Auto-Legality Mod (ALM)
For further information on how to generate sets compatible with ALM to use with the Link Trade bot, refer to the following pages on the PKHeX-Plugins Wiki:
- [Getting Started with Auto-Legality Mod](https://github.com/architdate/PKHeX-Plugins/wiki/Getting-Started-with-Auto-Legality-Mod) for basic information on creating a set.
- [ALM Showdown Sets](https://github.com/architdate/PKHeX-Plugins/wiki/ALM-Showdown-Sets) for additional customizations.
    - SysBot.NET currently supports `Ball:`, `Shiny:`, and `Language:` freely.
    - For custom Trainer Data inputs, `Operation > Legality > AllowTrainerDataOverride` must be toggled. This allows use of `OT:`, `TID:`, `SID:`, and `OTGender:`.
    - LA and LZA allow the use of `Alpha: Yes`.
    - Batch editor commands may be used if enabled under `Operation > Legality > AllowBatchCommands`. We won't cover the Batch Editor in further detail and recommend you read the [Batch Editor Guide](https://projectpokemon.org/tutorials/save-editing/using-pkhex/how-to-use-the-batch-editor-in-pkhex-r77/) to learn how to use it.
- [Using Custom Trainer Data](https://github.com/architdate/PKHeX-Plugins/wiki/Trainer-Data) to set default custom Trainer Data for yourself on a game-by-game basis. The configuration is the same except the `trainers` folder should be linked under `GeneratePathTrainerInfo` in SysBot.NET. See the [Legality Settings](https://github.com/kwsch/SysBot.NET/wiki/Legality#custom-trainer-data) page for more information.