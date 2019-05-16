Rankup has an API which can be easily hooked in to.
Firstly, to get an instance of the plugin, use
```java
JavaPlugin.getPlugin(sh.okx.rankup.Rankup.class)
```
[Rankups](https://github.com/okx-code/Rankup3/blob/master/src/main/java/sh/okx/rankup/RankList.java) can be retrieved though `Rankup#getRankups()`

## Custom requirements and operations

If you would like to register your own requirements or operations through Rankup, listen to the event [`sh.okx.event.RankupRegisterEvent`](https://github.com/okx-code/Rankup3/blob/master/src/main/java/sh/okx/rankup/RankupRegisterEvent.java).

When it is called, you can use `RankupRegisterEvent#addRequirement` and `RankupRegisterEvent#addOperation` to register requirements and operations.

Please note that this event can be called multiple times, such as when `/pru reload` is run. 

### Creating requirements

Rankup employs the prototype pattern for requirements. One instance is created, and it is cloned for each rank that has said requirement. Therefore, you must provide functionality for this.

Here is a simple example requirement for a player to be in a certain gamemode:

```java
public class GamemodeRequirement extends Requirement {
  public GamemodeRequirement(Rankup plugin, String name) {
    super(plugin, name);
  }

  protected GamemodeRequirement(Requirement clone) {
    super(clone);
  }

  @Override
  public boolean check(Player player) {
    return player.getGameMode().name().equalsIgnoreCase(getValueString());
  }

  @Override
  public Requirement clone() {
    return new GamemodeRequirement(this);
  }
}
```

You may also implement `double Requirement#getRemaining(Player)` which, by default, returns `getValueDouble()` but is implemented  for requirements where you may have a certain progress through (ie, a monetary requirement). This is used for placeholders only.

There is also an additional class, [`sh.okx.rankup.requirements.DeductibleRequirement`](https://github.com/okx-code/Rankup3/blob/master/src/main/java/sh/okx/rankup/requirements/DeductibleRequirement.java), which can do something with a player when they successfully /rankup using that requirement.

If you need any help, please, contact me on [Rankup's Discord server](https://discord.gg/H4Wqu4D).