*This page contains the documentation for Configuring MissileWarsX*

# Main/Global Configuration (`config.yml`)

`stationary-fireball-explode`` (Default: `true`) - Determines whether fireballs should explode when missiles collide with them.

`resupply-seconds` (Default: `15`) - The number of seconds in-between item drops.

`tps-critical-threshold`` (Default: `10`) - The threshold of TPS (when below) at which MissileWarsX will defensively reset lobbies. This is to mitigate potential lag machines or instabilities.

`use-fast-break` (Default: `true`) - Enables the fast break feature. For default speeds, see below.

```yaml
  break-speeds:
    PISTON: 500
    STICKY_PISTON: 500
    REDSTONE_BLOCK: 5000
    PISTON_HEAD: 500
    PISTON_STICKY_BASE: 500
    PISTON_EXTENSION: 500
    PISTON_BASE: 500
```

`allowed-entities` - Entities allowed to exist in the world. See below for the default values.

```yaml
  allowed-entities:
  - MINECART
  - MINECART_TNT
  - PRIMED_TNT
  - ARROW
  - ARMOR_STAND
  - FIREBALL
  - DROPPED_ITEM
  - PLAYER
  - SNOWBALL
```

`draw-seconds` (Default: `5`) - The number of seconds to wait at the end of the game to check for draws.

`lobby-entity-limit` (Default `1000`) - A hard entity cap for the number of entities allowed in a lobby.

`tps-warning-threshold` (Default: `17`) - The threshold at which a low TPS warning is broadcast to the server.

`use-helmets` (Default: `false`) - Determines whether the leather helmet is given to players.

`items` - A list of items and their ids. The ids should not be changed, but the items may be swapped out to be other reasonable items. These items are serialized as Bukkit item stacks.

# Lobby Configuration (`lobbies.yml`)

`lobbies` - A list of lobby objects with the first being lobby `1`.

`use-auto-join` - Determines whether the lobby uses the `mwx_template_auto` or `mwx_template_manual` template world. The join locations are also different.

`max-players-per-team` - Maximal allowed number of players on a given team in the lobby.

`lobby-type` - Determines the type of lobby. See below for the types:
- `NORMAL`: A regular MissileWars lobby.
- `RANKED`: A lobby where matches count towards trueskill rating.
- `PRACTICE`: A lobby where players are given creative mode and access to commands that are useful for practicing game strategies and mechanics. This type of lobby does not record statistics.