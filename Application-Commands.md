# Intro

You maybe have heard something about them. _"Slashcommands"_ or _"Contextcommands"_. They're a new command system added to discord.

For example if you open up a discord chat and type in `/`, you'll see a bunch of commands popping up, for example `/shrug`, `/spoiler` and some more commands. Tehy are called **slash commands**.

Context commands are a bit more _complicated?_. They are currently limited to desktop versions of discord (PC, Laptop, ...). You can use them by right-clicking on a user or a message when you head to the `Apps` tab. There are two types of them. **user context commands** and **message context commands**

# Usage

Enough talk, let's do some coding.

To create a simple slashcommand, we need to use the `ui` class which we previously created

```py
@ui.slash.command()
```

You can create slashcommands with python [decorators](https://www.programiz.com/python-programming/decorator).
All you gotta do is add that small piece of code before a callbackfunction


```py
@ui.slash.command()
async def my_command(ctx):
    ...
```