# Configuration

Gen-Splitter's configuration file is:

```
plugins/MBedwars/add-ons/Gen-Splitter/config.yml
```

It is created with the defaults on the first start. It is read only when the server starts; there is no reload
command, so restart the server after you change it. The options and defaults below are taken from
[`Config.java`](https://github.com/BlockStormHU/mc-gen-splitting-fork/blob/master/src/main/java/me/metallicgoat/gensplitter/config/Config.java)
and
[`ConfigValue.java`](https://github.com/BlockStormHU/mc-gen-splitting-fork/blob/master/src/main/java/me/metallicgoat/gensplitter/config/ConfigValue.java).

## Options

| Option | Default | What it does |
|---|---|---|
| `Gen-Splitter` | `true` | Turns [gen splitting](Features#gen-splitting) on or off. Also needed for LevelShop splitting. |
| `Split-Spawners` | `IRON_INGOT`, `GOLD_INGOT` | The materials that are split when picked up from a generator. Use Bukkit material names. |
| `Split-LevelShop-Addon` | `true` | With the MBedwars LevelShop add-on: also split picked-up levels. |
| `Split-Radius` | `2.5` | How close (in blocks) a teammate must be to get a copy. The file suggests 1.5 to 2.5. |
| `Anti-Void-Drops` | `false` | Stops players above the void from dropping items or clicking in their inventory. See [Anti void drops](Features#anti-void-drops). |
| `Auto-Collect.Enabled` | `true` | Turns [auto collect](Features#auto-collect) on or off. |
| `Auto-Collect.Percentage-Kept` | `100` | Percentage of each dropped resource stack that is kept, rounded up. `100` keeps everything. |
| `Auto-Collect.Message-Materials` | `IRON_INGOT`, `GOLD_INGOT`, `DIAMOND`, `EMERALD` | The materials that are listed in the killer's message. |
| `Auto-Collect.Message` | `{item} &f+{amount}` | The message the killer gets for each resource type. `{item}` is the resource's name, `{amount}` the amount. `&` color codes work. |
| `file-version` | the add-on version | Used to update the file automatically. Do not change it. |

Material names that the server does not know are skipped without a warning.

## The default file

The generated file looks roughly like this (exact formatting may differ):

```yaml
# Used for auto-updating the config file. Ignore it
file-version: 4.4.2

# Whether or not gen-splitting is enabled
# MAKE SURE MBedwars smart-item-sharing is DISABLED
Gen-Splitter: true

# Gens that can split
# https://helpch.at/docs/1.8/org/bukkit/Material.html
Split-Spawners:
- IRON_INGOT
- GOLD_INGOT

# With LevelShop Add-On: Whether picked up levels can split
Split-LevelShop-Addon: true

# How close players have to be together in order for items to split
# 1.5 - 2.5 is recommended
Split-Radius: 2.5

# Prevents people from dropping items in the void when falling to their death
# Basically useless is Auto-Collect is disabled
Anti-Void-Drops: false

# Overrides MBedwars auto-pickup system
# The killer only receives this message if a victim has items
# Only Items that the victim had will be included in the list
# So it will not say Iron +0 or whatever
Auto-Collect:
  Enabled: true
  Percentage-Kept: 100
  Message-Materials:
  - IRON_INGOT
  - GOLD_INGOT
  - DIAMOND
  - EMERALD
  Message: '{item} &f+{amount}'
```

The comment "Overrides MBedwars auto-pickup system" comes from the code. In practice auto collect does not hand the
items to the killer itself; see [Auto collect](Features#auto-collect).

## Automatic updates of the file

When `file-version` differs from the installed Gen-Splitter version, Gen-Splitter rewrites the file on startup with
your current values and the current comments.

If an option is missing from the file, the default is used, except for the two lists: a missing `Split-Spawners`
or `Auto-Collect.Message-Materials` is read as an empty list (nothing is split, or nothing is announced), and that
empty list is what gets written if the file is rewritten. To get the defaults back, delete the file and restart.

MBedwars' own smart item sharing (`smart-item-sharing-enabled` in MBedwars' `config.yml`) is turned off on startup
while `Gen-Splitter` is `true`. See [Features](Features#gen-splitting).
