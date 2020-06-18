Ranks have 3 basic options: The rank name, the next rank and the rank's requirements. It may also include commands or custom messages. Commands and custom messages support [config placeholders](https://github.com/okx-code/Rankup3/wiki/Config-Placeholders) and all [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) placeholders.

<!--     # at the very top is the name of the configuration section
     # this name doesn't matter, as long as it's unique
     a:
       # the name of the rank in your permissions system
       rank: 'a'
       # the name of the next rank
       next: 'b' 
       # see https://github.com/okx-code/Rankup3/wiki/Requirements
       requirements:
         - 'world world'
         - 'money 2'
       commands:
         - 'give {PLAYER} diamond 1'
       # custom messages
       # copy the path from messages.yml
       rankup:
         requirements-not-met: 'You need to be in the ''world''  world and have $2 to rankup'

Bare necessity with a money requirement, no comments:

    a:
      rank: 'a'
      next: 'b'
      requirements:
        - 'money 0'-->


Each section of the rankups.yml file defines a rankup from the *rank* group to the *next* group. All rank names are associated with groups of the same name in your permissions plugin. **Every rankup must have a *rank*, a *next*, and a list of *requirements***
  

## rank

The **rank** of a rank is one of the basic parts of a rankup. They are the permissions group that this rankup start from.

This is mandatory in all cases except for the first prestige.

## next

The **next** part of a rank defines what permsisions group a player will move to once they complete the rankup. This is mandatory in every rankup.

## from and to

The **from** and **to** options are manadtory for all prestiges while you have group-based rankup enabled. They specify the rankup a player needs to acheive to be able to use a prestige, and the rankup a player is moved to.

```yaml
first:
  from: 'B'
  to: 'A'
  next: 'P1'
  requirements:
    - 'money 10000'
```
When a player achieves B rank, they will be able to /prestige to P1. If you are using group-based rankups, they will be removed from the B group (from), and added to the A group (to) and the P1 group (next).

If you have group-based rankup disabled (`permission-rankup` is set to `true` in `config.yml`), these options are not mandatory and will do nothing if used.

## requirements

This defines a list of requirements the a player needs to satify in order to rankup from *rank* to *next*.

It is defined like this:

```yaml
member:
  rank: 'guest'
  next: 'member'
  requirements:
  - 'requirement1'
  - 'requirement2'
```

Requirements are in the format `requirement-name value`. Some requirements support sub-requirements, and can be used like `requirement-name sub-requirement value`. For example: `mob-kills skeleton 100`. Requirements may also be deductible, which means that they do something like deduct money when a player ranks up. All deductible requirements may be made non-deductible (that is: it does the same checks but won't take away money or xp etc) by adding a *h* to the end of the requirement name. For example: `money`, `moneyh`.

[A list of requirements is available here.](https://github.com/okx-code/Rankup3/wiki/List-of-Requirements)

All rankups must include a list of requirements. If you do not want to include any requirements, do it like so:

```yaml
a:
  rank: 'a'
  next: 'b'
  requirements: []
```

### Prestige-based requirements

You can also specify requirements by prestige. For example, if you had ranks A and B, and the prestiges P1 and P2, you might have this in your rankups.yml:

```yaml
a:
  rank: 'a'
  next: 'b'
  requirements:
    default: # used when a player hasn't prestiged
      - money 100
    p1: # used in p1
      - money 200
    p2: # used in p2
      - money 300
```
When a player ranks up from a -> b, they will be charged $100 first, then $200 after they have prestiged to p1, then $300 when they have prestiges to p2.

To use these, you must also have prestige enabled in the config.

## commands (optional)

A list of commands to run when a player ranks up.

Example:
```yaml
member:
  rank: 'guest'
  next: 'member'
  commands:
  - 'say {PLAYER}, you have ranked up to member'
```

You may define as many comamnds as you like - they support all [config placeholders](https://github.com/okx-code/Rankup3/wiki/Config-Placeholders), and all PlaceholderAPI placeholders as well.

Commands do not require a preceding `/`.

## displayname (optional)

Sets the display name for a rank. Used only in current_rank_name, next_rank_name, current_prestige_name, and next_prestige_name placeholders.

Usage:

```yaml
a:
  rank: 'a'
  next: 'b'
  requirements: []
  displayname: '[A]'
```

For example, when you use the placeholder %rankup_current_rank_name% (in PlaceholderAPI) or {CURRENT_RANK_NAME} (in the config files), it will show up as `[A]` instead of `A`.

Note that this is only partially supported in config placeholders. However, PlaceholderAPI placeholders using the display name is fully supported.

## Custom Messages (optional)

All rankups support custom messages. To make a custom message find the custom message you want to change in `locale/en.yml` (or your preferred locale file). Let's use the first one, *requirements-not-met*, as an example:
```yaml
rankup:
  requirements-not-met: "&cYou need {MONEY} money to rankup."
```
To change this, copy the path (including the rankup: bit) to the rankup:

```yaml
member:
  rank: 'guest'
  next: 'member'
  rankup:
    requirements-not-met: "&cYou need {MONEY} money to rankup."
```

For prestiges you should use the `prestige:` section of your locale file, like so:

```yaml
prestige2:
  from: 'member'
  to: 'guest'
  rank: 'p1'
  next: 'p2'
  prestige:
    requirements-not-met: "&cYou need {MONEY} money to rankup."
```