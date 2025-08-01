# Target Selecting
* Endstone does not support native target selecting, thus this section will go over how PrimeBDS tackles this. Nearly all commands, when available, will support @a @r @s and @p target selectors. Currently, only name, type, x, y, z, and r are supported filters. You cannot use != in the filters yet. Some commands have target selectors disable be default due to use-case. This section will be updated as needed until PrimeBDS supports target selecting fully.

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
