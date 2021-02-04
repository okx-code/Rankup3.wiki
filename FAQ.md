### Where should I start using this plugin?
> [Try the step by step configuration examples!](https://github.com/okx-code/Rankup3/wiki/Configuration-Example)
### Where can I find the latest default files for updating?
> [You can see the default config here.](https://github.com/okx-code/Rankup3/tree/master/src/main/resources)
### Where are a players' rankups stored in Rankup?
> Rankup doesn't save them! Instead, your permission plugin stores a player's group information and provides it to Vault.  
> Rankup uses what's provided to Vault to place a player on the ladder if possible. (example: a player's primary-group in LP)
### What should I save when migrating to a new host?
> When migrating, first you should make a copy of all the files in your `/plugins/rankup` directory to use on the new host.  
> Then use the migration information included with your permission plugin to maintain players' rankups on the new host.
### When I /rankup it still says `You need {MONEY} money to rankup.`
> You can read about why this message is displayed in [this section of the Configuration Example](https://github.com/okx-code/Rankup3/wiki/Configuration-Example#your-first-rank).  
> You can read about how to change the message's contents in [this section of the Configuration Example](https://github.com/okx-code/Rankup3/wiki/Configuration-Example#deciding-on-options).
### Do I need to add a command to manually change a player's group?
> No, Rankup automatically changes a player's groups when [`permission-rankup: false`](https://github.com/okx-code/Rankup3/blob/2bb17a0b714c36f0985a2973be849964766d8b98/src/main/resources/config.yml#L37-L43) (default).
### Does this clear a player's other groups or just change their rankup group?
> Rankup only changes the groups specified by the given rankup step in your [rankups.yml](https://github.com/okx-code/Rankup3/blob/master/src/main/resources/rankups.yml) when [`permission-rankup: false`](https://github.com/okx-code/Rankup3/blob/2bb17a0b714c36f0985a2973be849964766d8b98/src/main/resources/config.yml#L37-L43) (default).
### When I /rankup and/or /prestige, I don't get any rank or prestige. What do I do?
> This is a known issue if using GroupManager. GroupManager does not support Vault correctly, as it has not been updated since 1.7.  
> If you are on any permission manager not supported by Vault, like GroupManager or PermissionsEx, there are steps to [migrate to LuckPerms, the permissions plugin used in this wiki's example configurations, here](https://luckperms.net/wiki/Migration).  
### When I /rankup and/or /prestige, my rank/prestige doesn't change. What do I do?
> Make sure the group you want to rankup to actually exists in your Vault-Compatible group management plugin and has the same name.
> Otherwise, verify your groups are named identically to the rankup step's [`rank:`](https://github.com/okx-code/Rankup3/blob/2bb17a0b714c36f0985a2973be849964766d8b98/src/main/resources/rankups.yml#L12) and [`next:`](https://github.com/okx-code/Rankup3/blob/2bb17a0b714c36f0985a2973be849964766d8b98/src/main/resources/rankups.yml#L14) in your [rankups.yml](https://github.com/okx-code/Rankup3/blob/master/src/main/resources/rankups.yml). If the error occurs with `/prestige`, also check that prestiges have [been enabled in config.yml](https://github.com/okx-code/Rankup3/blob/64dafd2171029df556f279ec46cc062f6974b87e/src/main/resources/config.yml#L21).
### Why don't players automatically rankup when I have Auto-Rankup enabled?
> Auto-rankup needs the permission rankup.auto. It's provided by default but you may have negated it.
### What Rankup version do I need for Minecraft version 1.16/1.15/1.14/1.13/1.12/1.11/1.10/1.9/1.8/1.7?
> The latest Rankup version supports all Minecraft versions.
### Can I use a CraftBukkit server with Rankup?
> Do not use CraftBukkit with Rankup. Spigot or Paper are recommended.
### I'm getting a PlaceholderAPI error:
> `Caused by: java.lang.ClassNotFoundException: me.clip.placeholderapi.PlaceholderAPI`
Update your version of Rankup.
### Can I have a GUI for /ranks or /prestiges?
> Yes, with Rankup 3.10 or newer.

### How do I write multi-line messages?

> https://yaml-multiline.info/
>
> tl;dr
> use either |- and newlines or double quotes and \n
##### Example Block Style with |-
```yaml
message: |-
  firstline
  secondline
```
> will appear in chat as  
```
firstline
secondline
```  
#### OR  
##### Example Double Quoted Style with \n  
```yaml
message: "firstline\nsecondline"
```
> will appear in chat as
```
firstline
secondline
```  
Of these two, the first is recommended by Okx.  
The other newline behaviour options detailed in https://yaml-multiline.info/ are not recommended for beginners and are not included in default configurations.