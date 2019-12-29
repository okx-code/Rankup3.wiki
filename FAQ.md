#### Could you show me an example config?

[You can see the default config here.](https://github.com/okx-code/Rankup3/tree/master/src/main/resources)

#### Does this clear a player's other groups or just change their rankup group?

It just changes their rankup group.

#### Do I need to add a command to manually change a player's group?

No, the plugin does this for you.

#### When I /rankup, my rank doesn't change?

If you're using GroupManager, this is a known issue. Stop using a plugin last updated for 1.7. GroupManager does not support Vault correctly.

#### When I /rankup, I don't get any rank?

Make sure you have created the group that you're ranking up to actually exists and is created.

#### What Rankup version do I need for Minecraft version 1.15/1.14/1.13/1.12/1.11/1.10/1.9/1.8/1.7?

The latest Rankup version supports all Minecraft versions.

#### I'm getting a PlaceholderAPI error:
`Caused by: java.lang.ClassNotFoundException: me.clip.placeholderapi.PlaceholderAPI`
Update your version of Rankup.

#### Can I have a GUI for /ranks or /prestiges?
That is not possible with Rankup.

#### How do I have messages multiple lines long?

https://yaml-multiline.info/

tl;dr
```yaml
message: |-
  firstline
  secondline
```
will appear in chat as
```
firstline
secondline
```