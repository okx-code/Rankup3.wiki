### Could you show me an example config?
> [You can see the default config here.](https://github.com/okx-code/Rankup3/tree/master/src/main/resources)
### Do I need to add a command to manually change a player's group?
> No, Rankup automatically changes a player's groups when [`permission-rankup: false`](https://github.com/okx-code/Rankup3/blob/2bb17a0b714c36f0985a2973be849964766d8b98/src/main/resources/config.yml#L37-L43) (default).
### Does this clear a player's other groups or just change their rankup group?
> Rankup only changes the groups specified by the given rankup step in your [rankups.yml](https://github.com/okx-code/Rankup3/blob/master/src/main/resources/rankups.yml).
### When I /rankup, I don't get any rank?
> Make sure the group you want to rankup to actually exists in your group management plugin and has the same name.
### When I /rankup, my rank doesn't change?
> This is a known issue if using GroupManager. GroupManager does not support Vault correctly, as it has not been updated since 1.7.
> 
> Otherwise, verify your groups are named identically to the rankup step's [`rank:`](https://github.com/okx-code/Rankup3/blob/2bb17a0b714c36f0985a2973be849964766d8b98/src/main/resources/rankups.yml#L12) and [`next:`](https://github.com/okx-code/Rankup3/blob/2bb17a0b714c36f0985a2973be849964766d8b98/src/main/resources/rankups.yml#L14) in your [rankups.yml](https://github.com/okx-code/Rankup3/blob/master/src/main/resources/rankups.yml).
### What Rankup version do I need for Minecraft version 1.16/1.15/1.14/1.13/1.12/1.11/1.10/1.9/1.8/1.7?
> The latest Rankup version supports all Minecraft versions.
### I'm getting a PlaceholderAPI error:
> `Caused by: java.lang.ClassNotFoundException: me.clip.placeholderapi.PlaceholderAPI`
Update your version of Rankup.
### Can I have a GUI for /ranks or /prestiges?
> That is not possible with current Rankup releases. 
> 
> Ranks Gui (/ranksgui) is a planned feature only available in unstable/pre-release versions.
> 
> See the #rankup-pre-releases discord channel for more information about pre-releases if you are an Authenticated user from spigot.

### How do I have messages multiple lines long?

> https://yaml-multiline.info/
>
> tl;dr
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