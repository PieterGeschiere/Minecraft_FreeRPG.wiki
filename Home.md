# FreeRPG Reborn

![GitHub license](https://img.shields.io/github/license/PieterGeschiere/Minecraft_FreeRPG.svg)
![GitHub issues](https://img.shields.io/github/issues/PieterGeschiere/Minecraft_FreeRPG.svg)
![GitHub release](https://img.shields.io/github/v/release/PieterGeschiere/Minecraft_FreeRPG.svg)

FreeRPG Reborn is an RPG skill system plugin for **Minecraft 26.3** (Paper and Spigot). Inspired by
mcMMO, it aims to be a free alternative. Each skill has a skill tree, with an additional global
skill tree, all accessible through a simple, Hypixel inspired GUI.

This is a fork of [FreeRPG 1.16 by AdvancedWipe](https://github.com/AdvancedWipe/Minecraft_FreeRPG_1.16),
which is itself a fork of the original FreeRPG by Jack Carlton. Both are credited in the licence and
in `plugin.yml`. This project is not affiliated with or endorsed by them.

> **FreeRPG Reborn is not the original FreeRPG.** It is a separate, continued fork with its own
> releases, for Minecraft 26.3 only. If you run Minecraft 1.15 to 1.21 you want the original
> [FreeRPG](https://modrinth.com/plugin/freerpg) instead. The plugin is still called `FreeRPG`
> inside the server (`plugin.yml`, the `/frpg` command and the `plugins/FreeRPG` folder), so do not
> run both at the same time.

## Requirements

* Minecraft Java Edition **26.3** (Paper or Spigot)
* **Java 25** or newer
* Optional: WorldGuard and PlaceholderAPI

## Download

Download the latest jar from the [GitHub Releases](https://github.com/PieterGeschiere/Minecraft_FreeRPG/releases) page and place it in your
server's `plugins` folder.

> **Upgrading from an older FreeRPG version?** Back up your `plugins/FreeRPG` folder first. Old
> config files are not updated automatically, so new settings fall back to built-in defaults. This
> includes the Building and Aeronautics skills: a config without their sections still works, with
> the default numbers from this README. `perkConfig.yml` is now copied to your plugin folder the
> first time the plugin starts (an existing file is never overwritten), so you can edit the perk
> numbers there.
>
> **Saved toggles may swap once.** An older version saved each skill's exp-bar toggle and ability
> toggle into each other's slot. They are saved correctly now, so a player whose two toggles
> differed may find them swapped one time after updating. They stay correct afterwards.

## What's new in 2.0.0

* Ported to Minecraft 26.3 (new enchantment, potion, attribute and particle names, Java 25).
* Exp for blocks added since 1.18: all ore and storage blocks (including raw blocks, gold and
  copper blocks), amethyst, deepslate, tuff, copper, mud, resin, mangrove, cherry, pale oak and
  bamboo wood, pitcher and torchflower crops, honey, pale moss and more.
* Kill exp for newer mobs such as the Warden, Breeze, Bogged, Creaking, Camel, Nautilus, Sniffer,
  Armadillo, Frog, Allay and Copper Golem. Camel taming, riding and breeding exp.
* Copper tools and armor are recognised by the combat and repair skills, the Mace and spears by the repair skill and the Weapon Skills.
* **Weapon Skills**: new Mace, Trident, Spear, Bow and Crossbow Mastery skills with their own skill trees and
  abilities (see below), configured in `weaponSkills.yml` and opened with `/frpg weapons`. The Fighter
  and Training global perks apply to them too.
* **Repair and Salvage Stations** (see below).
* **Daily, weekly and seasonal Quests** with a reward wheel (see below).
* **Building**, a new skill that levels by placing blocks and protects your own builds (see below).
* **Aeronautics**, a new skill that levels by gliding with an elytra (see below).
* **Elite mobs and the Blood Moon**: hostile mobs now and then spawn as elites with random affixes,
  and some nights turn into a Blood Moon (see below).
* **World events**: eleven server-wide events such as Bountiful Harvest, Gold Rush, Eclipse, Titan Night
  and Mutator Night, with a title, sound and boss bar for each (see below).
* **Skill shortcut commands**: `/mining`, `/farming`, `/mace` and so on open that skill's tree.
* **Feedback effects**: more sounds, particles and messages across skills, quests and events.
* **Parties** with bonus XP sharing, an XP buff for nearby members, shared party quests, a party
  leaderboard, teleporting and more (see below).
* **Dutch** added as a language, and every language now has a text for everything (see Language Support).
* The `/frpg` command code was split into one small class per command, with a single skill
  registry, so adding a skill no longer means editing a dozen hard-coded lists.
* Many bug fixes, among them wrong playtime display, missing exp for deepslate and copper ores,
  raw metals smelting into themselves, Luck and Turtle Master potions without an effect and an
  error when killing glow squids. Also fixed: a player's exp-bar and ability toggles swapping places
  every time their stats were saved, a player standing exactly on a level's exp threshold being
  counted one level too low, `/frpg top playTime` and `/frpg setTokens` failing from the console,
  and `/frpg skillTreeGUI` ignoring skill names typed with capitals (`Smelting`, `Global`).

See the [changelog](https://github.com/PieterGeschiere/Minecraft_FreeRPG/blob/master/CHANGELOG.md) for the full list.

## Skills

**Gathering:** [Mining](Mining), [Digging](Digging), [Woodcutting](Woodcutting), [Farming](Farming), [Fishing](Fishing)

**Combat:** [Swordsmanship](Swordsmanship), [Axe Mastery](Axe-Mastery), [Defense](Defense), [Beast Mastery](Beast-Mastery)

**Crafting:** [Repair](Repair), [Alchemy](Alchemy), [Smelting](Smelting), [Enchanting](Enchanting)

**Movement and building:** [Agility](Agility), [Aeronautics](Aeronautics), [Building](Building)

**Global:** [Global skill tree](Global-Skill-Tree)

## Features

* [Weapon Skills](Weapon-Skills)
* [Parties](Parties)
* [Repair and Salvage Stations](Repair-and-Salvage-Stations)
* [Daily Quests](Daily-Quests)
* [Elite Mobs and the Blood Moon](Elite-Mobs-and-the-Blood-Moon)
* [World Events](World-Events)

## Setup

* [Getting Started](Getting-Started)
* [Configuration Files](Configuration-Files)
* [Commands and Permissions](Commands-and-Permissions)
* [Language Support](Language-Support)

## Links

* [Source code and issues](https://github.com/PieterGeschiere/Minecraft_FreeRPG)
* [Modrinth](https://modrinth.com/plugin/freerpg-reborn)

