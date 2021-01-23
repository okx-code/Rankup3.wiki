## Back to Basics
If you've followed the Configuration Example, you should now know how to make ranks and use the commands in Rankup3.
You should
1. Have met **[The Basics](https://github.com/okx-code/Rankup3/wiki/Configuration-Example#the-basics)**
2. Know how **[To Format](https://github.com/okx-code/Rankup3/wiki/Configuration-Example#starting-to-format)**
3. Have made and configured **[A Rankup](https://github.com/okx-code/Rankup3/wiki/Configuration-Example#your-first-rank)**
## What More?
Now that you know what is required for the plugin to work as intended, it's time to use the plugin to actually solve some problem for you;

What do you want the plugin to actually do?

This is the page where you'll find answers to specific questions about configuring ranks, prestiges, their text, and GUIs.

## Who's that {RANK}!

Customizing your ranks and their appearance in-game has gotten refined and improved within Rankup3's ``/ranks`` interface options: either text or GUI.

Since version 3.10, ranks can be displayed in an Inventory style GUI (previously only text and commands or text and confirmation GUI).

Since version 3.11, ranks have optional ``display-name:`` overrides usable in both text and GUI interface options.

In **[Your First Rank](https://github.com/okx-code/Rankup3/wiki/Configuration-Example#your-first-rank)** you may have named your ranks exactly how you wanted them, but been unable to apply formatting or color codes directly. The rank ``display-name:`` feature is where you can do so and is recommended for providing a unique appearance to ranks, separate from your group/permission manager. This feature does not require a toggle in the configuration to be activated. Instead, you may simply add display-names to your ranks in the rankups.yml and use the {RANK_NAME} placeholder to acquire them in your messages and GUIs. Your last rankup, however, will need a displayname [in the configuration file](https://github.com/okx-code/Rankup3/blob/64dafd2171029df556f279ec46cc062f6974b87e/src/main/resources/config.yml#L96). Any ranks that do not have a displayname provided for the {RANK_NAME} placeholder will default back to their {RANK}. 

Unlike Ranks, Prestiges do not currently support display-names or the GUI list features.

***

## How to implement CUSTOM requirements.

> Need more customisation? If you can write Java, see [Developers](https://github.com/okx-code/Rankup3/wiki/Developers)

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