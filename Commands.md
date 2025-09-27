# Target Selecting
* PrimeBDS comes with a built-in target selector API. Meaning, most target selectors should actually work for nearly all PrimeBDS commands. PrimeBDS aims to fully support all native Bedrock target selector arguments in time but the essential ones such as radius, location, scores, and tags should function along with = and != comparisons. 

# Scripts & Command Blocks
* All commands should currently support both command blocks and Script API (it will register as a server ran command in this case).

# Command Overrides
* PrimeBDS takes the liberty of including permissions from vanilla Minecraft and Endstone to fill more like an overall improvement while not taking away existing functionality. For example, /op will still function as normal but will also apply the necessary changes as if ran through the /setrank command. This applies to Endstone's /ban and /unban as well as Minecraft's /kick command for the default "mod" rank.

# Command Reference

## Gamemode
* **/gma [player: player]**  
  * Quickly enter adventure mode.
* **/gmc [player: player]**  
  * Quickly enter creative mode.
* **/gms [player: player]**  
  * Quickly enter survival mode.
* **/gmsp [player: player]**  
  * Quickly enter spectator mode.
* **/gmt [player: player]**  
  * Toggles between survival and creative mode.

---

## Inventory
* **/enderchest <player: player>**  
  * View another player’s ender chest.
* **/invsee <player: player>**  
  * View another player’s inventory.

---

## Item
* **/enchantforce**  
  * Forcefully apply enchantments to an item.
* **/giveforce**  
  * Forcefully give items to a player, bypassing restrictions.
* **/iteminfo**  
  * View detailed information about the item in hand.
* **/itemlore**  
  * Add or edit lore on an item.
* **/itemname**  
  * Rename the item in hand.
* **/itemtag**  
  * Add, edit, or view tags on an item.
* **/more**  
  * Duplicate the item stack in hand to a full stack.
* **/repair**  
  * Fully repair the item in hand.

---

## Java Parody
* **/alist <subaction: profiles|list|check>**  
* **/alist <subaction: add|remove> <player: string> [ignore_max_player_limit: bool]**  
* **/alist <subaction: create|delete|use> <name: string>**  
  * Enhanced allowlist command. Supports multiple profiles, adding/removing players, ignoring player limits, and checking usage.
* **/bossbar <player: player> <color: color> <percent: float> <title: message>**  
* **/bossbar <player: player> clear**  
  * Display a custom bossbar to a player, or clear an active bossbar.
* **/spectate [player: player]**  
  * Spectate another player. Behavior depends on config (tags, gamemode, etc.). Without arguments, opens a player list.

---

## Message
* **/broadcast <text: message>**  
  * Broadcast a message to the entire server.
* **/msgtoggle**  
  * Toggle private messaging on or off.
* **/note <text: message>**  
  * Create or send a personal note.
* **/popup <player: player> <text: message>**  
  * Send a popup message to a player.
* **/reply**  
  * Reply to the last private message received.
* **/socialspy [toggle: bool]**  
  * View private messages sent by other players.
* **/staffchat <text: message>**  
  * Send a message to staff chat.
* **/tip <player: player> <text: message>**  
  * Send a tip-style message to a player.
* **/toast <player: player> <title: string> <text: message>**  
  * Send a toast notification to a player.
* **/voice <text: message>**  
  * Send a voice-styled message.

---

## Moderation
* **/altspy**  
  * Toggle viewing alternate account logins.
* **/alts <player: player>**  
  * List alternate accounts by IP and device ID.
* **/ban <player: player> [reason: message]**  
  * Ban a player with optional reason.
* **/clearchat**  
  * Clear chat by sending 100 blank lines.
* **/globalmute**  
  * Mute all players without the exemption permission.
* **/ipban <player: player> <duration: int> <time: unit> [reason: message]**  
* **/ipban <player: player> forever [reason: message]**  
  * Temporarily or permanently ban a player’s IP.
* **/ipmute <player: player>**  
  * Mute all players sharing the same IP.
* **/jail <player: player> <jail: string> <duration: int> <time: unit> [reason: message]**  
* **/jail <player: player> <jail: string> forever [reason: message]**  
  * Place a player in jail.
* **/jails**  
  * List all configured jails.
