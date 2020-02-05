## ConsoleApp Configuration

- In order to run the console application launcher, you must set up the config files for the bots you wish to run.
- On first run, the application will create the folders of supported bots. (Surprise, LinkCode, ShinyEgg, etc).
- To configure a bot, create a text file starting with `bot` (e.g. `bot1.txt`), and edit it to have the following lines:

```
192.168.1.1 (IP ADDRESS HERE)
6000 (PORT HERE)
```

For specific bots like the Pokémon bots, supplementary lines are necessary to power the extra features.

### Surprise Trade Bot
```
192.168.1.1 (IP ADDRESS HERE)
6000 (PORT HERE)
Absolute Path to a folder where to load PKM files to randomly distribute
Absolute Path to a folder where to dump PKM files received via trade
```

### Trade Bot
```
192.168.1.1 (IP ADDRESS HERE)
6000 (PORT HERE)
Absolute Path to a folder where to dump PKM files received via trade
Absolute Path to a folder where to load PKM files to randomly distribute when idle
```

### Shiny Egg Bot
```
192.168.1.1 (IP ADDRESS HERE)
6000 (PORT HERE)
Absolute Path to a folder where to dump PKM files received from daycare lady (optional)
```