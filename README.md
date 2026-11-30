<div align="center">

<img width="640" src="https://github.com/user-attachments/assets/b3f75db7-9f9d-46e2-a991-c9683852b027" alt="Astralis">

**A lightweight and minimal Kotlin framework for developing Minecraft building plugins.**

[![Release](https://img.shields.io/github/v/release/raphael-goetz/astralis?style=flat&color=c026d3&label=release)](https://github.com/raphael-goetz/astralis/releases/latest)
[![Paper](https://img.shields.io/badge/Paper-1.21.10-a855f7?style=flat)](https://papermc.io)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.4-7c3aed?style=flat&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![License](https://img.shields.io/github/license/raphael-goetz/astralis?style=flat&color=581c87)](LICENSE)

</div>

## What's inside

| Area | Functions |
|---|---|
| Messages | `sendText`, `sendTitle`, `showActionbar`, each styled and with a matching sound per `CommunicationType` (success, warning, error, info...) |
| Translations | Items, text and inventories in the player's locale (`TranslatedItem`, `TranslatedInventory`, `sendTransText`), read from a `messages` resource bundle |
| Events | `listen<T> { }`, `Player.listen<T> { }`, `listenCancelled<T>()`, `ItemStack.listenClick { }` |
| Commands | `registerCommand(...)` with Paper's Brigadier commands, no `plugin.yml` entry |
| Inventories | `openInventory`, `openPageInventory`, `createSmartItem` with click sounds |
| Tasks | `doNow`, `doLater`, `doAgain` and their `Async` variants |
| Worlds | `createWorld`, `createBuildingWorld` (void, building game rules), `loadAsWorld` |
| Geometry and effects | Shapes, particles, colored particles, potions |

## Example

Extend `Astralis` instead of `JavaPlugin`:

```kotlin
class BuildPlugin : Astralis() {

    override fun enable() {
        listen<PlayerJoinEvent> { event ->
            event.player.sendText("Welcome to the build server") {
                type = CommunicationType.SUCCESS
            }
        }

        listenCancelled<BlockPhysicsEvent>()
    }
}

fun Player.openWorldMenu() = openInventory(adventureText("Worlds"), InventoryRows.ROW3) {
    setSlot(InventorySlots.SLOT5ROW2, createSmartItem<ItemMeta>("New world", Material.GRASS_BLOCK)) {
        createBuildingWorld("plot-${uniqueId}")
    }
}
```

[build-lite](https://github.com/raphael-goetz/build-lite), a world and build management plugin, is built on Astralis and shows the rest in a real project.

## Installation

Releases are published to GitHub Packages, which needs a GitHub token with `read:packages` even for public packages.

```groovy
repositories {
    maven {
        url = "https://maven.pkg.github.com/raphael-goetz/astralis"
        credentials {
            username = project.findProperty("github_username") ?: System.getenv("GITHUB_ACTOR")
            password = project.findProperty("github_token") ?: System.getenv("GITHUB_TOKEN")
        }
    }
}

dependencies {
    implementation "de.raphaelgoetz:astralis:0.0.20"
}
```

Put `github_username` and `github_token` in `~/.gradle/gradle.properties`, and shade Astralis into your plugin with the Shadow plugin. Astralis needs Java 21 and Paper 1.21.

<div align="center">
<br>
<sub><a href="https://github.com/raphael-goetz/astralis/releases">Releases</a> | <a href="LICENSE">Apache License 2.0</a> | Made by <a href="https://github.com/raphael-goetz">Raphael Goetz</a></sub>
</div>
