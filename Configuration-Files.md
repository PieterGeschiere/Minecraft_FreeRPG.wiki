# Configuration Files

Everything lives in `plugins/FreeRPG/`:

| File | What it holds |
|------|---------------|
| `config.yml` | Small, simple settings: default language, which skills are on, maximum levels, exp multipliers. |
| `advancedConfig.yml` | The detailed settings: ability durations and cooldowns, exp values for placing, gliding and so on. |
| `experienceConfig.yml` | The experience curve and per-skill exp settings. |
| `perkConfig.yml` | Skill tree and passive numbers (for example the Building and Aeronautics perks). Created on first start, never overwritten. |
| `languages.yml` | All texts, one block per language. |
| `weaponSkills.yml`, `party.yml`, `quests.yml` | Settings of the weapon skills, parties and daily quests. |
| `elites.yml` | Elite chance and strength, the affix numbers, rewards and the Blood Moon. |
| `worldevents.yml` | The other world events and the gap between events. |

`config.yml` and `advancedConfig.yml` repair themselves when a setting is missing (this removes their comments);
`general.autoUpdateConfig: false` in `config.yml` turns that off. The bundled `config2.yml` is an unused draft of a
planned split of the config files and is not read by the plugin.
