EnchantmentListeners are the way you listen to events.

EnchantmentListeners are easy to make, just create a new method, and annotate it with:

@EnchantmentListener(type = ListenerType.TYPE)

With TYPE as the listener type you are listening for.

The method has to take an EnchantmentEvent as the argument, you can specify the type of event or not.

```
@EnchantmentListener(type = ListenerType.BLOCKBREAK)
public void onBlockBreak(EnchantmentEvent<BlockBreakEvent>) {
    event.getUser().sendMessage("Block break!");
}
```

You can replace BlockBreakEvent with ? if you don't need direct access to the event.

See [[Events.md|Events.md]] for a list of events.
If an event is not compatible with the latest version, it will not be called (for instance ListenerType.RIPTIDE).