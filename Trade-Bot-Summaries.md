## Trade Bots
The bot performs trades separated by queue. The Seed Check queue is separate from the Trade queue, and bots only process the queue they are assigned to. If the bot is assigned as FlexTrade, it will process all queues assigned by their weight.

The bot will private message users when it is their turn to be processed.

1. **Surprise Trade**: The bot Surprise Trades PKM files from the Distribution folder.
1. **Link Code**: The bot link trades Pokémon from either a Showdown set or a file.
1. **Seed Check**: The bot link trades to peek at an offered Pokémon and then calculates the raid seed for Max Raid Den RNG abuse.
   - **ShowAllZ3Results**: Return all seeds that match a Pokémon's EC, PID, and IV spread. In some cases, such as promoted 5 star raids, a Pokémon can match multiple seeds. The users will have to look up each one in an RNG calculator to figure out the correct one.
1. **Clone**: The bot link trades to copy an offered Pokémon and then trades the clone back when the trade partner changes their offered Pokémon.
1. **Dump**: The bot link trades to dump all offered Pokémon and their legality checks into the DMs of the the user who requested the trade.
   - **MaxDumpsPerTrade**: Max number of Pokémon the bot scans before disconnecting.
   - **MaxDumpTradeTime**: Max number of seconds the bot waits for Pokémon before disconnecting.
1. **Flex**: Flexible bot will process anything in the SeedCheck->Clone->Dump->LinkCode queues. The priority for the queues can be adjusted with [Queue Settings](https://github.com/kwsch/SysBot.NET/wiki/Settings#queue-settings).
   * Handles all queues rather than being assigned to only one queue.
1. **Distribution**: Not a selectable bot. If **DistributeWhileIdle** is enabled, a trade bot will trade Pokémon from the Distribution folder based on the settings under **Distribution**.

You can schedule trades via Discord/Twitch/YouTube.

For trading bots, it is recommended to use the **Flex** bot as it will handle all types of trade. For information on how to configure Flex trading, refer to [the associated wiki topic](https://github.com/kwsch/SysBot.NET/wiki/Settings#flex-trade-settings).

#### Trade Bot Settings

- **TradeWaitTime**: Adjusts the number of seconds the bot waits for a trainer to meet it. Default is 45 seconds.
- **MinTradeCode** / **MaxTradeCode**: The range of Link Codes the bot uses. Set them to the same value if you want to use the same Link Code every time.