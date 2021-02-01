# The Basics
### First you need to meet some requirements to use Rankup:
* Rankup requires Vault and a Vault-Compatible Group Management Plugin.
* Rankup requires a permission group for each rank/prestige to be created before it can change users' groups automatically when [`permission-rankup: false`](https://github.com/okx-code/Rankup3/blob/2bb17a0b714c36f0985a2973be849964766d8b98/src/main/resources/config.yml#L37-L43) (default).
* We strongly recommend **[LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/)** for group management and we will be using it throughout this example.

# Steps and Ladders
## `/ranks` by default shows the entire Rankup "Ladder" or discrete set of Rankups available.
## `/prestiges` instead shows the entire Prestige "Ladder" [when enabled](https://github.com/okx-code/Rankup3/blob/64dafd2171029df556f279ec46cc062f6974b87e/src/main/resources/config.yml#L21).
### Each Rankup or Prestige is a step on their respective ladder.

## Starting to Format

* [Each rank needs a name, rank, next rank, and a requirement to be valid.](https://github.com/okx-code/Rankup3/wiki/How-to-rankups.yml-and-prestiges.yml#these-are-the-4-required-sections-in-the-rankupsyml-file-necessary-for-a-rankup-to-be-considered-valid-individually)
* You can only have one starter rank as multiple _"roots"_ aren't possible. Multiple roots will cause the following error:
`[Server] ERROR [Rankup] Multiple root rankup nodes detected (a root rankup nodes is a rankup that does not have anything that ranks up to it). This may lead to inconsistent behaviour.`
* The last rankup of a ladder (all the ranks/prestiges) should refer to the last rank in `next:`. This rank should not be the `rank:` of any other step.
* If you put a "#" in the code, everything that comes after it is known as a _"comment"_. These indicate non-functional code which the plugin will ignore. Use these to embed notes in your files wherever necessary. 
* If you're using a source code editor like Notepad++, Sublime Text, Visual Studio, Emacs, Vim, etc, "syntax highlighting" may color your functional code differently from comments (which we recommend).
* Validate your code's syntax before, during, and after making changes to the .yml files specifically. **[CodeBeautify](https://codebeautify.org/yaml-validator)** provides a syntax validation service.

***

# Your First Rank
The first time you start your server **with Rankup installed** the default **[rankups.yml](https://github.com/okx-code/Rankup3/blob/master/src/main/resources/rankups.yml)**, **[config.yml](https://github.com/okx-code/Rankup3/blob/master/src/main/resources/config.yml)**, and **[locale](https://github.com/okx-code/Rankup3/tree/master/src/main/resources/locale)** will generate like **[this](https://github.com/okx-code/Rankup3/tree/master/src/main/resources)**. Stop your server once the plugins have loaded. The **[rankups.yml](https://github.com/okx-code/Rankup3/blob/master/src/main/resources/rankups.yml)** file is where you will add your ranks to. We recommend you take your time to read through it and all the comments. You can safely remove the comments and refer to them in the above link if you prefer. Make sure to preserve the syntax outside the comments if you do delete large portions of comments. 

**IMPORTANT:** If you change the configuration file while the server is running, some settings may not be applied untill the next restart. However, you can safely work on the rankups.yml, prestiges.yml, and locale files while the server is running and use the command `/rankup3 reload` or `/pru reload` to apply any saved changes from those files. Contrary to what you might believe, **reloading Rankup specifically with the command will not cause issues**. If it does, then you've made a mistake somewhere in your YAML code. Check your console, check out the **[FAQ](https://github.com/okx-code/Rankup3/wiki/FAQ)** or ask for support in the **[Rankup Section](https://discord.gg/zbkbhBj)** of Okx's Discord Server if you're a premium user.  

As mentioned before, we will be using the permissions plugin **[LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/)** to manage our groups. We will be assuming you have already made groups for your ranks.

### An Example
* beginner:
* rank: beginner
* next: member
* requirements: - 'xp-level 5'

#### **NOTE:** [though the `'beginner'` heading is unused](https://github.com/okx-code/Rankup3/wiki/How-to-rankups.yml-and-prestiges.yml#1-heading), `'rank'`, `'next'`, `'requirement'` and subsequent section names are **Case Sensitive!**

We will use this example and build on it throughout this tutorial.
```yaml
beginner:
  rank: 'beginner'
  next: 'member'
  requirements:
    - 'xp-level 5' # the indentation of 2 spaces is very important
    # because YAML files are whitespace/formatting sensitive.
```

Let's see what's going on, on a line-by-line basis:
1. [`default:`](https://github.com/okx-code/Rankup3/wiki/How-to-rankups.yml-and-prestiges.yml#1-heading) Indicates the following subsections are part of a rankup step in the rankup ladder.
2. [`rank: 'default'`](https://github.com/okx-code/Rankup3/wiki/How-to-rankups.yml-and-prestiges.yml#2-rank) Sets the group players must be in to be able to use this rankup step to "default". (`beginner` is our example current group in {OLD_RANK})
3. [`next: 'member'`](https://github.com/okx-code/Rankup3/wiki/How-to-rankups.yml-and-prestiges.yml#3-next) Sets the group assigned to the player when they've met the requirements and use `/rankup` to complete this rankup to "member". (`'member'` is our example next group in {RANK})
4. [`requirements:`](https://github.com/okx-code/Rankup3/wiki/How-to-rankups.yml-and-prestiges.yml#4-requirements) This begins the list of requirements section.
5. [`- xp-level 5`](https://github.com/okx-code/Rankup3/wiki/List-of-Requirements) This example assumes the only requirement we want for a player to rankup is 5 xp levels as deducted (as a sort of payment). If we wanted to let players keep their xp levels when ranking up, we could check how many xp levels they _have_ with `xp-levelh` (compare) instead of `xp-level` (deduct). Rankup will only take the given number of any requirement (`xp-level 5` here) away once a player successfully ranks up. We only used one requirement for this example, but you can have many different kinds of **[requirements](https://github.com/okx-code/Rankup3/wiki/List-of-Requirements)** by following the above format.  

That's our first rank in rankups.yml done, so let's use `/pru reload` to apply the changes.  
#### **IMPORTANT:** If you use LuckPerms `displayname.<name>` feature, you should **use the display names for your groups instead of the literal group names** in rankups.yml lines like `rank:`, `next:`, `from:`, `to:`, etc.

[~We want the default rank people start in to be the beginner rank, so we're going to run the command:  
`/lp group default setdisplayname beginner`
Alternatively, you could use `rank: default` in the config and not set the display name. However, displaynames allow you to customize the group names like `rank: beginner` to show as `beginner` in `/ranks`, which looks a bit nicer than `default`.~ Deprecated Solution since 3.11! Please see this instead!](https://github.com/okx-code/Rankup3/wiki/How-to-rankups.yml-and-prestiges.yml#2-display-name)  
Refer to the **[LuckPerms Wiki](https://luckperms.net/wiki/Default-Groups)** pages for default groups , your group management plugin's instructions, or the **[Rankup Section](https://discord.gg/zbkbhBj)** of Okx's Discord Server for more information or support on group handling if you're a premium user.

Assuming all users start with the 'default' group, anyone should be able to immediately see the rankup as `Current` or in-progress!  
Before trying to complete the rankup, let's create the group `member`, otherwise Rankup won't change the player's group from default:
```
/lp creategroup member
```
Now, make sure you're in the default group and type /rankup to rankup the ladder to member.  
Let's say you **don't have** the xp levels needed. It will say in chat:
```
You need {MONEY} money to rankup.
```
You might think something went wrong, but that's not the case! This is the default message when you don't meet the requirements for a rankup step.  
# Deciding on Options
### So you have 2 options:
1. Edit the `locale` for your language of choice. We will be using `en.yml`. Editing the locale is more advanced as it will require more planning. See the **[Advanced Example](https://github.com/okx-code/Rankup3/wiki/Advanced-Configuration-Example)** section for more information on changing messages to affect **all rankups**.  
or  
2. Add a section to each rankup displaying what is missing. This is the method suggested by the plugin's author Okx.  
Lets change our default messages!  
We will demonstrate both option 1. and 2., but option 1. is explored at length in the **[Advanced Example](https://github.com/okx-code/Rankup3/wiki/Advanced-Configuration-Example)**.  
### Option 1:  
[Open the `locale` folder and open your language of choice](https://github.com/okx-code/Rankup3/tree/master/src/main/resources/locale), in our case [`en.yml`](https://github.com/okx-code/Rankup3/blob/master/src/main/resources/locale/en.yml).  
At the very top of the file, you can see the message we just received in chat: `requirements-not-met: "You need {MONEY} money to rankup."`. Changing the `{MONEY}` part to `{AMOUNT <requirement>}`, or in our case `xp-level`, will "fix" the problem.  
Try changing the message like this:
```yaml
requirements-not-met: "&cThis rank requires {AMOUNT xp-level} xp levels. You have {AMOUNT_DONE xp-level}, and need {AMOUNT_NEEDED xp-level} xp levels!"
```
Let's review the message on a per-placeholder basis this time:
* `{AMOUNT xp-level}` is the placeholder for how many levels the rankup step requires, as defined in the rankup step's `requirements:` section.
* `{AMOUNT_DONE xp-level}` is the placeholder for how many levels the player _already has_.
* `{AMOUNT_NEEDED xp-level}` is the placeholder for how many levels the player _needs_.
A **[List of Requirements](https://github.com/okx-code/Rankup3/wiki/List-of-Requirements)** and **[Config Placeholders](https://github.com/okx-code/Rankup3/wiki/Config-Placeholders)** will be useful for creating your ranks' requirements and messages.  

Unfortunately, using this method **has 1 drawback**. For example, what if we wanted to add more ranks that needed money instead of xp to rankup? It wouldn't make sense for future rankups that need money! It would put us back to where we started. Luckily Rankup is highly configurable, allowing you to change canned (default) messages and messages on a **per-rank basis**. Let's go back to rankups.yml and use option 2.

### Option 2:  
```yaml
rankup:
    requirements-not-met: "&cYou have {AMOUNT_DONE xp-level}, and need {AMOUNT xp-level} xp levels to rankup!"
```
Add the section above to the rank you're making. Be sure to properly _indent it_ (2 spaces). As you can see, this is exactly the same message we wrote in Option 1. This method uses a per rank message format identical to the structure in `locale`. [You can customize the other messages from the locale by copying those lines or rewriting them into your ranks using the identical structure found in your locale.](https://github.com/okx-code/Rankup3/tree/master/src/main/resources/locale) Continuing our example, after you've pasted the provided message into `rankups.yml` your rankup step should look like this:  
```yaml
beginner:
  rank: beginner
  next: member
  requirements:
  - xp-level 5
  rankup:
    requirements-not-met: "&cYou have {AMOUNT_DONE xp-level}, and need {AMOUNT xp-level} xp levels to rankup!"
```  
Let's analyze the last 2 lines:  
1. `rankup:` tells Rankup which section of the locale's messages we are overwriting for this particular rankup. The path for custom messages for rankups **must** be the same as in our locale file. For example, changing the prestiges' messages requires `prestige:` which follows the same structure as rankup.  
2. `requirements-not-met: <text>` is the message we're overwriting from the `locale`. You need to properly _indent_ it as well (2 spaces).  
Let's try ranking up with the new message! Assuming you have 0 xp, it will look like this:
```
You have 0, and need 5 xp levels to rankup!
```
That looks much better! Now let's try giving ourselves the 5 xp levels and ranking up now.  
```
/xp set @p 5 levels
/rankup
```
**NOTE:** if using @p gives the error "Error: player not found.", use your username instead.
## Confirmation GUI
Hmm, we hover over the emerald block and it says "Confirm. Rankup to member", but it doesn't say anything about needing the xp levels. Let's do something about that!  
![Confirm. Rankup to member.](https://i.imgur.com/US7layr.png)  
Go back to locale/en.yml and find the `gui:` section under `rankup:`. Watch out that you're not using the `prestige:` section for this Rankup! (or using `rankup:` in a Prestige). Using the wrong header won't have any impact on printed messages but that's exactly the problem. Use the `rankup:` to follow along, as we'll be using that one for this first Rankup. 
### The `rankup:` settings used in the image above:  
```yaml
  rankup:
    gui:
      material: EMERALD_BLOCK
      # index can be separated by spaces to show in multiple groups
      # for example: 0-3 9-12 18-21
      # you can also just use a single number instead of a range.
      index: 0-3
      name: '&a&lConfirm'
      # lore is optional
      lore: '&6Rankup to &b{RANK}'
```
The `index` might look confusing so use this to get an idea!  
The `index` starts at 0 and goes to 8, as you can see in the image below.  
![index for ease of access](https://i.imgur.com/ObvOjki.png)  
We're going to change the lore to tell players how many xp levels they need for this rankup specifically. We could do it in the `locale`, but it would apply to all ranks, which may not match the same requirements.  
#### Modify your rankups.yml like so:  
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
#### **NOTE:** the way `lore` is written has changed! Since we wanted 2 lines instead of one, we used **[multiline formatting](https://github.com/okx-code/Rankup3/wiki/FAQ#how-do-i-write-multi-line-messages)** which lets us add as many as we like, just be sure to properly _indent_ it as always.  
Save and run `/pru reload`, which is totally safe, and try `/rankup` again.  
![Now showing how much it costs](https://i.imgur.com/Fao0ueo.png)  
This is much better!  
That just about covers all the basics of setting up Rankup. For more information, look at the comments in the configuration files, check out the **[Advanced Example](https://github.com/okx-code/Rankup3/wiki/Advanced-Configuration-Example)** or look at other pages here on the wiki!