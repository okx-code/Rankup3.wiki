Deductible requirements perform an action when a player ranks up, such as taking away XP or money.

Requirements that support sub-requirements are used in the format `<requirement> <sub-requirement> <amount>` as opposed to `<requirement> <amount>` in the requirements list in the configuration file. <br/>
In placeholders, sub-requirements are `<requirement>#<sub-requirement>`.
For example, you might have `requirements-not-met: 'You have {AMOUNT_DONE block-break#stone}/{AMOUNT block-break#stone} stone left to break.'`, or, in PlaceholderAPI, `%rankup_requirement_block-break#stone%`

# Requirements

### `money`, `moneyh`

The money requirement is the simplest requirement in Rankup. It needs an economy plugin that will work with Vault to work, such as EssentialsEconomy or CraftConomy to work.
Usage is fairly straightforward:

    money 4000
This will mean a player has to have 4000 of whatever your unit of currency may be (such as dollars, $4000) to rankup. It will take away that amount of money when a player ranks up.

You may also use the **`moneyh`** requirement. The only difference is that the **`moneyh`** requirement will not take away any money when a player ranks up.

### `xp-level`, `xp-levelh`

Represents the number of xp levels a player has. `xp-level` will take away xp levels on /rankup, and `xp-levelh` will not. Usage: `xp-level 10`

### `playtime-minutes`

Counts the total number of minutes played. Uses the internal Minecraft statistic, viewable by pressing Escape and then Statistics. Usage: `playtime-minutes 60`

### `group`

Requires a player to be in an additional group on top of the rankup group. You may define a list with this requirement, and a player needs to be in at least one of the groups. For example:

    group one two three

To pass this requirement, a player needs to be in at least one of the groups one, two, or three.

### `permission`

Requires a player to have a certain permission before ranking up. You may define multiple permissions, and a player needs to be in at least one of them to rankup. Usage: `permission permission.one permission.two`

### `world`

Requires a player to be in any of the worlds listed. World names are separated by spaces. Usage: `world nether the_end`

### `player-kills`

Counts the number of times the player ranking up has killed another player. Uses the internal Minecraft statistic.

# Other requirements

## VotingPlugin

### `votingplugin-votes`

Counts the total number of votes a player has. Usage: `votingplugin-votes 100`. Is not deductible.

### `votingplugin-points`, `votingplugin-pointsh`

Represents the current amount of points a player has. `votingplugin-points` will take away the points after ranking up, `votingplugin-pointsh` will not. Usage: `votingplugin-points 100`.

For `placeholder` requirements, use the placeholder itself: `{AMOUNT_DONE placeholder#votes}` for `placeholder %votes% >= 10`

## List

S means "supports sub-requirements?". D means "is deductible?".

| Name | Format | S | D | Description | Example
| ---- | ------ | ---------------- | --------- | ----------- | -------
| `money` | number | no | yes | The amount of money a player has. | `money 1000`
| `moneyh` | integer | no | no | As above, but does not take money away.| `moneyh 10000`
| `xp-level` | integer | no | yes | The experience levels a player has. | `xp-level 30`
| `xp-levelh` | integer | no | no | As above, but does not take exp away.| `xp-levelh 50`
| `playtime-minutes` | integer | no | no | How long a player has been online, in minutes (uses the Minecraft statistic). | `playtime-minutes 120`
| `group` | string | no | no | Requires a player to be in at least one of a list of groups, separated by spaces. | `group vip mvp`
| `permission` | string | no | no | Requires player to have at least one of a list of permissions, separated by spaces. | `permission permission.one permission.two`
| `world` | string | no | no | Requires a player to be in any of the worlds listed, separated by spaces. | `world my_world_nether my_world_the_end`
| `player-kills` | string | no | no | Players killed. Uses the Minecraft statistic. | `player-kills 15`
| `mob-kills` | string | yes | no | Mobs of a certain type killed. Uses the Minecraft statistic. | `mob-kills skeleton 100`
| `item` | integer | yes | yes | The amount of items a player has | `item diamond 64`
| `itemh` | integer | yes | no | As above, but does not take items away | `itemh glass 64`
| `use-item` | integer | yes | no | The amount of times a player has used an item. | `use-item diamond_sword 200`
| `block-break` | integer | yes | no | The amount of times a player has broken a block | `block-break stone 1000`
| `craft-item` | integer | yes | no | The amount of times a player has crafted an item | `craft-item stone_bricks 256`
| `total-mob-kills` | integer | no | no | The total amount of mob kills a player has | `total-mob-kills 500`
| `advancement` | string | no | no | Checks for a specific Minecraft advancement | `advancement story/obtain_armor`
| `placeholder` |  `%placeholder% <operation> string`. Operation can be any of: `=`, `<`, `>`, `<=`, `>=`, `==` | no | no | Compares the PlaceholderAPI placeholder with the string via the operation. `=` works with string placeholders and must match **exactly** (`==` uses numbers). The other operations convert the string and the placeholder to a number first. Prefer the `>=` placeholder where possible. | `placeholder %server_tps% >= 19`
| `mcmmo` | integer | yes | no | Requires a player to have a certain level in an McMMO skill. | `mcmmo archery 1000`
| `mcmmo-power-level` | integer | no | no | Requires a player to have a certain power level in McMMO. | `mcmmo-power-level 500`
| `advancedachievements-achievement` | string | no | no | At least one of certain advanced achievements, separated by spaces. | `advancedachievements-achievement own_shop start_town`
| `advancedachievements-total` | string | no | no | The total number of advanced achievements a player has. | `advancedachievements-total 20`
| `votingplugin-votes` | integer | no | no | The amount of votes a player has, counted by VotingPlugin. |  `votingplugin-votes 10`
| `towny-resident` | boolean | no | no | Requires a player to (not) be a resident of a town. |  `towny-resident true`
| `towny-mayor` | boolean | no | no | Requires a player to (not) be a mayor of a town. |  `towny-mayor true`
| `towny-king` | boolean | no | no | Requires a player to (not) be a king of a nation. |  `towny-king true`
| `towny-mayor-residents` | integer | no | no | The amount of residents a player's town has (need to be mayor). |  `towny-mayor-residents 10`
| `towny-king-residents` | integer | no | no | The amount of residents a player's nation has (need to be king). |  `towny-king-residents 10`
| `towny-king-towns` | integer | no | no | The amount of towns a player's nation has (need to be king). |  `towny-king-towns 10`
| `tokenmanager-tokens` | integer | no | yes | The amount of tokens from the plugin [TokenManager](https://www.spigotmc.org/resources/tokenmanager.8610/). | `tokenmanager-tokens 10`
| `tokenmanager-tokensh` | integer | no | no | As above, but without deducting tokens | `tokenmanager-tokensh 10`

<!-- <sup><a id="ref_3" href="#ref_3">3</a></sup>not released on SpigotMC yet. Pre-release builds can be downloaded on [Jenkins](https://ci.okx.sh/job/Rankup3/) or on the [Discord server](https://discord.gg/maB4382). -->