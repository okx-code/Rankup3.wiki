## Back to Basics
If you've followed the Configuration Example, you should now know how to make ranks and use the commands in Rankup3.
You should
1. Know the **[Sections](https://github.com/okx-code/Rankup3/wiki/How-to-rankups.yml-and-prestiges.yml)**
2. Have met **[The Basics](https://github.com/okx-code/Rankup3/wiki/Configuration-Example#the-basics)**
3. Know how **[To Format](https://github.com/okx-code/Rankup3/wiki/Configuration-Example#starting-to-format)**
4. Have made **[A Rankup](https://github.com/okx-code/Rankup3/wiki/Configuration-Example#your-first-rank)**
## What More?
Now that you know what is required for the plugin to work as intended, it's time to use the plugin to actually solve some problem for you;

What do you want the plugin to actually do?

This is the page where you'll find answers to specific questions about configuring ranks, prestiges, their text, and GUIs.

## Who's that {RANK}!

### Customizing your ranks and their appearance in-game has gotten refined and improved within Rankup3's ``/ranks`` interface options: Either Text Or GUI.
#### Since version 3.10, ranks can be displayed in an Inventory style GUI (previously only text and commands or text and confirmation GUI).  
#### Since version 3.11, ranks have optional ``display-name:`` overrides usable in both text and GUI interface options. 
##### Unlike Ranks, Prestiges do not currently support display-names or the GUI list features, though [display-name placeholders like `{RANK_NAME}` will use their described default value](https://github.com/okx-code/Rankup3/wiki/How-to-rankups.yml-and-prestiges.yml#2-display-name).

***

## How to implement CUSTOM requirements.

> Need more customization? If you can write Java, see [Developers](https://github.com/okx-code/Rankup3/wiki/Developers)

**IMPORTANT:** Make sure the plugin you want to use supports **PlaceholderAPI** (PAPI), if it doesn't you won't be able to use it.

First of all, you'll need a placeholder. It needs to output a **raw number**. That means that there can't be any periods/dots or comma's mixed in there.

For example, if the placeholder outputs it like this it won't work:

`1000 = 1,000 or 1000.00`

Only __whole, unformatted numbers__ will work.

Now onto the syntax. This is the template:
```yaml
RankName:
  rank: 'currentRank'
  next: 'nextRank'
  requirements:
    - 'placeholder <placeholder> <operation> <number>'
```
__Important things to note:__
- when using a placeholder, write `placeholder` in front of it so Rankup knows it's a placeholder.
- `<placeholder>` is where your placeholder goes. Again, unformatted numbers only.
- `<operation>` is where you specify what should be checked for. See below for a list of operations.
- `<number>` is the number that will be used by the `operation`.

### Operations
All of the following operations will be explained assuming the syntax above is used.

`>` greater than

`<` smaller than

`>=` equal to or greater than (**recommended**)

`<=` smaller or equal to

`=` equal to/matches

`==` exact match (not recommended)

An example:
```yaml
RankName:
  rank: 'currentRank'
  next: 'nextRank'
  requirements:
    - 'placeholder %statistic_hours_since_death% >= 5'
```
***

# How to add lore to the ranksgui

![](https://i.imgur.com/rlLlcrp.png)

To understand the `offset` in the following explanation, I've posted the image above showing which number refers to what inventory slot.

`offset` will begin on the slot/number you specify.

### 1. In the `locale`
Go to your **translation file** (`en.yml` by default) and scroll down to `line 41` and under each section (`complete`, `current` and `incomplete`) add under `name` **on the same level of indentation** the text `lore:`

It should look like this:
```yml
  ranksgui:
    title: "Ranks"
    rows: 3
    offset: 10
    width: 7
    complete:
      material: GREEN_STAINED_GLASS_PANE
      name: "&aRank &7{RANK} &a(completed)"
      lore:
    current:
      material: ORANGE_STAINED_GLASS_PANE
      name: "&dRankup to &7{RANK}"
      lore:
    incomplete:
      material: RED_STAINED_GLASS_PANE
      name: "&cRank &7{RANK} &c(requires rankup)"
      lore:
    fill:
      material: BLACK_STAINED_GLASS_PANE
      name: ' '
```
### 2. In the `Rankups.yml`.
This is usually the preferred method but a bit more effort goes into it as well.

Go to your Rankups.yml, and add the following to __**each**__ rank:
```yaml
RankName:
  rank: 'currentRank'
  next: 'nextRank'
  requirements:
    - 'yourRequirementsHere'
  rankup: #start copying from this part! This note won't impact anything and can be removed. 
    ranksgui:
      title: "Ranks"
      rows: 3
      offset: 10
      width: 7
      complete:
        material: GREEN_STAINED_GLASS_PANE
        name: "&aRank &7{RANK} &a(completed)"
        lore:
      current:
        material: ORANGE_STAINED_GLASS_PANE
        name: "&dRankup to &7{RANK}"
        lore:
      incomplete:
        material: RED_STAINED_GLASS_PANE
        name: "&cRank &7{RANK} &c(requires rankup)"
        lore:
      fill:
        material: BLACK_STAINED_GLASS_PANE
        name: ' '
```
### Customize your Ranksgui!
- Make `material` for `incomplete`, `current` and `complete` the same material but different for each rank so when you open the GUI each rank has its own item. materials must match the **[Spigot ENUM](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)**

# Progress Bars
![](https://i.imgur.com/LcHp0Mx.png)

### Requirements:
- Have **[PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)** installed.
- Have the **[Progress](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders#progress)** extension installed.
***
###### I will not explain how to make your own progress bar. Instead, I will provide you with the link to the **[Progress wiki](https://github.com/aBooDyy/Progress-Expansion)** so you can learn to make your own.

### Important Notes:
- You can't use decimals.
- As long as you use percentages, the maximum should always be `100`.
- Placeholder (external) requirements require a different usage.
  - [Explanation.](https://github.com/okx-code/Rankup3/wiki/Advanced-Configuration-Example#progress-bars-with-placeholders)
- Rankup requirements that require sub-requirements will need their sub-requirements specified.
  - [Explanation.](https://github.com/okx-code/Rankup3/wiki/Advanced-Configuration-Example#progress-bars-with-sub-requirements)

##### The configuration below produced [the text in the first Progress Bar image](#progress-bars).
```yaml
rankName:
  rank: 'currentRank'
  next: 'nextRank'
  requirements:
    - 'money 5000'
    - 'xp-level 5'
  rankup:
    requirements-not-met: |-
      &4&m+                                       +
      &cYou need
      &c- &d&l$%rankup_money_formatted% &c&l- &b[%progress_bar_{PERCENT_DONE money}_c:&d|_p:&d|_r:&3|_l:20_m:100_fullbar:&a&lCompleted!%&b]
      &c- &d&l%rankup_requirement_xp-level% &5&lXP levels &c&l- &b[%progress_bar_{PERCENT_DONE xp-level}_c:&d|_p:&d|_r:&3|_l:20_m:100_fullbar:&a&lCompleted!%&b]
      &cto rankup from &7&l%rankup_current_rank%&r&c to &e&l%rankup_next_rank%&r&c!
      &4&m+                                       +
```
### Progress Bars with Placeholders.
External requirements require a different approach.

`%progress_bar_{FreeRPG_globalLevel}_c:&d|_p:&d|_r:&3|_l:20_m:25000_fullbar:&a&lCompleted!%`

Instead of using the `{PERCENT_DONE <requirement>}` provided by Rankup, simply use the PAPI placeholder wrapped with `{}` instead of `%%`.  
Then for the `m:` (maximum) of the Progress placeholder, use the same number as in the `requirements:` listed in the corresponding Rankup.

###### Example Bars with Placeholders:
```yaml
rankName:
  rank: 'currentRank'
  next: 'nextRank'
  requirements:
    - 'placeholder %FreeRPG_globalLevel% >= 25000'
  rankup:
    requirements-not-met: |-
      &4&m+                                       +
      &cYou need
      &c- Global level of &d&l25K &c&l- &b[%progress_bar_{FreeRPG_globalLevel}_c:&d|_p:&d|_r:&3|_l:20_m:25000_fullbar:&a&lCompleted!%&b]
      &cto rankup from &7&l%rankup_current_rank%&r&c to &e&l%rankup_next_rank%&c!
      &4&m+                                       +
```
### Progress Bars with Sub-Requirements.
For requirements with sub-requirements, use the Rankup placeholder itself like so:  

`%progress_bar_{PERCENT_DONE mob-kills#ENDER_DRAGON}_c:&d|_p:&d|_r:&3|_l:20_m:100_fullbar:&a&lCompleted!%`  

In this case, the requirement is to kill ender dragons. [Unlike previously with `m:`, the maximum amount doesn't matter as it is a percentage](https://github.com/aBooDyy/Progress-Expansion#m).  
###### Example Bars with Sub Requirements:
```yaml
rankName:
  rank: 'currentRank'
  next: 'nextRank'
  requirements:
    - 'mob-kills ENDER_DRAGON 7'
  rankup:
    requirements-not-met: |-
      &4&m+                                       +
      &cYou need
      &c- &d&l7 &5&lEnderdragon kills &c&l- &b[%progress_bar_{PERCENT_DONE mob-kills#ENDER_DRAGON}_c:&d|_p:&d|_r:&3|_l:20_m:100_fullbar:&a&lCompleted!%&b]
      &cto rankup from &7&l%rankup_current_rank%&r&c to &e&l%rankup_next_rank%&c!
      &4&m+                                       +
```