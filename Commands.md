# Target Selecting
* Endstone does not support native target selecting, thus this section will go over how PrimeBDS tackles this. Nearly all commands, when available, will support @a @r @s and @p target selectors. Currently, only name, type, x, y, z, and r are supported filters. You cannot use != in the filters yet. Some commands have target selectors disable by default due to use-case. This section will be updated as needed until PrimeBDS supports target selecting fully.

# Scripts & Command Blocks
* All commands should currently support both command blocks and Script API (it will register as a server ran command in this case).

# Command Overrides
* PrimeBDS takes the liberty of including permissions from vanilla Minecraft and Endstone to fill more like an overall improvement while not taking away existing functionality. For example, /op will still function as normal but will also apply the necessary changes as if ran through the /setrank command. This applies to Endstone's /ban and /unban as well as Minecraft's /kick command for the default "mod" rank.

# User
* /playtime [leaderboard: bool]
   * Displays the users playtime or optionally the top 10 highest playtimes on the leaderboard.
* /ping [player: player]
   * Returns the ping of the target
* /spectate [player: player]
   * Depending on the config, allows what is classified as a "spectating" player to wrap to those who are not "spectating" players. This can range from being tag specific or depending on the actual gamemode. Without an argument, will open a player list.
* /refresh
   * Refreshes the users commands and permissions based on their internal rank.

# Admin
## Server Management
* /activity <player: player> [page: int]
   * Returns a list of play sessions, outlining how long a player was online during each session they logged in and then logged off. The activity sessions list is paginated and can be viewed by inputting different page arguments. 
* /activitylist [page: int] [filter: highest|lowest|recent]
   * Returns a list of total playtime from every user. You can filter based on recent activity, lowest playtime, and highest playtime. Similar to activity the data is paginated.
* /alist <subaction: profiles|list|check>
* /alist <subaction: add|remove> <player: string> [ignore_max_player_limit: bool]
* /alist <subaction: create|delete|use> <name: string>
   * An improved variant of the allowlist command. Similar to the whitelist/allowlist command, you are able to add or remove players with the added option to ignore the max player limit on the server. You can create "profiles" which are multiple variants of allowlists and switch between them with the "use" argument. You can create or delete profiles, use "list" to list all players on that profile, use "profiles" to view all available profiles, and "check" how many users are listed on the given profile.
* /bossbar <player: player> <color: color> <percent: float> <title: message>
* /bossbar <player: player> clear
   * A simple bossbar command that'll display a bossbar to the target. You can customize the color, percentage, and title. To remove a boss bar, instead of a color you can type "clear".
* /grieflog <radius: int> [action: login|logout|block_break|block_place|opened_container] [player: player]
* /grieflog delete <subaction: all|time> [time_in_minutes: int]
   * Returns all logs depending on the radius and filter. The player argument determines which player's logs it'll search for, if empty, will search for any player within the range. In the config, you can set grief logs to automatically purge on a timer or manually delete the logs based on how old the log is or everything. For server memory, it may be important the file size of stored logs does not get too large.
* /levelscores <subaction: save|load|list|delete> [name: string]
   * This will save a json file representation of the entire server's scoreboard system and allow you to load it onto any world. This can be used to backup scoreboards or to transfer the scoreboards between levels.
* /monitor <subaction: on|off> [time_in_seconds: int]
   * Live updates, defaulting to 1 second or higher, of the servers performance. You can view the TPS, average MSPT, tick usage, loaded chunks, entity count, and many other useful variables to diagnose potential performance issues. From personal testing, the numbers will range from green, then yellow, then red to highlight severity for MSPT and TPS. Loaded chunks displays overworld chunks as green, nether chunks as red, and end chunks as gray.
* /reloadscripts
   * This command will reload all addon-based scripts and skip Endstone plugins. This command has a useful alias (/rs or /rscripts).
* /send <player: player> <ip: string> <port: int>
   * An improved variant of the transfer command. Unlike /transfer, this command is available to operators, able to utilize target selectors, and avoid invalid ip and port inputs. 
* /setrank <player: player> <rank: default|operator> (subject to change)
   * Sets both the public facing and internal rank of a target player. PrimeBDS has an internal permissions system and allows certain ranks to have permissions even if they do not have operator. This combines existing permissions from both Endstone and vanilla Minecraft. This command overrides /op and /deop.
* /updatepacks resource <subaction: version|uuid>
* /updatepacks behavior
   * Through Mojang's official npm library, you are able to update behavior packs in-game. In addition, you can update the version number or UUID of all resource packs. This will force any players that join the server after restart to redownload packs. UUIDs generated from this command is always randomly generated and should not cause conflicts. 
