# Aeronautics

Aeronautics is a passive skill for elytra flying, opened with `/aeronautics` or the elytra icon in the `/frpg`
menu. You earn exp for the **distance you actually glide** (3 exp per 50 blocks by default, up to 30 steps per
minute so flying in circles cannot be farmed). Firework rockets themselves give no exp.

| Skill tree entry | Levels | What it does |
|------------------|--------|--------------|
| **Glide Efficiency** (passive) | rises with your level | Your elytra lose 0.5% less durability per level, up to 50% less. |
| **Soft Landing** | 5 | You take 10% less damage per level (up to 50%) when you fly into a wall. This is separate from Agility's Roll. |
| **Long Burn** | 5 | Firework rockets you boost with last longer: +1, +1, +2, +2, +3 flight power. The rocket is still used up. |
| **Tailwind** | 1 | The first rocket after you take off is stronger (+1 flight power). Needs 10 points in the two perks above. |

There is no perk that saves rockets, on purpose: that would be free items. A rocket boost is recognised
as a rocket launched straight ahead by a gliding player, so rockets shot from a crossbow do not count.
Numbers are in `perkConfig.yml` and `advancedConfig.yml` under `aeronautics:`. Permission: `freeRPG.aeronauticsEXP`.
