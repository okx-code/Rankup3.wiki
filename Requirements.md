| Name | Format | Deductible?<sup><a href="#ref_1">1</a></sup> | Description
| ---- | ------ | ------------ | -----------
| `money` | number | yes | The amount of money a player has.
| `xp-level` | integer | yes | The experience levels a player has.
| `playtime-minutes` | integer | yes<sup><a href="#ref_2">2</a></sup> | How long a player has been online, in minutes.
| `group` | string | no | Requires a player to be in certain groups, separated by spaces.
| `permission` | string | no | Requires player to have certain permissions, separated by spaces.

<sup><a id="ref_1" href="#ref_1">1</a></sup>deductible requirements do something when a player ranks up/prestiges and also support amount left, percent done and percent needed placeholders.
<sup><a id="ref_2" href="#ref_2">2</a></sup>these requirements support the different placeholders but do not do something when a player ranks up or prestiges.