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

You can schedule trades via Discord/Twitch/YouTube. If **DistributeWhileIdle** is enabled, the bot will trade Pokémon from the Distribution folder based on the settings under **Distribution**.

For trading bots, it is recommended to use the **Flex** bot as it will handle all types of trade. For information on how to configure Flex trading, refer to [the associated wiki topic](https://github.com/kwsch/SysBot.NET/wiki/Settings#flex-trade-settings).

### Other Settings

1. Trade
   - **TradeWaitTime**: Adjusts the number of seconds the bot waits for a trainer to meet it. Default is 45 seconds.
   - **MinTradeCode** / **MaxTradeCode**: The range of Link Codes the bot uses. Set them to the same value if you want to use the same Link Code every time.
1. **Distribution**: Trades Pokémon from the Distribution folder while idle. If the Pokémon the other party shows matches a nickname from the folder, the bot will specifically inject that Pokémon to trade. Otherwise, it trades all the Pokémon in the folder in a specific order.
   - **DistributeWhileIdle**: Toggles idle distribution on or off.
   - **Shuffled**: The bot will trade all Pokémon in the Distribution folder and then shuffles the order when it starts over.
   - **LedySpecies**: If set, the bot will require a matching species for a Ledy swap via nickname.
   - **TradeCode** / **RandomCode**: If **RandomCode** is enabled, the bot will randomize Link Codes with **MinTradeCode** and **MaxTradeCode** under the Trade category. Otherwise, it uses the code specified in **TradeCode**.
   - **SynchronizeBots**: If multiple distribution bots are active, this allows them to start trades at the same time. It is recommended to have all bots block each other to avoid matching.
   - **SynchronizeDelayBarrier**: Amount of time in seconds to wait once all bots are prepared to start a trade.
   - **SynchronizeTimeout**: Amount of time in seconds to wait before all bots are released, even if not all bots are ready.