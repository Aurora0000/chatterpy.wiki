# API Reference
[[Skip to Function Hooks|API-Reference#function-hooks]].

**Disclaimer: All information here was collected from ChatterPy as of 0.3.0-pre.** Things may have changed since then (it's a pre-release, what do you expect?). The only *reliable* way to find out the API for certain is to check the code, however every effort's been made to update it for your convenience.

## chatterconf Files
ChatterPy plugins require two configuration files. This approach means that core plugin-related data (that users won't touch, like the module name) goes in the .yapsy-plugin file, whereas useful configuration that your plugin provides goes in .chatterconf files.

### JSON Overview
ChatterPy .chatterconf files use JSON formatting. It's pretty human readable, but if you're not acquainted with it, here's a quick overview.
- JSON is essentially a dictionary (think of Python dictionaries). It has key-value pairs, and these can be nested. For example:

`    {
        "somethingElse": {
            "otherValue": "whatever"
        }
    }`

- Keys must always be strings (enclosed with ""), values can be strings (`"value"`), integers (`1337`), arrays (`[1,2,3]`) or dictionaries (`{"key":"value"}`).

### Necessary values
    {
        "activated": "true",
        "depends": [
        
        ],
        "help": {
        
        }
    }
Here's an explanation of each element:
- Activated is an internal store of whether the plugin should be active or inactive. Set it to true or your plugin will never load!
- Depends lists your module dependencies. ChatterPy checks these and won't load your plugin unless the necessary modules are installed (this is a good thing, no-one likes ImportError crashes!)
- Help contains help texts for all of your commands. They must be in the following format:
    "help": {
        "task": {
            "argument": "Does something.",
            "argument2 [name]": "Does something with name."
        }
    }
- "Task"-level entries **must** contain another dictionary. They cannot contain help commands directly!

## yapsy-plugin Files
These are relatively simple to use.

    [Core]
    Name = Example
    Module = example

    [Documentation]
    Author = You
    Version = 0.1
    Website = https://int0x10.com
    Description = Whatever
The important things to remember are:
- Name must be unique, or things will go wrong badly (behaviour isn't predictable if you do this, it just depends whether your module is loaded last or first)
- Module must be the name of your code file (without the .py)

## Function Hooks
In your plugin's code, if you want to respond to a certain event (e.g. a !message), you just need to add that particular function to your code, and ChatterPy will run it when needed. If you don't care about an event, you don't need to do anything; if ChatterPy can't find the right hook, it'll just skip your plugin for that event.

**Important note:** If a function contains the parameter `user`, assume that it's provided in the form `nick!user@host`. If you want their nickname only, use:

    `user = user.split("!")[0]`

### `plugin_loaded(self)`
This is called when your plugin is being loaded. 

### `privmsg(self, user, channel, msg)`
This is called when a message is sent to any channel your bot is in, or a PM. If it's a PM, the channel will be the same as the bot's nick (accessible via manager.app.nickname). 

### `botmsg(self, user, channel, task, args)`
This is called when anyone send a message containing `!message`, or something in this format. `task` will be the `!message` section, with the exclamation mark removed. `args` will contain anything after this. **It may be empty!**

**Pitfall**: privmsg will *also* be called before this is called if the message contains `!`. Be aware of this.

### `joined(self, channel)`
This is called when the **bot** joins a channel. It is **not** called if a user joins a channel that your bot is in (if you want this, use the hook `user_joined(self, user, channel)`)

### `user_joined(self, user, channel)`
This is called when a user joins a channel that your bot is **already in**.

### `user_changed_nick(self, old_nick, new_nick)`
This is called when a user changes their nick and is visible to the bot (e.g. that user was in one of the bot's channels). **Both** `old_nick` and `new_nick` are in the nick!user@host format, for consistency.

### `action(self, user, channel, msg)`
This is called when a user sends a message with the /me command. `msg` **won't** include anything like `* User`, just the message they sent.

## `on_except(self, record)`
Called when there's an exception. `record` is a `LogRecord` detailing the error.

## `kicked(self, user, channel, kicker, message)`
Called when a user is kicked. `user` is `manager.app.nickname` if the bot is kicked.