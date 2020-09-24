## The Basics
Firstly you need to know a couple things:
* Rankup requires Vault and a Vault-Compatible Group Management Plugin to change users' groups automatically when [`permission-rankup: false`](https://github.com/okx-code/Rankup3/blob/2bb17a0b714c36f0985a2973be849964766d8b98/src/main/resources/config.yml#L37-L43) (default).
* Rankup requires a group for each rank to be created before groups can be added automatically.
* We strongly recommend **[LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/)** for group management and we will be using it throughout this example.

## Starting to Format

* Each rank needs a name, rank, next rank, and a requirement to be valid.
* You can only have one starter rank as multiple _"roots"_ aren't possible. Multiple roots will cause the following error:
`[Server] ERROR [Rankup] Multiple root rankup nodes detected (a root rankup nodes is a rankup that does not have anything that ranks up to it). This may lead to inconsistent behaviour.`
* The last rankup of a _"ladder"_ (all the ranks) should refer to the last rank in `next:`. This rank should not be the `rank:` of any another rankup step.
* If you put a "#" in the code, everything that comes after it is known as a _"comment"_. These indicate non-functional code which the plugin will ignore. Use these to embed notes in your config wherever necessary. 
* If you're using a source code editor like Notepad++, Sublime Text, Visual Studio, Emacs, Vim, etc, "syntax highlighting" may color your functional code differently from comments (which we recommend).
* Validate your code's syntax before, during, and after making changes to the .yml files specifically.

***

