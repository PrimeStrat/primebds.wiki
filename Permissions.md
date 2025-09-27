# Permissions System

This project includes a lightweight permissions system inspired by **LuckPerms**, designed as a parody but still highly usable.  
It allows you to define custom ranks, inheritance, weights, prefixes/suffixes, and permission nodes for **any plugin** that registers permissions.

---

## Features

- **Custom Ranks**  
  Define any number of ranks (e.g., `Default`, `Moderator`, `VIP`, `Operator`).
  
- **Permission Nodes**  
  Supports permission nodes from:
  - Built-in modules (`endstone.command.ban`, `primebds.exempt.mute`)
  - Vanilla Minecraft commands (`minecraft.command.teleport`)
  - Any Endstone plugin (any properly registered permission node)

- **Inheritance**  
  Ranks can inherit from others, making it easy to build hierarchies.  
  Example: `Operator` inherits `Default`.

- **Weight System**  
  Each rank has a numeric `weight`. Higher weights override lower ones when conflicts occur.  
  Useful for defining primary rank when players have multiple.

- **Prefix & Suffix Support**  
  Add chat formatting, tags, or rank displays through `prefix` and `suffix`.

- **Performance**  
  - Optimized for fast lookups.  
  - Uses in-memory maps for permission resolution.  
  - Utilizes a single attachment to act as an override, resulting in very fast reloads.

- Utilize the "permissions.json" file under plugins/primebds_data to modify the data.

## Differences
- This inherits **Minecraft Bedrock's** permissions system. This means that the "default" and "operator" rank are always accounted for and cannot be removed. However, they are fully customizable. The "*" permission when used with PrimeBDS, will auto-inherit all permission nodes from all plugins. Like other essentials plugins, use this with caution.

---

## Default Configuration Example

```json
{
    "Default": {
        "permissions": {
            "endstone.broadcast": true,
            "endstone.broadcast.user": true,
            "endstone.command.version": true,
            "endstone.command.plugins": true,
            "primebds.command.ping": true,
            "primebds.command.reply": true,
            "minecraft.command.list": true,
            "minecraft.command.tell": true,
            "minecraft.command.me": true
        },
        "inherits": [],
        "weight": 0
    },
    "Operator": {
        "permissions": {
            "*": true
        },
        "inherits": ["Default"],
        "weight": 100,
        "prefix": "§8[§cAdmin§8] §c",
        "suffix": "§r"
    }
}
