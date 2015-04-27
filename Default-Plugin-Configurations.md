Here's a list of default plugins and any specific configuration options that you can set (as of v0.2.0-pre). Remember that all of these can be edited on the fly with `!config set [option] [pluginNameShort] [value]`. All plugins listed below are in the `Name (plugins/path)` format.

## Note Plugin (`communications/notePlugin`)

`"allowedUsers"`: Array containing users allowed to purge the note database.

`"notes"`: Dictionary containing all notes and their destinations. You **don't** need to touch this, really.

## Rep Plugin (`communications/repPlugin`)

`"allowedUsers"`: Array containing users allowed to purge the rep database.

`"lastRep"`: String containing the last user to receive rep and from whom, to avoid users spamming one user with rep.

`"repData"`: Dictionary containing a list of users and their rep. **Don't** touch unless you want to artificially inflate your rep, or something sneaky like that.

## Forum Feed Viewer Plugin (`media/forumFeedPlugin`)

`"feedUrl"`: The URL of the feed to check. Get parameters and HTTPS are also supported.

## Man Plugin (`media/manPlugin`)

`"blacklist"`: Array containing users banned from using this plugin (useful if they're using the bot to amplify their spam)

## MSDN Plugin (`media/msdnPlugin`)

No available settings.

## Wikipedia Plugin (`media/wikipediaPlugin`)

`"blacklist"`: Array containing users banned from using this plugin (useful if they're using the bot to amplify their spam, or accessing *inappropriate* pages)

## Away Plugin (`util/awayPlugin`)

`"allowedUsers"`: Array of users allowed to purge the away database.

`"awayReasons"`: Dictionary of users and their away reasons. Internal use only.

`"pmOnly"`: `"yes"` if the plugin will only respond via PM, `"no"` if the plugin can respond into a channel.

## Configuration Editor Plugin (`util/configEditor`)

**WARNING: ** If you edit this via the !config command and mess it up, you'll not be able to edit the configuration any more through IRC; you'll have to log into the server that is running the bot and manually fix it. **You have been warned!**


`"allowedUsers"`: Array of users allowed to edit the configuration of plugins.
`"pmOnly"`: `"yes"` if the plugin will only respond via PM, `"no"` if the plugin can respond into a channel.

## Help Plugin (`util/helpPlugin`)
`"pmOnly"`: `"yes"` if the plugin will only respond via PM, `"no"` if the plugin can respond into a channel.
`"tasks"`: Dictionary containing all the help texts for the currently loaded commands. Rewritten when the bot restarts/rehashes. Internal use only.

## Plugin Administration Tool (`util/pluginAdmin`)

**WARNING: ** If you edit this via the !config command and mess it up, you'll not be able to rehash any more through IRC; you'll have to log into the server that is running the bot and manually fix it. **You have been warned!**

`"allowedUsers"`: An array of users allowed to load, unload and rehash plugins.

`"disallowedPlugins"`: An array of plugins that can't be unloaded (the `Plugin Administration Tool` setting is probably best left there!)

## Quit Plugin (`util/quitPlugin`)

`"allowedUsers"`: An array of users allowed to make the bot quit.

## Version Plugin (`util/versionPlugin`)

No available settings.