## Your First Rank
The first time you start your server **with Rankup installed** the default [rankups.yml](https://github.com/okx-code/Rankup3/blob/master/src/main/resources/rankups.yml), [config.yml](https://github.com/okx-code/Rankup3/blob/master/src/main/resources/config.yml), and [locale](https://github.com/okx-code/Rankup3/tree/master/src/main/resources/locale) will generate like [this](https://github.com/okx-code/Rankup3/tree/master/src/main/resources). Stop your server once the plugins have loaded. The **[rankups.yml](https://github.com/okx-code/Rankup3/blob/master/src/main/resources/rankups.yml)** file is where you will add your ranks to. We recommend you take your time to read through it and all the comments. You can safely remove the comments and refer to them in the above link if you prefer. Make sure to preserve the syntax outside the comments if you do delete large portions of comments. 

**IMPORTANT:** If you change the configuration file while the server is running, some settings may not be applied till the next restart. However, you can safely work on the rankups.yml, prestiges.yml, and locale files while the server is running and use the command `/rankup3 reload` or `/pru reload` to apply any saved changes.

As mentioned before, we will be using the permissions plugin **[LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/)** to manage our groups. We will be assuming you have already made groups for your ranks.

Here's an example using:
* Name: beginner (this 'name' isn't used by Rankup, it can be anything, even the group in `rank:` or `next:`. We named it beginner since it contains the `rank: beginner`.)
* Rank: beginner
* Next: member
* Requirements: - 'xp-level 5' (notice the _"indentation"_ of 2 spaces. That's very important because YAML files are whitespace/formatting sensitive.)

**NOTE:** `'rank'` and `'next'` are **Case Sensitive!**

We will use this example and build on it throughout this tutorial.
```yaml
beginner:
  rank: 'beginner'
  next: 'member'
  requirements:
    - 'xp-level 5'
```

Let's see what's going on, on a line-by-line basis:

1. `beginner:` This says that the following subsections are part of a separate rankup step in the rankup ladder. You must name each rankup step to start a new rankup, but the name is unused by rankup (you'll never see it reproduced in text unless it's an error). What you name is unimportant as long as it's unique for every rankup step.
2. `rank: beginner` Players must be in the group called beginner to be able to use this rankup step.
3. `next: member` When a player meets the requirements to and uses `/rankup` to complete this rankup, this is the group rankup will move them to.
4. `requirements:` This starts the list of requirements a player needs to complete to rankup. You can have [many different kinds of requirements](https://github.com/okx-code/Rankup3/wiki/List-of-Requirements).
5. `- xp-level 5` This example assumes the only requirement we want for a player to rankup is 5 xp levels. If we wanted to let players keep their xp levels when ranking up, we could check how many xp levels they _have_ with `xp-levelh` instead of `xp-level`. `xp-level` will take the given number of levels away once a player ranks up.

That's our first rank in rankups.yml done, so let's use `/pru reload` to apply the changes.

**IMPORTANT:** If you use LuckPerms `displayname.<name>` feature, you should use the display names for your groups instead of the literal group names in rankups.yml lines like `rank:`, `next:`, `from:`, `to:`, etc.

We want the default rank people start in to be the beginner rank, so we're going to run the command:

    /lp group default setdisplayname beginner

Alternatively, you could use `rank: default` in the config and not set the display name, but displaynames allow you to customize the group names like `rank: beginner` to show as `beginner` in `/ranks`, which looks a bit nicer than `default`.

Let's also create the group `member`, otherwise Rankup won't change the player's group:

    /lp creategroup member

Now, make sure you're in the default group named beginner and type /rankup to rankup the ladder to member.

Let's say you don't have the xp levels needed. It says in chat:

    You need {MONEY} money to rankup.

Oh no! Looks like something's broken. We didn't write money anywhere!

Don't worry! Nothing has broken yet. This is just the default message when you don't satisfy the requirements for a rankup step.

Lets change our default messages!

Open the `locale` folder and open `en.yml` or your locale of choice. At the very top of the file, you can see the message we just recieved in chat: `requirements-not-met: "You need {MONEY} money to rankup."`. We could change the message here to something about `{AMOUNT_DONE xp-levels}`, but what if we wanted to add more ranks that needed money to rankup? It wouldn't make sense for future rankups that need money. Luckily Rankup is highly configurable, allowing you to change default/canned messages and messages on a per-rank basis. Let's go back to rankups.yml.

```yaml
beginner:
  rank: beginner
  next: member
  requirements:
  - xp-level 5
  rankup:
    requirements-not-met: "&cYou have {AMOUNT_DONE xp-level}, and need {AMOUNT xp-level} xp levels to rankup!"
```

Here we've copied the message and a heading for `rankup:`. This tells rankup which section of the locale's messages we are overwriting for this rankup. The path for custom messages for rankups must be the same as in our locale file.

Notice that we are using the **AMOUNT_DONE** and **AMOUNT** [config placeholders](https://github.com/okx-code/Rankup3/wiki/Config-Placeholders). These show how much progress a player has made towards different requirements.

Let's try ranking up with the new message:

    You have 0, and need 5 xp levels to rankup!

That looks much better! Now let's try giving ourselves the 5 xp levels and ranking up now.

    /xp set @p 5 levels
    /rankup

Hmm, we hover over the emerald block and it says "Confirm. Rankup to member", but it doesn't say anything about needing the xp levels. Maybe we should do someting about that.

![Confirm. Rankup to member.](https://i.imgur.com/US7layr.png)

Go back to locale/en.yml and find the `rankup.gui.rankup` section. You can see here it has what we saw:

```yaml
  rankup:
    material: EMERALD_BLOCK
    # index can be separated by spaces to show in multiple groups
    # for example: 0-3 9-12 18-21
    # you can also just use a single number instead of a range.
    index: 0-3
    name: '&a&lConfirm'
    # lore is optional
    lore: '&6Rankup to &b{RANK}'
```

We're going to change the lore to tell players how many xp levels they need. We could do it in this file, but again, it would apply for all the ranks. Let's just change it for this one rank.

Modify your rankups.yml like so:

```yaml
beginner:
  rank: beginner
  next: member
  requirements:
  - xp-level 5
  rankup:
    requirements-not-met: "&cYou have {AMOUNT_DONE xp-level}, and need {AMOUNT xp-level} xp levels to rankup!"
    gui:
      rankup:
        material: EMERALD_BLOCK
        index: 0-3
        name: '&a&lConfirm'
        lore: |-
          &6Rankup to &b{RANK}
          &eCosts {AMOUNT xp-level} xp levels.
```
Save and run `/pru reload`, and try `/rankup` again.

![Now showing how much it costs](https://i.imgur.com/Fao0ueo.png)

This is much better!

That just about covers all the basics of setting up Rankup. For more information, look at the comments in the configuration files or on other pages here on the wiki.