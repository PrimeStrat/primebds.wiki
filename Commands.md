# Target Selecting
* PrimeBDS comes with a built-in target selector API. Meaning, most target selectors should actually work for nearly all PrimeBDS commands. PrimeBDS aims to fully support all native Bedrock target selector arguments in time but the essential ones such as radius, location, scores, and tags should function along with = and != comparisons. 

# Scripts & Command Blocks
* All commands should currently support both command blocks and Script API (it will register as a server ran command in this case).

# Command Overrides
* PrimeBDS takes the liberty of including permissions from vanilla Minecraft and Endstone to fill more like an overall improvement while not taking away existing functionality. For example, /op will still function as normal but will also apply the necessary changes as if ran through the /setrank command. This applies to Endstone's /ban and /unban as well as Minecraft's /kick command for the default "mod" rank.

# Command Descriptions
## Gamemode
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

## Inventory
* /enderchest <player: player>
   * Allows you to view another player's ender chest.
* /invsee <player: player>
   * Allows you to view another player's inventory.

## Item
* /enchantforce
* /giveforce
* /iteminfo
* /itemlore
* /itemname
* /itemtag
* /more
* /repair

## Java Parody
* /spectate [player: player]
   * Depending on the config, allows what is classified as a "spectating" player to wrap to those who are not "spectating" players. This can range from being tag specific or depending on the actual gamemode. Without an argument, will open a player list.
* /bossbar <player: player> <color: color> <percent: float> <title: message>
* /bossbar <player: player> clear
   * A simple bossbar command that'll display a bossbar to the target. You can customize the color, percentage, and title. To remove a boss bar, instead of a color you can type "clear".
* /alist <subaction: profiles|list|check>
* /alist <subaction: add|remove> <player: string> [ignore_max_player_limit: bool]
* /alist <subaction: create|delete|use> <name: string>
   * An improved variant of the allowlist command. Similar to the whitelist/allowlist command, you are able to add or remove players with the added option to ignore the max player limit on the server. You can create "profiles" which are multiple variants of allowlists and switch between them with the "use" argument. You can create or delete profiles, use "list" to list all players on that profile, use "profiles" to view all available profiles, and "check" how many users are listed on the given profile.

## Message
* /reply
   * Replies to the last message sent to the user
* /msgtoggle
* /staffchat
* /voice
* /note
* /broadcast
* /socialspy [toggle: bool]
   * Enables you to view private messages sent by other players.
* /tip <player: player> <text: message>
   * Allows you to send a tip message to the target player.
* /popup <player: player> <text: message>
   * Allows you to send a popup message to the target player.
* /toast <player: player> <title: string> <text: message>
   * Allows you to send a toast to the target player.

## Moderation
* /clearchat
   * Adds 100 new lines to the chat to remove immediate messages
* /globalmute
   * Players without the permission "primebds.globalmute.exempt" are unable to speak. Operators currently have this permission.
* /punishments <player: player> [page: int]
   * Allows you to view a player's punishment history.
* /alts <player: player>
   * Lists all valid alt accounts using the target's IP and device ID.
* /altspy
* /modspy [toggle: bool]
   * Toggles global moderation logs. This is enabled by default for "mod" rank and higher.
* /vanish
   * Hides your presence within the server. This command is currently in beta. As such, the only limitation is that this command does not remove vanished players from the playerlist.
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
* /ipmute
* /nameban
* /unnameban
* /warn
* /unwarn
* /warnings
* /jail
* /jails
* /unjail

## Movement
* /offlinetp <player: player>
   * Teleports you to the target player's last logoff location.
* /bottom
   * Teleports you to the closest air pocket downward.
* /top
   * Teleports you to the highest block above you.
* /fly [player: player] [toggle: bool]
   * A better variant of /ability mayfly. Utilizing Endstone's flight setter, this will toggle flight on the player. This will completely stop the player from flying if they are already in flight if toggled false.
* /speed <type: walkspeed|flypseed> <value: float> [player: player]
* /speed <value: float> 
* /speed reset <type: walkspeed|flypseed> [player: player]
   * Allows you to change the target player's speed while walking or flying. Currently, walkspeed seems to only change you perspective on Minecraft Bedrock and may be changed in the future. You may also revert the speed to the default.

# Server / Global
* /rank
* /permissions
* /permissionslist
* /monitor
* /levelscores <subaction: save|load|list|delete> [name: string]
   * This will save a json file representation of the entire server's scoreboard system and allow you to load it onto any world. This can be used to backup scoreboards or to transfer the scoreboards between levels.
* /monitor <subaction: on|off> [time_in_seconds: int]
   * Live updates, defaulting to 1 second or higher, of the servers performance. You can view the TPS, average MSPT, tick usage, loaded chunks, entity count, and many other useful variables to diagnose potential performance issues. From personal testing, the numbers will range from green, then yellow, then red to highlight severity for MSPT and TPS. Loaded chunks displays overworld chunks as green, nether chunks as red, and end chunks as gray.
* /reloadscripts
   * This command will reload all addon-based scripts and skip Endstone plugins. This command has a useful alias (/rs or /rscripts).
* /send <player: player> <ip: string> <port: int>
   * An improved variant of the transfer command. Unlike /transfer, this command is available to operators, able to utilize target selectors, and avoid invalid ip and port inputs. 
* /filterlist <filter: ops|default|offline|online|muted|banned|ipbanned|vanished>
   * A variant to the /list command with the addition of filters. This will list anyone who fits the given category.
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
* /primebds [subaction: info|config|command]
   * Provides information about the plugin, allows you to edit the configuration in-game, and fire commands from a menu rather than from the chat window.

## Misc
* /playtime [leaderboard: bool]
   * Displays the users playtime or optionally the top 10 highest playtimes on the leaderboard.
* /ping [player: player]
   * Returns the ping of the target
* /activity <player: player> [page: int]
   * Returns a list of play sessions, outlining how long a player was online during each session they logged in and then logged off. The activity sessions list is paginated and can be viewed by inputting different page arguments. 
* /activitylist [page: int] [filter: highest|lowest|recent]
   * Returns a list of total playtime from every user. You can filter based on recent activity, lowest playtime, and highest playtime. Similar to activity the data is paginated.
* /feed [player: player]
* /eat [player: player]
   * Restores saturation to full for the target player.
* /heal [player: player]
   * Restores health to the target player's max health.
* /check <player: player> [filter: info]
   * This will give a list of useful information about the player. Offline players can be targeted by this command. Filters will specify the type of info returned.
* /nickname <nick: string> [player: player]
* /nickname remove [player: player]
   * Allows you to change the target player's nametag or revert it back to the original.
* /entityinfo [subaction: list] 
   * The entity being looked at will return information about said entity. You can optionally list all loaded entities by type ID.
* /check [subaction: info|mod|jail|network|world]
   * Returns important information about the specified target. A parody of essentials commands such as "/modinfo" but combined into a single convenient command.