* **/modspy [toggle: bool]**  
  * Toggle global moderation logs. Enabled by default for mods+.
* **/mute <player: player> [reason: message]**  
  * Permanently mute a player.
* **/nameban <name: string>**  
  * Ban a specific username.
* **/parson <player: player>**  
  * Grant parole or remove punishment restrictions.
* **/permban <player: player> [reason: message]**  
  * Permanently ban a player.
* **/punishments <player: player> [page: int]**  
  * View a player’s punishment history.
* **/removeban <player: player>**  
  * Unban a player.
* **/tempmute <player: player> <duration: int> <time: unit> [reason: message]**  
  * Temporarily mute a player.
* **/tempban <player: player> <duration: int> <time: unit> [reason: message]**  
  * Temporarily ban a player.
* **/unban <player: player>**  
  * Remove a ban from a player.
* **/unmute <player: player>**  
  * Unmute a player.
* **/unnameban <name: string>**  
  * Remove a username ban.
* **/unjail <player: player>**  
  * Release a player from jail.
* **/unwarn <player: player>**  
  * Remove a warning from a player.
* **/vanish**  
  * Hide your presence on the server (beta feature).
* **/warn <player: player> [reason: message]**  
  * Issue a warning to a player.
* **/warnings <player: player>**  
  * View warnings a player has received.

---

## Movement
* **/bottom**  
  * Teleport to the nearest safe air pocket downward.
* **/fly [player: player] [toggle: bool]**  
  * Toggle flight for a player. Stops active flight if disabled.
* **/offlinetp <player: player>**  
  * Teleport to a player’s last logout location.
* **/speed <type: walkspeed|flyspeed> <value: float> [player: player]**  
* **/speed <value: float>**  
* **/speed reset <type: walkspeed|flyspeed> [player: player]**  
  * Adjust or reset walking/flying speed.
* **/top**  
  * Teleport to the highest block above you.

---

## Server / Global
* **/entityinfo [subaction: list]**  
  * Get info about the entity you’re looking at, or list entities by type.
* **/filterlist <filter: ops|default|offline|online|muted|banned|ipbanned|vanished>**  
  * List players filtered by category.
* **/levelscores <subaction: save|load|list|delete> [name: string]**  
  * Save/load/delete scoreboard snapshots as JSON files.
* **/monitor <subaction: on|off> [time_in_seconds: int]**  
  * Live server performance updates (TPS, MSPT, chunks, entities).
* **/permissions**  
  * View or manage permissions.
* **/permissionslist**  
  * List all available permissions.
* **/primebds [subaction: info|config|command]**  
  * Access plugin info, config editor, or command menu.
* **/rank <player: player>**  
  * Manage or view player rank.
* **/reloadscripts**  
  * Reload addon scripts (alias: /rs, /rscripts).
* **/send <player: player> <ip: string> <port: int>**  
  * Transfer a player to another server.
* **/updatepacks behavior**  
  * Update behavior packs in-game.
* **/updatepacks resource <subaction: version|uuid>**  
  * Update resource pack version/UUIDs for clients.
* **/viewscriptprofiles**  
  * View script CPU performance profiles.
* **/world create <name: string>**  
* **/world delete <name: string> [delete_files: bool]**  
* **/world list**  
* **/world send <name: string> <player: player>**  
* **/world cmd <name: string> <command: string>**  
  * Manage multiple worlds: create, delete, list, send players, or run commands.

---

## Misc
* **/activity <player: player> [page: int]**  
  * Show a player’s activity log of sessions online.
* **/activitylist [page: int] [filter: highest|lowest|recent]**  
  * Show a leaderboard of player activity.
* **/check <player: player> [filter: info]**  
  * Return player information (similar to Essentials /modinfo).
* **/eat [player: player]**  
  * Restore a player’s food saturation.
* **/feed [player: player]**  
  * Refill a player’s hunger.
* **/heal [player: player]**  
  * Fully heal a player.
* **/nickname <nick: string> [player: player]**  
* **/nickname remove [player: player]**  
  * Set or remove a nickname for a player.
* **/ping [player: player]**  
  * Show the ping of a player.
* **/playtime [leaderboard: bool]**  
  * Show playtime or leaderboard of top playtimes.

