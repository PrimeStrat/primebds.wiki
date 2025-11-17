# Target Selecting
* PrimeBDS comes with a built-in target selector API. Meaning, most target selectors should actually work for nearly all PrimeBDS commands. PrimeBDS aims to fully support all native Bedrock target selector arguments in time but the essential ones such as radius, location, scores, and tags should function along with = and != comparisons. 

# Scripts & Command Blocks
* All commands should currently support both command blocks and Script API (it will register as a server ran command in this case).

# Command Overrides
* PrimeBDS takes the liberty of including permissions from vanilla Minecraft and Endstone to fill more like an overall improvement while not taking away existing functionality. For example, /op will still function as normal but will also apply the necessary changes as if ran through the /rank command. This applies to Endstone's /ban and /unban as well as Minecraft's /kick command for the default "mod" rank.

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
* **/discord**
  * View the server's Discord link.
* **/motd**
  * View the server's message of the day.
* **/rules**
  * View the server's rules.
* **/setrules (add) <add_rule: add_rule> <text: message>**
  * Add a new rule to the rule list.
* **/setrules (edit) <edit_rule: edit_rule> <index: int> <text: message>**
  * Edit an existing rule at a given index.
* **/setrules (delete) <delete_rule: delete_rule> <index: int>**
  * Remove a rule at the provided index.
* **/setrules (insert) <insert_rule: insert_rule> <index: int> <text: message>**
  * Insert a new rule at a specific index.
* **/setrules (list) <list_rules: list_rules>**
  * List all rules.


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
* **/home**
  * Teleport to your default home.
* **/home (max) [home_max: home_max]**
  * View your maximum allowed homes.
* **/home (set) [home_set: home_set] [name: str]**
  * Set a home at your location.
  * Optional: give the home a name.
* **/home (list) [home_list: home_list]**
  * List all of your homes.
* **/home (warp) [home_warp: home_warp] <name: str>**
  * Warp to a specific home by name.
* **/home (delete) [home_del: home_del] <name: str>**
  * Delete a home by name.
* **/homeother <player: player>**
  * Teleport to another player's default home.
* **/homeother <player> (list) [home_list_other: home_list_other]**
  * List another player's homes.
* **/homeother <player> (warp) [home_warp_other: home_warp_other] [name: str]**
  * Warp to one of the player's homes.
  * Optional: specify the home name.
* **/homeother <player> (set) [home_set_other: home_set_other] [name: str]**
  * Set a home for another player.
* **/homeother <player> (delete) [home_del_other: home_del_other] [name: str]**
  * Delete a home for another player.
* **/homeother <player> (max) [home_max_other: home_max_other]**
  * View the player’s maximum home limit.
* **/back**
  * Teleport to your last saved location.
* **/setback [delay: int] [cooldown: int]**
  * Set the global delay and cooldown for /back.
* **/sethomes <delay: int> <cooldown: int> <cost: int>**
  * Set global home settings: delay, cooldown, and cost.
* **/setspawn [delay: int] [cooldown: int] [cost: int]**
  * Set the global spawn and its delay/cooldown/cost settings.
* **/spawn**
  * Teleport to the global spawn point.
* **/warp**
  * Open the warp selector or UI.
* **/warp [name: message]**
  * Warp directly to a warp by name.
* **/warp (list) [warp_list: warp_list]**
  * List available warps.
* **/warps**
  * Open the warp management UI.
* **/warps (list) [warps_list: warps_list]**
  * List all server warps.
* **/warps (create) [warp_create: warp_create] <name: string> [displayname: string] [category: string] [description: string] [delay: int] [cooldown: int] [cost: int]**
  * Create a warp with optional metadata.
* **/warps (delete) [warp_delete: warp_delete] <name: message>**
  * Delete a warp.
* **/warps (addalias) [warp_alias_add: warp_alias_add] <name: string> <alias: message>**
  * Add an alias to a warp.
* **/warps (removealias) [warp_alias_remove: warp_alias_remove] <name: string> <alias: message>**
  * Remove a warp alias.
* **/warps (setcost) [warp_setcost: warp_setcost] <name: str> <cost: float>**
  * Set a warp's cost.
* **/warps (setdescription) [warp_setdescription: warp_setdescription] <name: str> <description: message>**
  * Set the warp’s description.
* **/warps (setcategory) [warp_setcategory: warp_setcategory] <name: str> <category: message>**
  * Set the warp category.
* **/warps (setdisplayname) [warp_setdisplayname: warp_setdisplayname] <name: str> <displayname: message>**
  * Set the warp’s display name.
* **/warps (setdelay) [warp_setdelay: warp_setdelay] <name: str> <delay: float>**
  * Set warp delay.
* **/warps (setcooldown) [warp_setcooldown: warp_setcooldown] <name: str> <cooldown: float>**
  * Set warp cooldown.


---

## Server / Global
* **/worldtoggles**  
  * Allows access to "gamerules" not available in the base game
* **/entityinfo [subaction: list]**  
  * Get info about the entity you’re looking at, or list entities by type.
* **/filterlist <filter: ops|default|offline|online|muted|banned|ipbanned|vanished>**  
  * List players filtered by category.
* **/levelscores <subaction: save|load|list|delete> [name: string]**  
  * Save/load/delete scoreboard snapshots as JSON files.
* **/monitor <subaction: server|packets|disable>**  
  * Live server performance updates (TPS, MSPT, chunks, entities).
* **/permissions**  
  * View or manage permissions.
* **/permissionslist**  
  * List all available permissions.
* **/primebds [subaction: info|config|command]**  
  * Access plugin info, config editor, or command menu.
* **/rank (set) <rank_set: rank_set> <player: player> <rank: string>**
  * Set a player’s internal rank.
* **/rank (prefix|suffix) <rank_meta: rank_meta> <rank: string> <meta: message>**
  * Set the prefix or suffix metadata for a rank.
* **/rank (perm) <rank_perm: rank_perm> (add|remove) <perm_action: perm_action> <rank: string> <perm: string> [state: bool]**
  * Add or remove permissions from a rank.
  * Optional `state` forces allow/deny.
* **/rank (weight) <rank_weight: rank_weight> <rank: string> <weight: int>**
  * Set the weight / priority of a rank.
* **/rank (inherit) <rank_inherit: rank_inherit> <rank_child: string> <rank_parent: string>**
  * Make one rank inherit another’s permissions.
* **/rank (create|delete|list|info) <rank_action: rank_action> [rank: message]**
  * Create a rank.
  * Delete a rank.
  * List all ranks.
  * Show detailed info about a rank.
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

