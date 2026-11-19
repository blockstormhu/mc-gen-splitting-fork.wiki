# Installation

## Requirements

| | |
|---|---|
| **Server** | A Spigot or Paper server version that MBedwars supports. Gen-Splitter is compiled against the Spigot 1.8.8 API and uses no newer Bukkit API. |
| **Java** | 8 or newer |
| **MBedwars** | **5.5.9 or newer** (required). On startup Gen-Splitter checks the MBedwars API version; with an older MBedwars it logs "Sorry, your installed version of MBedwars is not supported. Please install at least v5.5.9" and disables itself. |
| **MBedwars LevelShop** | Optional. When the `MBedwars-LevelShop` plugin is installed, picked-up levels can be split too. |

## Getting the jar

This fork has no releases, so build it from source.

You need a JDK (8 or newer), Maven and Git. Maven downloads the Spigot API and the MBedwars API from their public
Maven repositories (`hub.spigotmc.org` and `repo.marcely.de`), so those must be reachable.

```bash
git clone https://github.com/BlockStormHU/mc-gen-splitting-fork.git
cd Gen-Splitting
mvn clean package
```

The jar is written to `target/Gen-Splitter-4.4.2.jar`.

### Upstream's release

Upstream publishes a `Gen-Splitter-4.4.2.jar` on its
[v4.4.2 release](https://github.com/MetallicGoat/Gen-Splitting/releases/tag/v4.4.2). That jar is upstream's, and it
was built from an older commit
([`a4a441f`](https://github.com/MetallicGoat/Gen-Splitting/commit/a4a441fd053c9c672aba8417e8b5692849732518)) than
the code in this fork, even though the version number is the same. The newer code changes the anti void drops check,
the LevelShop support and the minimum MBedwars version. Build from source to get the code documented in this wiki.

## Installing

1. Make sure MBedwars 5.5.9 or newer is installed.
2. Put `Gen-Splitter-4.4.2.jar` into the server's `plugins/` folder. Gen-Splitter is a normal plugin (it has a
   `plugin.yml` and depends on `MBedwars`) that registers itself with MBedwars as an add-on.
3. Restart the server.

Keep only one copy of the jar. MBedwars also loads add-on jars from its own `plugins/MBedwars/add-ons/` folder, so
do not put a second copy there.

On the first start, Gen-Splitter writes its configuration to:

```
plugins/MBedwars/add-ons/Gen-Splitter/config.yml
```

See [Configuration](Configuration) for the options. There is no reload command: restart the server after changing
the file.

## What happens on startup

- If gen splitting is enabled (`Gen-Splitter: true`), Gen-Splitter turns off MBedwars' own smart item sharing
  (`smart-item-sharing-enabled` in MBedwars' `config.yml`) so the two do not conflict, and logs a warning when it
  does so.
- If the `MBedwars-LevelShop` plugin is present, it logs `Hooked into "MBedwars-LevelShop"`.
- Gen-Splitter sends anonymous usage statistics to [bStats](https://bstats.org). Server owners can turn this off for
  all plugins in `plugins/bStats/config.yml` (`enabled: false`).
