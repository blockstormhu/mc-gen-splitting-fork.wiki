# Features

Gen-Splitter has no commands and no permissions. Everything is controlled in [Configuration](Configuration).

## Gen splitting

When a player picks up an item from a generator (an MBedwars spawner) during a game, every teammate who is close to
them also gets that item.

- Only items whose material is listed in `Split-Spawners` are split. By default that is iron and gold
  (`IRON_INGOT`, `GOLD_INGOT`), so diamonds and emeralds are not split.
- "Close" means within `Split-Radius` blocks (default `2.5`) of the player who picked up the item, in the same world.
- Only players in the same team get the item. Spectators get nothing.
- Each teammate gets **the same stack** that was picked up, added to their inventory, with the pickup sound. The
  items are copied, not divided: if a player picks up 1 iron with two teammates next to them, all three get 1 iron.
- For each teammate, Gen-Splitter fires MBedwars' pickup event first. If another plugin cancels it, that teammate
  gets nothing.
- Set `Gen-Splitter: false` to turn splitting off.

MBedwars has its own similar feature, smart item sharing (`smart-item-sharing-enabled` in MBedwars' `config.yml`).
While gen splitting is enabled, Gen-Splitter turns that setting off through the MBedwars API on startup and logs a
warning when it does.

### LevelShop support

With the MBedwars LevelShop add-on (plugin `MBedwars-LevelShop`) installed, levels picked up from orbs and level
items are split the same way: teammates within `Split-Radius` get the same number of levels. This needs both
`Gen-Splitter` and `Split-LevelShop-Addon` to be `true`.

## Auto collect

Auto collect works on the resources a player drops when they die in a game and has a killer.

- Gen-Splitter cuts each dropped resource stack to `Auto-Collect.Percentage-Kept` percent of its size (default
  `100`, so nothing is removed). The result is rounded up.
- It sends the killer one chat message per resource type, using `Auto-Collect.Message`, for example
  `Iron +12`. `{item}` is the resource's name and `{amount}` the total amount. `&` color codes work.
- Only resources listed in `Auto-Collect.Message-Materials` are announced (default: iron, gold, diamond, emerald).

Gen-Splitter does **not** move the items to the killer itself. Whether the killer receives them or they drop on the
ground is decided by MBedwars' own death drop settings, for example `drops-killer-auto-pickup` in MBedwars'
`config.yml`. If MBedwars is set to remove all drops on death, auto collect does nothing.

Set `Auto-Collect.Enabled: false` to turn it off.

> **Known issue** in the current code: Gen-Splitter goes through the dropped stacks in order and stops at the first one
> whose material is not in `Auto-Collect.Message-Materials`. When that happens, the killer gets no message, and the
> stacks after it are not cut to `Percentage-Kept`. If MBedwars only drops generator resources on death and every
> resource type is in `Message-Materials`, this does not come up.

## Anti void drops

Off by default (`Anti-Void-Drops: false`). When on, a player in a running game who is above the void cannot:

- drop items, and
- click in their inventory (the inventory is closed).

This stops players from throwing their resources away while they fall to their death, so the resources go through
the normal death handling (and auto collect) instead.

A player counts as "above the void" when they are in survival mode, not flying, and there is no solid block under
them: either no block at all in that column, or no solid block from their feet down to 5 blocks below their feet. The whole
width of the player is checked, so standing on the edge of a block does not count.
