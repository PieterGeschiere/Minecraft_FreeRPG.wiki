# Commands and Permissions

Type `/frpg help` in-game for the full list of `/frpg` subcommands. This page lists the commands and permissions that are registered in `plugin.yml`.

## Commands

| Command | What it does |
|---|---|
| `/frpg` (alias `/rpgFree`) | The main command. Opens the main menu, and `/frpg help` shows every subcommand. |
| `/party` | Parties: play together, share bonus XP and teleport to party members. |
| `/quests` | Daily quests and the reward wheel. |
| `/spite` | Tells you what spite is good for. |

### Skill shortcut commands

Each of these opens that skill's skill tree, the same as `/frpg skillTree <skill>`.

`/digging`, `/woodcutting`, `/mining`, `/farming`, `/fishing`, `/beastmastery`, `/swordsmanship`, `/defense`, `/axemastery`, `/repair`, `/agility`, `/alchemy`, `/smelting`, `/enchanting`, `/building`, `/aeronautics`

The weapon skills have shortcuts with aliases, and open the weapon skill's tree (see [Weapon Skills](Weapon-Skills)):

| Command | Aliases |
|---|---|
| `/macemastery` | `/mace` |
| `/tridentmastery` | `/trident` |
| `/spearmastery` | `/spear` |
| `/bowmastery` | `/bow` |
| `/crossbowmastery` | `/crossbow` |

### Admin subcommands

These are `/frpg` subcommands for operators. They are covered in more detail on their own pages.

| Subcommand | Needs permission | Page |
|---|---|---|
| `/frpg event start <type> [world]`, `stop`, `status`, `list` | `freerpg.events.admin` | [World Events](World-Events) |
| `/frpg elites ...`, `/frpg bloodmoon ...` | `freerpg.elites.admin` | [Elite Mobs and the Blood Moon](Elite-Mobs-and-the-Blood-Moon) |
| `/frpg quests reload`, `/frpg quests reset` | `freerpg.quests.admin` | [Daily Quests](Daily-Quests) |
| `/frpg party disband`, `kick`, `reload`, `info` | `freerpg.party.admin` | [Parties](Parties) |
| `/frpg reloadWeapons` | `freeRPG.reloadWeapons` | [Weapon Skills](Weapon-Skills) |

## Permissions

By default, normal players can do everything except the admin features. Admin permissions default to operators.

### Players (default: everyone)

| Permission | Allows |
|---|---|
| `freeRPG.standardPlayer` | The recommended set for a normal player. It includes the GUI, EXP, abilities, repair, salvage, fishing, info, help, leaderboard and toggles permissions. |
| `freeRPG.GUI` | All menus: the main menu, skill menus, config menu, craft menu and confirm menu. |
| `freeRPG.getEXP` | Gaining EXP in every skill (for example `freeRPG.miningEXP`). |
| `freeRPG.useAbilities` | Using every skill's ability (for example `freeRPG.miningAbility`). |
| `freeRPG.weaponSkills` | Opening the weapon skills menu (`/frpg weapons`). |
| `freeRPG.canRepair`, `freeRPG.canSalvage` | Using iron blocks to repair and gold blocks to salvage. |
| `freeRPG.fish` | Using the changed fishing system. |
| `freeRPG.getSouls` | Earning souls after unlocking the Soul Harvest perk. |
| `freeRPG.leaderboard`, `freeRPG.statLookup` | The leaderboard command and looking up other players' stats. |
| `freeRPG.toggles` | All perk toggle commands (flint finder, graceful feet, potion master, flame pickaxe, grappling hook, hot rod, vein miner, mega dig, leaf blower). |
| `freerpg.party.use`, `freerpg.party.create` | Using and creating parties. |
| `freerpg.quests.use` | Doing daily quests. |

### Operators (default: op)

| Permission | Allows |
|---|---|
| `freeRPG.*` | Parent permission for the common FreeRPG permissions. |
| `freeRPG.changeStats` | Every stat-changing command: giving EXP, setting levels, resetting stats, setting souls and tokens, saving stats, setting the EXP multiplier and resetting cooldowns. |
| `freeRPG.reloadWeapons` | Reloading `weaponSkills.yml`. |
| `freeRPG.enchantItem` | The enchant item command. |
| `freerpg.party.admin` | Disbanding, kicking, reloading and info for parties. |
| `freerpg.quests.admin` | Reloading and resetting quests. |
| `freerpg.elites.admin` | Elite mob and Blood Moon admin commands. |
| `freerpg.events.admin` | Starting and stopping world events. |

`freeRPG.createFakePlayers` (default: nobody, even operators) allows creating fake player files for testing.