* /viewscriptprofiles
   * In-game, you are able to view the CPU PROFILES generated when testing script performance using /script or similar debuggers.
* /world delete <name: string> [delete_files: bool]
* /world create <name: string>
* /world list
* /world send <name: string> <player: player>
* /world cmd <name: string> <command: string>
   * Manages the multiworld module of the plugin. You are able to create sub-worlds, delete sub-worlds, list all available worlds, send commands from the main world to sub-worlds, and transfer to any available world. You must use /world cmd to send commands from the terminal or in-game to another world. All worlds are managed within the modules section of the config. This command and the module is disabled by default.
* /primebds <subaction: configuration_path> 
   * The configuration path auto-fills and allows you to input values, strings, booleans, or any value into the config in-game. Configuration options can be edited in it's entirety in-game. However, you cannot add new configuration options in-game and will have to do so manually. This would be the case for things like modifying combat logic as well as multiworld.

## Moderation
* /clearchat
   * Adds 100 new lines to the chat to remove immediate messages
* /globalmute
   * Players without the permission "primebds.globalmute.exempt" are unable to speak. Operators currently have this permission.
* /enderchest <player: player>
   * Allows you to view another player's ender chest.
* /invsee <player: player>
   * Allows you to view another player's inventory.
* /punishments <player: player> [page: int]
   * Allows you to view a player's punishment history.
* /alts <player: player>
   * Lists all valid alt accounts using the target's IP and device ID.
* /modspy [toggle: bool]
   * Toggles global moderation logs. This is enabled by default for "mod" rank and higher.
* /socialspy [toggle: bool]
   * Enables you to view private messages sent by other players.
* /vanish
   * Hides your presence within the server. This command is currently in beta and does not remove users from the playerlist or prevent sounds from being heard from the player. However, you are immune to damage, cannot pickup items, and you are essentially invisible to other players.
* /mute <player: player> [reason: message]
   * Permanently mutes a player.
* /unmute <player: player> 
   * Unmutes a player.
* /tempmute <player: player> <duration: int> <time: second|minute|hour|day|week|month|year> [reason: message]
   * Temporarily mutes a player. This cancels private messages as well as global chat.
* /ban <player: player> [reason: message]
* /permban <player: player> [reason: message]
   * Permanently bans a player.
* /unban <player: player> 
* /parson <player: player> 
* /removeban <player: player> 
   * Unbans a player.
* /tempban <player: player> <duration: int> <time: second|minute|hour|day|week|month|year> [reason: message]
   * Temporarily bans a player.
* /ipban <player: player> <duration: int> <time: second|minute|hour|day|week|month|year>  [reason: message]
* /ipban <player: player> forever [reason: message]
   * Temporarily or permanently bans a player's IP address. This prevents users sharing an IP from joining.

## Miscellaneous & QoL Commands
* /gmc [player: player]
   * Alias to quickly enter creative mode.
* /gms [player: player]
   * Alias to quickly enter survival mode.
* /gma [player: player]
   * Alias to quickly enter adventure mode.
* /gmsp [player: player]
   * Alias to quickly enter spectator mode.
* /gmt [player: player]
   * This command will quickly toggle you between survival and creative mode.
* /feed [player: player]
* /eat [player: player]
   * Restores saturation to full for the target player.
* /heal [player: player]
   * Restores health to the target player's max health.
* /offlinetp <player: player>
   * Teleports you to the target player's last logoff location.
* /bottom
   * Teleports you to the closest air pocket downward.
* /top
   * Teleports you to the highest block above you.
* /plist <filter: ops|default|offline|online|muted|banned|ipbanned|vanished>
   * A variant to the /list command with the addition of filters. This will list anyone who fits the given category.
* /fly [player: player] [toggle: bool]
   * A better variant of /ability mayfly. Utilizing Endstone's flight setter, this will toggle flight on the player. This will completely stop the player from flying if they are already in flight if toggled false.
* /check <player: player> [filter: info]
   * This will give a list of useful information about the player. Offline players can be targeted by this command. Filters will specify the type of info returned.
* /nickname <nick: string> [player: player]
* /nickname remove [player: player]
   * Allows you to change the target player's nametag or revert it back to the original.
* /speed <type: walkspeed|flypseed> <value: float> [player: player]
* /speed reset <type: walkspeed|flypseed> [player: player]
   * Allows you to change the target player's speed while walking or flying. Currently, walkspeed seems to only change you perspective on Minecraft Bedrock and may be changed in the future. You may also revert the speed to the default.
* /tip <player: player> <text: message>
   * Allows you to send a tip message to the target player.
* /popup <player: player> <text: message>
   * Allows you to send a popup message to the target player.
* /toast <player: player> <title: string> <text: message>
   * Allows you to send a toast to the target player.
