### Trade Bots
1. **LinkCode**: The bot will carry out scheduled link trades to trade a PKM file.
   * Schedule trades via Discord/Twitch/Distribution folder.
1. **Seed Check**: The bot will carry out scheduled link trades to peek at an offered PKM, and will send details of the PKM's origin (raid seed).
   * Schedule trades via Discord/Twitch/Distribution folder.
1. **Clone**: The bot will carry out scheduled link trades to copy an offered PKM, and will send the same PKM via trade when the trade partner changes their offered PKM.
   * Schedule trades via Discord/Twitch/Distribution folder.
1. **Dump**: The bot will carry out scheduled link trades to dump all offered PKM and message the user whatever was dumped along with legality checks.
1. **Flex**: Flexible bot will process anything in the SeedCheck->Clone->Dump->LinkCode queues.
   * Handles all queues rather than being assigned to only one queue.
   * Schedule trades via Discord/Twitch/Distribution folder.

For Trading Bots, it is recommended to use the **Flex** bot as it will handle all types of Trade. 
* If wish to disallow certain trade types, blacklist the commands/modules for those queue types.
* You can adjust the weights of the queues to customize how users are prioritized:
   * First come, first serve: Set the Count weights to zero, set the weight mode to Add, and set the Time weights to the same value.
   * Biggest queue first: Set the Count weights to the same value, and set the time weights to zero.
   * Mix and match the weights as you see fit. Default is 100 for count, and 1 for time.
   * Note: Users with sudo permission are given highest weight, and will be processed first.