## The Basics
Firstly you need to know a couple things:
* Rankup requires you to make groups using a group management plugin. We recommend **[LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/)** and we will be using it throughout this example.
* Each rank needs a name, rank, next rank and a requirement to be valid.
* You can only have one starter rank, multiple _"roots"_ aren't possible yet.
* The last rank of a _"ladder"_ (all the ranks) doesn't have to be listed. the previous one will refer to it and that is enough.
* If you put a "#" in the code, everything that comes after it is known as a _"comment"_. Meaning, that it is just a comment and the plugin will ignore that text. If you're using a source code text editor like Notepad++, which we recommend, it will be a different color than the rest of the "real" code.

***

## Your First Rank
The first time you start your server **with Rankup installed** you will have to set up your ranks. Stop your server to safely work on the files and open the **rankups.yml** file. It will look like **[this](https://github.com/okx-code/Rankup3/blob/master/src/main/resources/rankups.yml)**. We recommend you take your time to read through it. Be sure to read all the comments (all text with a # in front of it) highlight everything and then delete the text. This will make everything easier to read.

As mentioned before, we will be using the permissions plugin **[LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/)** to manage our groups. We will be assuming you have already made groups for your ranks.

Here's an example using:
* Name: beginner (this name doesn't actually matter, it can be anything. We just named it beginner because the rank it refers to is beginner.)
* Rank: beginner
* Next: member (this is the next rank. As you can see it's not mentioned in the actual file, but it _does exist_.)
* Requirements: - 'xp-level 5' (notice the _"indentation"_ of 2 spaces. That's very important in a YAML file.)

**NOTE:** _"rank"_ and _"next"_ are **CaSE SenSItive!**

We will be building upon this example as we go on.
```yaml
beginner:
  rank: 'beginner'
  next: 'member'
  requirements:
    - 'xp-level 5'
```

Let's see what's going on, on a line-by-line basis:

1. `beginner:` This says that this part is a separate rankup. You must include this line at the start of every rank. Rankup doesn't really use the name here, so it doesn't matter what you put as long as it's different for every rank.
2. `rank: beginner` Players must be in the group called beginner to be able to use this rankup.
3. `next: member` When a player completes this rankup, we want to put them in the member group.
4. `requirements:` This starts the list of requirements a player needs to complete to rankup. You can have [many different kinds of requirements](https://github.com/okx-code/Rankup3/wiki/List-of-Requirements).
5. `- xp-level 5` But the only requirement we want is for a player to have 5 xp levels. If we wanted to let them keep the xp levels when ranking up, we could use `xp-levelh` instead of `xp-level`. `xp-level` will take the xp away once a player ranks up.

That's the rankup configuration done, so let's just do `/pru reload` to apply the changes.

If you use LuckPerms' display names feature, you should use the display names instead of the group names in rankup's config. We want the default rank people start in to be the beginner rank, so we're going to run the command:

    /lp group default setdisplayname beginner

Alternatively, you could use `rank: default` in the config and not set the display name instead of `rank: beginner`, but having it as beginner would make it show as beginner in /ranks, which looks a bit nicer.

Let's also create the member group, otherwise the plugin won't be able to put someone in that group:

    /lp creategroup member

Now, make sure you're in the default/beginner group, and type /rankup.

Let's say you don't have the xp levels needed. It says in chat:

    You need {MONEY} money to rankup.

Oh no! Looks like something's broken. We didn't put money anywhere in our config!

Actually, it's not broken. This is just the default message when you don't satisfy the requirements. Go into the Rankup configuration folder, then go into `locale`, and open `en.yml`. Right there at the top of the file, you can see the message: `requirements-not-met: "You need {MONEY} money to rankup."`. We could change the message here to something about xp-levels, but what if we wanted to add more ranks that needed money to rankup? It wouldn't make sense for the rankup that needs money. Luckily, Rankup is highly configurable and you can change messages on a per-rank basis. Let's go back to rankups.yml.

```yaml
beginner:
  rank: beginner
  next: member
  requirements:
  - xp-level 5
  rankup:
    requirements-not-met: "&cYou have {AMOUNT_DONE xp-level}, and need {AMOUNT xp-level} xp levels to rankup!"
```

We added the custom mesage here, but also a line saying `rankup:`. We need this, because if you look at `locale/en.yml` again, the `rankup:` bit is in there too. The path for custom messages for rankups must be the same as in this file.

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