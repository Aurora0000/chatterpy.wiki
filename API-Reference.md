# API Reference
**Disclaimer: All information here was collected from ChatterPy as of release `0e407e0666e8359396548fd86504fa1c06058f1a` (before v0.1.0-pre!).** Things may have changed since then (it's a pre-release, what do you expect?). The only *reliable* way to find out the API for certain is to check the code, however every effort's been made to update it for your convenience.

If you actually want the function hooks, scroll right down!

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