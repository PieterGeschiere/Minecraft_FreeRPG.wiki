# Building

Building is a passive skill, like Smelting or Enchanting. It has no ability to activate. Open its skill tree with
`/building` or the bricks icon in the `/frpg` menu. You earn Building exp by **placing blocks**: a flat amount per
block (more for decorative blocks such as stairs, slabs, walls and glass), never based on how valuable the block is.
You get no exp for placing a block where you just broke one, and each material only counts a limited number
of times per minute, so place-and-break loops do not pay.

| Skill tree entry | Levels | What it does |
|------------------|--------|--------------|
| **Builder's Reach** (passive) | rises with your level | Your block reach grows by 0.01 blocks per level, up to +3. |
| **Weatherproof** | 5 | Blocks *you placed* survive burning (fire, lava, lightning) with 20% / 40% / 60% / 80% / 100% chance. |
| **Fortified Blocks** | 5 | Blocks you placed survive creeper and TNT explosions with 10% / 20% / 30% / 40% / 50% chance. Needs Weatherproof level 2. |
| **Demolition Expert** | 1 | Blocks you placed break 25% faster and your tools lose 50% less durability breaking them. Needs 10 points in the two perks above. |

Building never gives you items, drops or free blocks. The game remembers who placed which block in
`plugins/FreeRPG/ServerData/buildingBlocks.dat` (up to 2,000,000 blocks; after that new blocks are no longer
protected). Blocks moved by pistons lose their protection. Numbers are in `perkConfig.yml` (perks and reach)
and `advancedConfig.yml` under `building:` (exp, limits). The skill can be turned off with `building.skillAllowed`
in `config.yml`. Permission: `freeRPG.buildingEXP`.

## Skill tree

These are the default values. Server owners can change them in `perkConfig.yml`.

## Passives

Passives are upgraded with passive tokens (you earn 1 per level). Each upgrade is a small increase.

| Passive | What it does |
|---|---|
| **Builder's Reach** | Increases block interaction range by 0.01 blocks per level (max +3) |

## Perks

Perks are unlocked in the skill tree with skill tokens (you earn 1 per 100 levels). Some can be upgraded to higher levels.

| Perk | What it does |
|---|---|
| **Weatherproof** | Your placed blocks have a +20% chance per level to survive burning (fire, lava, lightning) |
| **Fortified Blocks** | Your placed blocks have a +10% chance per level to survive creeper and TNT explosions |
| **Demolition Expert** | Blocks you placed break 25% faster and tools lose 50% less durability breaking them |
