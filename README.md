# SilkSpawners26

![Paper](https://img.shields.io/badge/Paper-26.1%2B-00a8e8)
![Java](https://img.shields.io/badge/Java-25-ED8B00?logo=openjdk&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![License](https://img.shields.io/badge/license-MIT-green)

A small [Paper](https://papermc.io) plugin for Minecraft 26.x: mine a mob spawner with a **Silk Touch netherite pickaxe** and it drops as an item named after its mob ("Zombie Spawner"). Place it again and it keeps the same mob type, spawn delays, spawn count and ranges.

No dependencies, one listener, one config file, no commands.

## Features

- **Faithful pickup.** The dropped item carries the broken spawner's full block-entity data, not just its mob type.
- **Clean stacking.** Spawner items with the same mob and settings stack; different ones don't.
- **Tool gate.** Netherite only by default, or any Silk Touch pickaxe.
- **Balancing knobs.** A drop chance and an optional allow-list of mob types.
- **Plays nicely with protection plugins.** Breaks that another plugin has already cancelled (a claim, a region) are ignored.
- **Permission-controlled.** `silkspawners.pickup`, granted to everyone by default.

## How it works

- Breaking a `SPAWNER` in Survival or Adventure with a qualifying pickaxe cancels the vanilla XP drop and drops a spawner item whose block-entity data is copied from the broken block.
- Placing the item restores that state. Paper applies an item's block-entity data on placement by itself; the plugin re-applies it only if the placed block doesn't match.
- If the drop-chance roll fails, the spawner is simply destroyed, as in vanilla.

## Configuration

`plugins/SilkSpawners26/config.yml`

| Key | Default | Meaning |
| --- | --- | --- |
| `require-netherite` | `true` | `false` lets any Silk Touch pickaxe pick up spawners |
| `drop-chance` | `1.0` | Probability (0.0–1.0) that a mined spawner drops as an item |
| `allowed-mobs` | `[]` | Entity IDs that may be picked up (`zombie`, `cave_spider`, …); empty means all |

Changes take effect after a restart.

### Permissions

| Node | Default | Grants |
| --- | --- | --- |
| `silkspawners.pickup` | everyone | Picking up spawners. Revoke it with a permissions plugin to restrict pickup to certain groups. |

## Installation

Put `SilkSpawners26-<version>.jar` in the server's `plugins/` folder and restart.

## Building

Requires JDK 25 and Maven 3.9+.

```bash
mvn clean package
# → target/SilkSpawners26-<version>.jar
```

## Project layout

```
src/main/java/dev/graygames/silkspawners/
  SilkSpawnersPlugin.java   plugin entry point
  SilkSpawnersConfig.java   typed config loader
  SpawnerListener.java      break and place handling
src/main/resources/
  plugin.yml                metadata and permission
  config.yml                defaults
```

## License

MIT — see [LICENSE](LICENSE).
