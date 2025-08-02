# Configuration
   - Modules govern certain rules that should be followed very various commands or just in general. You can modify this manually by entering the plugins directory, opening the "primebds_data" directory, and then opening the config.json file. You can modify existing settings using the /primebds command in-game.

# Discord Logging
   - Customizable embed color & title.
   - You can optionally log commands, moderation actions, chat messages, or grief actions.
   - WARNING: Grief actions is extremely taxing as it will log everything from block breaks to opening containers. This option is currently considered "experimental".

# Game Logging
   - You can add in-game "tags" that will allow users with the tag to receive moderation logs. 
   - WARNING: This will be removed in a future release when permissions become customizable. 

# Spectator Check
   - Check Gamemode: True | False
   - Check Tags: True | False
   - Allow Tags: []
   - Ignore Tags: []
   - Check gamemode will check if the user is in spectator mode and check tags will enable the following arguments. Allow tags requires players to have one of the tags in question to use /spectate. Ignore tags will prevent players from teleporting to the target who has one of the ignore tags. You CAN check gamemode and check tags as well as keep them entirely seperate. 

# Common /me Crasher Patch
   - Enabled: True | False
   - Ban: True | False
   - By default, this is enabled but will not ban the user. Users detected using the crasher are immediately kicked. This prevents the server from crashing.

# Grief Logger
   - Enabled: True | False
   - Disabling this will stop logging all actions and prevent /grieflog from being run.

## Grief Log Storage
   - Enabled: True | False
   - Removal Time In Seconds: 1209600 (about 2 weeks)
   - Once a log is old enough, on server start it will check and purge the logs. This is to conserve storage if Grief Logging is enabled.

# Check Prolonged Death Screen
   - Enabled: True | False
   - Kick: True | False
   - Time In Seconds: 10
   - If enabled, it will detect if a player is intentionally remaining in the respawn screen or within a glitched menu. For example, a player remains tabbed or in the escape window while dead, the player will not respawn even if the gamerule doimmediaterespawn is set to true. This function will stop such instances.

# Join Leave Messages
   - Send On Nick: True | False
   - Send On Vanish: True | False
   - Send On Connection: True | False
   - Join Message: "§e{player} joined the game"
   - Leave Message: "§e{player} left the game"
   - Sends the current join or leave message depending on the setting.

# Allowlist
   - This setting should not be modified. Modifying this setting will create errors. This setting will be removed in a future release.

# Combat
   - A fully functional combat editor that allows you to add modifiers to tweak knockback, hit delay, damage, projectile knockback, required fall height for fall damage, disable damage causes, and set custom tags that will override global settings.

# Multiworld
  - Allows you to manage multiple worlds on the same server. After enabling this module, you can copy and paste the example or modify the existing example to create and run new worlds.
  - Currently, the IPs MUST match and PORTs most be different. There is no linking setup so both worlds are entirely independent. Multiworld by nature, is performance intensive. It is recommended you test it with one additional world at a time.
  - A future release plans to include a way to disable automatic world creation to link different IPs, link player data between the worlds, and disable the ability to directly join created sub-worlds (forcing you to join the main server first). 