PlotSquared uses the [Guava EventBus](https://github.com/google/guava/wiki/EventBusExplained) to register listeners and dispatch events.

# Event List

Events can be found at https://github.com/IntellectualSites/PlotSquared/tree/v5/Core/src/main/java/com/plotsquared/core/events

# Registering a Listener

Registering a listener is super easy. Add the `@Subscribe` annotation to any methods that are listening to events, register the class with the EventBus through `PlotAPI#registerListener(Class)` and you're done!

```java
public class P2Listener {

  public void P2Listener(PlotAPI api) {
    api.registerListener(this)
  }

  @Subscribe
  public void onPlayerEnterPlot(PlayerEnterPlotEvent e) {
    //do stuff
  }
}
```

An alternative to the above would be to register the listener elsewhere, for example:

```java
public class MyPlugin extends JavaPlugin {

	@Override
	public void onEnable() {
		PlotAPI plotApi = new PlotAPI();
		api.registerListener(new P2Listener());
	}

}
```
```java

public class P2Listener {

  @Subscribe
  public void onPlayerEnterPlot(PlayerEnterPlotEvent e) {
    //do stuff
  }
  
}
```