## Trade Bots
The bot performs trades separated by queue. The Seed Check queue is separate from the Trade queue, and bots only process the queue they are assigned to. If the bot is assigned as FlexTrade, it will process all queues assigned by their weight.

The bot will private message users when it is their turn to be processed.

1. **Surprise Trade**: The bot will surprise trade PKM files from the Distribution folder.
1. **Link Code**: The bot will carry out scheduled link trades to trade a PKM file.
1. **Seed Check**: The bot will carry out scheduled link trades to peek at an offered PKM, and will send details of the PKM's origin (raid seed).
1. **Clone**: The bot will carry out scheduled link trades to copy an offered PKM, and will send the same PKM via trade when the trade partner changes their offered PKM.
1. **Dump**: The bot will carry out scheduled link trades to dump all offered PKM and message the user whatever was dumped along with legality checks.
1. **Flex**: Flexible bot will process anything in the SeedCheck->Clone->Dump->LinkCode queues. The priority for the queues can be adjusted with [Queue Settings](https://github.com/kwsch/SysBot.NET/wiki/Settings#queue-settings).
   * Handles all queues rather than being assigned to only one queue.

You can schedule trades via Discord/Twitch/YouTube. If **DistributeWhileIdle** is enabled, the bot will trade Pokémon from the Distribution folder based on the settings under **Distribution**.

For trading bots, it is recommended to use the **Flex** bot as it will handle all types of trade. For information on how to configure Flex trading, refer to [the associated wiki topic](https://github.com/kwsch/SysBot.NET/wiki/Settings#flex-trade-settings).