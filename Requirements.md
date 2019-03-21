| Name | Format | Deductible?<sup><a href="#ref_1">1</a></sup> | Description
| ---- | ------ | ------------ | -----------
| `money` | number | yes | The amount of money a player has.
| `xp-level` | integer | yes | The experience levels a player has.
| `playtime-minutes` | integer | no | How long a player has been online, in minutes (uses the Minecraft statistic).
| `group` | string | no | Requires a player to be in certain groups, separated by spaces.
| `permission` | string | no | Requires player to have certain permissions, separated by spaces.
| `world` | string | no | Requires a player to be in any any of the worlds listed, separated by spaces.
| `placeholder` | string | no | Format is: `%placeholder% <operation> string`. Operation can be any of: `=`, `<`, `>`, `<=`, `>=`. Compares the PlaceholderAPI placeholder with the string via the operation. `=` works with string placeholders and must match **exactly**. The other operations convert the string and the placeholder to a number first.
| `mcmmo-<skill>` | integer | no | Requires a player to have a certain level in an McMMO skill.
| `mcmmo-power-level` | integer | no | Requires a player to have a certain power level in McMMO.
| `advancedachievements-achievement` | string | no | Certain advanced achievements, separated by spaces.
| `advancedachievements-total` | string | no | The total number of advanced achievements a player has.
| `votingplugin-votes` | int | no | The amount of votes a player has, counted by VotingPlugin.<sup><a id="ref_2" href="#ref_2">2</a></sup>

<sup><a id="ref_1" href="#ref_1">1</a></sup>deductible requirements do something when a player ranks up/prestiges and also support amount left, percent done and percent needed placeholders. Some non-deductible requirements also support these placeholders (such as `playtime-minutes`)

<sup><a id="ref_2" href="#ref_2">2</a></sup>not released on SpigotMC yet. Pre-release builds can be downloaded on [Jenkins](https://ci.okx.sh/job/Rankup3/) or on the [Discord server](https://discord.gg/maB4382).