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

## next

The **next** part of a rank defines what permsisions group a player will move to once they complete the rankup.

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