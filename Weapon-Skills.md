# Weapon Skills

All weapon skills live in one menu, opened with `/frpg weapons` (or the mace icon in the main menu): Swordsmanship
and Axe Mastery (which open their normal skill trees) and the newer weapon skills below. The newer weapon skills have their own level, experience and perks, saved in `plugins/FreeRPG/weaponSkills/`.
All values can be changed in `weaponSkills.yml`.

**Mace Mastery**: earn exp by hitting, smashing (hitting while falling) and killing with a mace. It has its
own skill tree, opened by clicking it in the weapons menu. Passive tokens (1 per level) are invested in
passives, skill tokens (1 per 100 levels) unlock skills, like in the main skills.

| Type | Name | Effect |
|---|---|---|
| Passive | **Slam Duration** | Seismic Slam stays ready longer (up to 12 s) |
| Passive | **Smash Power** | Smash attacks deal bonus damage |
| Passive | **Soft Landing** | Less fall damage while holding a mace |
| Ability | **Seismic Slam** | Right-click a mace to ready it. For a few seconds (up to 3 smashes) your smash attacks send a shockwave through nearby hostile mobs |
| Skill 1a | **Wide Shockwave** | Bigger shockwave radius |
| Skill 1b | **Stagger** | Smash attacks slow the target |
| Skill 2a | **Aftershock** | Stronger shockwave damage |
| Skill 2b | **Rattle** | Smash attacks weaken the target |
| Skill 3a | **Earthshaker** | The shockwave launches mobs into the air and deals more damage |
| Skill 3b | **Adrenaline** | Smash attacks grant you Speed and Resistance for a few seconds |
| Mastery | **Titan's Wrath** | More smash damage and a wider shockwave |

**Trident Mastery**: earn exp by stabbing, throwing (more for long throws) and killing with a trident. It has the
same kind of skill tree as the Mace.

| Type | Name | Effect |
|---|---|---|
| Passive | **Maelstrom Duration** | Maelstrom stays ready longer (up to 14 s) |
| Passive | **Throwing Power** | Thrown tridents deal bonus damage |
| Passive | **Tidal Might** | Tridents deal bonus damage in water or rain |
| Ability | **Maelstrom** | Left-click a trident to ready it. Your next 2 thrown tridents create a whirlpool that pulls nearby hostile mobs towards it |
| Skill 1a | **Wide Maelstrom** | Bigger whirlpool |
| Skill 1b | **Undertow** | The whirlpool pulls harder |
| Skill 2a | **Maelstrom Bite** | The whirlpool damages the mobs it pulls |
| Skill 2b | **Barbed Tips** | Thrown tridents slow the target |
| Skill 3a | **Tidal Burst** | The whirlpool ends with a burst that damages and launches mobs |
| Skill 3b | **Sea Shield** | Thrown tridents that hit grant you Absorption |
| Mastery | **Poseidon's Wrath** | More thrown damage and a bigger whirlpool |

**Spear Mastery**: earn exp by hitting and killing with a spear, with bonus exp for charging in at full sprint or on a
mount. It has the same kind of skill tree.

| Type | Name | Effect |
|---|---|---|
| Passive | **Rush Duration** | Piercing Rush stays ready longer (up to 14 s) |
| Passive | **Momentum** | Spear hits deal bonus damage while sprinting |
| Passive | **Mounted Charge** | Spear hits deal bonus damage while riding a mount |
| Ability | **Piercing Rush** | Sneak and left-click a spear to ready it. Your next 3 hits also pierce every hostile mob in a line behind the target |
| Skill 1a | **Long Reach** | The pierce reaches further |
| Skill 1b | **Wide Pierce** | The pierce is wider |
| Skill 2a | **Skewer** | The pierce deals more damage |
| Skill 2b | **Hamstring** | Spear hits slow the target |
| Skill 3a | **Pin** | The last mob pierced is pinned in place |
| Skill 3b | **Triumph** | Killing a mob grants you Speed II |
| Mastery | **Dragoon's Wrath** | More spear damage and a longer pierce |

**Bow Mastery**: earn exp by hitting and killing with a bow, with bonus exp for long shots (up to 50 blocks).
It has the same kind of skill tree. Bow Mastery and Crossbow Mastery replaced the old Archery skill, which has been removed.

| Tree | Name | Effect |
|---|---|---|
| Passive | **Storm Duration** | Arrow Storm stays ready longer |
| Passive | **Draw Power** | Arrows deal bonus damage |
| Passive | **Sniper** | Arrows deal more damage the further away the target is (full bonus at 30 blocks) |
| Ability | **Arrow Storm** | Left-click a bow to ready it. Your next 3 shots also fire 2 extra arrows in a fan |
| Skill 1a | **Extra Arrows** | More extra arrows per shot |
| Skill 1b | **Pinning Shot** | Arrows slow the target |
| Skill 2a | **Volley Power** | The extra arrows deal more damage |
| Skill 2b | **Marked Prey** | Arrows make the target glow |
| Skill 3a | **Flaming Volley** | The extra arrows set targets on fire |
| Skill 3b | **Fleet Foot** | Arrow hits grant you Speed |
| Mastery | **Hawkeye's Wrath** | More arrow damage and more extra arrows |

**Crossbow Mastery**: earn exp by hitting and killing with a crossbow, with bonus exp for long shots. It has
the same kind of skill tree.

| Tree | Name | Effect |
|---|---|---|
| Passive | **Blast Duration** | Blast Bolt stays ready longer |
| Passive | **Bolt Power** | Bolts deal bonus damage |
| Passive | **Point Blank** | Bolts deal more damage to targets within 8 blocks |
| Ability | **Blast Bolt** | Left-click a crossbow to ready it. Your next 3 bolts explode where they land and hurt the hostile mobs around (no block damage) |
| Skill 1a | **Wide Blast** | Bigger explosion |
| Skill 1b | **Concussion** | Explosions slow the mobs they hit |
| Skill 2a | **Heavy Charge** | The explosion deals more damage |
| Skill 2b | **Rend** | Explosions weaken the mobs they hit |
| Skill 3a | **Shrapnel** | The explosion deals more damage and launches mobs into the air |
| Skill 3b | **Recoil Boost** | Shooting grants you Speed |
| Mastery | **Siege Master's Wrath** | More bolt damage and a bigger explosion |



**Effects**: every weapon ability has sounds and visuals, all switchable in the `effects:` section of
`weaponSkills.yml`: a burst and sound when an ability is readied, an aura around you and a boss bar
with the time and shots left while it is ready, a puff when it ends, a different sound for every
perk that works, a fanfare for each weapon skill when you level up, particle trails on the arrows
of Arrow Storm and the bolts of Blast Bolt (a layer for each perk you own, like flames for Flaming
Volley or a glow for Marked Prey), and rings and floating damage numbers where Blast Bolt and
Piercing Rush hit.

**Effects for the main skills and perks**: the abilities of the main skills (Big Dig, Timber, Berserk
Pick, Natural Regeneration, Super Bait, Spur Kick, Swift Strikes, Stone Soldier and Great
Axe) have a burst, an aura while they last and a puff when they end, each fitting the skill. The perks
you trigger yourself have effects too: Grappling Hook (a rope to the hook), Super Bait's extra catch,
Rob, Vein Miner, Leaf Blower, Growth Hormones, Roll and Dodge. All of these are played in the world, so
other players nearby see and hear them (only the "ability ready again" chime is private). They can be
switched off in the `effects:` section of `weaponSkills.yml` with `skillAbilitySounds`,
`skillAbilityParticles`, `perkSounds` and `perkParticles`.
