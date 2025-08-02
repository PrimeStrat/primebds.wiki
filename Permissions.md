# Current Permissions Layout

PERMISSIONS = {
    "Default": [
        "primebds.command.spectate",
        "primebds.command.ping",
        "primebds.command.playtime",
        "primebds.command.refresh",
    ],
    "Helper": [
        "primebds.command.check",
        "primebds.command.monitor",
        "primebds.command.activity",
        "primebds.command.activitylist",
        "primebds.command.inspect",
        "primebds.command.grieflog",
        "primebds.command.socialspy",
        "primebds.command.invsee",
        "primebds.command.enderchest",
    ],
    "Mod": [
        "primebds.command.ipban",
        "primebds.command.mute",
        "primebds.command.permban",
        "primebds.command.punishments",
        "primebds.command.removeban",
        "primebds.command.tempban",
        "primebds.command.tempmute",
        "primebds.command.unmute",
        "primebds.command.nickname",
        "primebds.command.modspy",
        "primebds.command.offlinetp",
        "primebds.command.plist",
        "primebds.command.kick",
        "primebds.command.ban",
        "primebds.command.unban",
        "primebds.command.vanish"
    ],
    "Operator": ["*"],
}

# Current System
  - The terminal bypasses rank permissions and will run any command regardless of "exemptions" or rank on any target.
  - Operators are exempt from being targeted by moderation commands as well as globalmute. 

# Future Plans
  - Allow the server owner to custom ranks, permission nodes, and provide a easy-to-understand template. 
  - Allow server owners to modify permissions in-game.
  - Allow those with the correct permissions to view player permissions.
  - Support permission nodes set by other plugins to function if set within the config.