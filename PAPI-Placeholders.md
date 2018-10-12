Note that to use these placeholders in FeatherBoard (or likewise plugins using MVdW placeholders) you must use {placeholderapi_placeholder} instead of %placeholder%.

| Placeholder | Description
| ----------- | -----------
| `%rankup_current_rank%` | the group name for the /rankup rank a player is in
| `%rankup_current_rank_name%` | like above, but uses the configuration section name instead
| `%rankup_next_rank%` |
| `%rankup_next_rank_name%` |
| `%rankup_current_prestige%` |
| `%rankup_current_prestige_name%` |
| `%rankup_next_prestige%` |
| `%rankup_next_prestige_name%` |
| `%rankup_money%` | the money requirement for a player to /rankup.
| `%rankup_money_formatted%` |
| `%rankup_prestige_money%` |
| `%rankup_prestige_money_formatted%` |
| `%rankup_money_left%` |
| `%rankup_money_left_formatted%` |
| `%rankup_percent_left%` | these percentages are for the money requirement only.
| `%rankup_percent_left_formatted%` |
| `%rankup_percent_done_formatted%` |
| `%rankup_percent_done_formatted%` |
| `%rankup_requirement_<requirement>[_<left/percent_left/percent_done>]` | the \<requirement> to /rankup. See [requirements](https://github.com/okx-code/Rankup3/wiki/Requirements).
| `%rankup_rank_requirement_<rank>_<requirement>[_<left/percent_left/percent_done>]` | the \<requirement> to /rankup from **<rank>**.
| `%rankup_rank_money_<rank>%` | the money requirement to rankup from **<rank>**. This is formatted.
| `%rankup_rank_money_<rank>_left%` | 

For money percentages, you can use `%rankup_rank_requirement_<rank>_money_percent_[done/left]`.