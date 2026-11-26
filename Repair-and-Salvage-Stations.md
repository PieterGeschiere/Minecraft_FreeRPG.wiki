# Repair and Salvage Stations

Repairing and salvaging no longer works on every iron or gold block, so you can build freely with
them. Craft a station instead:

| Station | Recipe | Use |
|---|---|---|
| **Repair Station** | 1 iron block in the middle, surrounded by 8 iron ingots | Sneak + right-click it while holding a damaged item |
| **Salvage Station** | 1 gold block in the middle, surrounded by 8 gold ingots | Sneak + right-click it while holding an item |

Both recipes show up in the recipe book. Stations drop themselves when broken, cannot be pushed by
pistons and survive explosions. The recipes and the on/off switch live in the `stations:` section of
`advancedConfig.yml`. Setting `enabled: false` restores the old behaviour (every iron block repairs,
every gold block salvages).
