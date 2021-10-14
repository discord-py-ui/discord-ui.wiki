# Installation

To get started, you need to install the libary of course.


### Windows
```cmd
> py -m pip install discord-ui
```

### Linux
```console
$ python3 -m pip install discord-ui
```


# Setup

All you need to do is creating a discord bot instance.

```py
# import the libary
import discord_ui
from discord.ext.commands import Bot
bot = Bot(" ")
```

Then you need to create a `UI` instance which we will use later

```py
...
ui = discord_ui.UI(bot)
```

That's everything for the setup