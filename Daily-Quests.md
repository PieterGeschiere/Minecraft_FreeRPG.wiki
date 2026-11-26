# Daily Quests

Every day each player gets 3 random quests, for example "mine 40 ores", "kill 25 hostile mobs" or "earn
800 Mining exp". Open them with `/quests` (or the clock icon in the `/frpg` main menu). Progress counts
while you play in survival or adventure mode; blocks you placed yourself do not count.

When all 3 quests are done you get **one spin of the reward wheel**. Click the glowing wheel button in the
quest menu: a ring of prizes spins, slows down and stops on your prize, which you receive at once. The
prize is completely random:

* an **enchanted book** with any enchantment (Mending and the other treasure enchantments included) at
  a random level up to its maximum, or
* **Minecraft exp**, or
* **FRPG skill exp** in a random skill.

A spin you do not use stays until the next daily reset. New quests are dealt at midnight server time.
Everything is set in `quests.yml` (reload with `/frpg quests reload`): the quest pool and amounts, how many
quests per day, the reset time and time zone, how often each prize type shows up, the exp ranges, the
worlds where quests are off and the sound and particle effects. Admins can give a player new quests with
`/frpg quests reset <player>`.

### Weekly and seasonal quests

Besides the daily quests there are **weekly quests** (a new set every Monday, at the reset hour) and
**seasonal quests** (a new set every calendar quarter: January, April, July and October). They count
the same things at the same time as the daily ones, but ask for more (5 times as much for weekly, 20 times
for seasonal, by default) and give one wheel spin with **bigger prizes** (3 times and 8 times the exp) when
all of them are done. Open them with the clock, compass and sapling tabs in the `/quests` menu, or with
`/quests weekly` and `/quests seasonal`. Set the number of quests, the scale and the prize multiplier
under `weekly:` and `seasonal:` in `quests.yml`, or give them a quest pool of their own with
`weekly.pool` / `seasonal.pool` (same format as `quests`). Admins can reset them with
`/frpg quests reset <player> [daily|weekly|seasonal|all]`.

Party quests are described under Parties.

Permissions: `freerpg.quests.use` (everyone by default) and `freerpg.quests.admin` (ops). The quest texts
are translated into all the languages (see Language Support).
