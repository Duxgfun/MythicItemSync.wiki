### `config.yml` Overview

All features are configurable in `config.yml`.
Comments are provided in **English and Vietnamese (EN / VI)**.

#### Sync Triggers

* Player join
* MythicMobs reload
* Plugin enable
* Taking Mythic items from containers

#### Container Take Sync

* Triggered when a Mythic item is taken from:

  * Chests
  * Shulker boxes
  * Other container inventories
* Supports shift-click, drag, hotbar swap

#### Cooldown Protection

* Per-player cooldown
* Prevents spam and lag
* Default behavior: skip sync silently

#### Shulker Scanning

* Supports nested shulker boxes
* Configurable depth limit

#### Performance

* Items processed per tick
* Maximum concurrent player syncs
