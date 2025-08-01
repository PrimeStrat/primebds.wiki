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
