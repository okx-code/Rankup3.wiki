## Notes

Deductible requirements perform an action when a player ranks up, such as taking away XP or money.

Requirements that support sub-requirements are used in the format `<requirement> <sub-requirement> <amount>` as opposed to `<requirement> <amount>` in the requirements list in the configuration file. In placeholders, sub-requirements are `<requirement>#<sub-requirement>`. For example, you might have `requirements-not-met: 'You have {AMOUNT_DONE block-break#stone}/{AMOUNT block-break#stone} stone left to break.`, or, in PlaceholderAPI, `%rankup_requirement_block-break#stone`

## List

| Name | Format | Sub-requirement?<sup><a href="#ref_1">1</a></sup> | Deductible?<sup><a href="#ref_2">2</a></sup> | Description
| ---- | ------ | ---------------- | ---------------------------------------------| -----------
| `money` | number | no | yes | The amount of money a player has.
| `xp-level` | integer | no | yes | The experience levels a player has.
| `playtime-minutes` | integer | no | no | How long a player has been online, in minutes (uses the Minecraft statistic).
| `group` | string | no | no | Requires a player to be in at least one of a list of groups, separated by spaces.
| `permission` | string | no | no | Requires player to have at least one of a list of permissions, separated by spaces.
| `world` | string | no | no | Requires a player to be in any of the worlds listed, separated by spaces.
| `placeholder` | string | no | no | Format is: `%placeholder% <operation> string`. Operation can be any of: `=`, `<`, `>`, `<=`, `>=`. Compares the PlaceholderAPI placeholder with the string via the operation. `=` works with string placeholders and must match **exactly**. The other operations convert the string and the placeholder to a number first.
| `player-kills` | string | no | no | Players killed. Uses the Minecraft statistic.
| `mob-kills` | string | yes | no | Mobs of a certain type killed. Uses the Minecraft statistic.
| `mcmmo` | integer | yes | no | Requires a player to have a certain level in an McMMO skill.
| `mcmmo-power-level` | integer | no | no | Requires a player to have a certain power level in McMMO.
| `advancedachievements-achievement` | string | no | no | Certain advanced achievements, separated by spaces.
| `advancedachievements-total` | string | no | no | The total number of advanced achievements a player has.
| `votingplugin-votes` | int | no | no | The amount of votes a player has, counted by VotingPlugin.

<!-- <sup><a id="ref_3" href="#ref_3">3</a></sup>not released on SpigotMC yet. Pre-release builds can be downloaded on [Jenkins](https://ci.okx.sh/job/Rankup3/) or on the [Discord server](https://discord.gg/maB4382). -->