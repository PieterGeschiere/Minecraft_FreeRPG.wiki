# World Events

The Blood Moon is one of eleven **world events**. Only one event runs at a time on the whole server. Every
Minecraft day each event rolls once for its chance, inside its own time window, and after any event ends
nothing starts by itself for 2 Minecraft days (`minGapDays`). Every event shows a title, a sound and a boss
bar with the time left.

| Event | When | What it does |
|-------|------|--------------|
| **Blood Moon** | night, 6.25% per night | Tougher mobs, gear and more elites (see above) |
| **Bountiful Harvest** | daytime, 5% per day | 1.5x exp for farming, fishing and woodcutting, and ripe crops, logs and fish sometimes drop twice |
| **Gold Rush** | any time, 4% per day, 10 minutes | 1.5x mining exp and ore sometimes drops twice, but breaking natural ore is loud and can draw a few mobs |
| **Eclipse** | night, 5% per day | 60% of the natural hostile spawns do not happen (elites and spawner mobs are kept) |
| **Fishing Festival** | any time, 4% per day, 10 minutes | Everyone fishes for points. Needs 2 players online to start by itself |
| **Lumberjack's Day** | daytime, 5% per day | 1.5x exp for woodcutting and axe mastery, and logs sometimes drop twice |
| **Forge Fever** | any time, 4% per day, 10 minutes | 1.5x exp for smelting and repair, and flame pick smelts a double drop 25 points more often (only with the flame pick perk) |
| **Scholar's Moon** | night, 5% per day | 1.5x exp for enchanting and alchemy, and enchanting costs half the levels (given back right after the enchant) |
| **Adventurer's Wind** | daytime, 5% per day | 1.5x exp for agility and aeronautics, a Speed I effect, and a small push for gliding players |
| **Titan Night** | night, 5% per day | Natural hostile mobs spawn 1.4x to 2.2x bigger, with more health and damage the bigger they are. Killing one gives 1.5x kill exp (in the skill of your weapon) and its loot sometimes drops twice, but not in spawner or mob farms. A mob never grows into a ceiling or a tight gap |
| **Mutator Night** | night, 5% per day | Two random rule twists for the night (see below) |

Extra drops and mining noise only count for natural blocks and ripe crops, never for blocks players placed.

**Mutator Night twists.** Each Mutator Night picks 2 different twists from this pool. Every twist can be switched
off or given a weight in `worldevents.yml`.

| Twist | What it does |
|-------|--------------|
| **Low Gravity** | You jump higher, fall slower and have a larger safe fall distance |
| **Glass Cannon** | You deal double damage to mobs and they deal double damage to you (player against player is unchanged) |
| **Exploding Loot** | Mobs killed by a player sometimes drop extra loot and sometimes explode (no block damage, no fire) |
| **Hungry Night** | You get hungry faster (it stops at 6 food, so it never starves you), and food restores 1.5x as much |
| **Swift Mobs** | Natural hostile mobs move 30% faster |
| **Double Trouble** | Natural hostile spawns often bring a twin that drops nothing and gives no exp |
| **Soul Storm** | Souls from kills are doubled (you still need the Soul Harvest perk) |
| **Glowing Mobs** | Natural hostile mobs glow, so you can see them through walls |

**Fishing Festival prizes.** Everyone who scored gets souls (even without the Soul Harvest perk), Minecraft exp
and fishing exp. The top 3 get more and a free spin of the quest wheel, which you use with `/quests bonus`.
Players who caught nothing, or are offline at the end, get nothing. An admin stop pays nothing.

Admins can use `/frpg event start <type> [world]`, `/frpg event stop`, `/frpg event status` and
`/frpg event list` (permission `freerpg.events.admin`, ops by default; an admin start ignores the chance, the gap
and the 2 player rule). The types are `blood_moon`, `bountiful_harvest`, `gold_rush`, `eclipse`,
`fishing_festival`, `lumberjacks_day`, `forge_fever`, `scholars_moon`, `adventurers_wind`,
`titan_night` and `mutator_night`. Everything except the Blood Moon is set in `worldevents.yml`; `/frpg elites reload` reloads it.
